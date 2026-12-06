---
layout: ../../layouts/CaseLayout.astro
title: "Por qué en Nutriplo el navegador no calcula nada"
description: "Cómo el motor clínico de Nutriplo se ejecuta solo en el servidor: licencias, un único resultado y una comprobación en CI."
date: "diciembre de 2026"
---

Detrás de Nutriplo y Nutritools hay un motor de cálculo clínico: fórmulas de gasto energético, curvas de crecimiento de la OMS,
composición corporal, cuestionarios de cribado nutricional. Desde el principio lo puse en el servidor. La web manda las medidas,
la API calcula y devuelve el resultado, y en el navegador no hay ni una fórmula.

Lo decidí por varias razones. Algunas escalas de cribado tienen dueño y se usan con licencia de pago; si su puntuación va dentro
del JavaScript que se descarga cualquiera, la estás repartiendo, aunque la pantalla solo se la enseñe a quien tiene acceso.
Además, el mismo cálculo sale en la app, en el PDF de la evaluación, en el asistente y en las páginas públicas, y si una parte se
calcula en el navegador y otra en el servidor, que coincidan depende de no equivocarse nunca. Con datos clínicos prefiero que la
respuesta salga siempre del mismo código. Y está el trabajo propio: las fórmulas son públicas, pero las tablas de referencia que
procesamos y revisamos a mano, y la manera de aplicarlas, nos han llevado meses.

Eso no quiere decir que esté cerrado. Las calculadoras de Nutritools son gratis y cada una tiene una ficha con su fórmula y sus
referencias. Lo que decido es dónde se ejecuta el cálculo, no quién puede usarlo.

## La excepción que se coló

Una regla así se respeta sola mientras el proyecto es pequeño. Con dos apps, un monorepo y decenas de calculadoras, ya no. En
noviembre de 2026 revisé dónde se ejecutaba cada cosa y encontré una excepción: la puntuación de los cuestionarios de cribado
seguía en el navegador. Se había quedado ahí para que el formulario pudiera ir sumando puntos en directo mientras respondías.

Al arreglarlo dejé por escrito qué va en cada lado. En el servidor, las tablas de referencia, las fórmulas y la puntuación de los
cuestionarios, con sus puntos, bandas y puntos de corte. En el navegador, los formularios (preguntas, opciones, qué medida
responde cada pregunta), los tipos y los textos. Los puntos de corte de clasificación y el sistema de intercambios del plan
alimentario también se quedaron en el navegador: llevarlos al servidor no protegía nada y habría hecho la app más lenta.

Lo más delicado fueron los cuestionarios (NRS-2002, SARC-F, STRONGkids, la valoración global subjetiva, los de síndrome de
realimentación y alguno más). Partí cada uno en dos: el formulario, que puede ver cualquiera, y la puntuación, que vive en el
servidor. Fueron 86 archivos. Antes de borrar el código viejo pasé un montón de respuestas de ejemplo por las dos versiones y las
comparé. En los nueve cuestionarios salían las mismas puntuaciones, las mismas bandas y los mismos errores de validación.

Las calculadoras públicas de Nutritools, las que traen visitas desde Google, siguen la misma regla sin que se note. Astro ejecuta
el motor en el servidor al generar la web y escribe el HTML con los números ya puestos. Las gráficas de crecimiento las dibuja la
API (de SVG a PNG) y a la web solo le llega la imagen.

## Una comprobación en el CI

No me fío de una norma que depende de que me acuerde. Añadí al CI una comprobación (`layers:check`) que recorre todo el código
que acaba en el navegador (las webs, las landings y los paquetes de interfaz) y falla si alguno importa el código de servidor del
motor o una función de puntuación. Pasada sobre el código de antes del cambio, habría parado 17 archivos.

Perdí una cosa que me gustaba. El formulario ya no suma los puntos mientras respondes: ahora pone «Se calcula al enviar» y la
puntuación llega con el resultado. Además cada cálculo es una ida y vuelta a la API, y la web tiene que manejar estados de carga
y errores de red que antes no existían. Lo asumí.

La decisión de fondo era buena desde el principio. Lo que haría distinto es poner la comprobación del CI el mismo día que la
regla, porque mientras una norma solo está en la cabeza de quien programa, acaba teniendo excepciones.
