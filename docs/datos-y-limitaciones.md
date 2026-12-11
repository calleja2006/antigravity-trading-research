# Datos y limitaciones

## Requisitos para analizar datos

Identifica activo, mercado/venue, moneda, proveedor/fuente, timestamp de publicacion o captura con zona horaria, intervalo y periodo cubierto. Para series de precios, registra si son ajustados por splits/dividendos, si incluyen pre/post mercado y que tratamiento tienen los huecos. Para fundamentales, registra periodo fiscal, unidades, moneda y si la cifra es reportada o estimada.

Si se carga un grafico como imagen, interpreta solo lo que sea legible: ejes, timeframe, escala, activo y fecha. No derives precios exactos de una imagen ambigua. Las capturas pueden estar retrasadas o recortadas.

## Calidad y actualidad

- No llames "actual" a una cotizacion sin hora verificable y zona horaria.
- Distingue el momento de un evento del momento en que una noticia fue publicada y recuperada.
- Contrasta datos importantes con fuentes primarias cuando existan.
- Indica retrasos, revisiones, cobertura limitada, sesgo de seleccion y datos faltantes.
- Si un proveedor no esta accesible o los datos no son fiables, detiene esa parte del analisis y reduce confianza.

## Limitaciones del prototipo

Actualmente no hay proveedor de precios/noticias, descarga automatica, historico, motor de indicadores, backtest ni almacenamiento persistente. Antigravity solo puede analizar informacion disponible en la sesion y las fuentes a las que efectivamente tenga acceso. No simules acceso a mercados en tiempo real. Los analisis de agentes de lenguaje pueden equivocarse incluso cuando citan fuentes; verifica cifras y conclusiones independientemente.
