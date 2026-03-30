[← Volver al índice](../)

# Dominio 4: Facturación, precios y soporte

Preguntas sobre modelos de precios de Amazon EC2, herramientas de gestión de costos, facturación consolidada y planes de soporte de AWS.

📝 **10 preguntas** en esta sección.

---

### Pregunta 87

Una empresa lanza un nuevo laboratorio de innovación, donde los desarrolladores prueban prototipos en máquinas virtuales que pueden ejecutarse unos días y apagarse varios. No tienen idea del uso futuro, y necesitan iniciar/detenerlas sin compromisos.
¿Qué opción de compra en Amazon EC2 es la MÁS adecuada?

A. Instancias reservadas  
B. Saving Plans  
C. Instancias bajo demanda  
D. Instancias dedicadas

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Instancias bajo demanda**

Las instancias bajo demanda permiten pagar por capacidad de cómputo por segundo sin compromisos a largo plazo. Son ideales para cargas de trabajo impredecibles o de corta duración donde no se puede estimar el uso futuro.

📖 [Documentación oficial de AWS: Opciones de compra de instancias de Amazon EC2](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/instance-purchasing-options.html)

</details>

---

### Pregunta 88

Una empresa ejecuta varias aplicaciones en AWS utilizando EC2, Fargate y algunas funciones Lambda. El consumo total de cómputo se mantiene estable mes a mes, pero necesitan cambiar de tipo de instancia cada cierto periodo por mejoras de rendimiento.
¿Qué opción les permitiría ahorrar sin perder flexibilidad?

A. Compute Saving Plans  
B. Instancias reservadas  
C. EC2 Saving Plans  
D. Hosts dedicados

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: A. Compute Saving Plans**

Los Compute Savings Plans ofrecen hasta un 66% de descuento y se aplican automáticamente al uso de EC2, Fargate y Lambda, independientemente de la familia de instancia, tamaño, región o sistema operativo. Esto permite cambiar de tipo de instancia sin perder el descuento.

📖 [Documentación oficial de AWS: Tipos de Savings Plans](https://docs.aws.amazon.com/es_es/savingsplans/latest/userguide/plan-types.html)

</details>

---

### Pregunta 89

Un equipo de análisis de datos ejecuta trabajos intensivos que pueden pausarse y reanudarse sin afectar el resultado final. Su objetivo principal es minimizar costos, y toleran interrupciones de las instancias.
¿Qué opción de compra en Amazon EC2 es la MÁS adecuada?

A. Saving Plans  
B. Instancias bajo demanda  
C. Instancias spot  
D. Instancias reservadas

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Instancias spot**

Las instancias spot permiten aprovechar capacidad de EC2 no utilizada con descuentos de hasta el 90% respecto al precio bajo demanda. Son ideales para cargas de trabajo tolerantes a interrupciones, como análisis de datos por lotes.

📖 [Documentación oficial de AWS: Instancias spot de Amazon EC2](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/using-spot-instances.html)

</details>

---

### Pregunta 90

Una startup quiere asegurarse de no superar un límite de gasto mensual en AWS. Buscan recibir alertas automáticas cuando el consumo estimado se acerque a su presupuesto, antes de que ocurra un sobrecosto.

A. AWS Cost Explorer  
B. AWS Budgets  
C. AWS Pricing Calculator  
D. AWS Cost & Usage Report

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. AWS Budgets**

AWS Budgets permite establecer presupuestos de costos y configurar alertas automáticas cuando el gasto real o previsto se acerca o supera el umbral definido. Es la herramienta diseñada específicamente para controlar límites de gasto.

📖 [Documentación oficial de AWS: Administración de costos con AWS Budgets](https://docs.aws.amazon.com/es_es/cost-management/latest/userguide/budgets-managing-costs.html)

</details>

---

### Pregunta 91

Un analista financiero necesita revisar cómo han cambiado los costos de AWS en los últimos seis meses, identificar qué servicios consumen más presupuesto y visualizar tendencias por día y mes.
¿Qué herramienta debe utilizar?

A. AWS Budgets  
B. AWS CloudTrail  
C. AWS Pricing Calculator  
D. AWS Cost Explorer

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: D. AWS Cost Explorer**

AWS Cost Explorer permite visualizar y analizar los costos y el uso de AWS con datos históricos de hasta 13 meses. Ofrece gráficos y filtros para identificar tendencias de gasto por servicio, día y mes.

📖 [Documentación oficial de AWS: Análisis de costos con AWS Cost Explorer](https://docs.aws.amazon.com/es_es/cost-management/latest/userguide/ce-what-is.html)

</details>

---

### Pregunta 92

Una empresa maneja varias cuentas de AWS para separar equipos y proyectos. Quieren centralizar los pagos en una sola cuenta, recibir una factura consolidada y obtener descuentos por volumen entre todas las cuentas.
¿Qué servicio de AWS deben activar?

A. AWS Cost Explorer  
B. AWS Organizations  
C. AWS Cost Categories  
D. AWS Budgets

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. AWS Organizations**

AWS Organizations permite consolidar la facturación de múltiples cuentas de AWS en una sola cuenta de administración. Esto proporciona una factura única, seguimiento centralizado de cargos y descuentos por volumen al combinar el uso de todas las cuentas.

📖 [Documentación oficial de AWS: Facturación consolidada para AWS Organizations](https://docs.aws.amazon.com/es_es/awsaccountbilling/latest/aboutv2/consolidated-billing.html)

</details>

---

### Pregunta 93

Una compañía que ejecuta cargas de misión crítica necesita soporte personalizado e interacción directa con un Technical Account Manager (TAM), además de revisiones de arquitectura y orientación continua.
¿Qué plan de soporte es el MÁS adecuado?

A. Business Support  
B. Enterprise Support  
C. Basic Support  
D. Developer Support

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Enterprise Support**

El plan Enterprise Support incluye un Technical Account Manager (TAM) designado, revisiones estratégicas de negocio con expertos de AWS y tiempos de respuesta de hasta 15 minutos para casos críticos de producción.

📖 [Documentación oficial de AWS: Planes de AWS Support](https://docs.aws.amazon.com/es_es/awssupport/latest/user/aws-support-plans.html)

</details>

---

### Pregunta 94

Una empresa que opera servicios en producción requiere acceso 24/7 a ingenieros de soporte de AWS y a guías telefónicas en casos críticos. También quieren recibir alertas proactivas mediante AWS Trusted Advisor.
¿Qué plan de soporte es SUFICIENTE para cumplir lo que requieren?

A. Basic Support  
B. Developer Support  
C. Business Support  
D. Enterprise Support

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: C. Business Support**

El plan Business Support ofrece acceso 24/7 por teléfono, web y chat a ingenieros de soporte de AWS, además de acceso completo a todas las verificaciones de AWS Trusted Advisor. Es el plan mínimo suficiente que cumple con estos requisitos.

📖 [Documentación oficial de AWS: Planes de AWS Support](https://docs.aws.amazon.com/es_es/awssupport/latest/user/aws-support-plans.html)

</details>

---

### Pregunta 95

Un equipo desea acceder a todas las verificaciones de AWS Trusted Advisor, incluyendo recomendaciones avanzadas de rendimiento, seguridad y optimización de costos.
¿Qué planes de soporte de AWS ofrecen esto? *(Elija TRES.)*

A. Basic Support  
B. Developer Support  
C. Business Support  
D. Enterprise On-Ramp  
E. Enterprise Support  
F. Corporate Support

<details>
<summary>Ver respuesta</summary>

**Respuestas correctas:**
- **C. Business Support**
- **D. Enterprise On-Ramp**
- **E. Enterprise Support**

El acceso completo a todas las verificaciones de AWS Trusted Advisor está disponible para clientes con planes Business Support, Enterprise On-Ramp y Enterprise Support. Los planes Basic y Developer solo ofrecen verificaciones limitadas en las categorías de límites de servicio y algunas de seguridad.

📖 [Documentación oficial de AWS: AWS Trusted Advisor](https://docs.aws.amazon.com/es_es/awssupport/latest/user/trusted-advisor.html)

</details>

---

### Pregunta 96

Una empresa quiere implementar seguimiento detallado de costos a través de múltiples departamentos y proyectos. Necesitan entender patrones de gasto y asignar costos con precisión.
¿Qué deberían asignar primero para lograr esto?

A. AWS Budgets  
B. Etiquetas de asignación de costos  
C. AWS Cost Explorer  
D. Recomendaciones de Instancias Reservadas

<details>
<summary>Ver respuesta</summary>

**Respuesta correcta: B. Etiquetas de asignación de costos**

Las etiquetas de asignación de costos permiten organizar y rastrear los costos de AWS a nivel detallado. Al asignar etiquetas que representen categorías de negocio (como centros de costo, departamentos o proyectos), se pueden generar reportes de costos agrupados por estas categorías.

📖 [Documentación oficial de AWS: Organización y seguimiento de costos con etiquetas de asignación de costos](https://docs.aws.amazon.com/es_es/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)

</details>

---

| ← Anterior |
|:---|
| [Dominio 3: Tecnología y servicios en la nube](../dominio-3-tecnologia-y-servicios-en-la-nube/) |
