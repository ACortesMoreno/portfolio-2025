---
layout: ../../layouts/CaseLayout.astro
title: "Por qué en Nutriplo el navegador no calcula nada"
description: "Cómo el motor clínico de Nutriplo se ejecuta solo en el servidor: licencias, un único resultado y una comprobación en CI."
date: "diciembre de 2026"
---

Nutriplo y Nutritools tienen detrás un motor de cálculo clínico: fórmulas de gasto energético, curvas de crecimiento de la OMS,
composición corporal, cuestionarios de cribado nutricional… Desde el principio del desarrollo decidí que ese motor viviera en
el servidor: la web manda las medidas, la API calcula y devuelve solo el resultado.

Los motivos eran tres.

**Licencias.** Algunas escalas de cribado tienen dueño, y su uso se paga con licencia. Si su puntuación va dentro del JavaScript
que se descarga cualquiera, la estás repartiendo, aunque la pantalla solo se la enseñe a quien tiene acceso.

**Un resultado, un sitio.** El mismo cálculo aparece en la app, en el PDF de la evaluación, en el asistente y en las páginas
públicas. Si una parte se calcula en el navegador y otra en el servidor, mantenerlas iguales depende de no equivocarse nunca.
En un dato clínico prefiero que la respuesta salga siempre del mismo código.

**Lo que es nuestro.** Las fórmulas están publicadas y son de todos. Las tablas de referencia que procesamos y revisamos a mano,
y la forma de aplicarlas, son meses de trabajo. No tiene sentido regalarlas en un archivo JavaScript.

Eso no significa cerrar nada. Las calculadoras de Nutritools son gratis y públicas, y cada una tiene una ficha que explica el
método con su fórmula y sus referencias. Lo que se decide es dónde se ejecuta el cálculo, no quién puede usarlo.

## El hueco que quedaba

Una regla así se cumple bien mientras el proyecto es pequeño. Con dos apps, un monorepo y decenas de calculadoras, en noviembre
de 2026 revisé dónde se ejecutaba cada cosa y encontré una excepción: la puntuación de los cuestionarios de cribado seguía en el
navegador, porque así el formulario podía enseñar los puntos en directo mientras respondías.

Al cerrarlo dejé escrito qué se queda en el servidor y qué no:

- En el servidor: las tablas de referencia, las fórmulas y la puntuación de los cuestionarios (puntos, bandas, puntos de corte).
- En el navegador: los formularios (preguntas, opciones, qué medida responde cada pregunta), los tipos y los textos.
- También en el navegador: los puntos de corte de clasificación y el sistema de intercambios del plan alimentario. Moverlos
  al servidor no protegía nada y habría hecho la app más lenta.

## El cambio

Lo más delicado fueron los cuestionarios de cribado (NRS-2002, SARC-F, STRONGkids, la valoración global subjetiva, los de
síndrome de realimentación y alguno más). Cada uno se partió en dos: el formulario, que puede verlo cualquiera, y la
puntuación, que vive en el servidor. El cambio tocó 86 archivos. Para no romper nada, antes de borrar el código viejo pasé un
montón de respuestas de ejemplo por las dos versiones y comparé: mismas puntuaciones, mismas bandas y mismos errores de
validación en los nueve cuestionarios.

Las páginas públicas de Nutritools (las calculadoras gratis que traen tráfico de Google) siguen la misma regla sin que quien
las visita note nada: el cálculo se hace al generar la web, Astro lee el motor en el servidor y escribe el HTML con los números
ya puestos. Las gráficas de crecimiento las dibuja la API (SVG a PNG) y la web solo recibe la imagen.

## Que no vuelva a pasar

Una norma que depende de que me acuerde no dura. Así que añadí una comprobación al CI (`layers:check`): recorre el código que
acaba en el navegador (las webs, las landings y los paquetes de interfaz) y falla si alguno importa el código de servidor del
motor o alguna de las funciones de puntuación. Pasada sobre el código de antes del cambio, habría parado 17 archivos.

## Lo que costó

- **El formulario dejó de puntuar en directo.** Antes veías los puntos sumarse mientras respondías; ahora pone «Se calcula al
  enviar» y la puntuación llega con el resultado. Es peor experiencia, y lo asumí.
- **Más peticiones y algo más de espera.** Cada cálculo es una ida y vuelta a la API, y la web tiene que manejar los estados
  de carga y los errores de red que antes no existían.

## Lo que haría distinto

Poner la comprobación automática el primer día, junto con la regla. La decisión era buena desde el principio, pero una norma que
solo está en la cabeza de quien programa acaba teniendo excepciones. Una comprobación en el CI no las deja pasar.
