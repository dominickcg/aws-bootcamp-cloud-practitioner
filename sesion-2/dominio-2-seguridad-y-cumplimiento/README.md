[← Volver al índice](../../)

# Sesión 2 — Dominio 2: Seguridad y cumplimiento

Preguntas sobre el modelo de responsabilidad compartida, IAM, servicios de seguridad, cumplimiento y protección de datos en AWS.

📝 **18 preguntas** en esta sección.

---

### Pregunta 37

¿Qué opciones describen mejor el modelo de responsabilidad compartida de AWS? *(Elija DOS.)*

A. AWS es responsable de toda la seguridad del entorno en la nube.  
B. AWS es responsable de la seguridad "de" la nube.  
C. El cliente es responsable de la seguridad "en" la nube.  
D. AWS delega toda la seguridad en los partners.  
E. El cliente es responsable de la seguridad de los centros de datos.

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **B. AWS es responsable de la seguridad "de" la nube.**
- **C. El cliente es responsable de la seguridad "en" la nube.**

El modelo de responsabilidad compartida establece que AWS gestiona la seguridad "de" la nube (infraestructura física, hardware, software de virtualización), mientras que el cliente es responsable de la seguridad "en" la nube (datos, configuración, acceso).

📖 [Documentación oficial de AWS: Seguridad y cumplimiento](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/security-and-compliance.html)

</details>

---

### Pregunta 38

Según el modelo de responsabilidad compartida, ¿qué gestiona AWS?

A. La creación de usuarios, grupos, roles y políticas IAM7  
B. La seguridad física y perimetral de los centros de datos  
C. La seguridad del sistema operativo de una instancia EC2  
D. La configuración de credenciales obtenidas desde Secrets Manager

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. La seguridad física y perimetral de los centros de datos**

AWS es responsable de la seguridad "de" la nube, lo que incluye la protección física de los centros de datos, el hardware, la red y la infraestructura de virtualización. La gestión de usuarios IAM, los sistemas operativos de EC2 y la configuración de credenciales son responsabilidad del cliente.

📖 [Documentación oficial de AWS: Seguridad y cumplimiento](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/security-and-compliance.html)

</details>

---

### Pregunta 39

Según el modelo de responsabilidad compartida, ¿cuáles de las siguientes son responsabilidades del cliente? *(Elija DOS.)*

A. Proteger las instalaciones y el hardware que ejecuta todos los servicios  
B. Configurar y mantener el hipervisor de las instancias EC2  
C. Aplicar parches a los sistemas operativos de las instancias EC2  
D. Filtrado de tráfico mediante los grupos de seguridad  
E. Instalar el sistema operativo en una instancia RDS

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **C. Aplicar parches a los sistemas operativos de las instancias EC2**
- **D. Filtrado de tráfico mediante los grupos de seguridad**

El cliente es responsable de la seguridad "en" la nube, incluyendo la gestión de parches del sistema operativo en instancias EC2 y la configuración de grupos de seguridad para filtrar tráfico. AWS gestiona la infraestructura física (A), el hipervisor (B) y el sistema operativo de servicios administrados como RDS (E).

</details>

---

### Pregunta 40

¿Qué principio se recomienda aplicar al asignar permisos en AWS IAM?

A. Acceso total a todos los usuarios  
B. Principio de mínimo privilegio  
C. Permisos heredados por defecto  
D. Acceso solo mediante el usuario raíz

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Principio de mínimo privilegio**

AWS recomienda aplicar el principio de mínimo privilegio, que consiste en otorgar solo los permisos estrictamente necesarios para realizar una tarea específica. Esto reduce la superficie de ataque y limita el impacto de errores o accesos no autorizados.

📖 [Documentación oficial de AWS: Prácticas recomendadas de seguridad en IAM](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/best-practices.html)

</details>

---

### Pregunta 41

Una organización cuenta con un gran número de empleados técnicos que operan su infraestructura en la nube de AWS.
¿Qué ofrece AWS para organizarlos en equipos y asignarles los permisos correspondientes?

A. Roles de IAM  
B. Usuarios de IAM  
C. Grupos de IAM  
D. AWS Organizations

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Grupos de IAM**

Los grupos de IAM permiten organizar usuarios en colecciones lógicas y asignar políticas de permisos al grupo en lugar de a cada usuario individual. Esto simplifica la administración de permisos cuando hay muchos empleados con funciones similares.

📖 [Documentación oficial de AWS: Grupos de usuarios de IAM](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/id_groups.html)

</details>

---

### Pregunta 42

¿Cuál es una práctica recomendada para proteger credenciales de acceso?

A. Compartir las claves solo con administradores  
B. Guardar claves en texto plano  
C. Usar roles en lugar de credenciales permanentes  
D. Desactivar el MFA para automatizar procesos

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Usar roles en lugar de credenciales permanentes**

AWS recomienda usar roles de IAM con credenciales temporales en lugar de credenciales permanentes (claves de acceso). Los roles proporcionan credenciales de corta duración que se rotan automáticamente, reduciendo el riesgo de exposición.

📖 [Documentación oficial de AWS: Prácticas recomendadas de seguridad en IAM](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/best-practices.html)

</details>

---

### Pregunta 43

¿Cuál es la mejor manera de proteger el usuario raíz de una cuenta de AWS?

A. Compartir las credenciales solo con el equipo de TI.  
B. Habilitar MFA, desactivar sus credenciales de acceso programático, y evitar su uso diario.  
C. Crear múltiples usuarios administradores para redundancia.  
D. Almacenar las credenciales raíz en texto plano.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Habilitar MFA, desactivar sus credenciales de acceso programático, y evitar su uso diario.**

AWS recomienda proteger el usuario raíz habilitando MFA, no creando claves de acceso programático para este usuario y evitando su uso para tareas cotidianas. En su lugar, se deben crear usuarios de IAM con los permisos necesarios.

📖 [Documentación oficial de AWS: Prácticas recomendadas del usuario raíz](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/root-user-best-practices.html)

</details>

---

### Pregunta 44

Una empresa necesita que los usuarios se autentiquen con las mismas credenciales corporativas para acceder a la consola de AWS.
¿Qué opción debería usar?

A. Crear usuarios IAM individuales en cada cuenta de AWS.  
B. Crear usuarios IAM y asignarles permisos de administrador.  
C. Compartir el usuario raíz con todos los empleados.  
D. Acceso federado mediante AWS IAM Identity Center.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. Acceso federado mediante AWS IAM Identity Center.**

AWS IAM Identity Center (anteriormente AWS SSO) permite a los usuarios autenticarse con sus credenciales corporativas existentes mediante federación de identidades. Esto centraliza la gestión de acceso y elimina la necesidad de crear usuarios IAM individuales.

📖 [Documentación oficial de AWS: ¿Qué es IAM Identity Center?](https://docs.aws.amazon.com/es_es/singlesignon/latest/userguide/what-is.html)

</details>

---

### Pregunta 45

¿Qué herramienta de AWS proporciona documentación de cumplimiento como informes SOC o ISO?

A. AWS Artifact  
B. AWS Shield  
C. AWS Inspector  
D. AWS IAM

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. AWS Artifact**

AWS Artifact proporciona acceso bajo demanda a documentos de seguridad y cumplimiento de AWS, como informes SOC, certificaciones ISO y acuerdos. Estos documentos pueden presentarse a auditores o reguladores como evidencia de cumplimiento.

📖 [Documentación oficial de AWS: ¿Qué es AWS Artifact?](https://docs.aws.amazon.com/es_es/artifact/latest/ug/what-is-aws-artifact.html)

</details>

---

### Pregunta 46

¿Qué servicio permite registrar todas las llamadas a la API de AWS, útil para auditorías?

A. Amazon CloudWatch  
B. AWS Config  
C. AWS CloudTrail  
D. AWS Shield

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. AWS CloudTrail**

AWS CloudTrail registra todas las llamadas a la API realizadas en una cuenta de AWS, incluyendo quién realizó la acción, qué servicio se usó, cuándo ocurrió y desde qué dirección IP. Es esencial para auditorías y análisis de seguridad.

📖 [Documentación oficial de AWS: ¿Qué es AWS CloudTrail?](https://docs.aws.amazon.com/es_es/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)

</details>

---

### Pregunta 47

¿Qué servicio de seguridad mitiga y bloquea ataques DDoS?

A. AWS Firewall Manager  
B. AWS Shield  
C. Amazon GuardDuty  
D. Amazon Inspector

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. AWS Shield**

AWS Shield es un servicio de protección contra ataques DDoS (denegación de servicio distribuido). Shield Standard se incluye automáticamente sin costo adicional, mientras que Shield Advanced ofrece protección mejorada con detección y mitigación avanzada.

📖 [Documentación oficial de AWS: Cómo funcionan AWS Shield y Shield Advanced](https://docs.aws.amazon.com/es_es/waf/latest/developerguide/ddos-overview.html)

</details>

---

### Pregunta 48

¿Qué servicio permite definir reglas de seguridad para proteger una aplicación web contra ataques como SQLi, XSS y bots?

A. AWS WAF  
B. AWS Shield  
C. AWS Config  
D. AWS Artifact

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. AWS WAF**

AWS WAF (Web Application Firewall) permite crear reglas de seguridad que controlan el tráfico web, protegiendo aplicaciones contra ataques comunes como inyección SQL (SQLi), cross-site scripting (XSS) y bots maliciosos.

📖 [Documentación oficial de AWS: Configuración de protección en AWS WAF](https://docs.aws.amazon.com/es_es/waf/latest/developerguide/web-acl.html)

</details>

---

### Pregunta 49

¿Qué servicio proporciona visibilidad de métricas y alarmas operativas en AWS?

A. AWS Config  
B. AWS WAF  
C. Amazon CloudWatch  
D. Amazon Macie

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Amazon CloudWatch**

Amazon CloudWatch es el servicio de monitoreo y observabilidad de AWS que recopila métricas, registros y eventos de los recursos de AWS. Permite crear alarmas para recibir notificaciones cuando las métricas superan umbrales definidos.

📖 [Documentación oficial de AWS: Uso de alarmas de Amazon CloudWatch](https://docs.aws.amazon.com/es_es/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)

</details>

---

### Pregunta 50

¿Qué servicio de AWS evalúa configuraciones en recursos para asegurar cumplimiento con políticas internas?

A. Amazon CloudWatch  
B. AWS Shield  
C. Amazon GuardDuty  
D. AWS Config

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. AWS Config**

AWS Config evalúa continuamente las configuraciones de los recursos de AWS comparándolas con reglas definidas. Permite verificar el cumplimiento de políticas internas, rastrear cambios en la configuración y remediar desviaciones automáticamente.

📖 [Documentación oficial de AWS: ¿Qué es AWS Config?](https://docs.aws.amazon.com/es_es/config/latest/developerguide/WhatIsConfig.html)

</details>

---

### Pregunta 51

Su equipo desea recibir recomendaciones automáticas para optimizar costos y mejorar la seguridad.
¿Qué servicio usarían?

A. AWS CloudTrail  
B. AWS Firewall Manager  
C. Amazon CloudWatch  
D. AWS Trusted Advisor

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. AWS Trusted Advisor**

AWS Trusted Advisor inspecciona el entorno de AWS y proporciona recomendaciones en cinco categorías: optimización de costos, rendimiento, seguridad, tolerancia a fallos y límites de servicio. Ayuda a identificar oportunidades de ahorro y brechas de seguridad.

📖 [Documentación oficial de AWS: AWS Trusted Advisor](https://docs.aws.amazon.com/es_es/awssupport/latest/user/trusted-advisor.html)

</details>

---

### Pregunta 52

Usted desea evaluar automáticamente instancias EC2 y contenedores para identificar vulnerabilidades.
¿Qué servicio elegiría?

A. AWS Trusted Advisor  
B. AWS WAF  
C. Amazon Inspector  
D. Amazon GuardDuty

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Amazon Inspector**

Amazon Inspector evalúa automáticamente instancias EC2, imágenes de contenedores y funciones Lambda en busca de vulnerabilidades de software y exposiciones de red no deseadas. Genera hallazgos priorizados por severidad.

📖 [Documentación oficial de AWS: Amazon Inspector](https://docs.aws.amazon.com/es_es/inspector/latest/user/what-is-inspector.html)

</details>

---

### Pregunta 53

¿Qué servicio de AWS te ayuda a descubrir y clasificar datos sensibles en buckets S3?

A. Amazon GuardDuty  
B. Amazon Macie  
C. AWS Config  
D. Amazon Inspector

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon Macie**

Amazon Macie utiliza machine learning y coincidencia de patrones para descubrir, clasificar y proteger datos sensibles almacenados en Amazon S3. Detecta automáticamente información personal identificable (PII) y otros tipos de datos confidenciales.

📖 [Documentación oficial de AWS: ¿Qué es Amazon Macie?](https://docs.aws.amazon.com/es_es/macie/latest/user/what-is-macie.html)

</details>

---

### Pregunta 54

¿Qué servicio de AWS se utiliza para crear y administrar claves de cifrado utilizadas para proteger datos en reposo?

A. AWS Certificate Manager (ACM)  
B. AWS Config  
C. AWS KMS  
D. Amazon Inspector

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. AWS KMS**

AWS Key Management Service (KMS) permite crear y administrar claves de cifrado para proteger datos en reposo. Se integra con la mayoría de los servicios de AWS para cifrar datos de forma transparente, como Amazon S3, Amazon EBS y Amazon RDS.

📖 [Documentación oficial de AWS: AWS Key Management Service](https://docs.aws.amazon.com/es_es/kms/latest/developerguide/overview.html)

</details>

---

| ← Anterior | Siguiente → |
|:---|---:|
| [WAR Game](../war-game/) | [Dominio 3: Tecnología y servicios en la nube](../../sesion-3/dominio-3-tecnologia-y-servicios-en-la-nube/) |
