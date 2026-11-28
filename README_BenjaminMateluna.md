# 👤 Benjamin Mateluna: aportes al proyecto EcoTerra

**Rama:** `BenjaminMateluna` · **Repositorio:** [r3xyzz/Proyecto-Sistema-Ecoterra](https://github.com/r3xyzz/Proyecto-Sistema-Ecoterra)
**Periodo de trabajo:** 24 de septiembre al 8 de noviembre de 2026 · **Commits propios:** ~105

Este documento resume lo que desarrollé dentro de **EcoTerra**, el sistema de gestión operativa, facturación e IA del equipo. El sistema usa **React + TypeScript (Vite, Tailwind)** en el frontend, **Django REST Framework** en el backend y **PostgreSQL en Supabase** como base de datos.

---

## 🧭 Resumen general

Trabajé como desarrollador **full-stack**. Me encargué sobre todo de los módulos comerciales del sistema: **clientes, cotizaciones, órdenes de compra, facturación y notas de crédito**. También me ocupé de la conexión con la base de datos, de la generación de PDFs y de corregir errores en toda la aplicación (sesión, usuarios, inventario, dashboard).

---

## 🧩 Aportes por módulo

### 1. Clientes y direcciones
- Creé los **modelos Django** de clientes y direcciones, y el **CRUD completo en la API**.
- En el frontend, conecté los botones de crear, editar y eliminar clientes.
- Hice que un cliente pueda tener **varias direcciones**, pero solo **una principal**.
- Agregué la **validación de RUT** chileno. Si el cliente no es chileno, el RUT no es obligatorio y se guarda como "No Posee".
- Agregué los selectores de **país y región**.
- Escribí las pruebas del módulo (`backend/clientes/tests.py`).

### 2. Base de datos e infraestructura
- Conecté el backend directamente a **Supabase (PostgreSQL)** y ajusté `settings.py`.
- Hice que **todos los PDFs se guarden en un bucket de Supabase Storage**.
- Configuré el proyecto para que **backend y frontend se levanten con un solo comando** (Vite + `concurrently`).
- Conecté el **catálogo de productos** a la base de datos.
- Actualicé la documentación de instalación de dependencias.

### 3. Cotizaciones
- Generé el **PDF de cotizaciones** y corregí su vista previa.
- Agregué el **tipo de operación** y el **cálculo de IVA**.
- Agregué la **anulación con trazabilidad** y las reglas de cambio de estado.
- Mejoré el listado. Ahora el estado se mantiene al editar.
- Asocié de forma **persistente** cada cotización con su orden de compra.

### 4. Órdenes de compra
- Conecté los **documentos, la edición y los filtros** con el backend.

### 5. Facturación
- Desarrollé el módulo de facturación conectado a la base de datos, incluido el **botón para descargar la factura en PDF**.
- Corregí cómo se guardan las facturas y sus detalles.
- **Unifiqué los modelos de ventas y facturación** para que no hubiera datos duplicados.
- Agregué **filtros, vista de detalle y transiciones de estado con trazabilidad**.
- Ahora la factura tiene un campo de **observación** y **hereda el IVA de la orden de compra**.

### 6. Notas de crédito
- Agregué la **edición, emisión y anulación** de notas de crédito, con trazabilidad.
- Ahora la nota de crédito **hereda la moneda y el tipo de operación** de su factura.
- Al editar, se conserva la fecha de registro original.

### 7. Usuarios, sesión y aplicación general
- Corregí los **roles y los permisos efectivos**, y mejoré el diseño de la gestión de usuarios.
- La **sesión ya no se pierde al recargar la página** y ahora maneja el vencimiento correctamente.
- Corregí el logo, la navegación y la actualización de stock.

### 8. Inventario, proveedores y dashboard
- Corregí el alta de productos y protegí la edición de lotes. Agregué **pruebas de los límites de stock** y del alta de productos sin lotes.
- Agregué un **selector de países** al formulario de proveedores.
- Conecté los **indicadores y la actividad reciente del dashboard** con el backend.
- Mejoré la tarjeta de alertas de inventario.

### 9. Pruebas y documentación
- Escribí pruebas unitarias y de integración para clientes, cotizaciones (incluidos los PDFs), facturación, ventas e inventario.
- Documenté las funciones del backend y del frontend.
- Subí mis evidencias individuales de la Fase 1 y la Fase 2 en `docs/`.

---

## 🛠️ Tecnologías que usé

| Área | Tecnologías |
|------|-------------|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Python, Django, Django REST Framework |
| Base de datos | PostgreSQL (Supabase), Supabase Storage |
| Documentos | Generación de PDF (cotizaciones y facturas) |
| Pruebas | Django TestCase / pytest |
| Control de versiones | Git y GitHub (trabajo por ramas) |

---

## 📅 Línea de tiempo

| Fecha | Hito |
|-------|------|
| Sep 24–28 | Modelos, API y frontend de clientes y direcciones |
| Oct 1–2 | Conexión a Supabase, catálogo de productos, validación de RUT |
| Oct 20–26 | Facturación, asociación cotización ↔ OC, PDFs en bucket, unificación de ventas y facturación |
| Oct 29 – Nov 4 | Sesión persistente, IVA, anulaciones con trazabilidad, notas de crédito, usuarios y permisos |
| Nov 6–8 | Dashboard conectado, RUT opcional para extranjeros, alertas de inventario |
