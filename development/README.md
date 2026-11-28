# Aporte de Ethan Silvestre al sistema Ecoterra

Esta rama reúne el aporte de Ethan Silvestre a la estructura del frontend, a los módulos de usuarios, proveedores, cotizaciones y ventas, y a la seguridad del sistema. La estructura conserva las rutas del proyecto para localizar las partes en la rama compartida. Ethan es autor del 42% del código vigente en `development`, y del 51% si no se cuentan los tests.

* Estructura del frontend en `src/layout/AppLayout.tsx`, `src/shared.tsx`, `src/App.tsx`, `src/index.css` y `vite.config.ts`. Pantallas en `src/modules/`, con mayor autoría en `Proveedores.tsx`, `Usuarios.tsx`, `Movimientos.tsx`, `Lotes.tsx`, `Cotizaciones.tsx`, `Productos.tsx` y `CotizacionDocumento.tsx`.
* Apps de Django en `backend/usuarios/`, `backend/proveedores/`, `backend/cotizaciones/` y `backend/ventas/`. Detección automática de órdenes de compra en `backend/ventas/deteccion_oc.py`, PDF de cotizaciones en `backend/cotizaciones/pdf.py` y descuento de stock al facturar en `backend/inventario/stock_facturas.py`.
* Inicio de sesión en `backend/usuarios/auth_views.py`, permisos por rol y por usuario, y cifrado de contraseñas con PBKDF2-SHA256. Entrenamiento del modelo de stock en `backend/predicciones/ml/entrenar_modelo_stock.py`.

Los archivos corresponden al estado del commit [e4e4750](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/e4e4750) y forman una selección del código. Para ejecutar el sistema completo se utiliza la rama compartida `development`.

## Historial del aporte

* [db496e5](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/db496e5) crea el prototipo del frontend a partir del diseño en Figma.
* [8a5adc8](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/8a5adc8) divide cada interfaz en archivos TSX independientes y centraliza los componentes compartidos.
* [3336a9f](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/3336a9f) completa la gestión de cotizaciones y sus relaciones documentales.
* [204bb5b](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/204bb5b) agrega la importación de órdenes de compra mediante PDF.
* [7867f70](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/7867f70) conecta Django a PostgreSQL de Supabase.
* [19c57c2](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/19c57c2) implementa el CRUD de usuarios con Django REST.
* [453dd03](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/453dd03) implementa el CRUD de proveedores y lo integra con React.
* [9a6690d](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/9a6690d) crea el inicio de sesión conectado al backend.
* [8dd39e1](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/8dd39e1) incorpora el sistema de permisos por rol.
* [c9442ae](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/c9442ae) cifra las contraseñas con PBKDF2-SHA256.
* [d8678a4](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/d8678a4) agrega las apps de cotizaciones y ventas conectadas a Supabase.
* [d7b3cb7](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/d7b3cb7) integra la autenticación Bearer en cotizaciones y ventas.
* [d28da99](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/d28da99) implementa las notas de crédito y rediseña el PDF de facturas.
* [db45529](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/db45529) asigna permisos personalizados por usuario.
* [b4f9b8e](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/b4f9b8e) detecta automáticamente las órdenes de compra y unifica el PDF de notas de crédito.
* [bcc0198](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/bcc0198) descuenta el stock al emitir facturas y limita las notas de crédito.
* [f90148b](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/f90148b) reentrena el modelo de stock con perfiles de venta esporádica.
* [c0a5b1d](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/c0a5b1d) entrena el modelo de precio con facturas reales.
* [5ac1cff](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/5ac1cff) lee `DEBUG` desde el entorno y restringe hosts y CORS.
* [e4e4750](https://github.com/aravegac/Proyecto-Sistema-Ecoterra/commit/e4e4750) actualiza el README según el manual de usuario.

Las pruebas automatizadas del backend corresponden principalmente a otros integrantes. La rama compartida incorpora cambios posteriores de otros integrantes en los módulos de Facturación, Clientes, Notas de Crédito y Panel de IA, que Ethan inició.
