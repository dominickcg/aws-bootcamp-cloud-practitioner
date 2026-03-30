[← Volver al índice](../)

# Dominio 3: Tecnología y servicios en la nube

Preguntas sobre herramientas de interacción con AWS, modelos de despliegue, servicios de cómputo, contenedores, almacenamiento, bases de datos, redes y entrega de contenido.

📝 **32 preguntas** en esta sección.

---

### Pregunta 55

Una empresa está construyendo una aplicación que necesita realizar operaciones de datos en Amazon DynamoDB de forma programática directamente desde el código fuente de la aplicación.
¿Qué herramienta o servicio de AWS permite esto?

A. Consola de Administración de AWS  
B. AWS CLI  
C. AWS SDK  
D. AWS CloudFormation

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. AWS SDK**

Los AWS SDK (Software Development Kits) permiten interactuar con los servicios de AWS directamente desde el código fuente de una aplicación, proporcionando bibliotecas y APIs para múltiples lenguajes de programación como Python, Java, JavaScript, entre otros.

📖 [Documentación oficial de AWS: Acceso a DynamoDB](https://docs.aws.amazon.com/es_es/amazondynamodb/latest/developerguide/AccessingDynamoDB.html)

</details>

---

### Pregunta 56

Un administrador de sistemas necesita automatizar tareas repetitivas en múltiples servicios de AWS mediante scripts desde la terminal de su computadora local.
¿Qué herramienta o servicio de AWS debe utilizar para esto?

A. Consola de Administración de AWS  
B. AWS CloudFormation  
C. AWS SDK  
D. AWS CLI

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. AWS CLI**

AWS CLI (Command Line Interface) es una herramienta que permite interactuar con los servicios de AWS desde la línea de comandos de la terminal. Es ideal para automatizar tareas repetitivas mediante scripts de shell.

📖 [Documentación oficial de AWS: ¿Qué es la AWS CLI?](https://docs.aws.amazon.com/es_es/cli/latest/userguide/cli-chap-welcome.html)

</details>

---

### Pregunta 57

Una organización desea conectar su infraestructura local existente con nuevos recursos en la nube de AWS para mantener ciertos sistemas en sus propios centros de datos.
¿Qué modelo de despliegue describe esto?

A. En las instalaciones  
B. Nube  
C. Híbrido  
D. Multi-nube

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Híbrido**

El modelo de despliegue híbrido combina infraestructura local (on-premises) con recursos en la nube, permitiendo a las organizaciones mantener ciertos sistemas en sus propios centros de datos mientras aprovechan los servicios de AWS.

📖 [Documentación oficial de AWS: Tipos de computación en la nube](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/types-of-cloud-computing.html)

</details>

---

### Pregunta 58

Una empresa quiere que sus entornos de Dev, Test y Prod sean idénticos y fáciles de replicar mediante plantillas de Infraestructura como Código (IaC).
¿Qué herramienta o servicio de AWS es el más adecuado para esto?

A. AWS CLI  
B. AWS CloudFormation  
C. Consola de Administración de AWS  
D. AWS SDK

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. AWS CloudFormation**

AWS CloudFormation permite modelar y aprovisionar recursos de AWS mediante plantillas declarativas (JSON o YAML), facilitando la replicación consistente de entornos como Dev, Test y Prod con Infraestructura como Código.

📖 [Documentación oficial de AWS: ¿Qué es AWS CloudFormation?](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/UserGuide/Welcome.html)

</details>

---

### Pregunta 59

Una empresa debe ejecutar una aplicación heredada que requiere acceso completo y control total sobre el sistema operativo para instalar software personalizado.
¿Qué servicio de cómputo de AWS es el más adecuado?

A. AWS Lambda  
B. Amazon Lightsail  
C. Amazon EC2  
D. Amazon ECS

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Amazon EC2**

Amazon EC2 proporciona instancias de servidores virtuales con control total sobre el sistema operativo, permitiendo instalar y configurar cualquier software personalizado. Es la opción ideal para aplicaciones heredadas que requieren acceso completo al entorno.

📖 [Documentación oficial de AWS: ¿Qué es Amazon EC2?](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/concepts.html)

</details>

---

### Pregunta 60

Una aplicación alojada en una instancia EC2 requiere acceso a un bucket S3.
Según las mejores prácticas de seguridad, ¿qué recurso debe asignarse a la instancia EC2 para otorgar permisos en el bucket S3, sin gestionar credenciales permanentes dentro de la instancia?

A. Access Keys  
B. Rol de IAM  
C. Usuario de IAM  
D. Etiqueta (tag)

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Rol de IAM**

AWS recomienda asignar roles de IAM a las instancias EC2 en lugar de usar credenciales permanentes. Los roles proporcionan credenciales temporales que se rotan automáticamente, eliminando la necesidad de almacenar claves de acceso dentro de la instancia.

📖 [Documentación oficial de AWS: Uso de perfiles de instancia](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html)

</details>

---

### Pregunta 61

Una empresa ejecuta una aplicación de análisis científico que realiza operaciones intensivas de procesamiento y necesita un alto rendimiento de CPU.
¿Qué familia de instancias de Amazon EC2 es la MÁS adecuada para este caso?

A. M (uso general)  
B. C (optimizadas para cómputo)  
C. R (optimizadas para memoria)  
D. I (optimizadas para almacenamiento)

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. C (optimizadas para cómputo)**

Las instancias de la familia C (Compute Optimized) están diseñadas para cargas de trabajo que requieren alto rendimiento de CPU, como análisis científico, modelado y procesamiento por lotes. Ofrecen la mejor relación precio-rendimiento de cómputo.

📖 [Documentación oficial de AWS: Tipos de instancias de Amazon EC2](https://docs.aws.amazon.com/es_es/ec2/latest/instancetypes/co.html)

</details>

---

### Pregunta 62

Una empresa está implementando una aplicación empresarial que ejecuta distintos procesos sin requerimientos especiales de cómputo, memoria o red.
¿Qué familia de instancias de Amazon EC2 es la MEJOR opción para este tipo de carga?

A. P (cómputo acelerado con GPU)  
B. R (optimizadas para memoria)  
C. C (optimizadas para cómputo)  
D. M (uso general)

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. M (uso general)**

Las instancias de la familia M (General Purpose) proporcionan un equilibrio de recursos de cómputo, memoria y red. Son ideales para aplicaciones empresariales con cargas de trabajo diversas que no requieren optimización específica en ningún recurso.

📖 [Documentación oficial de AWS: Tipos de instancias de Amazon EC2](https://docs.aws.amazon.com/es_es/ec2/latest/instancetypes/gp.html)

</details>

---

### Pregunta 63

Una Cloud Engineer configuró una instancia EC2 con el sistema operativo y el software que necesita para una aplicación interna. Ahora desea lanzar otras instancias con la misma configuración inicial.
¿Qué recurso de AWS debe utilizar para replicar ese entorno?

A. Snapshot de Amazon EBS  
B. Amazon Machine Image (AMI)  
C. Script de User Data  
D. AWS CloudFormation

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon Machine Image (AMI)**

Una AMI (Amazon Machine Image) es una plantilla que contiene la configuración del sistema operativo, el software y los datos necesarios para lanzar instancias EC2 idénticas. Permite replicar un entorno configurado de forma rápida y consistente.

📖 [Documentación oficial de AWS: AMIs de Amazon EC2](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/AMIs.html)

</details>

---

### Pregunta 64

Una empresa debe implementar en AWS un firewall virtual del mismo proveedor externo que utiliza en su centro de datos, debido a sus políticas corporativas de seguridad y cumplimiento.
¿Qué tipo de AMI es la opción MÁS adecuada para desplegar este firewall en una instancia EC2?

A. Una AMI del proveedor disponible en AWS Marketplace  
B. Una AMI personalizada creada por la empresa  
C. Una AMI pública compartida por la comunidad  
D. Una AMI base proporcionada por AWS

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Una AMI del proveedor disponible en AWS Marketplace**

AWS Marketplace ofrece AMIs de proveedores externos verificados, incluyendo firewalls virtuales de fabricantes reconocidos. Esta opción garantiza que el software proviene directamente del proveedor original, cumpliendo con las políticas corporativas de seguridad y cumplimiento.

📖 [Documentación oficial de AWS: AWS Marketplace](https://docs.aws.amazon.com/es_es/marketplace/latest/buyerguide/what-is-marketplace.html)

</details>

---

### Pregunta 65

Un equipo de desarrollo está diseñando un nuevo sistema que se ejecutará en contenedores y desean utilizar un servicio de AWS que ofrezca orquestación totalmente integrada con la plataforma, sin necesidad de administrar clústeres complejos.
¿Qué servicio de AWS es el MÁS adecuado para este caso?

A. Amazon EC2  
B. Amazon EKS  
C. Amazon ECS  
D. AWS Lambda

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Amazon ECS**

Amazon ECS (Elastic Container Service) es el servicio de orquestación de contenedores nativo de AWS, totalmente integrado con la plataforma. Permite ejecutar y gestionar contenedores sin la complejidad de administrar clústeres de Kubernetes.

📖 [Documentación oficial de AWS: ¿Qué es Amazon ECS?](https://docs.aws.amazon.com/es_es/AmazonECS/latest/developerguide/Welcome.html)

</details>

---

### Pregunta 66

Un equipo opera cargas de trabajo basadas en Kubernetes en su propio centro de datos. El equipo quiere migrarlas a AWS manteniendo las mismas herramientas y configuraciones.
¿Qué servicio de AWS es el MÁS adecuado para este caso?

A. Amazon ECS  
B. Amazon EKS  
C. Amazon Lightsail  
D. AWS App Runner

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon EKS**

Amazon EKS (Elastic Kubernetes Service) es el servicio administrado de Kubernetes en AWS. Permite migrar cargas de trabajo de Kubernetes existentes manteniendo las mismas herramientas, configuraciones y compatibilidad con el ecosistema de Kubernetes.

📖 [Documentación oficial de AWS: ¿Qué es Amazon EKS?](https://docs.aws.amazon.com/es_es/eks/latest/userguide/what-is-eks.html)

</details>

---

### Pregunta 67

Un equipo quiere ejecutar contenedores sin administrar servidores, clústeres ni nodos de cómputo.
¿Qué combinación de servicios de AWS es la MÁS adecuada?

A. Amazon ECS y AWS Fargate  
B. Amazon ECS y AWS Elastic Beanstalk  
C. Amazon EKS y Amazon EC2  
D. Amazon EKS y AWS Outposts

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Amazon ECS y AWS Fargate**

AWS Fargate es un motor de cómputo serverless para contenedores que funciona con Amazon ECS y Amazon EKS. Elimina la necesidad de aprovisionar y administrar servidores, clústeres o nodos de cómputo, permitiendo enfocarse únicamente en las aplicaciones.

📖 [Documentación oficial de AWS: AWS Fargate para Amazon ECS](https://docs.aws.amazon.com/es_es/AmazonECS/latest/developerguide/AWS_Fargate.html)

</details>

---

### Pregunta 68

Durante campañas promocionales, una aplicación web de comercio electrónico, alojada en una instancia EC2, recibe tráfico masivo. El equipo necesita que sus instancias EC2 escalen automáticamente y que el tráfico entrante se distribuya entre ellas para mantener alta disponibilidad, sin intervención manual.
¿Qué combinación de servicios y/o recursos de AWS ayudan a cumplir estos objetivos? *(Elija DOS).*

A. Amazon CloudFront  
B. Application Load Balancer  
C. Network Load Balancer  
D. Amazon S3  
E. Amazon EC2 Auto Scaling

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **B. Application Load Balancer**
- **E. Amazon EC2 Auto Scaling**

Amazon EC2 Auto Scaling ajusta automáticamente el número de instancias según la demanda, mientras que Application Load Balancer distribuye el tráfico entrante entre las instancias disponibles. Juntos, garantizan escalabilidad automática y alta disponibilidad.

📖 [Documentación oficial de AWS: Adjuntar un balanceador de carga a un grupo de Auto Scaling](https://docs.aws.amazon.com/es_es/autoscaling/ec2/userguide/attach-load-balancer-asg.html)

</details>

---

### Pregunta 69

¿Qué capacidad de Amazon EC2 Auto Scaling contribuye directamente a la resiliencia de una aplicación?

A. Balancear el tráfico entrante de red entre las instancias en ejecución  
B. Optimizar el enrutamiento global de usuarios hacia la aplicación  
C. Sustituir instancias con fallas detectadas por nuevas instancias saludables  
D. Migrar instancias EC2 a otra AZ cuando aumenta la demanda

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Sustituir instancias con fallas detectadas por nuevas instancias saludables**

Amazon EC2 Auto Scaling monitorea la salud de las instancias y reemplaza automáticamente aquellas que fallan las verificaciones de estado por nuevas instancias saludables, contribuyendo directamente a la resiliencia de la aplicación.

📖 [Documentación oficial de AWS: Comprobaciones de estado de Auto Scaling](https://docs.aws.amazon.com/es_es/autoscaling/ec2/userguide/ec2-auto-scaling-health-checks.html)

</details>

---

### Pregunta 70

Una empresa está implementando una arquitectura de dos capas en una VPC. Necesitan que las instancias EC2 que alojan la base de datos no sean accesibles directamente desde Internet, pero sí puedan comunicarse con los servidores web.
¿Dónde deben desplegarse estas instancias?

A. En una subred privada sin acceso directo a Internet  
B. En una subred pública con un NAT Gateway  
C. En una subred privada detrás de un Application Load Balancer  
D. En una subred pública conectada a un Internet Gateway

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. En una subred privada sin acceso directo a Internet**

Las instancias de base de datos deben desplegarse en una subred privada, que no tiene ruta directa a Internet. Esto las protege de accesos externos mientras permite la comunicación interna con los servidores web en la misma VPC.

📖 [Documentación oficial de AWS: Subredes para su VPC](https://docs.aws.amazon.com/es_es/vpc/latest/userguide/configure-subnets.html)

</details>

---

### Pregunta 71

Una organización necesita que algunas instancias EC2 dentro de su VPC tengan acceso directo a Internet para ofrecer servicios públicos. El equipo de redes debe habilitar la conectividad de forma adecuada.
¿Qué recursos deben configurarse? *(Elija DOS).*

A. Internet Gateway  
B. NAT Gateway  
C. VPC Peering  
D. Tabla de enrutamiento  
E. VPC Endpoint

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **A. Internet Gateway**
- **D. Tabla de enrutamiento**

Para habilitar acceso directo a Internet en una VPC, se requiere un Internet Gateway adjunto a la VPC y una tabla de enrutamiento con una ruta que dirija el tráfico de Internet (0.0.0.0/0) hacia el Internet Gateway.

📖 [Documentación oficial de AWS: Habilitar el acceso a Internet mediante un Internet Gateway](https://docs.aws.amazon.com/es_es/vpc/latest/userguide/VPC_Internet_Gateway.html)

</details>

---

### Pregunta 72

Un equipo despliega servidores en una subred privada que deben conectarse a servicios en Internet para descargas y actualizaciones, pero sin ser accesibles desde el exterior.
¿Qué componente de la VPC permite este acceso seguro, sin exposición a Internet?

A. Internet Gateway  
B. Transit Gateway  
C. NAT Gateway  
D. VPC Peering

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. NAT Gateway**

Un NAT Gateway permite que las instancias en subredes privadas inicien conexiones salientes hacia Internet (para descargas y actualizaciones) sin permitir que el tráfico entrante desde Internet llegue a esas instancias.

📖 [Documentación oficial de AWS: NAT Gateways](https://docs.aws.amazon.com/es_es/vpc/latest/userguide/vpc-nat-gateway.html)

</details>

---

### Pregunta 73

¿Cuáles de las siguientes afirmaciones describen correctamente las diferencias entre Grupos de Seguridad (SG) y ACLs de Red (NACL)? *(Elija DOS.)*

A. Los SGs se aplican a subredes; las NACLs a instancias individuales  
B. Las NACLs permiten reglas con estado; los SGs son sin estado  
C. Las NACLs solo controlan tráfico saliente y los SGs solo entrante  
D. Las NACLs se aplican a subredes; los SGs a instancias individuales  
E. Los SGs permiten reglas con estado; las NACLs son sin estado

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **D. Las NACLs se aplican a subredes; los SGs a instancias individuales**
- **E. Los SGs permiten reglas con estado; las NACLs son sin estado**

Los Grupos de Seguridad operan a nivel de instancia y son con estado (el tráfico de retorno se permite automáticamente). Las NACLs operan a nivel de subred y son sin estado (requieren reglas explícitas para tráfico entrante y saliente).

📖 [Documentación oficial de AWS: Control del tráfico de subred con ACLs de red](https://docs.aws.amazon.com/es_es/vpc/latest/userguide/vpc-network-acls.html)

</details>

---

### Pregunta 74

Una empresa de streaming desea entregar contenido estático y de video a usuarios en todo el mundo con baja latencia.
¿Qué servicio de AWS está diseñado específicamente para esta función

A. Amazon Route 53  
B. Amazon CloudFront  
C. Amazon VPC  
D. AWS Global Accelerator

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon CloudFront**

Amazon CloudFront es la red de entrega de contenido (CDN) de AWS que distribuye contenido estático, dinámico y de video a usuarios en todo el mundo con baja latencia, utilizando una red global de ubicaciones de borde (edge locations).

📖 [Documentación oficial de AWS: ¿Qué es Amazon CloudFront?](https://docs.aws.amazon.com/es_es/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

</details>

---

### Pregunta 75

Una empresa lanza un nuevo servicio web y necesita registrar su dominio, administrar el DNS y asegurarse de que los usuarios sean dirigidos al servidor correcto al ingresar la URL.

A. Amazon CloudFront  
B. Elastic Load Balancing  
C. Amazon Route 53  
D. Amazon VPC

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Amazon Route 53**

Amazon Route 53 es el servicio de DNS y registro de dominios de AWS. Permite registrar nombres de dominio, administrar registros DNS y dirigir el tráfico de los usuarios al servidor correcto mediante políticas de enrutamiento.

📖 [Documentación oficial de AWS: ¿Qué es Amazon Route 53?](https://docs.aws.amazon.com/es_es/Route53/latest/DeveloperGuide/Welcome.html)

</details>

---

### Pregunta 76

Una institución financiera necesita transferir grandes volúmenes de datos entre su centro de datos y AWS con alta confiabilidad y menor latencia que una conexión pública a Internet.
¿Qué servicio proporciona este tipo de enlace?

A. AWS Direct Connect  
B. AWS Site-to-Site VPN  
C. AWS Client VPN  
D. NAT Gateway

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. AWS Direct Connect**

AWS Direct Connect establece una conexión de red dedicada y privada entre el centro de datos del cliente y AWS, ofreciendo mayor confiabilidad, menor latencia y mayor ancho de banda que una conexión pública a Internet.

📖 [Documentación oficial de AWS: ¿Qué es AWS Direct Connect?](https://docs.aws.amazon.com/es_es/directconnect/latest/UserGuide/Welcome.html)

</details>

---

### Pregunta 77

Una empresa debe almacenar grandes cantidades de imágenes, videos, documentos y respaldos con alta durabilidad y acceso desde múltiples aplicaciones dentro y fuera de AWS, usando un servicio que escale sin límites.
¿Qué servicio satisface estos casos de uso?

A. Amazon EBS  
B. Amazon S3  
C. Amazon EFS  
D. AWS Backup

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon S3**

Amazon S3 es un servicio de almacenamiento de objetos que ofrece escalabilidad prácticamente ilimitada, durabilidad del 99.999999999% (11 nueves) y acceso desde cualquier lugar. Es ideal para almacenar imágenes, videos, documentos y respaldos.

📖 [Documentación oficial de AWS: ¿Qué es Amazon S3?](https://docs.aws.amazon.com/es_es/AmazonS3/latest/userguide/Welcome.html)

</details>

---

### Pregunta 78

Una organización almacena reportes que se consultan pocas veces al año. Requieren bajo costo, pero los datos deben estar inmediatamente disponibles cuando se necesiten.
¿Qué clase de S3 es la MÁS adecuada?

A. S3 Standard  
B. S3 One-Zone IA  
C. S3 Standard-IA  
D. S3 Glacier Flexible Retrieval

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. S3 Standard-IA**

S3 Standard-IA (Infrequent Access) está diseñada para datos de acceso infrecuente que requieren disponibilidad inmediata en milisegundos. Ofrece menor costo que S3 Standard y almacena los datos en múltiples zonas de disponibilidad para mayor resiliencia.

📖 [Documentación oficial de AWS: Clases de almacenamiento de Amazon S3](https://docs.aws.amazon.com/es_es/AmazonS3/latest/userguide/storage-class-intro.html)

</details>

---

### Pregunta 79

Una televisora almacena miles de grabaciones que se usan de forma impredecible: algunas se consultan con frecuencia, otras pueden pasar años sin usarse. El equipo quiere una solución que reduzca costos y se adapte a estos cambios.
¿Qué clase de almacenamiento de S3 es la MÁS adecuada?

A. S3 Standard  
B. S3 Intelligent-Tiering  
C. S3 Glacier Instant Retrieval  
D. S3 Standard-IA

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. S3 Intelligent-Tiering**

S3 Intelligent-Tiering mueve automáticamente los objetos entre niveles de acceso frecuente e infrecuente según los patrones de uso, optimizando costos sin impacto en el rendimiento. Es ideal cuando los patrones de acceso son impredecibles o cambiantes.

📖 [Documentación oficial de AWS: Clases de almacenamiento de Amazon S3](https://docs.aws.amazon.com/es_es/AmazonS3/latest/userguide/storage-class-intro.html)

</details>

---

### Pregunta 80

Una organización gubernamental debe conservar documentos históricos durante más de 15 años para cumplir requisitos legales. Estos archivos rara vez se consultan y aceptan tiempos de recuperación de varias horas a cambio de reducir costos al máximo.
¿Qué clase de almacenamiento de S3 es la MÁS adecuada?

A. S3 Glacier Flexible Retrieval  
B. S3 Glacier Instant Retrieval  
C. S3 One Zone-IA  
D. S3 Glacier Deep Archive

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. S3 Glacier Deep Archive**

S3 Glacier Deep Archive es la clase de almacenamiento más económica de Amazon S3, diseñada para retención a largo plazo (10 años o más) de datos que rara vez se consultan. Los tiempos de recuperación son de horas, lo cual se ajusta al requisito del escenario.

📖 [Documentación oficial de AWS: Clases de almacenamiento de Amazon S3](https://docs.aws.amazon.com/es_es/AmazonS3/latest/userguide/storage-class-intro.html)

</details>

---

### Pregunta 81

Un equipo de ingeniería ejecuta un motor de procesamiento de datos en instancias EC2 que genera grandes volúmenes de archivos intermedios que solo se utilizan durante la ejecución. Estos archivos no necesitan conservarse si la instancia se detiene.
¿Qué opción de almacenamiento es la MÁS adecuada para este caso?

A. Amazon EBS  
B. Amazon S3  
C. Almacén de Instancias (Instance Store)  
D. AWS Backup

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Almacén de Instancias (Instance Store)**

Instance Store proporciona almacenamiento temporal a nivel de bloque para instancias EC2, ideal para datos que cambian frecuentemente como cachés y archivos temporales. Los datos se pierden cuando la instancia se detiene o termina.

📖 [Documentación oficial de AWS: Almacenamiento de instancias](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/InstanceStorage.html)

</details>

---

### Pregunta 82

Una empresa quiere migrar su servidor de archivos local basado en NFS hacia un servicio en AWS que permita a múltiples instancias EC2 acceder simultáneamente al mismo conjunto de archivos, incluso si están distribuidas en distintas AZs.
¿Qué servicio es el mejor para este caso con la MAYOR eficiencia operativa?

A. Amazon EFS  
B. Amazon FSx for Windows File Server  
C. Amazon EBS  
D. Amazon S3

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Amazon EFS**

Amazon EFS es un sistema de archivos NFS completamente administrado que permite el acceso simultáneo desde múltiples instancias EC2 distribuidas en distintas zonas de disponibilidad. Es la opción ideal para migrar servidores de archivos basados en NFS.

📖 [Documentación oficial de AWS: Cómo funciona Amazon EFS](https://docs.aws.amazon.com/es_es/efs/latest/ug/how-it-works.html)

</details>

---

### Pregunta 83

Una organización quiere una base de datos relacional que continúe operando en caso de falla de una zona de disponibilidad, sin tener que configurar manualmente replicación o failover.
¿Qué servicio cumple con estos requisitos?

A. Amazon DynamoDB  
B. Amazon RDS en una sola AZ  
C. Amazon RDS Multi-AZ  
D. Read Replicas de Amazon RDS

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Amazon RDS Multi-AZ**

Amazon RDS Multi-AZ mantiene una réplica en espera en otra zona de disponibilidad y realiza failover automático en caso de falla, sin necesidad de configurar manualmente la replicación ni el proceso de conmutación.

📖 [Documentación oficial de AWS: Implementaciones Multi-AZ de Amazon RDS](https://docs.aws.amazon.com/es_es/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

</details>

---

### Pregunta 84

Una plataforma de reservas de viajes experimenta picos de tráfico y requiere bases de datos relacionales con rendimiento superior al de implementaciones tradicionales y con alta disponibilidad integrada. Deben ser compatibles con MySQL o PostgreSQL.
¿Qué servicio de AWS es el MÁS adecuado?

A. Amazon RDS for MySQL  
B. Amazon Aurora  
C. Amazon Redshift  
D. Amazon RDS for PostgreSQL

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon Aurora**

Amazon Aurora es compatible con MySQL y PostgreSQL, ofreciendo hasta 5 veces el rendimiento de MySQL y 3 veces el de PostgreSQL. Incluye alta disponibilidad integrada con replicación automática en múltiples zonas de disponibilidad.

📖 [Documentación oficial de AWS: ¿Qué es Amazon Aurora?](https://docs.aws.amazon.com/es_es/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)

</details>

---

### Pregunta 85

Una plataforma de videojuegos en línea debe almacenar perfiles, puntajes y estados de partida con acceso en milisegundos de un dígito. La carga varía mucho según los jugadores conectados, y necesitan un servicio totalmente administrado que escale automáticamente.
¿Qué servicio de AWS es el MÁS adecuado?

A. Amazon Aurora Serverless  
B. Amazon DynamoDB  
C. Amazon ElastiCache  
D. Amazon Redshift

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Amazon DynamoDB**

Amazon DynamoDB es una base de datos NoSQL totalmente administrada que ofrece rendimiento en milisegundos de un dígito a cualquier escala. Su modo bajo demanda escala automáticamente la capacidad según el tráfico, sin necesidad de administración.

📖 [Documentación oficial de AWS: ¿Qué es Amazon DynamoDB?](https://docs.aws.amazon.com/es_es/amazondynamodb/latest/developerguide/Introduction.html)

</details>

---

### Pregunta 86

El equipo de NovaRetail necesita procesar imágenes que los usuarios cargan en una aplicación web. Cada vez que se sube una imagen a un bucket de S3, debe ejecutarse automáticamente código que genere versiones comprimidas.
¿Qué servicio de AWS es el MÁS adecuado para este caso?

A. AWS Batch  
B. Amazon ECS  
C. Amazon EC2  
D. AWS Lambda

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. AWS Lambda**

AWS Lambda permite ejecutar código automáticamente en respuesta a eventos de Amazon S3, como la carga de un objeto. Es ideal para procesamiento de imágenes bajo demanda sin necesidad de aprovisionar ni administrar servidores.

📖 [Documentación oficial de AWS: Uso de AWS Lambda con Amazon S3](https://docs.aws.amazon.com/es_es/lambda/latest/dg/with-s3.html)

</details>

---

| ← Anterior | Siguiente → |
|:---|---:|
| [Dominio 2: Seguridad y cumplimiento](../dominio-2-seguridad-y-cumplimiento/preguntas-tipo-examen-dominio-2/) | [Dominio 4: Facturación, precios y soporte](../dominio-4-facturacion-precios-y-soporte/) |
