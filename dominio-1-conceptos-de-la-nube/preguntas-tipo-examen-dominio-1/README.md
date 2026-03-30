[← Volver al índice](../../)

# Dominio 1: Conceptos de la nube

Preguntas sobre los conceptos fundamentales de la nube, ventajas, estrategias de migración y el AWS Well-Architected Framework.

📝 **20 preguntas** en esta sección.

---

### Pregunta 11

¿Cuál de los siguientes es una ventaja clave de la computación en la nube?

A. Gestionar y mantener los centros de datos del proveedor  
B. Siempre firmar contratos a largo plazo  
C. Dejar de adivinar la capacidad a provisionar  
D. No es posible adquirir servicios globales en minutos

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Dejar de adivinar la capacidad a provisionar**

"Dejar de adivinar la capacidad" es una de las seis ventajas de la computación en la nube según AWS. Con la nube, puedes acceder a tanta o tan poca capacidad como necesites y escalar según la demanda.

📖 [Documentación oficial de AWS: Seis ventajas de la computación en la nube](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)

</details>

---

### Pregunta 12

¿Qué característica de AWS respalda el requisito de una empresa internacional de ofrecer baja latencia a todo usuario?

A. Tolerancia a fallos  
B. Alcance global  
C. Precios de pago por uso  
D. Velocidad y agilidad

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Alcance global**

El alcance global de AWS permite desplegar aplicaciones en múltiples regiones del mundo, lo que reduce la latencia para los usuarios finales sin importar su ubicación geográfica. Esto se alinea con la ventaja "Adquirir alcance global en minutos".

📖 [Documentación oficial de AWS: Seis ventajas de la computación en la nube](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)

</details>

---

### Pregunta 13

¿Cuál es una de las principales ventajas de usar la nube de AWS frente a un centro de datos on-premises?

A. Costos fijos anuales para todos los servicios  
B. Control directo sobre el hardware  
C. Acceso físico ilimitado a los servidores de AWS  
D. Capacidad de lanzar recursos en minutos en lugar de semanas

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. Capacidad de lanzar recursos en minutos en lugar de semanas**

La velocidad y agilidad de la nube permite aprovisionar nuevos recursos de TI en minutos, en lugar de las semanas que tomaría en un centro de datos tradicional. Esto reduce significativamente el tiempo y costo de experimentación.

📖 [Documentación oficial de AWS: Seis ventajas de la computación en la nube](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)

</details>

---

### Pregunta 14

¿Qué significa que AWS permita beneficiarse de "economías de escala"?

A. Los costos aumentan al crecer la demanda global.  
B. Cada cliente debe comprar su propia infraestructura dedicada.  
C. AWS puede ofrecer precios más bajos gracias a su uso masivo.  
D. Los costos son fijos sin importar el volumen de uso.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. AWS puede ofrecer precios más bajos gracias a su uso masivo.**

Al agregar el uso de cientos de miles de clientes, AWS logra mayores economías de escala, lo que se traduce en precios más bajos de pago por uso para todos los clientes.

📖 [Documentación oficial de AWS: Seis ventajas de la computación en la nube](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)

</details>

---

### Pregunta 15

¿Cuál opción afirma correctamente la diferencia entre costos fijos y variables en la nube?

A. Los costos fijos desaparecen completamente.  
B. Todos los costos siguen siendo fijos por contrato.  
C. La nube ofrece más costos variables y menor inversión inicial.  
D. Los costos variables solo aplican si se usan servicios administrados.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. La nube ofrece más costos variables y menor inversión inicial.**

Una de las seis ventajas de la nube es "cambiar gastos fijos por gastos variables". En lugar de invertir fuertemente en centros de datos antes de saber cómo los usarás, solo pagas por los recursos que consumes.

📖 [Documentación oficial de AWS: Seis ventajas de la computación en la nube](https://docs.aws.amazon.com/es_es/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)

</details>

---

### Pregunta 16

¿Cuál opción describe mejor una región de AWS?

A. Una zona de disponibilidad  
B. Una ubicación geográfica con múltiples zonas de disponibilidad  
C. Un centro de datos  
D. Un lugar de alojamiento de servidores

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Una ubicación geográfica con múltiples zonas de disponibilidad**

Una región de AWS es un área geográfica separada que contiene múltiples zonas de disponibilidad (AZs) independientes, conectadas entre sí mediante redes de baja latencia y alta redundancia.

📖 [Documentación oficial de AWS: Regiones y zonas de disponibilidad de AWS](https://docs.aws.amazon.com/es_es/global-infrastructure/latest/regions/aws-regions-availability-zones.html)

</details>

---

### Pregunta 17

¿Cuál opción describe mejor una zona de disponibilidad (AZ) en AWS?

A. Agrupa uno o más centros de datos dentro de una región.  
B. Es un punto de presencia usado por CloudFront para entregar contenido.  
C. Es un único centro de datos dentro de una región.  
D. Es una única instalación física que alberga todos los servicios de AWS.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Agrupa uno o más centros de datos dentro de una región.**

Cada zona de disponibilidad consiste en uno o más centros de datos discretos, cada uno con energía, redes y conectividad redundantes, alojados en instalaciones separadas.

📖 [Documentación oficial de AWS: Regiones y zonas de disponibilidad de AWS](https://docs.aws.amazon.com/es_es/global-infrastructure/latest/regions/aws-regions-availability-zones.html)

</details>

---

### Pregunta 18

¿Cuáles afirmaciones sobre las zonas de disponibilidad (AZs) en AWS son verdaderas? *(Elija DOS.)*

A. Las AZs comparten infraestructura física para reducir costos.  
B. Laz AZs solo se usan como respaldo en caso de que falle una región entera.  
C. Las AZs son independientes en energía, red y ubicación física.  
D. Las AZs dentro una región están interconectadas por redes de alta velocidad.  
E. Cada AZ dentro de una región tiene servicios diferentes a los de otras AZs.

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **C. Las AZs son independientes en energía, red y ubicación física.**
- **D. Las AZs dentro una región están interconectadas por redes de alta velocidad.**

Cada AZ está compuesta por centros de datos con energía, redes y conectividad redundantes en instalaciones separadas. Las AZs dentro de una región están conectadas mediante redes de baja latencia, alto ancho de banda y alta redundancia.

📖 [Documentación oficial de AWS: Regiones y zonas de disponibilidad de AWS](https://docs.aws.amazon.com/es_es/global-infrastructure/latest/regions/aws-regions-availability-zones.html)

</details>

---

### Pregunta 19

¿Cómo puede una empresa lograr fiabilidad en AWS? *(Elija DOS.)*

A. Ejecutando todos los recursos en una sola AZ.  
B. Usando únicamente una región sin replicación.  
C. Distribuyendo recursos entre varias AZs dentro de una región.  
D. Haciendo copias manuales en servidores locales.  
E. Habilitando replicación entre regiones en caso de desastres.

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **C. Distribuyendo recursos entre varias AZs dentro de una región.**
- **E. Habilitando replicación entre regiones en caso de desastres.**

La mejor práctica para lograr fiabilidad es desplegar la aplicación en múltiples zonas de disponibilidad, de modo que permanezca disponible incluso si una AZ falla. La replicación entre regiones añade protección adicional ante desastres a nivel regional.

📖 [Documentación oficial de AWS: Regiones y zonas de disponibilidad de AWS](https://docs.aws.amazon.com/es_es/global-infrastructure/latest/regions/aws-regions-availability-zones.html)

</details>

---

### Pregunta 20

¿Cuál de los siguientes describe mejor el propósito de las ubicaciones periféricas (edge locations) en AWS?

A. Son regiones completas que proporcionan todos los servicios de AWS.  
B. Permiten entregar contenido desde ubicaciones cercanas al usuario final.  
C. Funcionan como AZs remotas para bases de datos relacionales.  
D. Representan la región principal donde se alojan todos los recursos en AWS.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Permiten entregar contenido desde ubicaciones cercanas al usuario final.**

Las ubicaciones periféricas (edge locations) son puntos de presencia utilizados por Amazon CloudFront para almacenar en caché y entregar contenido desde ubicaciones cercanas a los usuarios finales, reduciendo la latencia.

📖 [Documentación oficial de AWS: ¿Qué es Amazon CloudFront?](https://docs.aws.amazon.com/es_es/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

</details>

---

### Pregunta 21

¿Cuáles son servicios de infraestructura de borde de AWS diseñados para desplegar recursos cerca al usuario o cliente? *(Elije TRES.)*

A. AWS Local Zones  
B. Región  
C. Zona de disponibilidad (AZ)  
D. AWS Outposts  
E. AWS Wavelength

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **A. AWS Local Zones**
- **D. AWS Outposts**
- **E. AWS Wavelength**

AWS Local Zones permiten colocar recursos más cerca de los usuarios finales. AWS Outposts extiende la infraestructura de AWS a las instalaciones del cliente. AWS Wavelength despliega servicios de AWS en el borde de las redes 5G de los operadores de telecomunicaciones. Las regiones y AZs no son infraestructura de borde.

📖 [Documentación oficial de AWS: Regiones y zonas de disponibilidad de AWS](https://docs.aws.amazon.com/es_es/global-infrastructure/latest/regions/aws-regions-availability-zones.html)

</details>

---

### Pregunta 22

¿Cuál de los siguientes son ejemplos de estrategias de migración a la nube?

A. Retirar, Retener, Realojar, Reubicar  
B. Replicar base de datos local sin cambiar infraestructura.  
C. Recomprar, Redefinir la plataforma, Rediseñar  
D. Ignorar los backups en la nube.

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **A. Retirar, Retener, Realojar, Reubicar**
- **C. Recomprar, Redefinir la plataforma, Rediseñar**

Las 7 Rs de migración a la nube de AWS son: Retirar (Retire), Retener (Retain), Realojar (Rehost), Reubicar (Relocate), Recomprar (Repurchase), Redefinir la plataforma (Replatform) y Rediseñar/Refactorizar (Refactor). Las opciones A y C listan estrategias válidas.

📖 [Documentación oficial de AWS: Estrategias de migración](https://docs.aws.amazon.com/es_es/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)

</details>

---

### Pregunta 23

¿Cuál opción describe mejor la estrategia de migración a la nube "realojar" (lift and shift)?

A. Reescribir toda la aplicación antes de moverla.  
B. Retener sistemas on-premises indefinidamente.  
C. Mover a la nube sin cambiar la arquitectura.  
D. Automatizar todo desarrollo en la nube desde cero.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Mover a la nube sin cambiar la arquitectura.**

La estrategia de realojar (rehost), también conocida como "lift and shift", consiste en mover las aplicaciones del entorno de origen a la nube de AWS sin realizar cambios en la aplicación ni en su arquitectura.

📖 [Documentación oficial de AWS: Estrategias de migración](https://docs.aws.amazon.com/es_es/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)

</details>

---

### Pregunta 24

¿Cuál opción describe mejor la estrategia de migración a la nube "redefinir la plataforma" (replatform)?

A. Cambiar algunos componentes para usar servicios de la nube.  
B. Retener sistemas on-premises indefinidamente.  
C. Moverla sin cambiar arquitectura a la nube.  
D. Eliminar la aplicación.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Cambiar algunos componentes para usar servicios de la nube.**

La estrategia de redefinir la plataforma (replatform) implica mover la aplicación a la nube realizando algunas optimizaciones para aprovechar los servicios en la nube, sin cambiar la arquitectura central de la aplicación.

📖 [Documentación oficial de AWS: Estrategias de migración](https://docs.aws.amazon.com/es_es/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)

</details>

---

### Pregunta 25

¿Cuál es el objetivo principal del AWS Well-Architected Framework?

A. Proporcionar una guía para diseñar sistemas en la nube según sus pilares.  
B. Establecer reglas para migrar aplicaciones desde entornos locales.  
C. Describir los servicios de AWS según su costo.  
D. Definir políticas de cumplimiento normativo para cada región.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Proporcionar una guía para diseñar sistemas en la nube según sus pilares.**

El AWS Well-Architected Framework ayuda a comprender las ventajas y desventajas de las decisiones que se toman al construir sistemas en AWS. Proporciona mejores prácticas arquitectónicas para diseñar y operar sistemas fiables, seguros, eficientes, rentables y sostenibles en la nube.

📖 [Documentación oficial de AWS: AWS Well-Architected Framework](https://docs.aws.amazon.com/es_es/wellarchitected/latest/framework/welcome.html)

</details>

---

### Pregunta 26

¿Cuál de los siguientes no es un pilar del Well-Architected Framework?

A. Sostenibilidad  
B. Seguridad  
C. Eficiencia del rendimiento  
D. Elasticidad

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. Elasticidad**

Los seis pilares del AWS Well-Architected Framework son: Excelencia operativa, Seguridad, Fiabilidad, Eficiencia del rendimiento, Optimización de costos y Sostenibilidad. "Elasticidad" no es un pilar del framework, aunque es un concepto importante de la nube.

📖 [Documentación oficial de AWS: AWS Well-Architected Framework](https://docs.aws.amazon.com/es_es/wellarchitected/latest/framework/welcome.html)

</details>

---

### Pregunta 27

Según el AWS Well-Architected Framework, ¿cuál es el objetivo principal del pilar de Optimización de Costos?

A. Reducir gastos sin considerar el rendimiento.  
B. Usar recursos eficientes al menor costo posible.  
C. Apagar monitoreo para evitar cargos adicionales.  
D. Disminuir tamaños de instancias en todos los casos.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Usar recursos eficientes al menor costo posible.**

El pilar de Optimización de Costos incluye la capacidad de ejecutar sistemas para entregar valor de negocio al precio más bajo posible, sin sacrificar el rendimiento ni la calidad del servicio.

📖 [Documentación oficial de AWS: Optimización de costos — AWS Well-Architected Framework](https://docs.aws.amazon.com/es_es/wellarchitected/latest/cost-optimization-pillar/welcome.html)

</details>

---

### Pregunta 28

¿Qué pilar del AWS Well-Architected Framework está asociado con la innovación rápida, la experimentación y la entrega de valor al cliente?

A. Seguridad  
B. Excelencia operativa  
C. Optimización de costos  
D. Fiabilidad

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Excelencia operativa**

El pilar de Excelencia operativa se enfoca en ejecutar y monitorear sistemas para entregar valor de negocio, y en mejorar continuamente los procesos y procedimientos de soporte. Incluye la capacidad de innovar rápidamente y experimentar.

📖 [Documentación oficial de AWS: Excelencia operativa — AWS Well-Architected Framework](https://docs.aws.amazon.com/es_es/wellarchitected/latest/operational-excellence-pillar/welcome.html)

</details>

---

### Pregunta 29

¿Qué pilar del AWS Well-Architected Framework se centra en la capacidad de un sistema para recuperarse de fallos y satisfacer la demanda?

A. Fiabilidad  
B. Seguridad  
C. Eficiencia del rendimiento  
D. Excelencia operativa

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Fiabilidad**

El pilar de Fiabilidad abarca la capacidad de una carga de trabajo para realizar su función prevista de forma correcta y consistente. Esto incluye la capacidad de operar y probar la carga de trabajo a lo largo de todo su ciclo de vida, recuperarse de fallos y satisfacer la demanda.

📖 [Documentación oficial de AWS: Fiabilidad — AWS Well-Architected Framework](https://docs.aws.amazon.com/es_es/wellarchitected/latest/reliability-pillar/welcome.html)

</details>

---

### Pregunta 30

¿Cuál de las siguientes prácticas está alineada con el pilar de Seguridad del AWS Well-Architected Framework?

A. Ejecutar todas las cargas de trabajo en una sola zona de disponibilidad.  
B. Usar contraseñas genéricas para simplificar la administración.  
C. Implementar monitoreo continuo y control de acceso con privilegios mínimos.  
D. Permitir acceso total a todos los usuarios por defecto.

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Implementar monitoreo continuo y control de acceso con privilegios mínimos.**

El pilar de Seguridad del Well-Architected Framework recomienda aplicar el principio de mínimo privilegio en el control de acceso y mantener monitoreo continuo para detectar y responder a eventos de seguridad.

📖 [Documentación oficial de AWS: Seguridad — AWS Well-Architected Framework](https://docs.aws.amazon.com/es_es/wellarchitected/latest/security-pillar/welcome.html)

</details>

---

| ← Anterior | Siguiente → |
|:---|---:|
| [Práctica inicial: Verdadero o Falso](../verdadero-o-falso/) | [WAR Game](../../dominio-2-seguridad-y-cumplimiento/war-game/) |
