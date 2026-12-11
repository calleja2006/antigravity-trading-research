# Arquitectura del prototipo

## Objetivo

El repositorio configura una investigacion multiagente dentro de Google Antigravity. El workflow expresa un proceso repetible: acotar pregunta y evidencia, analizar perspectivas independientes en paralelo, hacer una revision adversarial de riesgo y sintetizar un informe auditable.

## Flujo y responsabilidades

1. **Entrada:** activo/mercado, horizonte, pregunta, timestamp y fuentes o datos autorizados.
2. **Coordinacion:** el coordinador define alcance y reparte subtareas independientes.
3. **Analisis paralelo:** tecnico, fundamental y macro/mercado. Cada agente cita evidencia y declara limites.
4. **Cartera opcional:** solo si se suministra exposicion agregada y anonimizada.
5. **Revision de riesgo:** comprueba supuestos, fuentes, contraevidencia e invalidadores despues de recibir los analisis.
6. **Sintesis:** el comite presenta escenarios, discrepancias y confianza; conserva las lagunas.
7. **Registro:** se genera un informe siguiendo la plantilla. El usuario decide si necesita consultar a un profesional autorizado.

## Como abrirlo

Clona el repositorio y abre su directorio en Antigravity. Las reglas del workspace estan en `.agent/rules/` y el workflow invocable se encuentra en `.agent/workflows/revision-de-mercado.md`. Los perfiles detallados en `agents/` actuan como contratos de tarea citados por el workflow; la capacidad y cantidad de subagentes disponibles depende de la version y configuracion de Antigravity.

## Coste y estado del prototipo

No hay dependencias de software, APIs, proveedores de datos, alojamiento, servicios de pago ni conexiones a brokers. La arquitectura se limita a archivos Markdown y fuentes publicas de acceso gratuito. Antigravity/GitHub y sus cuotas son servicios externos: usa solo opciones gratuitas que esten disponibles y comprueba sus condiciones actuales; no habilites facturacion. No se puede garantizar que un proveedor mantenga una modalidad gratuita para siempre.

Este starter no contiene conectores de datos, un backend de agentes, calculadora de indicadores, base de datos, interfaz, backtesting ni conexion a brokers. Antes de anadir una fuente, documenta licencia, retraso, cobertura y tratamiento de errores. Antes de hacer una evaluacion cuantitativa, define pruebas reproducibles contra datos historicos y evita filtracion de informacion futura. No habilites ejecucion de operaciones.
