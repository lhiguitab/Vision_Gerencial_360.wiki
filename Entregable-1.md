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
Listar y describir el tipo de personas que van a interactuar con el sistema que se va a desarrollar y describirlos. Así como los sistemas de software y hardware que van a interactuar con dicho sistema.
RECOMENDACIÓN: Elaborar un diagrama de contexto.
## Diagrama de Flujo:
Una descripción textual o a través de un diagrama de flujo que demuestra cómo CADA TIPO DE USUARIO interactúa con el sistema.
## Glosario de Términos:
Identifique e incluya una definición de los conceptos, términos o expresiones particulares al problema.

# Sección 2: Determinación de Necesidades
## Requisitos Funcionales:

#### **Técnicas de Elicitación de Requerimientos**

Para la identificación de los requisitos funcionales del sistema, se aplicaron las siguientes técnicas:

| Técnica                                            | Descripción                                                                                                              | Fecha      | Participantes                                      | Evidencia                                    |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------- | -------------------------------------------------- | -------------------------------------------- |
| **Entrevistas estructuradas**                      | Se realizó una reunión con el cliente para asentar las bases del proyecto, entrevistas con líderes de equipo y personal administrativo para entender el proceso actual de evaluación. | 04/08/2025 | Luis Cano, 4 líderes de equipo.      | Foto de la reunion y notas adjuntas. |
| **Cuestionario**                           | Se estructuró bien el problema a solucionar y los objetivos para identificar puntos críticos en el sistema actual.                  | 05/08/2025 | Product Owner y Scrum Master                       | Resultados en presentación estructurada.  |
| **Workshops colaborativos (sesiones de ideación)** | Sesión de trabajo conjunto entre el equipo técnico y líderes para definir necesidades y prioridades.                     | 05/08/2025 | Jose Jimenez, Daniel Arcila, Lucas Higuita, Andres Garnica | Mural colaborativo y acta de reunión.        |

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



## Antecedentes:

---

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
  ![](https://gdm-catalog-fmapi-prod.imgix.net/ProductScreenshot/60fd5107-1bd5-4ad0-bfa3-5989b186c799.png?w=600&h=450&fit=fill&fill=blur&auto=format&q=50)* **Descripción:**
  Plataforma para retroalimentación continua, seguimiento de desempeño y desarrollo del talento. Enfatiza las "conversaciones de mejora continua".
* **Diferenciador:**
  Centrada en desarrollo humano. La herramienta propuesta para Visión Gerencial tiene un enfoque más cuantitativo y automatizado basado en integración con KPIs financieros.



# Sección 3: User Story Mapping y Backlog del Producto
## Story Mapping:
Realice el Story Mapping del sistema que se va a desarrollar. Se puede realizar en páginas externas como Canva o Miro.
## Backlog:
Diligenciar el Backlog del producto en la plataforma de gestión de proyectos, y agregar un link en la wiki.
Deben ser al menos 20 historias de usuario, reunidas en épicas.
## Planeación Sprint 1:
Detalle las historias de usuario asignadas para el Sprint 1. Cada historia debe de incluir:
● Lista de tareas que se deben de cumplir
● Criterios de aceptación
● Estimación de esfuerzo
● Responsable

# Sección 4: Diseño de la Arquitectura
## Alcance:
Se refiere al alcance que tendrá el MVP a desarrollar con respecto a la solución completa planteada.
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

---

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
Nombre y descripción de las herramientas y plataformas tecnológicas requeridas para el desarrollo.

# Sección 5: Diseño de Interfaces
## Prototipo:
Presentar un prototipo dinámico (tipo mockup-interactivo) que permita las primeras pruebas de aceptación por parte del usuario.
## Prueba de Prototipo:
Incluir una sesión con casos de pruebas iniciales para la aplicación, indicar si el usuario ha aceptado el diseño y el desarrollo.