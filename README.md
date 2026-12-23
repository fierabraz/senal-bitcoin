# Señales cripto

Web de una sola página que compara diez criptomonedas y resume cada día, con cuatro indicadores del precio, si la señal de cada una es de comprar, vender o esperar.

- `index.html` contiene todo: diseño, cálculo y gráfico. No necesita instalación.
- Las monedas se cambian en la lista `COINS`.
- Los precios los pide el navegador a Binance y, si falla, a Kraken o Coinbase.
- El detalle de cada moneda compara el resultado histórico de seguir la señal con el de comprar y mantener.

Son reglas mecánicas sobre precios pasados. No es asesoramiento financiero.

La sección de analistas es una foto con fecha (`PEOPLE` y `ASOF` en `index.html`) y se actualiza a mano. Cita a CryptoQuant con enlace; su política no permite recopilar sus datos de forma automática.
