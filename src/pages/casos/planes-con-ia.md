---
layout: ../../layouts/CaseLayout.astro
title: "Un plan alimentario semanal con IA que no se cobra dos veces"
description: "Planes alimentarios generados con IA entre dos servicios: pedidos idempotentes, leases en PostgreSQL y un presupuesto por usuario."
date: "diciembre de 2026"
---

En Nutriplo y Nutritools, la nutricionista define cuánto tiene que comer su paciente (calorías, macros y porciones de cada
grupo de alimentos por comida) y pulsa «Generar con IA». Unos minutos después tiene la semana entera: recetas elegidas de
nuestro catálogo, adaptadas a las porciones de cada comida y, si no hay ninguna que encaje, escritas nuevas. Respeta alergias,
dieta y lo que el paciente no come, y deja una nota explicando las decisiones.

Hacer que la IA proponga recetas fue lo fácil. Lo difícil fue todo lo que pasa alrededor.

## Dos servicios y un trabajo lento

Las recetas viven en un servicio aparte, el catálogo, que es el que habla con los modelos: Claude para escribir, adaptar y
revisar recetas, y Gemini para hacer las fotos de las que no tienen. Un plan tarda varios minutos y cuesta dinero de verdad en
cada llamada. La app pide el plan y luego tiene que enterarse de cuándo acaba, traerlo e importarlo.

Con un trabajo así, cualquier fallo de red es un problema de dinero. Si la app pide un plan y la respuesta no llega (un timeout,
el proxy reiniciando), no sabe si el catálogo lo recibió. Si lo vuelve a pedir, puede pagarlo dos veces. Si no lo pide, puede
que nunca llegue.

La solución fue una clave única por pedido. La app genera la clave antes de enviarlo y, si duda, lo reenvía con la misma.
El catálogo busca primero si ya tiene un plan con esa clave y, si lo tiene, lo devuelve sin hacer nada más. Así un reintento
nunca genera ni cobra un segundo plan.

## El proceso que vigila los pedidos

En la API corre un proceso que cada 15 segundos revisa los pedidos en curso. La API puede tener varias instancias, así que
cada pedido se reserva con un *lease* en PostgreSQL (`UPDATE … RETURNING` con `SKIP LOCKED` y un token): solo la instancia
que lo tiene puede tocarlo y, si se cae, el pedido queda libre a los pocos minutos para otra.

Algunas reglas que salieron de casos reales:

- **Turnos y esperas.** El pedido que lleva más tiempo sin revisarse va primero, y uno que falla espera cada vez más (hasta
  media hora) sin quitarle el turno a los demás.
- **Plazos.** Un pedido que el catálogo nunca confirmó se reenvía durante una hora y luego se da por perdido. Uno que no
  termina en unas horas, también. Nada se queda «generando» para siempre.
- **Importar una sola vez.** La semana se reescribe en una única transacción, y el pedido se cierra dentro de esa misma
  transacción. Si algo falla a mitad, el plan queda como estaba. Si dos instancias llegaran a la vez, solo una importa.
- **Un pedido por plan.** Un índice único parcial impide tener dos en curso para el mismo plan.
- **El aviso por correo** se reclama antes de enviarlo y se libera si falla, para reintentarlo sin mandar dos.

## Cuánto puede gastar cada usuario

En Nutriplo, cada usuario tiene un presupuesto de IA por ciclo de facturación. El catálogo lo respeta como un límite duro: antes de cada llamada al modelo
reserva su peor caso posible (todo lo que se envía contado como tokens, más el máximo de salida) y, si no cabe, no la hace.
Al terminar descuenta lo que costó de verdad.

Reservar siempre el peor caso tenía una trampa: el peor caso de escribir una receta nueva es unas diez veces lo que cuesta
normalmente, así que con esa cuenta un plan se habría quedado sin presupuesto en la primera receta. Al final hay dos niveles.
Cada llamada reserva su peor caso mientras corre, pero una cadena de pasos (escribir la receta y revisarla) empieza si queda
el doble de su coste típico.

Y un plan nunca falla por falta de presupuesto. Se entrega con lo que se hizo hasta ese momento, los huecos quedan vacíos para
que la nutricionista los rellene y la nota explica por qué. El usuario paga solo lo gastado.

## Que la IA no se invente una receta mala

Una receta que escribe la IA no entra en el catálogo sin una segunda lectura de otro modelo, que hace de editor. Si esa
lectura falla o no hay presupuesto para ella, la receta se queda en borrador y no se sirve, aunque ya se haya pagado.

Además, cuando una receta se sirve a un tamaño muy distinto del original (el doble, la mitad), un modelo más barato revisa que
siga teniendo sentido, sobre todo lo que no cuenta en las porciones: el agua, la sal y las especias no pueden crecer en la misma
proporción que el resto. El veredicto se guarda por receta y proporción, y se reutiliza en cualquier plan que vuelva a pedir lo mismo.

Las fotos de las recetas se hacen por lotes, con la API Batch de Gemini, que cuesta la mitad que pedirlas una a una. Tarda unos
minutos más (2 de mediana y 4 en el percentil 90, medido en producción) y, si una no llega a tiempo, el plan se entrega con
una imagen de respaldo y esa foto la terminamos nosotros a nuestra cuenta.

## Lo que costó

- **Mucho estado que guardar.** La tabla de pedidos tiene más columnas de control (lease, turnos, intentos, avisos, coste
  pendiente) que de datos del plan. Cada una está ahí por un fallo que pasó o que podía pasar.
- **Más espera para el usuario.** Entre la generación, las revisiones y las fotos por lotes, un plan tarda minutos. Por eso
  la app avisa por correo al terminar y marca el plan en el menú hasta que se abre.
- **Probarlo es caro.** Cada prueba real con los modelos cuesta dinero, así que casi todo se prueba con el catálogo simulado
  y errores forzados: solo los pedidos de IA tienen 57 tests, entre ellos la cola llena, el proxy devolviendo un 404 mientras
  reinicia, un lease perdido justo antes de importar o un correo que no se pudo enviar.

## Lo que haría distinto

Diseñar la clave única y el presupuesto antes que la primera llamada al modelo. Con la IA, la tentación es empezar por el
prompt, pero en un producto de pago lo que más trabajo da es que cada fallo de red no se convierta en un cobro doble o en un
plan perdido.
