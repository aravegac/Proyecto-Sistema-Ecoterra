# Kryshsna Cerda — Aportes al proyecto Ecoterra

Esta rama reúne mis aportes al desarrollo de las predicciones de tiempo de llegada y precio, mi participación en las pruebas y la documentación del proyecto.

## Modelos predictivos y panel de inteligencia artificial

- Implementación original de los modelos Random Forest para estimar tiempo de llegada y precio.
- Preprocesamiento, entrenamiento, evaluación y almacenamiento portable de los modelos entrenados.
- Integración de los endpoints con Django y conexión de los formularios del panel de React con la API.
- Validación de fechas y año de embarque, selección de CLP y USD y permisos individuales para las predicciones de llegada y precio.

**Código de mi aporte:** [modelos y endpoints](development/backend/predicciones/) y [panel de predicciones](development/src/modules/IaPanel.tsx).

El código conservado en esta rama es una selección de la implementación original del commit [542bbb1](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/542bbb1). Los commits posteriores se identifican en el historial de esta página. El sistema completo y las actualizaciones del equipo se encuentran en la rama [development](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/tree/development).

## Pruebas y documentación

Mis aportes incluyen la elaboración y actualización de fichas y retrospectivas de los sprints 3, 4 y 5, la consolidación del plan de pruebas y la organización de evidencias. También participé en las pruebas junto con el equipo y publiqué los archivos de prueba del backend entregados para respaldar ese trabajo compartido.

- [Archivos de pruebas del backend](development/backend/).
- [Evidencias de pruebas de los sprints](docs/Fase%202/Evidencias%20Proyecto/evidencias/).
- [Plan consolidado de pruebas en Word](docs/Fase%202/Evidencias%20Proyecto/docs/05_pruebas/plan_pruebas.docx).
- [Documento de inicio](docs/Fase%202/Evidencias%20Proyecto/docs/01_inicio/Documento%20de%20inicio.docx), [Definition of Done](docs/Fase%202/Evidencias%20Proyecto/agil/Definition%20of%20Done.docx) y [diseño del sistema](docs/Fase%202/Evidencias%20Proyecto/docs/04_diseno/Documento%20de%20dise%C3%B1o%20del%20sistema.docx): actualización y organización de las versiones entregadas para el proyecto.

| Sprint | Ficha en mi rama | Retrospectiva en mi rama |
| --- | --- | --- |
| 3 | [Ficha Sprint 3](docs/Fase%203/Evidencias%20Proyecto/agil/sprints/Ficha%20de%20Sprint%203.docx) | [Retrospectiva Sprint 3](docs/Fase%203/Evidencias%20Proyecto/agil/retrospectivas/Retrospectiva%20Sprint%203.docx) |
| 4 | [Ficha Sprint 4](docs/Fase%204/Evidencias%20Proyecto/agil/sprints/Ficha%20de%20Sprint%204.docx) | [Retrospectiva Sprint 4](docs/Fase%204/Evidencias%20Proyecto/agil/retrospectivas/Retrospectiva%20Sprint%204.docx) |
| 5 | [Ficha Sprint 5](docs/Fase%205/Evidencias%20Proyecto/agil/sprints/Ficha%20de%20Sprint%205.docx) | [Retrospectiva Sprint 5](docs/Fase%205/Evidencias%20Proyecto/agil/retrospectivas/Retrospectiva%20Sprint%205.docx) |

## Documentación publicada en la rama docs

La documentación compartida del proyecto está organizada en la rama [docs](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/tree/docs). Allí también publiqué las versiones finales de las fichas, retrospectivas y plan de pruebas, y colaboré con la organización y publicación del manual técnico, el cierre y la matriz de trazabilidad entregados por el equipo.

- Sprint 3: [ficha PDF](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/agil/sprints/fichaSprint_03.pdf) y [retrospectiva PDF](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/agil/retrospectivas/retrospectivaSprint_03.pdf).
- Sprint 4: [ficha PDF](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/agil/sprints/fichaSprint_04.pdf) y [retrospectiva PDF](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/agil/retrospectivas/retrospectivaSprint_04.pdf).
- Sprint 5: [ficha PDF](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/agil/sprints/fichaSprint_05.pdf) y [retrospectiva PDF](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/agil/retrospectivas/retrospectivaSprint_05.pdf).
- [Plan de pruebas PDF](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/docs/05_pruebas/plan_pruebas.pdf).
- [Manual técnico](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/docs/06_despliegue/manual_tecnico.pdf).
- [Cierre e innovación](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/docs/07_cierre/cierre_e_innovacion.pdf).
- [Matriz de trazabilidad](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/blob/docs/Fase%202/Evidencias%20Proyecto/docs/trazabilidad.xlsx).

## Reflexión individual

- [Diario de reflexión Fase 1](docs/Fase%201/Evidencias%20Individuales/CERDA_KRYSHSNA_1.2_APT122_DiarioReflexionFase1.docx).
- [Diario de reflexión Fase 2](docs/Fase%202/Evidencias%20Individuales/CERDA_KRYSHSNA_2.1_APT122_DiarioReflexionFase2.docx).
- [Diario de reflexión Fase 3](docs/Fase%203/Evidencias%20Individuales/CERDA_KRYSHSNA_3.1_APT122_DiarioReflexionFase3.docx).

## Historial del aporte

- [ee4d400](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/ee4d400) implementa el modelo de llegada.
- [fcf3c39](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/fcf3c39) implementa el modelo de precio.
- [fd08ffd](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/fd08ffd) integra ambos endpoints en Django.
- [1bbde78](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/1bbde78) conecta los formularios con la API.
- [d90e3d9](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/d90e3d9) valida las fechas y el año de embarque.
- [4e3829b](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/4e3829b) incorpora CLP y USD.
- [542bbb1](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/542bbb1) guarda los modelos entrenados en formato portable.
- [4de37fd](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/4de37fd) identifica Random Forest y ajusta el diseño de los formularios.
- [4b87ba4](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/4b87ba4) asigna permisos individuales a llegada y precio.

Los datos de entrenamiento de esta entrega son simulados. La rama compartida incorpora cambios posteriores, entre ellos el entrenamiento del precio con facturas reales.
