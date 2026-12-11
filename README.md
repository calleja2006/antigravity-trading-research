# Antigravity Trading Research

Proyecto inicial para Google Antigravity: un equipo de agentes que prepara investigacion de mercados trazable, contrasta hipotesis y comunica riesgos. Es una herramienta de investigacion y educacion; no es asesor financiero, no personaliza recomendaciones y no envia ordenes a un broker.

## Empezar en Antigravity

1. Clona este repositorio y abre la carpeta como workspace en Google Antigravity.
2. Revisa las reglas en `.agent/rules/` y el flujo `/revision-de-mercado` en `.agent/workflows/`.
3. Antes de analizar, proporciona el activo y mercado, horizonte temporal, zona horaria, datos con fuente y fecha de captura, y el alcance del analisis. No incluyas credenciales ni datos personales.
4. Ejecuta el flujo y revisa el informe. Si faltan datos o los agentes discrepan, el resultado debe decirlo; nunca rellenar huecos con cifras inventadas.

## Equipo de investigacion

- **Coordinador:** define la pregunta, asigna trabajo paralelo y recopila evidencia.
- **Analista tecnico:** describe tendencia, volatilidad y niveles observables a partir de datos suministrados.
- **Analista fundamental:** revisa negocio, estados financieros y valoracion cuando hay fuentes verificables.
- **Analista macro/mercado:** resume regimen, catalizadores y contexto sectorial.
- **Responsable de riesgo:** busca invalidadores, liquidez, drawdowns y escenarios adversos.
- **Analista de cartera:** comprueba concentracion y correlaciones si el usuario entrega una cartera anonimizada.
- **Comite editorial:** sintetiza escenarios, desacuerdos y limites sin convertirlos en una orden.

Los perfiles y el flujo estan documentados en [`agents/`](agents/), [`docs/arquitectura.md`](docs/arquitectura.md) y [`docs/principios-inversion.md`](docs/principios-inversion.md).

## Formato del resultado

Cada informe debe registrar fecha/hora y zona horaria, activo, horizonte, fuentes y antiguedad de los datos, hechos frente a inferencias, escenarios alcista/base/bajista, riesgos e invalidadores, desacuerdos, nivel de confianza y preguntas pendientes. La conclusion es una lectura analitica (favorable, mixta, desfavorable o insuficiente evidencia), no una instruccion personalizada de comprar/vender.

Usa la plantilla de [`docs/plantilla-informe.md`](docs/plantilla-informe.md) y consulta [`docs/datos-y-limitaciones.md`](docs/datos-y-limitaciones.md) antes de interpretar graficos o cifras.

## Coste cero como requisito

El prototipo no integra APIs, servicios de datos, hosting, suscripciones, libros de pago ni conexiones a brokers. La documentacion recomienda fuentes publicas de acceso gratuito y herramientas gratuitas si estan disponibles; no hay dependencias de software que instalar. Para Antigravity y GitHub, usa un plan gratuito si esta disponible y comprueba sus condiciones y limites actuales: precios y cuotas pueden cambiar, asi que no se puede prometer que un proveedor externo mantenga siempre una opcion gratuita. No habilites facturacion ni conectes un servicio que solicite un plan de pago. Ver [`docs/costos-y-recursos-gratuitos.md`](docs/costos-y-recursos-gratuitos.md).

## Principios de seguridad y alcance

- No ejecuta operaciones, no conecta a cuentas de corretaje y no gestiona dinero.
- No promete rentabilidad ni presenta una prediccion como certeza.
- No emite una recomendacion de inversion personalizada ni determina que hacer con el patrimonio de una persona.
- No inventa cotizaciones, indicadores, noticias, citas ni datos ausentes.
- Separa hechos, supuestos, estimaciones e interpretaciones; incluye fecha, fuente y limites.
- Protege claves y datos financieros personales: no los pegues en prompts, issues o archivos del repositorio.

Lee [`docs/principios-inversion.md`](docs/principios-inversion.md) para el contexto educativo basado en ideas publicadas de gestores e inversores reconocidos. El proyecto resume principios en palabras propias; no suplanta sus voces ni afirma que exista un "mejor trader" universal.

## Estado del proyecto

Este repositorio contiene configuracion e instrucciones para un prototipo de investigacion dentro de Antigravity. Aun no integra proveedores de datos financieros, una base historica, ejecucion de estrategias ni backtesting validado. La informacion y analisis generados dependen de la calidad y actualidad de las fuentes gratuitas que se proporcionen.
