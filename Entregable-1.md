# Sección 1: Generalidades del Proyecto
## Descripción del Problema:
Visión Gerencial, empresa especializada en recuperación de cartera, enfrenta dificultades en la evaluación del desempeño de sus negociadores. Actualmente, este proceso se realiza a través de formularios manuales y subjetivos en Microsoft Forms, lo que genera varios problemas:

* No hay trazabilidad de las evaluaciones anteriores.

* Los resultados son subjetivos y no integran indicadores reales del negocio.

* No se generan retroalimentaciones automáticas ni documentos de compromiso o reconocimiento.

Esto limita la capacidad de los líderes para tomar decisiones basadas en datos, dificulta el seguimiento del desempeño de los negociadores y afecta el control de la operación por parte de la parte administrativa.

## Solución Planteada:
Se propone desarrollar una aplicación web 360 de evaluación de desempeño, que automatice el proceso, integre datos operacionales reales desde Databricks, permita evaluar indicadores objetivos y subjetivos, y genere retroalimentación automática basada en IA.

Esta aplicación contará con:

* Autenticación con OAuth2.

* Dashboards de indicadores por tipo de usuario.

* Evaluaciones con trazabilidad histórica.

* Integración de datos en tiempo real desde Databricks.

* Generación automática de recomendaciones mediante OpenAI.

## Personas y Roles del Proyecto:
| Nombre Completo         | Correo Institucional         | Rol                                      |
|-------------------------|------------------------------|------------------------------------------|
| Luis Cano               | luiscano@grupovg.com.co      | Product Owner                            |
| Daniel Arcila           | darcilas1@eafit.edu.co       | Scrum Master / Arquitecto y Desarrolador |
| Lucas Higuita           | lhiguitab@eafit.edu.co       | Arquitecto y Desarrolador                |
| Andrés Gárnica          | afgarnicar@eafit.edu.co      | Arquitecto y Desarrolador                |
| Jose Alejandro Jimenéz  | jajimenez4@eafit.edu.co        | Arquitecto y Desarrolador                |

## Público Objetivo y Contexto:

### Tipos de usuarios:

#### **Líderes de negociadores**
Encargados de supervisar entre 15 y 30 negociadores. Deben acceder al sistema para consultar indicadores individuales, realizar evaluaciones y generar retroalimentaciones automáticas a los miembros de su equipo.

#### **Área administrativa**
Accede a dashboards globales que muestran indicadores agregados de desempeño por líder, negociador, y por semestre. Usan esta información para tomar decisiones estratégicas y de mejora continua.

### Tecnología requerida:

- Navegador web moderno (Chrome, Edge, Firefox).
- Acceso a Internet.
- Dispositivo con pantalla suficiente para visualizar dashboards (PC o portátil).


## Diagrama de Flujo:
![WhatsApp Image 2025-08-05 at 9 21 41 AM](https://github.com/user-attachments/assets/bcfd4281-1298-4b4b-90b1-0cc80c291602)

## Glosario de Términos:
| Término         | Definición         |
|-------------------------|------------------------------|
| Evaluación del ser               | Evaluación subjetiva basada en preguntas de percepción del desempeño humano.      |
| Evaluación 360               | Evaluación integral que combina indicadores cuantitativos y cualitativos.      |
| KPI               | Key Performance Indicator. Indicador clave de rendimiento.      |
| Recaudo               | Monto total recuperado por un negociador en un periodo.      |
| Conversión               | Porcentaje de gestiones exitosas frente al total de contactos.      |
| Databricks               | Plataforma de análisis de datos utilizada para orquestar los KPIs.      |
| OpenAI               | Herramienta de inteligencia artificial utilizada para generar sugerencias.      |
| OAuth2               | Protocolo de autenticación segura para gestionar el acceso a la aplicación.      |


# Sección 2: Determinación de Necesidades
## Requisitos Funcionales:

#### **Técnicas de Elicitación de Requerimientos**

Para la identificación de los requisitos funcionales del sistema, se aplicaron las siguientes técnicas:

| Técnica                                            | Descripción                                                                                                              | Fecha      | Participantes                                      | Evidencia                                    |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------- | -------------------------------------------------- | -------------------------------------------- |
| **Reuniones Informativas**                      | Se realizó una reunión con el cliente para asentar las bases del proyecto, conversación y lluvia de ideas realizada en conjunto con Wilson y Luis para entender el proceso actual de evaluación. | 04/08/2025 | Luis Cano y Wilson Arcila.      | Foto de la reunión y notas adjuntas. |
| **Estudio de Cuestionario**                           | Se estructuró bien el problema a solucionar y los objetivos para identificar puntos críticos en el sistema actual.                  | 05/08/2025 | Luis Cano y Daniel Arcila.                       | Resultados en presentación estructurada.  |
| **Retroalimentación de Propuesta** | Sesión de solución de dudas y finalizar el planteamiento de la solución entre el equipo técnico, Luis Cano y el acompañamiento de la empresa.                     | 05/08/2025 | Jose Jiménez, Daniel Arcila, Lucas Higuita, Andrés Garnica y Luis Cano. | Mural colaborativo y acta de reunión.        |

---

### **Requisitos Funcionales Identificados**

| ID   | Requisito                               | Descripción                                                                               |
| ---- | --------------------------------------- | ----------------------------------------------------------------------------------------- |
| RF01 | Autenticación OAuth2                    | Acceso seguro mediante autenticación federada.                                            |
| RF02 | Dashboard por tipo de usuario           | Dashboards diferenciados para líderes y administrativos.                                  |
| RF03 | Registro y trazabilidad de evaluaciones | Cada evaluación debe almacenarse con historial y versiones.                               |
| RF04 | Integración con Databricks              | Obtener datos en tiempo real para análisis objetivos.                                     |
| RF05 | Evaluaciones automáticas con IA         | Generar retroalimentaciones, compromisos o felicitaciones usando inteligencia artificial. |
| RF06 | Visualización de indicadores            | Ver promedios, KPIs individuales y grupales.                                              |
| RF07 | Acceso a histórico por negociador       | Consultar todas las evaluaciones anteriores de cada negociador.                           |
| RF08 | Gestión de pendientes                   | Mostrar alertas o notificaciones para evaluaciones no realizadas.                         |
| RF09 | Exportación de resultados               | Permitir descarga de informes individuales o grupales en PDF/Excel.                       |
| RF10 | Notificaciones automáticas              | Enviar alertas a líderes cuando haya nuevas evaluaciones que diligenciar.                 |
| RF11 | Evaluación del ser                      | Formulario estructurado con preguntas de 1 a 5 con evaluación objetiva.                   |
| RF12 | Promedio automático                     | Calcular automáticamente porcentaje final de desempeño.                                   |
| RF13 | Sugerencias automáticas IA              | IA genera documento con compromisos o felicitaciones según resultados.                    |
| RF14 | Acceso limitado por rol                 | Los líderes solo pueden ver datos de sus negociadores asignados.                          |

### Requisitos No Funcionales 
| ID    | Requisito                               | Descripción                                                                               |
| ----  | --------------------------------------- | ----------------------------------------------------------------------------------------- |
| RNF01 | Tiempo de respuesta                     | Las vistas deben cargar en menos de 3 segundos.                                           |
| RND02 | Seguridad de datos                      | Toda la información sensible debe estar encriptada.                                       |
| RNF03 | Accesibilidad                           | Debe ser usable desde navegadores y dispositivos móviles.                                 |
| RNF04 | Escalabilidad                           | El sistema debe soportar al menos 20 usuarios concurrentes sin fallos.                    |
| RNF05 | Usabilidad                              | La interfaz debe ser intuitiva y fácil de navegar para usuarios no técnicos.              |
| RNF06 | Disponibilidad                          | El sistema debe estar disponible 99% del tiempo.                                          |



## Antecedentes:

#### **1. Lattice**

* **URL:** [https://lattice.com/](https://lattice.com/)
* **Captura de Pantalla:**
  
![](https://storage.mlcdn.com/account_image/106188/jwnKjbH44lWr28KK46aijX0yFvT0TqQHLTpZrYqJ.png)
* **Descripción:**
  Lattice es una plataforma avanzada de gestión de desempeño que permite realizar evaluaciones 360, establecer objetivos (OKRs) y generar retroalimentación continua.
* **Diferenciador:**
  Lattice está más orientada a grandes corporativos con estructuras de OKRs. A diferencia del proyecto propuesto, no está especializada en empresas de cobranza ni tiene integración con Databricks ni personalización para líderes operativos de campo.

---

#### **2. CultureAmp**

* **URL:** [https://www.cultureamp.com/](https://www.cultureamp.com/)
* **Captura de Pantalla:**
  
![](https://gdm-catalog-fmapi-prod.imgix.net/ProductScreenshot/2e0f7b38-0ebb-4147-9126-b4eff86c21be.png?auto=format&q=50)
* **Descripción:**
  CultureAmp permite medir desempeño, cultura organizacional y compromiso. Tiene encuestas de 360 grados con dashboards avanzados.
* **Diferenciador:**
  Muy centrado en temas de clima organizacional y cultura empresarial. La solución para Visión Gerencial es más operativa, centrada en KPIs de recuperación de cartera y control individual por líder.

---

#### **3. 15Five**

* **URL:** [https://www.15five.com/](https://www.15five.com/)
* **Captura de Pantalla:**

![](https://gdm-catalog-fmapi-prod.imgix.net/ProductScreenshot/60fd5107-1bd5-4ad0-bfa3-5989b186c799.png?w=600&h=450&fit=fill&fill=blur&auto=format&q=50)
* **Descripción:**
  Plataforma para retroalimentación continua, seguimiento de desempeño y desarrollo del talento. Enfatiza las "conversaciones de mejora continua".
* **Diferenciador:**
  Centrada en desarrollo humano. La herramienta propuesta para Visión Gerencial tiene un enfoque más cuantitativo y automatizado basado en integración con KPIs financieros.



# Sección 3: User Story Mapping y Backlog del Producto
## Story Mapping:
<img width="1064" height="828" alt="image" src="https://github.com/user-attachments/assets/5e5a0aa4-9dfd-4609-a05f-ad0a8caf5944" />

Enlace para Mejor Visualización: https://miro.com/welcomeonboard/dTNReG9QajBweUVLQlNZWCtVM2QxNVZ1UDNDTktVKzd0MWY5a01GQnZxWmtySDVEV2FTejNMY0xuVGFvODRxbzNmMEtnOXQ3UG94NDZBUGtvMSszSHpYWEQzdzd5Y2dBbktndzBsOW1pZTE0K04vOGNLV1V1cnZmNzczMEs2WDB3VHhHVHd5UWtSM1BidUtUYmxycDRnPT0hdjE=?share_link_id=861997135247

## Backlog:
<img width="1391" height="856" alt="image" src="https://github.com/user-attachments/assets/0995d64e-c3d5-4706-945b-89770f2cae1a" />

Enlace del Backlog Estructurado: https://github.com/users/lhiguitab/projects/6

## Planeación Sprint 1:
<img width="846" height="863" alt="image" src="https://github.com/user-attachments/assets/3536669a-5623-41e4-b2e2-acccd554588d" />

Enlace del Backlog del Sprint 1: https://github.com/users/lhiguitab/projects/6/views/3?filterQuery=-status%3ATodo%2C"SPRINT+2"%2C"SPRINT+3"&groupedBy%5BcolumnId%5D=&visibleFields=%5B"Title"%2C"Assignees"%2C"Status"%2C"Labels"%5D

### Descripción de las Historias de Usuario:
#### HU01: Inicio de sesión seguro para líderes.
Como líder, quiero iniciar sesión de forma segura para acceder a la plataforma.

**Criterios de aceptación:**
* El sistema debe validar usuario y contraseña contra la base de datos.
* Debe permitir iniciar sesión solo con credenciales correctas.
* Si las credenciales son inválidas, debe mostrar un mensaje de error claro.

#### HU02: Visualización de negociadores asignados
Como líder, quiero ver todos mis negociadores asignados al iniciar sesión, para comenzar mis evaluaciones.

**Criterios de aceptación:**
* Al iniciar sesión, se listan únicamente los negociadores asignados al líder.
* La lista debe mostrar nombre, ID y estado de evaluaciones pendientes.
* Si no tiene negociadores asignados, debe mostrar un mensaje informativo.

#### HU03: Listado de evaluaciones pendientes por negociador.
Como líder, quiero visualizar las evaluaciones pendientes por cada negociador, para saber cuál debo diligenciar.

**Criterios de aceptación:**
* Cada negociador debe mostrar el número de evaluaciones pendientes.
* La lista de pendientes debe actualizarse automáticamente si se completa una evaluación.
* Si no hay evaluaciones pendientes, debe indicarlo de manera visible.

#### HU04: Inicio de evaluación de desempeño para negociador.
Como líder, quiero iniciar una nueva evaluación para un negociador seleccionado, para analizar su desempeño.

**Criterios de aceptación:**
* Al hacer clic en un negociador, debe aparecer la opción "Iniciar evaluación".
* El formulario de evaluación debe cargarse correctamente con sus indicadores.
* No debe permitir iniciar la evaluación si ya existe una en progreso no completada.

#### HU05: Visualización de indicadores históricos y actuales del negociador.
Como líder, quiero ver los indicadores históricos y actuales del negociador en gráficas, para evaluar su progreso.

**Criterios de aceptación:**
* Se deben mostrar indicadores clave: conversión, recaudación, ausentismo, etc.
* Debe existir un gráfico de tendencias de desempeño histórico.
* La información debe provenir de Databricks en tiempo real.

#### HU06: Consulta de última evaluación del negociador.
Como líder, quiero consultar la última evaluación de un negociador antes de diligenciar una nueva, para tener contexto.

**Criterios de aceptación:**
* El sistema debe mostrar la última evaluación con fecha y puntaje.
* Debe permitir visualizar comentarios o retroalimentación previa.
* Si no hay evaluaciones previas, mostrar un mensaje indicando que será la primera.

#### HU07: Diligenciamiento de evaluación del ser con escala 1-5.
Como líder, quiero calificar preguntas de 1 a 5 durante la evaluación del ser, para dar una valoración objetiva.

**Criterios de aceptación:**
* Cada pregunta debe permitir seleccionar un valor del 1 al 5.
* El sistema debe validar que todas las preguntas estén respondidas antes de enviar.
* Al guardar, debe confirmarse que la evaluación fue registrada correctamente.

# Sección 4: Diseño de la Arquitectura
## Alcance:

El MVP (Producto Mínimo Viable) representa la versión más básica y funcional del sistema de evaluación 360, que permita a **los líderes de Visión Gerencial** realizar evaluaciones de desempeño con base en datos objetivos, almacenarlas con trazabilidad y consultar indicadores clave de sus negociadores.

El objetivo del MVP es poner en marcha la solución de forma funcional, aunque limitada, enfocándose en cubrir los procesos más críticos para los usuarios principales (líderes de equipo), dejando funcionalidades complementarias o avanzadas para versiones posteriores.

---

### **Funcionalidades incluidas en el MVP**

| ID   | Requisito                               | Incluido en el MVP  | Justificación                                                                                                                  |
| ---- | --------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| RF01 | Autenticación OAuth2                    | Sí                  | Es esencial para garantizar la seguridad mínima y segmentar el acceso por tipo de usuario.                                     |
| RF02 | Dashboard por tipo de usuario           | Sí                  | Se requiere una visualización simple diferenciada para líderes y área administrativa desde el inicio.                          |
| RF03 | Registro y trazabilidad de evaluaciones | Sí                  | Es la funcionalidad central del sistema: permite registrar evaluaciones y hacer seguimiento histórico.                         |
| RF04 | Integración con Databricks              | Sí (versión básica) | Necesaria para alimentar indicadores reales. La integración se hará de forma inicial y simple, sin automatizaciones complejas. |
| RF05 | Evaluaciones automáticas con IA         | No                  | Aunque es un valor agregado importante, no es indispensable en la primera versión funcional. Puede desarrollarse después.      |
| RF06 | Visualización de indicadores            | Sí                  | Permite a los líderes tomar decisiones informadas. Se incluirán solo los indicadores clave definidos con el negocio.           |
| RF07 | Acceso a histórico por negociador       | Sí                  | Es necesario que los líderes puedan consultar evaluaciones pasadas de cada negociador para seguimiento y retroalimentación.    |
| RF08 | Gestión de pendientes                   | No                  | No es imprescindible para que el proceso de evaluación funcione. Se puede gestionar manualmente en esta etapa.                 |
| RF09 | Exportación de resultados               | No                  | En la versión inicial no se requiere exportar los datos. Esta funcionalidad puede añadirse más adelante.                       |
| RF10 | Notificaciones automáticas              | No                  | El envío de alertas automáticas no es vital para la operación básica y se dejará para una futura versión.                      |

---

### **Requisitos No Funcionales considerados en el MVP**

| ID    | Requisito                          | Incluido en el MVP  | Justificación                                                                                                                           |
| ----- | ---------------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| RNF01 | Rendimiento del sistema            | Sí                  | Se buscará que el sistema responda en tiempos aceptables para el usuario final.                                                         |
| RNF02 | Seguridad y protección de datos    | Sí (nivel básico)   | Se implementará autenticación y cifrado en tránsito para proteger la información crítica.                                               |
| RNF03 | Usabilidad                         | Sí (nivel básico)   | La interfaz será funcional y clara, aunque sin personalización avanzada. Lo importante es que sea utilizable desde el inicio.           |
| RNF04 | Accesibilidad                      | No                  | No se abordarán requerimientos formales de accesibilidad en esta etapa inicial.                                                         |
| RNF05 | Disponibilidad                     | Sí                  | El sistema deberá estar disponible de forma estable para los usuarios durante las jornadas laborales.                                   |
| RNF06 | Escalabilidad                      | No                  | No se contempla un entorno escalable en esta fase; el foco está en validar la funcionalidad básica.                                     |
| RNF07 | Mantenibilidad                     | Sí (nivel básico)   | El código se organizará para permitir mejoras y crecimiento futuro, aunque no se aplicarán herramientas complejas de monitoreo o CI/CD. |
| RNF08 | Integración robusta con Databricks | Sí (versión básica) | Se establecerá una conexión funcional con Databricks para traer datos, sin buscar aún un sistema de sincronización avanzada.            |
| RNF09 | Exportación y backup               | No                  | Las copias de seguridad y exportaciones de datos no se contemplan para la primera versión.                                              |
| RNF10 | Soporte de carga y concurrencia    | Sí (limitado)       | Se garantizará el funcionamiento estable con una carga controlada, suficiente para pilotos o pruebas con líderes reales.                |

---

### **Resumen del Alcance del MVP**

El MVP **permitirá a los líderes**:

* Ingresar de forma segura al sistema.
* Visualizar un dashboard simple con indicadores de sus negociadores.
* Registrar evaluaciones con criterios objetivos y subjetivos.
* Consultar el histórico de evaluaciones previas.
* Acceder a indicadores clave extraídos desde Databricks.

**No se incluirán aún** funcionalidades avanzadas como:

* Notificaciones automáticas.
* Generación de retroalimentaciones con IA.
* Exportaciones en PDF o Excel.
* Accesibilidad certificada.
* Escalado automatizado ni alta disponibilidad.

El MVP será suficiente para **validar el proceso de evaluación digital**, recolectar retroalimentación de los usuarios clave y establecer la base para iteraciones futuras del producto.


## Requisitos No Funcionales:

| ID    | Requisito                          | Descripción                                                                                                                                   |
| ----- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| RNF01 | Rendimiento del sistema            | El sistema debe responder en menos de 2 segundos en operaciones estándar y menos de 5 segundos en procesos de IA como generación de feedback. |
| RNF02 | Seguridad y protección de datos    | Autenticación mediante OAuth2, cifrado de datos en tránsito y en reposo, roles definidos, y registro de actividad (logs de auditoría).        |
| RNF03 | Usabilidad                         | Interfaz intuitiva, con validaciones en tiempo real, navegación clara y diseño responsivo compatible con tabletas y computadores.             |
| RNF04 | Accesibilidad                      | Cumplimiento con los estándares WCAG 2.1 AA: navegación por teclado, contraste adecuado y soporte básico para lectores de pantalla.           |
| RNF05 | Disponibilidad                     | El sistema debe garantizar una disponibilidad mínima del 99.5% mensual, especialmente durante los períodos de evaluación.                     |
| RNF06 | Escalabilidad                      | Arquitectura capaz de escalar horizontalmente para soportar un crecimiento de usuarios y evaluaciones sin degradación del rendimiento.        |
| RNF07 | Mantenibilidad                     | Código modular y documentado. API REST documentada con Swagger. Cobertura de pruebas superior al 80%.                                         |
| RNF08 | Integración robusta con Databricks | Debe garantizar consistencia de datos incluso si hay latencia o intermitencia temporal entre fuentes de datos.                                |
| RNF09 | Exportación y backup               | Soporte para exportar datos e informes. Backups automáticos diarios de evaluaciones, logs y configuraciones clave.                            |
| RNF10 | Soporte de carga y concurrencia    | El sistema debe soportar al menos 50 usuarios concurrentes y hasta 15 peticiones por segundo en horas pico sin fallos ni degradaciones.       |


## Diagrama de Clases:
Enumerar y describir las principales entidades que componen el dominio del negocio y la solución planteada.
Incluir algún diagrama que muestre cómo se relacionan estas entidades. Por ejemplo: diagrama de clases, diagrama entidad relación, diagrama de contextos acotados, etc.


## Descripción de los Componentes:
Enumerar y describir los componentes y subsistemas de la arquitectura del proyecto. Especificar las tecnologías que se van a utilizar para implementar dicho componente.
Un componente es una parte modular, que desempeña una función específica dentro de un sistema y puede interactuar con otros componentes a través de interfaces.


## Diagrama de Componentes:
Diagrama que muestre la solución arquitectónica del sistema.
Justifique el diseño propuesto, acorde al tipo de aplicación y los requisitos no funcionales prioritarios.


## Tecnologías a Emplear:
| Herramienta / Plataforma                       | Nombre                                      | Descripción y Justificación                                                                                                                                                                                                         |
| ---------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Framework web**                              | Django                                      | Framework web en Python que permite un desarrollo rápido y estructurado. Incluye ORM, panel administrativo, sistema de autenticación y plantillas HTML. Ideal para construir el MVP sin necesidad de frameworks frontend complejos. |
| **Lenguaje de programación**                   | Python 3.x                                  | Lenguaje principal del desarrollo. Utilizado tanto para la lógica del backend como para el manejo de integraciones y posibles procesos con IA en el futuro.                                                                         |
| **Base de datos**                              | PostgreSQL                                  | Sistema de base de datos relacional robusto, escalable y con soporte completo en Django. Ideal para manejar relaciones complejas como usuarios, evaluaciones, roles, etc.                                                           |
| **ORM**                                        | Django ORM                                  | Sistema de mapeo objeto-relacional incorporado en Django, que permite trabajar con la base de datos sin escribir SQL directamente. Facilita la mantenibilidad.                                                                      |
| **Sistema de autenticación**                   | Django Allauth (con OAuth2)                 | Biblioteca de Django para autenticación que soporta OAuth2. Permite implementar el login seguro requerido con roles diferenciados para líderes y administrativos.                                                                   |
| **Frontend**                                   | Django Templates (HTML + Bootstrap básico)  | El frontend se desarrollará utilizando el motor de plantillas de Django junto con HTML, CSS y Bootstrap básico. Esto permite mantener la interfaz funcional y responsiva sin necesidad de JavaScript avanzado.                      |
| **Plataforma de integración de datos**         | Databricks (conexión vía PyODBC o API REST) | Utilizada para consultar en tiempo real los indicadores operativos necesarios para alimentar las evaluaciones. Se establecerá una conexión directa desde Python utilizando PyODBC, pandas o peticiones HTTP según disponibilidad.   |
| **Entorno de desarrollo**                      | Visual Studio Code / PyCharm                | Editores recomendados para el desarrollo en Python. Ofrecen herramientas de depuración, gestión de entornos virtuales y control de versiones.                                                                                       |
| **Control de versiones**                       | Git + GitHub / GitLab                       | Herramientas para gestionar el código fuente, trabajar en equipo y mantener trazabilidad de los cambios. GitHub es ideal para colaboración y seguimiento.                                                                           |
| **Entorno de ejecución local**                 | Docker (opcional)                           | Aunque no es obligatorio, se puede usar Docker para garantizar entornos reproducibles y facilitar despliegue en pruebas. Si no se usa, se trabajará con entornos virtuales (`venv`).                                                |
| **IA para retroalimentación (no en MVP)** | OpenAI API                                  | Se prevé usar la API de OpenAI (por ejemplo, GPT) para generar sugerencias automáticas de retroalimentación en versiones posteriores.                                                            |


# Sección 5: Diseño de Interfaces
## Prototipo:
Presentar un prototipo dinámico (tipo mockup-interactivo) que permita las primeras pruebas de aceptación por parte del usuario.
## Prueba de Prototipo:
Incluir una sesión con casos de pruebas iniciales para la aplicación, indicar si el usuario ha aceptado el diseño y el desarrollo.