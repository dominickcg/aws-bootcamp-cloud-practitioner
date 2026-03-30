[← Volver al índice](../../)

# Sesión 2 — WAR Game

Escenario de seguridad donde asumes el rol de Cloud Security Analyst.

📝 **6 preguntas** en esta sección.

> Acabas de asumir el rol de Cloud Security Analyst, en una organización que
> opera en AWS. Tu misión es evaluar eventos y configuraciones para detectar
> riesgos, responder a incidentes y recomendar la acción más segura y efectiva.

---

### Pregunta 31

Durante una revisión rutinaria, el equipo detecta que se han creado recursos no planificados (instancias EC2 desproporcionadas y un bucket S3). Uno de los desarrolladores menciona que creó un usuario IAM temporal para hacer pruebas.
¿Qué acción deberías tomar primero como responsable de seguridad?

A. Eliminar el usuario IAM inmediatamente sin investigar.  
B. Desactivar claves/permisos del usuario y revisar políticas asociadas.  
C. Ignorar el evento, es solo entorno de desarrollo.  
D. Conceder acceso de administrador al desarrollador para investigar.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Desactivar claves/permisos del usuario y revisar políticas asociadas.**

Ante un posible incidente de seguridad, la primera acción es contener el riesgo desactivando las credenciales del usuario sospechoso y luego revisar las políticas IAM asociadas para entender el alcance del problema. Eliminar sin investigar destruiría evidencia valiosa.

📖 [Documentación oficial de AWS: Prácticas recomendadas de seguridad en IAM](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/best-practices.html)

</details>

---

### Pregunta 32

Mientras investigas, descubres políticas IAM modificadas y usuarios nuevos con permisos de administrador. No hay explicación por parte del equipo. El auditor interno te solicita detectar quién realizó esos cambios.
¿Qué deberías hacer a continuación?

A. Eliminar todos los usuarios IAM recién creados.  
B. Cambiar todas las contraseñas sin revisar los eventos.  
C. Revisar CloudTrail para identificar el origen de las acciones.  
D. Adquirir un Plan de Soporte de AWS y contactar.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Revisar CloudTrail para identificar el origen de las acciones.**

AWS CloudTrail registra todas las llamadas a la API realizadas en la cuenta de AWS, incluyendo quién realizó la acción, desde qué dirección IP y en qué momento. Es la herramienta adecuada para auditar e identificar el origen de cambios no autorizados en políticas IAM.

📖 [Documentación oficial de AWS: ¿Qué es AWS CloudTrail?](https://docs.aws.amazon.com/es_es/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)

</details>

---

### Pregunta 33

Tras revisar CloudTrail, confirmas que las acciones provinieron del usuario raíz, el cual no tiene habilitado MFA y fue usado desde una IP desconocida fuera del país.
¿Cuál es la siguiente acción más urgente?

A. Crear un nuevo usuario raíz y eliminar el anterior.  
B. Revocar todos los permisos IAM del usuario raíz.  
C. Habilitar MFA, desactivar sus credenciales de acceso programático, y evitar su uso diario.  
D. Compartir las credenciales del usuario raíz con el equipo para monitoreo.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Habilitar MFA, desactivar sus credenciales de acceso programático, y evitar su uso diario.**

Las mejores prácticas de AWS para el usuario raíz incluyen habilitar MFA como segundo factor de autenticación, no crear ni mantener claves de acceso programático, y evitar su uso para tareas cotidianas. No es posible crear un nuevo usuario raíz ni revocar sus permisos, ya que tiene acceso completo por diseño.

📖 [Documentación oficial de AWS: Prácticas recomendadas del usuario raíz](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/root-user-best-practices.html)

</details>

---

### Pregunta 34

Tras el incidente anterior, el equipo de seguridad desea implementar monitoreo continuo para detectar accesos no autorizados y comportamientos anómalos o potencialmente maliciosos.
¿Qué servicio de AWS deberías habilitar?

A. AWS Config  
B. Amazon GuardDuty  
C. AWS CloudTrail  
D. Amazon CloudWatch

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon GuardDuty**

Amazon GuardDuty es un servicio de detección de amenazas que monitorea continuamente la actividad en la cuenta de AWS para identificar comportamientos maliciosos o no autorizados. Analiza fuentes como logs de CloudTrail, VPC Flow Logs y logs de DNS para detectar amenazas como accesos no autorizados, exfiltración de datos y malware.

📖 [Documentación oficial de AWS: ¿Qué es Amazon GuardDuty?](https://docs.aws.amazon.com/es_es/guardduty/latest/ug/what-is-guardduty.html)

</details>

---

### Pregunta 35

Días después de habilitar GuardDuty, se detecta un gran volumen de solicitudes desde múltiples IPs desconocidas hacia la app web alojada en una instancia EC2. El tráfico está degradando el rendimiento del sitio, lo que sugiere un posible ataque DDoS.
¿Qué servicios de AWS deberías implementar para proteger la aplicación web frente a este tipo de ataque? *(Elija DOS.)*

A. AWS Config  
B. Amazon CloudWatch  
C. AWS WAF  
D. Amazon Inspector  
E. AWS Shield

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **C. AWS WAF**
- **E. AWS Shield**

AWS WAF es un firewall de aplicaciones web que permite filtrar tráfico malicioso a nivel de capa 7 (aplicación), mientras que AWS Shield proporciona protección contra ataques DDoS a nivel de red y transporte. Juntos ofrecen una defensa integral contra ataques de denegación de servicio distribuido.

📖 [Documentación oficial de AWS: ¿Qué son AWS WAF, AWS Shield Advanced y AWS Firewall Manager?](https://docs.aws.amazon.com/es_es/waf/latest/developerguide/what-is-aws-waf.html)

</details>

---

### Pregunta 36

Debido a los múltiples incidentes recientes, el CISO exige una vista consolidada que reporte alertas de eventos provenientes de los demás servicios, y que permita evaluar el estado general de la seguridad en la cuenta.
¿Qué servicio deberías implementar para lograrlo?

A. AWS Security Hub  
B. AWS Trusted Advisor  
C. AWS Artifact  
D. AWS CloudTrail

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. AWS Security Hub**

AWS Security Hub proporciona una vista consolidada del estado de seguridad en AWS, agregando y priorizando hallazgos de múltiples servicios como Amazon GuardDuty, Amazon Inspector y AWS Config. Permite evaluar el cumplimiento de estándares de seguridad y tomar acciones de remediación desde un solo lugar.

📖 [Documentación oficial de AWS: Introducción a AWS Security Hub](https://docs.aws.amazon.com/es_es/securityhub/latest/userguide/what-is-securityhub.html)

</details>

---

| ← Anterior | Siguiente → |
|:---|---:|
| [Dominio 1: Conceptos de la nube](../../dominio-1-conceptos-de-la-nube/preguntas-tipo-examen-dominio-1/) | [Dominio 2: Seguridad y cumplimiento](../preguntas-tipo-examen-dominio-2/) |
