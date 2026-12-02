# Phishing Email Investigation

**Investigación de seguridad de un correo electrónico sospechoso desde la perspectiva de un analista SOC.**

Este proyecto reproduce un escenario educativo de phishing para practicar el análisis de correos electrónicos, la identificación de indicadores sospechosos y la documentación de incidentes de seguridad.

## 1. Descripción del proyecto

El laboratorio consiste en investigar un correo electrónico simulado que suplanta visualmente la identidad de Microsoft 365 e intenta generar urgencia para conseguir que el destinatario verifique sus credenciales.

La investigación sigue un flujo básico de análisis SOC, desde la identificación de características sospechosas hasta la clasificación del incidente y la elaboración de un informe ejecutivo.

## 2. Objetivos

- Identificar técnicas de ingeniería social.
- Analizar el remitente, el asunto y el contenido de un correo.
- Identificar dominios y URLs sospechosos en una muestra simulada.
- Interpretar resultados de autenticación SPF, DKIM y DMARC.
- Identificar indicadores técnicos y contextuales.
- Relacionar las técnicas observadas con MITRE ATT&CK.
- Documentar hallazgos y proponer medidas de respuesta.

## 3. Herramientas y tecnologías

- **GitHub:** documentación y organización del laboratorio.
- **Markdown:** elaboración de informes técnicos.
- **MITRE ATT&CK:** referencia para clasificar técnicas de ataque.
- **Análisis de cabeceras:** práctica de interpretación de SPF, DKIM, DMARC y Received.

## 4. Metodología

La investigación se desarrolla mediante una muestra de correo creada artificialmente.

Las fases del laboratorio son:

1. Identificación del correo sospechoso.
2. Análisis del remitente, asunto, contenido y enlace.
3. Revisión de cabeceras simuladas.
4. Interpretación de resultados de autenticación.
5. Identificación de indicadores sospechosos.
6. Clasificación del escenario mediante MITRE ATT&CK.
7. Elaboración de recomendaciones y del informe ejecutivo.

## 5. Estructura del proyecto

- `samples/`: contiene el correo simulado y los documentos de análisis.
- `evidences/`: documenta las evidencias utilizadas en el laboratorio.
- `reports/`: contiene el informe ejecutivo de la investigación.

## 6. Resultados

El laboratorio incluye:

- Análisis técnico del correo sospechoso.
- Revisión de cabeceras SMTP simuladas.
- Interpretación de resultados SPF, DKIM y DMARC.
- Identificación de indicadores técnicos y contextuales.
- Clasificación del escenario con referencias MITRE ATT&CK.
- Informe ejecutivo y recomendaciones de respuesta.

## 7. Limitaciones

Este proyecto utiliza exclusivamente datos ficticios con fines educativos.

No se ha investigado una campaña real, no se ha interactuado con infraestructura maliciosa y no se han realizado consultas de reputación sobre dominios o URLs reales.

Los resultados de autenticación y las cabeceras han sido generados artificialmente y no representan verificaciones realizadas por un servidor de correo.
