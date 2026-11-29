# Aporte de Araceli Vega al proyecto Sistema Ecoterra

Esta carpeta reúne los principales aportes realizados por **Araceli Vega** al proyecto Sistema Ecoterra, tanto en el desarrollo de funcionalidades del sistema como en la documentación técnica, planificación y verificación del software.

Las contribuciones abarcan principalmente la seguridad y gestión de permisos, los movimientos de inventario, la integración y optimización del módulo de predicción de stock, las notificaciones, las mejoras de interfaz y la elaboración de documentación del proyecto.

Los cambios de desarrollo se encuentran principalmente en la rama compartida `development`, mientras que los documentos y evidencias se organizan en la rama `docs`.

## Áreas de contribución

### 1. Seguridad y gestión de permisos

- Participación en la implementación de autenticación mediante tokens Bearer y autorización basada en roles y permisos.
- Integración de la autenticación en las solicitudes del frontend.
- Implementación y estandarización de permisos de consulta, creación, edición y eliminación en los módulos de clientes, direcciones, productos, proveedores, lotes, movimientos, cotizaciones, órdenes de compra, facturación y notas de crédito.
- Incorporación de controles de autorización específicos para el módulo de predicción de reposición de stock.
- Corrección de condiciones de acceso y visualización de funcionalidades según los permisos del usuario autenticado.

### 2. Gestión de inventario y movimientos de stock

- Optimización de los cálculos de stock disponible y stock total de productos en el backend.
- Implementación de validaciones para entradas, salidas y ajustes de inventario:
  - Validación de cantidades numéricas.
  - Prevención de salidas superiores al stock disponible del lote.
  - Validación de la capacidad máxima de los envases.
  - Permitir ajustes de inventario a cero y rechazar ajustes sin cambios.
- Incorporación de mensajes descriptivos ante operaciones inválidas.
- Mejora de la visualización de cantidades mediante signos positivos, negativos o neutros según el tipo de movimiento.
- Incorporación de información del stock anterior y posterior a los movimientos.
- Implementación de una vista previa del stock resultante antes de registrar entradas o salidas.

### 3. Inteligencia Artificial: predicción de reposición de stock

- Preparación e integración de la aplicación `predicciones` en Django.
- Integración del endpoint `GET /api/predicciones/stock/` con el panel de inteligencia artificial.
- Incorporación de indicadores de stock actual, stock mínimo, promedio de ventas de los últimos 90 días y días estimados hasta el agotamiento de existencias.
- Implementación de estados de reposición y disponibilidad de predicciones.
- Modificación y reentrenamiento del modelo predictivo de stock para detectar valores fuera de los rangos observados durante el entrenamiento (OOD).
- Incorporación de `rangos_variables_stock.json` para almacenar los rangos de referencia de las variables.
- Implementación de advertencias para identificar valores fuera de rango y potencialmente atípicos.
- Incorporación de indicadores visuales para facilitar la interpretación de las predicciones y advertencias.
- Optimización de la carga del modelo y de sus rangos de entrenamiento mediante caché en memoria.
- Incorporación de métricas de evaluación e identificación visual del modelo como Random Forest.

### 4. Notificaciones y alertas de inventario

- Implementación de un panel desplegable de notificaciones para informar sobre productos sin stock o con existencias iguales o inferiores al mínimo establecido.
- Incorporación de un contador dinámico de notificaciones pendientes.
- Implementación de funcionalidades para marcar notificaciones como leídas individualmente o en conjunto.
- Persistencia del estado de lectura mediante `localStorage`, separada por usuario.
- Integración de las alertas con el dashboard y el módulo de predicción de stock.
- Sincronización de predicciones ante cambios en productos, inventario, movimientos y facturación.
- Incorporación de navegación directa hacia el panel de inteligencia artificial.
- Eliminación de registros ficticios de actividad reciente.

### 5. Optimización del backend

- Optimización de consultas de cotizaciones y detalles de cotización.
- Incorporación de `prefetch_related` en las consultas de facturación para recuperar detalles y productos asociados.
- Centralización de los cálculos de las predicciones de precios mediante `calcular_importes_precio()`, contemplando estimaciones, MAE, conversión de moneda y totales en CLP y USD.
- Optimización de la carga y validación de los componentes del modelo predictivo de stock, evitando operaciones repetitivas.

### 6. Interfaz y experiencia de usuario

- Reorganización del dashboard para presentar el stock actual por producto y la actividad reciente en columnas independientes.
- Incorporación de desplazamiento vertical independiente en los paneles de alertas IA, stock y actividad reciente.
- Implementación de encabezados persistentes durante el desplazamiento.
- Ajustes de altura y distribución responsive.
- Incorporación de la clase reutilizable `.table-scroll` para habilitar desplazamiento vertical y horizontal en las tablas de los distintos módulos.
- Personalización de las barras de desplazamiento y aplicación de encabezados persistentes mediante `position: sticky`.
- Mejoras en la visualización de logotipos, eliminando fondos blancos innecesarios.
- Ajustes visuales en los paneles de predicciones, incluyendo colores, iconografía, indicadores y estados de carga.

### 7. Pruebas de software

Participación en la ejecución, revisión y documentación de pruebas del sistema junto a **Kryshsna Cerda**, colaborando en la verificación de los distintos módulos e incrementos desarrollados durante los sprints.

- Incorporación de pruebas unitarias para las funcionalidades de predicción de llegada y predicción de precios.
- Desarrollo de pruebas para el servicio de predicción de reposición de stock, incluyendo:
  - Cálculo de variables de demanda.
  - Obtención y procesamiento del historial de ventas.
  - Validaciones de entrada.
  - Evaluación de rangos de entrenamiento.
  - Construcción de resultados predictivos.
  - Disponibilidad del modelo.
  - Procesamiento por lotes.
- Verificación del funcionamiento de las pruebas automatizadas del módulo de inteligencia artificial.
- Organización de scripts, resultados y evidencias de pruebas por tipo y sprint.
- Participación en la elaboración y recopilación de evidencias de pruebas unitarias, integración, rendimiento y seguridad.

Los informes y evidencias correspondientes se encuentran organizados en la estructura de documentación de cada sprint.

### 8. Documentación técnica y planificación del proyecto

Participación en la elaboración, actualización y organización de los documentos que describen los requisitos, planificación y diseño del sistema.

**Documentos elaborados y mantenidos directamente:**

- `Documento de inicio.docx`: elaboración del documento de inicio del proyecto.
- `product_vision.pdf`: elaboración de la visión del producto.
- `product_backlog.pdf`: elaboración y actualización del Product Backlog.
- `ImagenTableroTrello.png`: incorporación de la representación visual del tablero de planificación.
- `enlace_tablero_trello.txt`: registro del enlace al tablero de seguimiento del proyecto.
- `Diccionario de Datos_ver2.4.pdf`: elaboración y actualización del diccionario de datos según las estructuras del sistema.
- `modeloDatosv2.4_SistemaEcoterra.png`: elaboración y actualización del modelo de datos.

**Actualización de documentación compartida:**

- Actualización del Product Backlog para reflejar el estado de las funcionalidades implementadas.
- Actualización de las secciones de arquitectura y modelo de datos del documento de diseño del sistema.
- Actualización de los diagramas de arquitectura.
- Modificación de las estructuras documentadas en el diccionario de datos y el modelo de datos.

**Organización documental:**

- Organización de documentos y evidencias en la rama `docs`.
- Incorporación y distribución de documentación de planificación ágil, requisitos, diseño, pruebas y despliegue.
- Organización de las evidencias correspondientes a los distintos sprints.

La incorporación de otros documentos y evidencias a la rama `docs` corresponde a tareas de organización y publicación del repositorio, no necesariamente a su elaboración individual.

## Estructura de los aportes

### Rama `development`

Contiene las implementaciones y modificaciones realizadas en el código fuente del sistema:

- `backend/usuarios/`: autenticación y autorización.
- `backend/inventario/`: cálculos y validaciones de movimientos de stock.
- `backend/predicciones/`: integración, optimización y pruebas de los modelos predictivos.
- `backend/cotizaciones/` y `backend/facturacion/`: optimización de consultas y cálculos.
- `src/modules/`: permisos, movimientos, predicciones, dashboard y notificaciones.
- `src/layout/`: integración del sistema de notificaciones.
- Archivos CSS compartidos: mejoras de visualización y desplazamiento de tablas.

### Rama `docs`

Contiene la documentación y las evidencias del proyecto:

- `Fase 2/Evidencias Proyecto/agil/`: Product Backlog, Definition of Done, fichas de sprint y retrospectivas.
- `Fase 2/Evidencias Proyecto/docs/01_inicio/`: documento de inicio.
- `Fase 2/Evidencias Proyecto/docs/02_requisitos/`: visión del producto.
- `Fase 2/Evidencias Proyecto/docs/03_planificacion/`: tablero Trello y enlace de seguimiento.
- `Fase 2/Evidencias Proyecto/docs/04_diseno/`: documento de diseño, diagramas, diccionario de datos y modelo de datos.
- `Fase 2/Evidencias Proyecto/docs/05_pruebas/`: plan de pruebas.
- `Fase 2/Evidencias Proyecto/docs/06_despliegue/`: manual técnico.
- `Fase 2/Evidencias Proyecto/docs/07_cierre/`: documentación de cierre e innovación.
- `Fase 2/Evidencias Proyecto/docs/trazabilidad.xlsx`: matriz de trazabilidad.
- `Fase 2/Evidencias Proyecto/evidencias/`: evidencias de los incrementos y pruebas de los sprints 1 al 5.

## Tecnologías y herramientas

| Área | Tecnologías y herramientas |
|---|---|
| Frontend | React, TypeScript, CSS |
| Backend | Python, Django, Django REST Framework |
| Base de datos | PostgreSQL, Supabase |
| Inteligencia Artificial | Scikit-learn, Pandas, Joblib |
| Seguridad | Tokens Bearer, roles y permisos |
| Optimización | Caché en memoria, `prefetch_related` |
| Pruebas | Django Test Framework, pruebas unitarias y pruebas de integración |
| Documentación | Microsoft Word, PDF, Excel, Draw.io |
| Planificación | Trello, metodología ágil y Sprints |
| Control de versiones | Git, GitHub |

## Historial de contribuciones

### Rama `development`

**Seguridad y autenticación**
- [b7c8d18](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/b7c8d18) implementa autenticación Bearer y autorización basada en roles y permisos.

**Inventario y movimientos**
- [49c3486](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/49c3486) optimiza los cálculos de stock de productos en el backend.
- [1764126](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/1764126) incorpora una vista previa del stock resultante en los movimientos.
- [c0ac2fe](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/c0ac2fe) mejora la visualización de cantidades y stocks anteriores y posteriores.
- [48bcddd](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/48bcddd) incorpora validaciones de stock y capacidad de envases.

**Optimización del backend**
- [08e4b60](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/08e4b60) optimiza la recuperación de objetos en cotizaciones.
- [93eda56](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/93eda56) optimiza las consultas de detalles de cotización.
- [19a6b43](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/19a6b43) incorpora `prefetch_related` en facturación.

**Inteligencia Artificial**
- [550e075](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/550e075) configura la aplicación de predicciones.
- [1fd5714](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/1fd5714) incorpora dependencias para los modelos predictivos.
- [b54db2e](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/b54db2e) integra las URLs y vistas de los tres modelos predictivos.
- [88560c0](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/88560c0) integra la predicción de reposición de stock en el frontend.
- [8ef601f](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/8ef601f) mejora la visualización de las predicciones de stock.
- [f0f3b9e](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/f0f3b9e) incorpora desplazamiento vertical al listado de predicciones.
- [204a018](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/204a018) incorpora detección de anomalías y advertencias OOD.
- [a6af89e](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/a6af89e) implementa permisos específicos para las predicciones de stock.
- [48e5617](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/48e5617) centraliza las predicciones y sincroniza las alertas del dashboard.
- [49590ce](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/49590ce) optimiza la caché del modelo y los rangos OOD.
- [e65aa26](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/e65aa26) mejora el manejo de errores OOD e identifica el modelo predictivo.

**Notificaciones, permisos e interfaz**
- [6fe2fbb](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/6fe2fbb) implementa notificaciones de stock con estado de lectura.
- [e84fbba](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/e84fbba) mejora la gestión de permisos y notificaciones de stock.
- [b65bd3d](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/b65bd3d) implementa controles de permisos en productos y proveedores.
- [277f25b](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/277f25b) unifica los controles de acceso y mejora la distribución visual del dashboard.
- [0f9025f](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/0f9025f) corrige la visualización de direcciones según los permisos.
- [a14e393](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/a14e393) unifica el desplazamiento de tablas y mejora la visualización de logotipos.
- [82a44f3](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/82a44f3) optimiza la altura del panel de alertas IA.

**Pruebas**
- [449df1b](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/449df1b) refactoriza los cálculos de precios e incorpora pruebas unitarias para los modelos predictivos.

**Organización de pruebas**
- [e04783b](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/e04783b) redistribuye los archivos y scripts utilizados para las pruebas de los módulos.

### Rama `docs`

**Documentación y planificación**
- [e6f2afe](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/e6f2afe) crea la estructura de evidencias del proyecto e incorpora documentos de requisitos, planificación, diseño y metodología ágil. Entre los documentos incorporados se encuentran aquellos elaborados directamente como el Product Backlog, la visión del producto, el tablero Trello, el documento de inicio, el diccionario de datos y el modelo de datos.
- [819252a](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/819252a) incorpora el informe de pruebas del Sprint 2 y sus evidencias por tipo de prueba.
- [24c767a](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/24c767a) actualiza el Product Backlog, el documento de diseño, los diagramas de arquitectura, el diccionario de datos y el modelo de datos.

---

**Resumen de contribuciones:** Mi participación en Sistema Ecoterra estuvo orientada al desarrollo y fortalecimiento de funcionalidades transversales del sistema, especialmente la seguridad y autorización, la gestión de inventario, la integración y optimización de las predicciones de stock, las notificaciones y las mejoras de interfaz. También contribuí a la elaboración y actualización de la documentación técnica y de planificación, además de participar junto a Kryshsna Cerda en las actividades de pruebas y recopilación de evidencias del proyecto.
