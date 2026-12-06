---
layout: ../../layouts/CaseLayout.astro
title: "Un plan alimentario semanal con IA que no se cobra dos veces"
description: "Planes alimentarios generados con IA entre dos servicios: pedidos idempotentes, leases en PostgreSQL y un presupuesto por usuario."
date: "diciembre de 2026"
---

La nutricionista pone las calorías, los macros y las porciones de cada comida de su paciente, pulsa «Generar con IA» y a los
pocos minutos tiene la semana hecha. Las recetas salen de nuestro catálogo, ajustadas a esas porciones, y cuando ninguna encaja
se escribe una nueva. Se respetan las alergias, la dieta y lo que el paciente no come, y al final queda una nota que explica
por qué se eligió cada cosa.

Conseguir que el modelo propusiera recetas razonables me llevó menos tiempo del que esperaba. Casi todo el trabajo estuvo en
otra parte: en que un corte de red no nos costara dinero.

## Pagar dos veces el mismo plan

Las recetas viven en un servicio aparte, el catálogo, que es el que llama a los modelos. Claude escribe, adapta y revisa
recetas, y Gemini hace las fotos de las que no tienen. La app pide el plan, espera y lo importa cuando está listo. Un plan tarda
minutos y cada llamada al modelo se paga.

Imagina que la app manda el pedido y la respuesta no vuelve, porque el proxy se estaba reiniciando o saltó un timeout. La app no
sabe si el catálogo lo recibió. Si lo repite, a lo mejor paga dos planes. Si no lo repite, a lo mejor no llega ninguno.

Lo resolví con una clave por pedido que la app genera antes de enviarlo. Si tiene dudas, reenvía con la misma clave, y el
catálogo, antes de hacer nada, mira si ya tiene un plan con ella. Si lo tiene, devuelve ese. Un reintento nunca genera un
segundo plan.

En la API hay un proceso que cada 15 segundos repasa los pedidos abiertos. Como puede haber varias instancias de la API, cada
pedido se reserva con un *lease* en PostgreSQL (`UPDATE … RETURNING` con `SKIP LOCKED` y un token). Mientras lo tiene una
instancia, las demás no lo tocan, y si esa instancia se cae, a los pocos minutos queda libre para otra.

Muchas de las reglas de ese proceso las fui añadiendo después de ver fallar algo. El pedido que lleva más rato sin revisarse va
el primero, y el que falla espera cada vez un poco más, hasta media hora, sin quitarle el turno a nadie. Si el catálogo nunca
confirma un pedido, se reenvía durante una hora y después se da por perdido; lo mismo si no termina en unas horas. No quería
planes «generando» para siempre. La semana se importa en una sola transacción que también cierra el pedido, así que si algo
falla a mitad el plan se queda como estaba, y si dos instancias llegan a la vez solo importa una. Un índice único parcial
impide que haya dos pedidos abiertos para el mismo plan. Hasta el correo de «tu plan está listo» se reserva antes de enviarlo y
se libera si falla, para poder reintentarlo sin mandar dos.

## Un tope de gasto que no rompa el plan

En Nutriplo cada usuario tiene un presupuesto de IA por ciclo de facturación, y el catálogo no se lo salta nunca. Antes de cada
llamada reserva lo máximo que podría costar (todo lo que envía contado como tokens, más la salida máxima). Si no cabe, no la
hace. Al acabar descuenta lo que costó de verdad.

Con esa cuenta tal cual, los planes se quedaban sin presupuesto en la primera receta nueva, porque el peor caso de escribir una
receta es unas diez veces lo que cuesta normalmente. Acabé con dos niveles: cada llamada sigue reservando su peor caso mientras
corre, pero una cadena de pasos, como escribir una receta y revisarla, arranca si queda el doble de lo que suele costar.

Tampoco quería que un plan fallara por falta de saldo. Si se acaba, se entrega lo que haya, los huecos quedan vacíos para que
la nutricionista los rellene y la nota lo explica. Se paga solo lo gastado.

## Recetas que alguien revisa

Ninguna receta escrita por la IA entra en el catálogo sin que otro modelo la lea antes, como haría un editor. Si esa segunda
lectura falla o ya no hay presupuesto para hacerla, la receta se queda en borrador y no se sirve, aunque ya se haya pagado.

Hay otro problema menos evidente. Cuando una receta se sirve al doble o a la mitad de su tamaño, el agua, la sal y las especias
no pueden crecer igual que el resto, y eso no lo recogen las porciones. En esos casos un modelo más barato revisa que la receta
siga teniendo sentido. El veredicto se guarda por receta y proporción, y se reutiliza en cualquier plan que vuelva a pedir lo
mismo.

Las fotos se piden por lotes a la API Batch de Gemini, que cuesta la mitad. Tarda algo más: en producción, 2 minutos de mediana
y 4 en el percentil 90. Si alguna no llega a tiempo, el plan sale con una imagen de respaldo y esa foto la terminamos después,
a nuestra cuenta.

## El precio de hacerlo así

La tabla de pedidos tiene más columnas de control (lease, turnos, intentos, avisos, coste pendiente) que datos del plan, y cada
una responde a algo que falló o pudo fallar. El usuario espera minutos, así que la app le avisa por correo y marca el plan en el
menú hasta que lo abre. Y probarlo de verdad cuesta dinero, de modo que casi todo se prueba con el catálogo simulado y errores
provocados. Solo los pedidos de IA tienen 57 tests: cola llena, el proxy devolviendo un 404 mientras reinicia, un lease perdido
justo antes de importar, un correo que no sale…

Si lo empezara hoy, diseñaría la clave del pedido y el presupuesto antes de escribir el primer prompt. Con la IA apetece empezar
por el prompt, pero en un producto que cobra lo que más trabajo da es que un fallo de red no acabe en un cobro doble o en un plan
perdido.
