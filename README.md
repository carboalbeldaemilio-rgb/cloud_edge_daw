# # Tarea (a+b) · Cloud: niveles y funciones (DAW 1º)

# Área A — Niveles de Cloud (IaaS / PaaS / SaaS)

Este documento muestra **10 servicios reales de computación en la nube**, clasificados según el modelo de servicio (IaaS, PaaS, SaaS), con enlaces oficiales y responsabilidades de proveedor y usuario.

| Servicio | Proveedor | Nivel | Enlace oficial | Qué gestiona el proveedor | Qué gestiona el equipo/usuario |
|---------|----------|-------|----------------|--------------------------|-------------------------------|
| Amazon EC2 | AWS | IaaS | [EC2](https://aws.amazon.com/ec2/) | Hardware, red, almacenamiento, virtualización | Sistema operativo, middleware, aplicaciones, datos |
| Amazon S3 | AWS | IaaS (Storage) | [S3](https://aws.amazon.com/s3/) | Infraestructura de almacenamiento, replicación, red | Organización de datos, seguridad de acceso |
| Azure Virtual Machines | Microsoft Azure | IaaS | [VMs](https://azure.microsoft.com/en-us/services/virtual-machines/) | Infraestructura, red y hardware | Sistema operativo, aplicaciones, configuración de seguridad |
| Google Compute Engine | Google Cloud | IaaS | [Compute Engine](https://cloud.google.com/compute) | Infraestructura de computación y red | Sistema operativo, aplicaciones, datos |
| AWS Elastic Beanstalk | AWS | PaaS | [Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) | Plataforma, runtime, escalado automático, balanceo de carga | Código de aplicación, configuración de entorno |
| Google App Engine | Google Cloud | PaaS | [App Engine](https://cloud.google.com/appengine/) | Plataforma y entorno de ejecución | Desarrollo de aplicaciones y datos de app |
| Heroku | Salesforce/AWS | PaaS | [Heroku](https://www.heroku.com/) | Plataforma, runtimes, escalado | Código, configuración y datos de la app |
| Microsoft 365 | Microsoft | SaaS | [Microsoft 365](https://www.microsoft.com/microsoft-365) | Infraestructura, aplicaciones, seguridad | Configuración del usuario y gestión de datos propios |
| Salesforce CRM | Salesforce | SaaS | [Salesforce](https://www.salesforce.com/) | Aplicación completa, seguridad, infraestructura | Personalización del CRM, gestión de datos de clientes |
| Dropbox | Dropbox | SaaS | [Dropbox](https://www.dropbox.com/) | Infraestructura, aplicación, sincronización de datos | Archivos de usuario, permisos y compartición |

---



## 🅱️ Tarea B — Funciones principales de cloud (arquitectura)
Incluye un diagrama (ASCII/Mermaid/imagen) y una explicación breve.

### Diagrama
                   flowchart TB
    U[Usuarios] --> NET[Internet]
    NET --> LB[Balanceador de carga]

    LB --> APP[Servicios de Cómputo<br/>(VMs / Contenedores)]
    LB --> SRV[Funciones Serverless]

    APP --> DB[Base de Datos]
    SRV --> DB

    APP --> ST[Almacenamiento]
    SRV --> ST

    APP --> SEC[Seguridad y Autenticación]
    SRV --> SEC

    APP --> MON[Monitoreo y Logs]
    SRV --> MON


### Explicación (8–12 líneas)
(Describe el flujo front → API → BBDD/storage y dónde entra la cloud)

El usuario accede a la aplicación desde el front-end (navegador o app) a través de Internet.
La petición llega a la infraestructura cloud, donde un balanceador de carga la dirige al servicio adecuado.
El front-end se comunica con una API alojada en la nube, que contiene la lógica de la aplicación.
Esta API se ejecuta en servicios de cómputo como máquinas virtuales, contenedores o funciones serverless.
Cuando la API necesita datos, consulta una base de datos en la nube.
Los archivos como imágenes o documentos se guardan en servicios de almacenamiento cloud.
La cloud gestiona la escalabilidad, permitiendo atender más usuarios automáticamente.
También se encarga de la seguridad, autenticación y control de accesos.
El monitoreo y los logs permiten detectar errores y asegurar el correcto funcionamiento del sistema.


### Mapeo de funciones cloud a componentes (mínimo 3)
Procesamiento → Servicios de cómputo (VMs / contenedores / serverless)
Se encargan de ejecutar la lógica de la aplicación y procesar las peticiones del usuario.

Ejecución → API en la nube (backend)
La API ejecuta las operaciones del sistema y conecta el front-end con los datos.

Almacenamiento → Bases de datos y almacenamiento cloud (S3, Blob, Cloud Storage)
Guardan información estructurada y archivos como imágenes o documentos.

Intercambio → Red y balanceador de carga
Permiten la comunicación entre usuarios, front-end, API y servicios cloud.

## 📚 Fuentes (enlaces oficiales)
(Enlaces oficiales usados en la tabla A y en la B)

Amazon EC2 — AWS — https://aws.amazon.com/ec2/

Amazon S3 — AWS — https://aws.amazon.com/s3/

Azure Virtual Machines — Microsoft Azure — https://azure.microsoft.com/services/virtual-machines/

Google Compute Engine — Google Cloud — https://cloud.google.com/compute

AWS Elastic Beanstalk — AWS — https://aws.amazon.com/elasticbeanstalk/

Google App Engine — Google Cloud — https://cloud.google.com/appengine

Heroku — Salesforce — https://www.heroku.com/

Microsoft 365 — Microsoft — https://www.microsoft.com/microsoft-365

Salesforce CRM — Salesforce — https://www.salesforce.com/

Dropbox — Dropbox — https://www.dropbox.com/

AWS Cloud Computing Concepts — https://aws.amazon.com/what-is-cloud-computing/

Microsoft Azure Cloud Architecture — https://learn.microsoft.com/azure/architecture/

Google Cloud Architecture Framework — https://cloud.google.com/architecture/framework
