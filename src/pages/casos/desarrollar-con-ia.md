---
layout: ../../layouts/CaseLayout.astro
title: "Cómo desarrollo con IA sin perder el control del código"
description: "Reglas en el repositorio, comprobaciones de CI que rompen el build y lo que no delego: así trabajo a diario con un asistente de código en dos SaaS en producción."
date: "diciembre de 2026"
---

Trabajo a diario con un asistente de código, Claude. Desde octubre de 2026, casi 9 de cada 10 commits del monorepo de Nutriplo y
Nutritools lo llevan como coautor. No me parece algo que haya que esconder. Lo que me parece interesante es qué hago para que ese
código siga siendo mío: que lo entienda, que cumpla las reglas del proyecto y que nada delicado llegue a producción sin pasar
por mí.

## El repositorio se acuerda por la IA

La IA no recuerda lo que le dije la semana pasada, así que todo lo que tiene que respetar está escrito en el propio repo. Hay un
`AGENTS.md` con la estructura y las reglas que no se tocan, un mapa de qué paquete puede importar a cuál, y guías por tema (cómo
se prueba, cómo se despliega, cómo se nombran los errores de la API) que solo se cargan cuando hacen falta.

Algunas reglas son de sentido común y aun así conviene escribirlas. Cada cambio va con sus tests en cada capa que toca, y un
arreglo empieza por un test que falla sin él. Los tests no usan red, ni la hora real, ni azar, porque si no se pueden repetir no
sirven. Si cambias un paquete compartido, tienen que pasar los tipos y los tests de las dos apps. Y si renombras algo que ya está
guardado en las evaluaciones de los pacientes, la migración de datos va en el mismo cambio.

## Lo que importa, lo para el CI

Una regla escrita se puede saltar sin querer, y la IA también se la salta. Por eso las importantes tienen una comprobación que
rompe el build. `deps:check` mira que cada paquete importe solo lo que declara. `layers:check` impide que el motor clínico
importe nada y que el código del navegador importe código de servidor (lo cuento en el
[caso de los cálculos en el servidor](/casos/calculos-en-el-servidor/)). Luego van el lint, los tipos y la validación del esquema
de Prisma, una cobertura mínima de tests que solo puede subir, y pruebas de extremo a extremo con Playwright contra un PostgreSQL
que se crea y se tira en cada ejecución.

Con eso me da igual quién haya escrito el código: si no cumple, no entra.

## Lo que decido yo

Qué se construye y cómo encaja lo decido yo: la arquitectura, los límites entre paquetes y qué datos se guardan. Todo lo que toca
pagos, datos de pacientes o migraciones lo leo y lo pruebo antes de que salga. Y lo que no tiene vuelta atrás, como un despliegue,
una migración que borra columnas o cualquier cosa con dinero de por medio, no se lo dejo hacer sola.

También la uso para buscar fallos, no solo para escribir. En noviembre le pedí una auditoría de las dos apps y del catálogo:
errores, lógica y seguridad. Salieron cosas serias que ningún test cubría. Una segunda pestaña podía crear otra suscripción de
pago encima de la primera, una suscripción que Stripe había terminado antes de tiempo seguía dando acceso y una sola petición mal
formada podía bloquear la API de gráficas. Cada arreglo llevó su test, y lo que pedía una decisión de producto lo apunté para
decidirlo yo en vez de arreglarlo a ciegas.

## Lo que me ha enseñado

Escribir y mantener las reglas lleva su tiempo, y una regla desfasada hace más daño que no tenerla. La IA tiende a poner de más:
abstracciones que nadie ha pedido, dependencias nuevas, archivos que sobran. Tengo instrucciones en contra (lo más simple que
funcione, nada «por si acaso») y aun así lo reviso en cada cambio. Y para revisar bien un cambio en pagos o en concurrencia tienes
que entenderlo mejor que si lo hubieras escrito tú. Trabajar así no me ha hecho saber menos; me obliga a saber más.

Al principio fui añadiendo reglas y comprobaciones después de cada susto, y el código de esa época es el que más he tenido que
rehacer. Hoy las escribiría antes de pedirle la primera línea.
