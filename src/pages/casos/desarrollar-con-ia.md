---
layout: ../../layouts/CaseLayout.astro
title: "Cómo desarrollo con IA sin perder el control del código"
description: "Reglas en el repositorio, comprobaciones de CI que rompen el build y lo que no delego: así trabajo a diario con un asistente de código en dos SaaS en producción."
date: "diciembre de 2026"
---
Nutriplo y Nutritools los he construido trabajando a diario con un asistente de código (Claude). No lo escondo: desde octubre de 2026,
casi 9 de cada 10 commits del monorepo llevan su firma como coautor. Lo que me interesa contar es lo otro: qué hago
yo para que eso no acabe en un código que nadie entiende ni controla.

## Las reglas viven en el repositorio

La IA no recuerda lo que le dije la semana pasada. Así que todo lo que tiene que respetar siempre está escrito en el propio repo:
un `AGENTS.md` con la estructura y las reglas que no se negocian, un mapa de paquetes con quién puede importar a quién, y guías
por tema que se cargan solo cuando hacen falta (cómo se prueba, cómo se despliega, cómo se nombran los errores de la API).

Algunas de esas reglas:
- Cada cambio va con sus tests, en cada capa que toca. Un arreglo empieza por un test que falla sin él.
- Los tests no usan red, ni la hora real, ni azar: o son reproducibles o no sirven.
- Cambiar un paquete compartido obliga a pasar los tipos y los tests de las dos apps.
- Renombrar algo que ya está guardado en las evaluaciones de los pacientes exige su migración de datos en el mismo cambio.

## Lo que no se deja a la buena voluntad, lo comprueba el CI

Una regla escrita se puede saltar sin querer, también la IA. Por eso las importantes tienen una comprobación que rompe el build:
- `deps:check`: cada paquete solo importa lo que declara.
- `layers:check`: el motor clínico no importa nada; el código del navegador nunca importa código de servidor (lo conté en el [caso
  de los cálculos en el servidor](/casos/calculos-en-el-servidor/)).
- Lint, tipos y validación del esquema de Prisma.
- Cobertura de tests con umbral: si baja, falla. El umbral solo puede subir.
- Pruebas de extremo a extremo con Playwright contra un PostgreSQL de usar y tirar.

Con eso, que el código lo escriba yo o la IA da igual: lo que no cumple, no entra.

## Qué no delego

- **Qué se construye y cómo encaja.** La arquitectura, los límites entre paquetes y qué datos se guardan los decido yo.
- **Revisar lo delicado.** Lo que toca pagos, datos de pacientes o migraciones no sale a producción sin que yo lo lea y lo pruebe.
- **Lo que no se puede deshacer.** Despliegues, migraciones que borran columnas y cualquier cosa con dinero de por medio.

## Usar la IA también para buscar fallos

En noviembre le pedí una auditoría completa de las dos apps y del catálogo: errores, fallos de lógica y seguridad. Salieron cosas
serias que ningún test cubría: una segunda pestaña podía crear otra suscripción de pago encima de la primera; una suscripción que
Stripe había terminado antes de tiempo seguía dando acceso; una sola petición mal formada podía bloquear la API de gráficas.
Cada arreglo llevó su test, y lo que necesitaba una decisión de producto quedó apuntado para decidirlo yo, en vez de
arreglarse a ciegas.

## Lo que costó

- **Escribir las reglas lleva tiempo**, y hay que mantenerlas: una regla desfasada es peor que ninguna.
- **La IA tiende a añadir de más.** Abstracciones que nadie pidió, dependencias nuevas, archivos de sobra. Tengo instrucciones
  explícitas en contra (lo más simple que funcione, nada «por si acaso») y aun así hay que vigilarlo en cada revisión.
- **Hay que saber más, no menos.** Para revisar bien un cambio en pagos o en concurrencia tienes que entenderlo mejor que si lo
  hubieras escrito tú.

## Lo que haría distinto

Escribir las reglas y las comprobaciones del CI antes de pedirle la primera línea de código. Al principio las fui añadiendo
después de cada susto, y el código de esa época es el que más he tenido que rehacer.
