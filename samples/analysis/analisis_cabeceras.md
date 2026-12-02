# Análisis de cabeceras del correo electrónico

## 1. Objetivo

Analizar las cabeceras del correo simulado para identificar anomalías relacionadas con la autenticación del remitente y la ruta de recepción del mensaje.

Los resultados se han generado artificialmente con fines educativos y no proceden de un servidor de correo real.

## 2. Análisis SPF

**Resultado:** FAIL

SPF (Sender Policy Framework) permite comprobar si la dirección IP que envía un correo está autorizada por el dominio remitente.

En este escenario simulado, el resultado SPF es `fail`.

Esto indica que la IP de origen no estaría autorizada por la política SPF del dominio remitente.

## 3. Análisis DKIM

**Resultado:** NONE

DKIM (DomainKeys Identified Mail) utiliza firmas criptográficas para verificar que un mensaje está asociado a un dominio y que su contenido no ha sufrido modificaciones no autorizadas.

El resultado `none` indica que no se ha detectado una firma DKIM en el escenario simulado.

## 4. Análisis DMARC

**Resultado:** FAIL

DMARC (Domain-based Message Authentication, Reporting and Conformance) permite aplicar una política de autenticación basada en la alineación del dominio visible del remitente con SPF o DKIM.

En este escenario, el resultado es `fail`, lo que indica que el mensaje no ha superado la comprobación DMARC simulada.

## 5. Análisis de la dirección IP

**IP identificada:** 192.0.2.45

La dirección pertenece al rango `192.0.2.0/24`, reservado para documentación y ejemplos.

Por tanto, no representa una dirección IP de un servidor atacante real ni permite atribuir el correo a una infraestructura maliciosa.

## 6. Análisis de Received

La cabecera Received muestra una recepción desde un host identificado como `unknown-host`.

En un entorno real, esta información ayudaría a reconstruir la ruta seguida por el correo y a identificar posibles servidores intermedios.

En este laboratorio, los datos son ficticios y no permiten determinar el origen real del mensaje.

## 7. Evaluación del analista SOC

Los resultados simulados muestran varias anomalías:

- SPF: FAIL.
- DKIM: NONE.
- DMARC: FAIL.
- Host de origen: unknown-host.
- IP de origen: dirección reservada para documentación.

La combinación de estos elementos sería motivo para investigar el correo con mayor profundidad en un entorno real.

No obstante, los resultados no constituyen una prueba de actividad maliciosa real, ya que las cabeceras han sido creadas artificialmente.

## 8. Conclusión

El análisis de autenticación simulado muestra resultados compatibles con un correo sospechoso.

La revisión de SPF, DKIM, DMARC y Received constituye una parte importante del análisis de correos electrónicos en un entorno SOC.

En una investigación real, sería necesario contrastar estos resultados con las cabeceras originales y la configuración de autenticación del dominio.
