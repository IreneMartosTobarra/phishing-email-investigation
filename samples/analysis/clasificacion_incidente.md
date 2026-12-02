# Clasificación del incidente

## 1. Identificación

**Tipo de incidente:** Phishing.

**Objetivo potencial:** Robo de credenciales.

**Servicio suplantado:** Microsoft 365.

**Entorno:** Simulación educativa.

**Severidad estimada:** Alta.

## 2. Técnica de ataque

El correo simulado presenta características asociadas a las siguientes técnicas de MITRE ATT&CK:

### T1566.002 - Spearphishing Link

El mensaje contiene un enlace que dirige al usuario a una página de verificación ficticia.

En un ataque real, este tipo de enlace podría utilizarse para dirigir a la víctima a una página fraudulenta.

Referencia: https://attack.mitre.org/techniques/T1566/002/

### T1036.005 - Match Legitimate Name or Location

El remitente utiliza un nombre que imita visualmente al servicio Microsoft 365 para generar confianza.

Esta técnica puede relacionarse con el uso de nombres o ubicaciones que aparentan ser legítimos.

Referencia: https://attack.mitre.org/techniques/T1036/005/

## 3. Factores de riesgo identificados

- Suplantación visual de una marca conocida.
- Solicitud urgente de verificación de credenciales.
- Amenaza de bloqueo de cuenta.
- Enlace con un dominio visualmente similar al de Microsoft.
- Resultados de autenticación simulados que no superan las comprobaciones SPF y DMARC.

## 4. Acciones recomendadas

Desde una perspectiva SOC, se recomiendan las siguientes acciones ante un caso real:

- Identificar y poner en cuarentena mensajes similares.
- Comprobar si algún usuario ha accedido al enlace.
- Revisar posibles inicios de sesión sospechosos.
- Bloquear los indicadores confirmados en las herramientas de seguridad.
- Restablecer las credenciales si se confirma que han sido comprometidas.
- Comunicar el incidente a los usuarios afectados.

## 5. Conclusión

El escenario representa un intento simulado de phishing orientado a la obtención de credenciales.

La combinación de ingeniería social, suplantación visual y un enlace sospechoso justifica su clasificación como incidente de phishing de severidad potencial alta.

Las técnicas MITRE ATT&CK se utilizan como referencia para contextualizar el comportamiento observado. La clasificación no implica que se haya producido un ataque real.
