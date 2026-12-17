# Gestión de ventas en punto de venta

Prototipo académico de Dashboard gerencial y operativo elaborado a partir del proceso BPMN de **Gestión de ventas en punto de venta**.

## Cómo ejecutar
1. Descargue o descomprima la carpeta del proyecto.
2. Abra `index.html` directamente en Chrome, Edge o Firefox.
3. No requiere instalación, servidor backend ni conexión a internet (los gráficos y estilos funcionan de forma autónoma).

## Módulos del Dashboard
- **Indicadores clave (KPIs):** total de ventas, ventas confirmadas (y tasa de confirmación), pendientes (revisión/crédito), total monetario confirmado (y ticket promedio) y existencias totales con alertas.
- **Gráficos analíticos dinámicos:**
  - Gráfico circular (SVG) con la distribución de estados BPMN (`Confirmada`, `En revisión`, `Pendiente de crédito`, `Rechazada`).
  - Barras de ventas por forma de pago (`Efectivo`, `Transferencia`, `Crédito pendiente`) y ranking de productos más vendidos.
- **Alertas de stock:** panel de monitoreo automático para productos agotados o con stock bajo (≤ 5 unidades), con reposición rápida (`+5 u.`) disponible para Administración.
- **Navegación por vistas:** pestañas en la barra superior para alternar entre `Vista completa`, `Punto de venta`, `Seguimiento y supervisión` e `Inventario y alertas`.
- **1. Registrar una venta (POS):** búsqueda por nombre o código (`P001`–`P006`), carrito con ajuste de cantidades, validaciones y manejo de stock insuficiente.
- **2. Seguimiento de pedidos y administración:** búsqueda por ID, comprador, referencia o producto; filtro por estado; aprobación/rechazo de excepciones y resumen visual del flujo BPMN.
- **3. Inventario y administración de catálogo:** edición de precios, ajuste y reposición de existencias, alta de nuevos productos de demostración y valorización total del stock.

## Perfiles de demostración
- **Cajero / asesor de ventas:** busca productos por nombre o código, arma y corrige el carrito y registra ventas.
- **Administración / supervisión:** aprueba o rechaza transferencias y créditos pendientes, edita precios/existencias, repone o agrega productos y tiene acceso exclusivo al botón **Restablecer datos de demostración**.
- **Cliente:** perfil de consulta únicamente, sin permisos para registrar, editar, aprobar ni restablecer datos.

Los perfiles se simulan mediante un selector en el encabezado; no constituyen autenticación segura.

## Flujo y reglas BPMN implementadas
- **Efectivo:** valida carrito, cantidades y existencias; confirma la venta inmediatamente (`Confirmada`) y descuenta inventario.
- **Transferencia:** exige referencia obligatoria y envía la operación a validación (`En revisión`) sin descontar stock hasta su aprobación.
- **Crédito pendiente:** exige nombre e identificación ficticia del comprador (`Pendiente de crédito`) y requiere autorización de administración.
- **Stock insuficiente o carrito vacío:** impide registrar la venta y ante falta de existencias ofrece reducir al disponible, elegir alternativa o cancelar la venta.
- **Rechazo:** conserva el registro en el historial (`Rechazada`) y nunca descuenta inventario.

## Persistencia
Los productos y ventas se guardan en `localStorage` del navegador (`bpm_products` y `bpm_sales`). Los datos permanecen al recargar la página en el mismo navegador y dispositivo. Para reiniciar la demostración desde la interfaz, seleccione el perfil **Administración / supervisión** y utilice el botón **Restablecer datos de demostración**.

## Publicar con GitHub Pages
1. Cree un repositorio público en GitHub.
2. Suba `index.html` y `README.md` a la raíz del repositorio.
3. Entre a `Settings > Pages`.
4. En `Build and deployment` seleccione `Deploy from a branch`.
5. Elija la rama `main` y carpeta `/root`, luego guarde.
6. Espere la publicación y copie la URL que GitHub Pages muestra.

## Publicar con Netlify
1. Ingrese a Netlify y cree una cuenta.
2. Seleccione `Add new site > Deploy manually`.
3. Arrastre la carpeta que contiene `index.html`.
4. Copie la URL pública generada.

## Nota académica
Es un prototipo para evaluación académica. No utilizar datos personales reales, contraseñas reales ni información bancaria. Para producción se requerirían autenticación real, base de datos y controles de seguridad del lado del servidor.
