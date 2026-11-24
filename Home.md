# EcoAnalytics: Sistema de análisis y monitoreo ambiental con Machine Learning

### Proyecto académico — Diseño de Software

Bienvenido a la wiki de **EcoAnalytics**, un proyecto de la asignatura Diseño de Software del programa de Ingeniería de Software de la Universidad Cooperativa de Colombia, campus Pasto.

Esta documentación presenta el problema que aborda el proyecto, su alcance y las decisiones que orientan su construcción. El propósito académico es conectar las necesidades de los usuarios con las responsabilidades de los objetos, los contratos, la arquitectura y una implementación que pueda evolucionar durante el curso.

### Descripción General del Proyecto

EcoAnalytics propone integrar, validar, almacenar, analizar y visualizar información ambiental, con un enfoque inicial en la **calidad del aire**. Trabaja con mediciones de PM2.5 y PM10, acompañadas de temperatura, humedad, fecha, hora y estación de procedencia.

El problema que motiva el proyecto es la dificultad de convertir datos dispersos o registrados en formatos diferentes en información que pueda consultarse, compararse e interpretarse. La solución organiza el recorrido desde la incorporación de mediciones hasta la consulta de indicadores, pronósticos y alertas.

El sistema contempla tres perfiles principales: **ciudadano, analista ambiental y administrador**. Cada uno accede a funciones según sus responsabilidades, desde consultar la información disponible hasta administrar estaciones, revisar datos y gestionar modelos predictivos.

La implementación desplegada utiliza una interfaz web con React y TypeScript, un backend en Java con Spring Boot y persistencia en MongoDB. La demostración incluye datos ambientales sintéticos. Sus resultados sirven para explorar el funcionamiento del software y requieren validación con datos reales antes de utilizarse como evidencia sobre condiciones ambientales.

### Aplicación en AWS

La [demostración de EcoAnalytics](https://dsjd5zau1tr4h.cloudfront.net) utiliza una interfaz web, Java/Spring Boot y MongoDB sobre AWS. En el acceso se incluyen botones para las cuentas demo. Los datos ambientales son sintéticos.

### Guía clave

- **Para comprender el propósito, las convenciones y los límites del proyecto:** consultar [1. Introducción](1.-Introducción).
- **Para revisar la descripción general, los perfiles y los diagramas:** consultar [2. Descripción General](2.-Descripción-General).
- **Para conocer las pantallas, los equipos y las conexiones del sistema:** consultar [3. Interfaces](https://github.com/santhiagoxinge/EcoAnalytics/wiki/3.-Interfaces).
- **Para consultar las historias de usuario y abrir sus issues:** visitar [4. Características del sistema](https://github.com/santhiagoxinge/EcoAnalytics/wiki/4.-Características-del-sistema).
- **Para conocer las condiciones de calidad y sus escenarios de evaluación:** consultar [5. Requisitos no funcionales](https://github.com/santhiagoxinge/EcoAnalytics/wiki/5.-Requisitos-No-funcionales).
- **Para ubicar el repositorio del proyecto:** visitar [EcoAnalytics en GitHub](https://github.com/santhiagoxinge/EcoAnalytics).
- **Para comprender la asignación de responsabilidades y consultar los diagramas:** visitar [Arquitectura y GRASP](Arquitectura-y-GRASP).
- **Para repetir las pruebas de la API:** consultar [Pruebas de API con Postman](Pruebas-de-API-con-Postman).

Las 16 historias de usuario están publicadas como issues e incluyen sus criterios de aceptación y capturas de los prototipos. Los modelos corregidos de Visual Paradigm, la explicación de GRASP y las colecciones de Postman están disponibles en el repositorio, además de los archivos locales del proyecto.

### Características del sistema

**Acceso y administración**

- Registro e inicio de sesión, con acceso según el rol asignado.
- Gestión de usuarios, estaciones y parámetros del sistema.
- Consulta de eventos de auditoría y seguimiento técnico.

**Gestión y análisis de información ambiental**

- Incorporación de archivos CSV y JSON, con revisión de los registros antes de confirmar su importación.
- Validación de datos incompletos, duplicados o fuera de los rangos definidos.
- Consulta de condiciones recientes, exploración histórica y comparación de períodos.
- Visualización de tendencias, cálculo de indicadores y detección de anomalías.

**Predicción, alertas y reportes**

- Entrenamiento y evaluación de modelos para pronosticar PM2.5.
- Consulta de pronósticos para horizontes de 24 y 48 horas en la implementación local.
- Generación de alertas a partir de mediciones o predicciones que cumplan las reglas configuradas.
- Preparación y exportación de reportes en PDF, CSV y Excel.

La demostración contempla avisos dentro de la plataforma; los emisores de correo y notificaciones push están simulados. La incorporación de servicios externos de entrega constituye trabajo posterior.

### Objetivos

**Objetivo general**

Diseñar y documentar un sistema de software para gestionar, analizar y visualizar información de calidad del aire, incorporando capacidades predictivas y alertas mediante una estructura que facilite su mantenimiento y evolución.

**Objetivos específicos**

- Delimitar el problema ambiental y relacionar las necesidades de los usuarios con los requisitos e historias de usuario.
- Modelar el dominio, los casos de uso y las interacciones mediante artefactos de diseño coherentes con la implementación.
- Asignar responsabilidades a entidades, servicios, controladores y repositorios, justificando las decisiones con principios de diseño orientado a objetos, GRASP y SOLID.
- Definir contratos que permitan incorporar nuevos formatos de entrada, modelos predictivos y mecanismos de salida.
- Mantener la trazabilidad entre requisitos, modelos, código y evidencias de verificación, diferenciando el comportamiento implementado de las ampliaciones propuestas.

### Cristhian Santiago Parra Erazo

Proyecto desarrollado por **Cristhian Santiago Parra Erazo**, estudiante de cuarto semestre de Ingeniería de Software de la Universidad Cooperativa de Colombia, campus Pasto.

Contacto académico: cristhian.parraera@campusucc.edu.co.

### Agradecimiento

Este proyecto permite aplicar los contenidos de la asignatura a un caso que exige organizar datos, distribuir responsabilidades y responder a nuevos requisitos. La documentación busca facilitar su comprensión, revisión y mejora a lo largo del curso.

**Autor:** Cristhian Santiago Parra Erazo — ID 926222

**Docente:** Miguel Tovar Bastidas

**Programa:** Ingeniería de Software

**Asignatura:** Diseño de Software

**Semestre:** Cuarto

**Institución:** Universidad Cooperativa de Colombia

**Campus:** Pasto
