---
layout: ../../layouts/CaseLayout.astro
title: "Cobrar en la moneda de cada país con Stripe"
description: "Suscripciones con Stripe en casi 30 países: un precio con varias monedas, el país de cada cliente y tests con eventos reales."
date: "diciembre de 2026"
---

A Nutriplo se suscriben nutricionistas de España y de casi toda Latinoamérica. A una nutricionista de Lima no le puedes cobrar
lo mismo que a una de Madrid, y tampoco tiene ganas de ver el precio en dólares y echar cuentas con el cambio. Por eso cada país
paga en su moneda y con un precio pensado para ese mercado: euros en España y el resto de Europa, pesos en México, Chile,
Colombia o Argentina, soles en Perú, reales en Brasil, y dólares donde la economía está dolarizada o donde Stripe no maneja la
moneda, como en Venezuela o Cuba.

## Más de cien precios, o uno

Lo primero que se me ocurrió fue crear en Stripe un precio por país y por plan. Hice la cuenta y salían más de cien precios que
mantener a mano. Lo descarté enseguida.

Ahora cada plan tiene un único precio en Stripe con importes en varias monedas (`currency_options`). La API guarda qué moneda
corresponde a cada país y, al crear la suscripción, le pide a Stripe el importe en esa moneda. Si el precio aún no la tiene,
cobra en la moneda por defecto y lo deja anotado en el registro. Prefiero eso a que el pago falle.

## Saber de dónde es cada cliente

Parecía la parte fácil y fue la que más vueltas me dio.

El país lo elige la profesional al registrarse y después ya no se puede cambiar desde la configuración. Si se pudiera, bastaría
con ponerse en el país más barato. Ese es el dato con el que se cobra.

La IP la uso solo para enseñar precios. La página de precios muestra el importe en la moneda de quien la visita, con el país que
le da la CDN, pero al pagar la API vuelve a calcular la región por su cuenta. Y solo hace caso a esas cabeceras de país si la
petición viene de verdad de ese proxy, porque si no cualquiera podría inventárselas.

Faltaba un agujero: con una VPN se podía pagar el precio de otro país. Lo cerré exigiendo que los precios regionales se paguen
con una tarjeta de ese país. Si pagas en pesos chilenos, la tarjeta tiene que ser chilena. En euros y dólares no lo compruebo.

## Detalles que rompen cosas

Hay monedas sin decimales. En pesos chilenos o en guaraníes Stripe no cuenta céntimos, así que 10.000 CLP se mandan como 10000 y
no como 1000000. Un despiste ahí multiplica o divide el precio por cien, y el formato de importes de la web y de los correos
tiene en cuenta esa lista.

Con los descuentos pasa algo parecido. Conviven tres tipos de código: el de una colega que te invita, el de un socio y las
promociones normales. Un cupón de importe fijo creado en otra moneda se rechaza, porque quitarle 10 euros a un precio en pesos
no tiene sentido.

Y los webhooks. Stripe reintenta los eventos y a veces manda dos casi iguales para lo mismo (`invoice.paid` e
`invoice.payment_succeeded`). Cada evento se procesa una sola vez: guardo una marca con su id antes de procesarlo y, si algo
falla, la borro para que el reintento de Stripe entre.

## Tests que pasaban y no probaban nada

Los primeros tests de webhooks usaban eventos escritos a mano, con la forma que indican los tipos del SDK, y pasaban todos. El
problema es que probaban lo que yo creía que mandaba Stripe. Los webhooks llegaban en una versión más nueva de su API, en la que
las facturas ya no traen dos campos que el código leía (`subscription` y `payment_intent`). Con eventos inventados eso no podía
salir nunca.

Lo arreglé capturando eventos reales en el modo de prueba de Stripe (primer pago, renovación, pago fallido, disputa…) y pasándolos
por el código de las dos apps. Contra el código anterior al arreglo fallaban seis. También hay un test que fija la versión de la
API del SDK: si alguien la cambia, obliga a capturar los eventos de nuevo y revisar el código.

## Lo que no ha quedado redondo

Una nutricionista registrada en Chile que solo tiene tarjeta española no puede pagar el precio chileno con ella. El pago se
rechaza y hay que explicárselo bien para que no parezca un fallo nuestro. Si alguien se muda, el país se cambia a mano. Y cada
precio nuevo necesita sus importes en todas las monedas: si falta una no se rompe nada, pero esa persona paga en la moneda por
defecto.

Si volviera a empezar, capturaría los eventos reales de Stripe desde el primer día. Unos tests que pasan con datos inventados te
dan una tranquilidad que no es real, y con los pagos es donde menos te la puedes permitir.
