# Revisión de la vista lógica

Revisión separada de los archivos de `docs/nuevas-vistas`, que conservan su versión anterior.

- [Vista lógica en PNG](3.png).
- [Vista lógica en SVG para ampliar](3.svg).
- [VPP individual editable](3-Vista-logica.vpp).
- [VPP maestro con las siete vistas](EcoAnalytics-Revision-Logica.vpp).

## Correcciones

Se añadieron 25 dependencias hacia enumerados que faltaban. Sumadas a las ocho conexiones existentes, quedan representados 33 usos de enumerados en atributos y retornos de las clases mostradas. Incluyen estados de usuarios, estaciones, mediciones, lotes, incidencias, anomalías, alertas y versiones; tipos de fuente, de reporte y de alerta; variables ambientales y contratos que devuelven enumerados.

También se añadió la asociación entre `Pronostico.Punto` e `IndiceCalidadAire`, correspondiente al atributo `ica`.

Las conexiones se encaminan fuera de las cajas. Las dependencias se muestran como flechas discontinuas; sus nombres se ocultan para reducir la superposición de etiquetas. Los tipos continúan visibles en atributos y operaciones.

## Composición

No se añadieron rombos de composición por semejanza con el ejemplo. Las relaciones entre estación, mediciones, lotes, incidencias, anomalías y alertas se implementan mediante identificadores entre documentos independientes. `Pronostico.recortado()` comparte objetos `Punto` con el pronóstico original; por eso se mantiene una asociación sin composición.

## Verificación

Se contrastaron atributos y retornos con el código de `backend/src/main/java/com/ecoanalytics/model`. Los 33 usos de enumerados identificados tienen conexión y las 52 relaciones del diagrama tienen ambos extremos. Se comprobaron las rutas contra las cajas, sin cruces por el interior de otras clases, y se inspeccionó la exportación PNG. El texto requiere ampliación por el tamaño del modelo.

Se volvió a abrir el VPP individual: contiene una vista. El maestro conserva siete vistas. Ambos archivos pasaron la comprobación de integridad de su base SQLite. Estas comprobaciones son de los diagramas; no se ejecutaron pruebas de la aplicación ni se modificó código Java.
