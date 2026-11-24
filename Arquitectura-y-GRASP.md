# Arquitectura y principios GRASP

EcoAnalytics organiza la entrada HTTP, los casos de uso, el dominio, la persistencia y los colaboradores técnicos. La documentación de GRASP explica qué objeto asume cada responsabilidad y por qué, con clases y métodos reales del proyecto.

| Principio | Lugar del código | Mejora aportada |
|---|---|---|
| Experto en información | [Usuario.validarInicioSesion()](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/model/Usuario.java) | Centraliza la decisión de acceso basada en el estado de la cuenta. |
| Creador | [IngestaService.cargar()/confirmar()](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/service/IngestaService.java) | Construye lotes, incidencias y mediciones donde se reúnen los datos necesarios. |
| Controlador | [IngestaService](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/service/IngestaService.java) | Coordina el caso de uso y delega lectura, validación y persistencia. |
| Bajo acoplamiento | [ExcepcionNegocio](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/exception/ExcepcionNegocio.java) | Mantiene el tipo de error de negocio separado de su traducción HTTP. |
| Alta cohesión | [ValidacionService.validar()](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/service/ValidacionService.java) | Agrupa la validación y delega cada comprobación en una regla específica. |
| Polimorfismo | [ModeloPredictivo](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/model/prediccion/ModeloPredictivo.java) | Permite consumir los cuatro algoritmos mediante un contrato común. |
| Fabricación pura | [GeneradorSecuencias.reservar()](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/repository/GeneradorSecuencias.java) | Aísla la numeración técnica y permite reservar ids por bloque. |
| Indirección | [AsignadorIdSecuencial.onBeforeConvert()](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/repository/AsignadorIdSecuencial.java) | Evita repetir la asignación de ids en cada servicio. |
| Variaciones protegidas | [AdaptadorFuenteMediciones](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/backend/src/main/java/com/ecoanalytics/model/ingesta/AdaptadorFuenteMediciones.java) | Aísla formatos de entrada; exportadores y emisores siguen contratos equivalentes. |

La [explicación completa de GRASP](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/docs/GRASP.md) contiene enlaces al código fuente, los métodos, los beneficios y las limitaciones de cada ejemplo. La reserva de identificadores por bloque es una optimización observable en el código; no se presentan porcentajes de rendimiento sin medición.

## Implementación y beneficios en el código

La [explicación de GRASP en el repositorio](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/docs/GRASP.md) detalla los nueve principios con enlaces a las clases. `Usuario` decide el acceso según su estado; `IngestaService` coordina y crea lotes y mediciones; las reglas de validación separan sus comprobaciones; los algoritmos y exportadores trabajan mediante interfaces; y `GeneradorSecuencias`/`AsignadorIdSecuencial` centralizan la numeración.

Esto facilita localizar reglas, reutilizar colaboradores y modificar formatos o algoritmos. La optimización concreta de `InsercionMasiva.insertar()` reserva un bloque de ids para el lote antes de insertar sus documentos. No se midió un porcentaje de aceleración ni se presenta todo GRASP como una optimización de velocidad. El dominio mantiene dependencia de las anotaciones MongoDB, y algunas fábricas y listas de reglas requieren cambios explícitos al añadir opciones.

La [sección 2.5](2.-Descripción-General#25-restricciones-del-diseño-e-implementación) relaciona estas decisiones con las vistas.

## Vistas corregidas

Se utiliza como base el proyecto de `docs/vistas`. Las mejoras se conservaron en una carpeta nueva, con un maestro de siete vistas y un VPP individual por vista.

| Vista | Propósito |
|---|---|
| Contexto | Perfiles, aplicación completa y servicio externo OpenStreetMap. |
| Funcional | Módulos, interfaces, persistencia y eventos internos. |
| Lógica | Entidades, valores, estados, operaciones y relaciones. |
| Contratos e implementaciones | Realizaciones de interfaces que apoyan GRASP. |
| Desarrollo | Organización de clases y paquetes Java. |
| Despliegue AWS | CloudFront, EC2, contenedores, MongoDB, EBS, S3 y Systems Manager. |
| Desarrollo local | Navegador, Vite, JVM y MongoDB para trabajar con localhost. |

Consultar las [imágenes y archivos VPP](https://github.com/santhiagoxinge/EcoAnalytics/tree/main/docs/nuevas-vistas), junto con la [guía de cambios y verificación](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/docs/nuevas-vistas/README.md). Las vistas detalladas pueden ampliarse con sus SVG.

![Contratos e implementaciones de EcoAnalytics](https://raw.githubusercontent.com/santhiagoxinge/EcoAnalytics/main/docs/nuevas-vistas/img/3.1.png)

La vista 5 representa el [despliegue real en AWS](https://dsjd5zau1tr4h.cloudfront.net); la 5.1 conserva el desarrollo local. Los sensores y emisores de correo/push continúan simulados dentro del backend. No se utiliza un servidor Python.
