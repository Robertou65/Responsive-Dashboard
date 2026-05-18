# PulseBoard Dashboard

Dashboard administrativo moderno y responsive diseñado con HTML5 y CSS3 para simular un producto SaaS profesional orientado a operaciones de inventario, ventas y usuarios.

## Objetivos

- Construir una interfaz administrativa limpia y profesional sin frameworks externos.
- Aplicar maquetación avanzada con CSS Grid y Flexbox.
- Entregar una experiencia responsive para desktop, tablet y mobile.
- Incorporar buenas prácticas de accesibilidad y navegación por teclado.

## Tecnologías utilizadas

- HTML5 semántico
- CSS3 moderno
- CSS Grid (`grid-template-areas`)
- Flexbox
- CSS Custom Properties (variables)
- Media Queries

## Estructura del proyecto

```text
responsive_dashboard/
├── index.html
├── styles.css
└── README.md
```

## Uso de HTML semántico

Se utilizan etiquetas estructurales para separar responsabilidades:

- `<aside>` para la barra lateral
- `<header>` para el encabezado principal
- `<main>` para el contenido central
- `<section>` para bloques funcionales
- `<nav>` para la navegación del dashboard
- `<footer>` para créditos e información final

## Layout con Grid y composición con Flexbox

### Grid principal

El contenedor principal usa `grid-template-areas` para definir:

- Sidebar
- Header
- Main
- Footer

Esto permite una distribución clara y facilita cambios por breakpoints.

### Flexbox interno

Flexbox se usa para:

- Menú lateral y estados activos
- Alineación del header superior
- Tarjetas y encabezados internos
- Actividad reciente y controles de tabla

## Estrategia responsive

- **Desktop**: sidebar fija visible y paneles en varias columnas.
- **Tablet**: reordenamiento de tarjetas y paneles en una sola columna de contenido.
- **Mobile**: layout de una columna, menú lateral desplazable con botón hamburguesa y tabla con scroll horizontal.

## Accesibilidad implementada

- Roles ARIA: `navigation`, `banner`, `main`, `contentinfo`.
- Enlace “Saltar al contenido principal”.
- Estados de `:focus-visible` en controles interactivos.
- Etiquetas accesibles (`aria-label`) en botones y acciones.
- Contraste visual adecuado entre texto, fondos y estados.

## Componentes incluidos

- Sidebar con navegación, estado activo y modo colapsable (solo CSS).
- Header con título, búsqueda, notificaciones y perfil.
- Tarjetas de métricas con tendencias y hover.
- Tabla de pedidos con estados visuales y acciones.
- Gráfico de barras simulado con CSS.
- Panel de actividad reciente.

## Decisiones de diseño

- Paleta azul/índigo para identidad corporativa y claridad visual.
- Superficies elevadas con sombras suaves para jerarquía.
- Bordes redondeados para un lenguaje visual moderno.
- Microinteracciones (`hover`, `active`, `transform`, `transition`) para sensación de UI viva.

## Capturas de pantalla (espacios reservados)

- `docs/screenshot-desktop.png`
- `docs/screenshot-tablet.png`
- `docs/screenshot-mobile.png`

## Cómo ejecutar el proyecto

1. Abrir la carpeta del proyecto.
2. Ejecutar `index.html` en cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
3. No requiere instalación de dependencias.
