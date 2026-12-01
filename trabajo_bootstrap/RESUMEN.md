# Resumen del trabajo - Bootstrap

## Objetivo
Crear una web sencilla de **venta de libros** con Bootstrap, cumpliendo el enunciado: uso de al menos 3 plantillas/componentes de Bootstrap y contenidos del tema CSS.

## Requisitos cumplidos
- **Tema elegido:** Web de ventas de libros, con carrito, facturas y detalles de envío.
- **Bootstrap:** uso de varios componentes/plantillas (más de 3).
- **CSS del tema:** selectores, propiedades de texto, colores, contenedores, tablas e imágenes.
- **Ubicación:** `C:\visual\Diseño web\css\trabajo bootstrap pareja\`

## Estructura de archivos
```text
trabajo bootstrap pareja/
├── index.html        # Inicio y catálogo
├── carrito.html      # Carrito de compra
├── factura.html      # Factura y datos de envío
├── css/
│   └── estilos.css   # Estilos propios
└── RESUMEN.md
```

## Páginas y componentes Bootstrap

### `index.html` - Inicio / Catálogo
- **Navbar**: menú de navegación responsive.
- **Jumbotron**: bloque principal de bienvenida.
- **Carousel**: carrusel de imágenes.
- **Cards**: tarjetas para mostrar libros.
- **Alert**: aviso de oferta.
- **Grid/Container/Buttons**: maquetación y acciones.

### `carrito.html` - Carrito
- **Navbar**: navegación común.
- **Breadcrumb**: ruta de navegación.
- **Table**: tabla de productos del carrito.
- **Buttons/Utilidades**: resumen y acciones.

### `factura.html` - Factura y envío
- **Navbar**: navegación común.
- **Breadcrumb**: ruta de navegación.
- **Form**: formulario de datos de envío y pago.
- **Table**: resumen de factura.
- **Alert**: información de envío estimado.

## CSS propio aplicado (`css/estilos.css`)
- **Selectores:** por etiqueta (`body`, `footer`), por clase (`.hero-personalizado`, `.precio`, etc.).
- **Texto:** `font-family`, `font-size`, `font-weight`, `text-align`, `text-transform`, `letter-spacing`.
- **Colores/fondo:** `color`, `background-color`.
- **Contenedores/cajas:** `padding`, `margin`, `border`, `border-radius`, `box-shadow`.
- **Tablas:** estilos en `thead`, `td/th`, `hover`.
- **Imágenes:** `height`, `object-fit` en imágenes de cards.

## Cómo probar
1. Abrir `index.html` en el navegador.
2. Navegar con el menú a **Carrito** y **Factura y envío**.
3. Comprobar que se cargan Bootstrap (CDN) y los estilos de `css/estilos.css`.
