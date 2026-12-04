---
layout: ../../layouts/CaseLayout.astro
title: "Cobrar en la moneda de cada país con Stripe"
description: "Suscripciones con Stripe en casi 30 países: un precio con varias monedas, el país de cada cliente y tests con eventos reales."
date: "diciembre de 2026"
---

Nutriplo se usa en España y en casi toda Latinoamérica. Una nutricionista de Lima no puede pagar lo mismo que una de Madrid, y
tampoco quiere ver el precio en dólares y hacer la cuenta con el tipo de cambio. Así que cada país paga en su moneda y con un
precio pensado para ese mercado: euros en España y el resto de Europa, pesos en México, Chile, Colombia o Argentina, soles en
Perú, reales en Brasil… y dólares en los países dolarizados o con monedas que Stripe no maneja, como Venezuela o Cuba.

## Un precio por plan, no uno por país

La forma obvia era crear en Stripe un precio distinto para cada país y cada plan. Con casi treinta países y varios planes,
eso son más de cien precios que mantener a mano.

En su lugar, cada plan tiene un solo precio en Stripe con importes en varias monedas (`currency_options`). La API tiene una
tabla de país a moneda y, al crear la suscripción, pide a Stripe el importe en la moneda que toca. Si ese precio todavía no
tiene esa moneda, cobra en la moneda por defecto del precio y lo deja anotado en el registro, en vez de fallar.

## De qué país eres

Parece lo más fácil y fue lo que más vueltas me dio.

- **El país lo elige la profesional al registrarse y luego queda fijo.** Es lo que manda para cobrar. Si se pudiera cambiar
  desde la configuración, cualquiera podría ponerse en el país más barato.
- **La IP solo sirve para enseñar precios.** La web de precios muestra el importe en la moneda de quien la visita, con el país
  que le da la CDN. Pero eso es solo para mirar: al pagar, la API vuelve a calcular la región por su cuenta. Y las cabeceras de
  país solo se aceptan si la API está de verdad detrás de ese proxy; si no, cualquiera podría mandarlas inventadas.
- **Los precios regionales piden una tarjeta de ese país.** Si pagas en pesos chilenos, la tarjeta tiene que ser chilena. Con
  euros y dólares no se comprueba. Sin esto, una VPN bastaba para pagar el precio de otro país.

## Los detalles que rompen cosas

- **Monedas sin decimales.** En pesos chilenos o guaraníes, Stripe no usa céntimos: 10.000 CLP son 10000, no 1000000. Un
  descuido aquí multiplica o divide un precio por cien. El formato de importes en la web y en los correos tiene esa lista en
  cuenta.
- **Códigos de descuento.** Conviven tres tipos: el de una colega que te invita, el de un socio y las promociones normales.
  Un cupón de importe fijo creado en otra moneda se rechaza, porque restar 10 euros a un precio en pesos no tiene sentido.
- **Webhooks repetidos.** Stripe reintenta los eventos y a veces manda dos parecidos para lo mismo (`invoice.paid` e
  `invoice.payment_succeeded`). Cada evento se procesa una sola vez: primero se guarda una marca con su id y, si el proceso
  falla, se borra la marca para que el reintento de Stripe sí se procese.

## Probar contra lo que manda Stripe de verdad

Al principio los tests de los webhooks usaban eventos escritos a mano, con la forma que dicen los tipos del SDK. Pasaban todos.
El problema es que probaban lo que yo creía que mandaba Stripe: los webhooks llegaban en una versión más nueva de su API, en
la que las facturas ya no traen dos campos que el código leía (`subscription` y `payment_intent`). Con los eventos inventados
eso no se veía nunca.

Lo arreglé capturando eventos reales en el modo de prueba de Stripe (primer pago, renovación, pago fallido, disputa…) y
haciendo que los tests los pasen por el código de las dos apps. Contra el código de antes del arreglo, fallaban seis. Además,
un test fija la versión de la API del SDK: si alguien la cambia, obliga a capturar de nuevo los eventos y revisar el código.

## Lo que costó

- **Gente con tarjeta de otro país.** Una nutricionista registrada en Chile que solo tiene tarjeta española no puede pagar el
  precio chileno con ella: el pago se rechaza y hay que explicárselo bien para que no parezca un error.
- **Mudanzas.** Como el país queda fijo, si alguien se muda hay que cambiarlo a mano.
- **Mantener las monedas al día.** Cada precio nuevo necesita sus importes en todas las monedas. Si falta una, no se rompe
  nada, pero esa persona paga en la moneda por defecto.

## Lo que haría distinto

Capturar los eventos reales de Stripe desde el primer día. Unos tests que pasan con datos inventados dan una seguridad que no
existe, y con los pagos es donde menos te lo puedes permitir.
