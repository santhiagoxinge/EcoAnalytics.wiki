# Arquitectura y principios GRASP

EcoAnalytics organiza la entrada HTTP, los casos de uso, el dominio, la persistencia y los colaboradores técnicos. La documentación de GRASP explica qué objeto asume cada responsabilidad y por qué, con clases y métodos reales del proyecto.

| Principio | Ejemplo del código |
|---|---|
| Experto en información | `Usuario.validarInicioSesion()`. |
| Creador | `IngestaService.cargar()` y `confirmar()`. |
| Controlador | Servicios que coordinan casos de uso, separados de los adaptadores HTTP. |
| Bajo acoplamiento | `ExcepcionNegocio` y su traducción en `ManejadorExcepciones`. |
| Alta cohesión | `ValidacionService` y las reglas de identificación, valores y duplicados. |
| Polimorfismo | `ModeloPredictivo` y sus cuatro implementaciones; `TipoIndicador.calcular()`. |
| Fabricación pura | `GeneradorSecuencias` e `InsercionMasiva`. |
| Indirección | `AsignadorIdSecuencial` y publicación/recepción de eventos Spring. |
| Variaciones protegidas | Contratos de lectores, exportadores y emisores de alertas. |

La [explicación completa de GRASP](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/docs/GRASP.md) contiene las rutas del código local, los métodos, los beneficios y las limitaciones de cada ejemplo. La reserva de identificadores por bloque es una optimización observable en el código; no se presentan porcentajes de rendimiento sin medición.

## Vistas corregidas

Se utiliza como base el proyecto de `docs/vistas`. Las mejoras se conservaron en una carpeta nueva, con un maestro de seis vistas y un VPP individual por vista.

| Vista | Propósito |
|---|---|
| Contexto | Perfiles, aplicación completa y servicio externo OpenStreetMap. |
| Funcional | Módulos, interfaces, persistencia y eventos internos. |
| Lógica | Entidades, valores, estados, operaciones y relaciones. |
| Contratos e implementaciones | Realizaciones de interfaces que apoyan GRASP. |
| Desarrollo | Organización de clases y paquetes Java. |
| Despliegue local | Navegador, Vite, JVM, MongoDB y sus protocolos en el entorno local. |

Consultar las [imágenes y archivos VPP](https://github.com/santhiagoxinge/EcoAnalytics/tree/main/docs/nuevas-vistas), junto con la [guía de cambios y verificación](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/docs/nuevas-vistas/README.md). Las vistas detalladas pueden ampliarse con sus SVG.

![Contratos e implementaciones de EcoAnalytics](https://raw.githubusercontent.com/santhiagoxinge/EcoAnalytics/main/docs/nuevas-vistas/img/3.1.png)

El despliegue representado es local. Los sensores y los emisores de correo/push están simulados dentro del backend; no se presenta AWS ni un servidor Python como infraestructura implementada.
