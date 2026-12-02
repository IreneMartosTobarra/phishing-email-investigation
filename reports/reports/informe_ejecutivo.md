# Informe ejecutivo - Investigación de phishing

## 1. Resumen

Se ha desarrollado una investigación simulada de un correo electrónico que suplanta visualmente la identidad de Microsoft 365.

El objetivo del escenario es identificar indicadores de phishing, revisar las cabeceras del mensaje, evaluar los resultados de autenticación y documentar las acciones que podría realizar un analista SOC.

## 2. Objetivos de la investigación

- Identificar características sospechosas en un correo electrónico.
- Detectar posibles técnicas de ingeniería social.
- Revisar los campos relevantes de las cabeceras.
- Interpretar resultados SPF, DKIM y DMARC.
- Identificar indicadores técnicos y contextuales.
- Relacionar el escenario con MITRE ATT&CK.
- Documentar medidas de respuesta ante incidentes.

## 3. Hallazgos principales

Durante el análisis del correo simulado se identificaron:

- Un remitente con un dominio visualmente similar al de Microsoft.
- Un asunto que utiliza urgencia y amenaza de bloqueo.
- Una solicitud de verificación de credenciales.
- Un enlace con un dominio ficticio.
- Resultados de autenticación simulados SPF FAIL, DKIM NONE y DMARC FAIL.

## 4. Evaluación

**Clasificación:** Phishing simulado.

**Severidad estimada:** Alta.

La combinación de los elementos identificados representa un escenario de riesgo potencial para las credenciales de una organización.

La evaluación se limita a los datos ficticios del laboratorio y no confirma una amenaza real.

## 5. Recomendaciones

Ante un incidente similar en un entorno corporativo real, se recomienda:

- Poner en cuarentena los mensajes sospechosos.
- Identificar a los posibles destinatarios.
- Comprobar si algún usuario ha interactuado con el enlace.
- Revisar los registros de autenticación.
- Aplicar medidas de protección de cuentas si existe compromiso.
- Documentar los hallazgos y comunicar el incidente.

## 6. Conclusión

El laboratorio permite demostrar un flujo básico de investigación de phishing desde la perspectiva de un analista SOC Junior.

Se han documentado el análisis del mensaje, la revisión de cabeceras, la clasificación del incidente y las recomendaciones de respuesta.

Todos los datos son simulados y se utilizan exclusivamente con fines educativos.
