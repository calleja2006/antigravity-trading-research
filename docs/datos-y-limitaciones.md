# Datos y limitaciones

## Requisitos para analizar datos

Identifica activo, mercado/venue, moneda, proveedor/fuente, timestamp de publicacion o captura con zona horaria, intervalo y periodo cubierto. Para series de precios, registra si son ajustados por splits/dividendos, si incluyen pre/post mercado y que tratamiento tienen los huecos. Para fundamentales, registra periodo fiscal, unidades, moneda y si la cifra es reportada o estimada.

Si se carga un grafico como imagen, interpreta solo lo que sea legible: ejes, timeframe, escala, activo y fecha. No derives precios exactos de una imagen ambigua. Las capturas pueden estar retrasadas o recortadas.

## Fuentes gratuitas sugeridas

- Estados financieros y documentos regulatorios de empresas estadounidenses: SEC EDGAR, https://www.sec.gov/edgar/search/.
- Datos macroeconomicos estadounidenses: FRED, https://fred.stlouisfed.org/, y U.S. Bureau of Labor Statistics, https://www.bls.gov/.
- Informacion corporativa: informes y comunicados publicados gratuitamente por la propia empresa; verifica que sean documentos originales.
- Otras regiones/activos: prioriza reguladores, bancos centrales, bolsas y organismos estadisticos oficiales de acceso publico.

No se incluye proveedor comercial de precios en tiempo real ni se garantiza que exista una fuente gratuita, completa y licenciada para cada activo o mercado. Algunas cotizaciones publicas tienen retraso; los limites, terminos de uso y derechos de redistribucion varian. Si una web pide pago, no la uses: busca una fuente publica alternativa o declara que el dato no esta disponible. No eludas paywalls ni limites de acceso.

## Calidad y actualidad

- No llames "actual" a una cotizacion sin hora verificable y zona horaria.
- Distingue el momento de un evento del momento en que una noticia fue publicada y recuperada.
- Contrasta datos importantes con fuentes primarias cuando existan.
- Indica retrasos, revisiones, cobertura limitada, sesgo de seleccion y datos faltantes.
- Si un proveedor no esta accesible o los datos no son fiables, detiene esa parte del analisis y reduce confianza.
- No habilites APIs o servicios que exijan facturacion ni pegues claves en el repositorio.

## Limitaciones del prototipo

Actualmente no hay proveedor de precios/noticias, descarga automatica, historico, motor de indicadores, backtest ni almacenamiento persistente. Antigravity solo puede analizar informacion disponible en la sesion y las fuentes gratuitas a las que efectivamente tenga acceso. No simules acceso a mercados en tiempo real. Los analisis de agentes de lenguaje pueden equivocarse incluso cuando citan fuentes; verifica cifras y conclusiones independientemente.
