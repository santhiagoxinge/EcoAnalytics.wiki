# Pruebas de API con Postman

Las colecciones de EcoAnalytics permiten comprobar las respuestas del backend real mediante solicitudes HTTP. La aplicación continúa ejecutándose en Java con MongoDB; Postman actúa como cliente de pruebas.

| Colección | Peticiones | Comprobaciones aprobadas |
|---|---:|---:|
| Verificación de API | 39 | 93 |
| Demostración de importación CSV | 5 | 14 |
| Total de ambas colecciones | 44 | 107 |

La ejecución local del 23 de noviembre de 2026 terminó sin fallos. El 24 de noviembre se repitieron ambas colecciones contra el [despliegue AWS](https://dsjd5zau1tr4h.cloudfront.net): 44 peticiones y 107 comprobaciones aprobadas, sin fallos. Además, la colección principal se repitió en el Runner de Postman Desktop con 93 comprobaciones aprobadas, cero fallidas y cero errores.

## Uso

1. Para AWS, importar `EcoAnalytics-AWS.postman_environment.json`; para desarrollo, mantener MongoDB y el backend local disponibles.
2. Importar las dos colecciones y la plantilla del entorno; seleccionar **EcoAnalytics — AWS** o **EcoAnalytics — Local**, según el entorno.
3. Completar localmente las contraseñas de las cuentas demo.
4. Ejecutar las carpetas en orden para que los inicios de sesión capturen los tokens automáticamente.
5. Para la demostración de ingesta, seleccionar el CSV de ejemplo en el campo `archivo` y ejecutar sus cinco peticiones en orden.

La [guía de Postman](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/postman/README.md) contiene los archivos importables, la relación de peticiones con HU-01 a HU-16 y las instrucciones para repetir la demostración. El [resumen de evidencia](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/postman/evidencias/RESUMEN.md) describe los resultados y su alcance.

![Resultado del Runner de Postman](https://raw.githubusercontent.com/santhiagoxinge/EcoAnalytics/main/postman/evidencias/postman-runner.png)

Estas pruebas comprueban las operaciones indicadas en la guía. No certifican todos los criterios de aceptación ni la precisión de los modelos. La demostración de ingesta incorpora tres mediciones a la base del entorno seleccionado y deja un lote confirmado. Las contraseñas, los tokens y los reportes completos permanecen fuera de los archivos públicos.

La [evidencia del despliegue AWS](https://github.com/santhiagoxinge/EcoAnalytics/blob/main/aws/evidencias/RESUMEN.md) incluye además la recuperación comprobada de MongoDB.
