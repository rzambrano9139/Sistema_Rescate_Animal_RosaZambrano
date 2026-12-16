# Sistema_Rescate_Animal_RosaZambrano
## Actividad 5 - Biblioteca de Componentes UI

Se desarrolló una biblioteca de componentes visuales
reutilizables para el Sistema de Rescate Animal,
utilizando HTML5 y CSS3.

### 1. Design System

Se implementó una identidad visual basada en verde
petróleo y coral, utilizando variables CSS para
definir colores, tipografía, espaciados y sombras.

### 2. Componentes desarrollados

**Botones**
- Primario: `.btn .btn-primario`
- Secundario: `.btn .btn-secundario`
- Peligro: `.btn .btn-peligro`
- Estados interactivos hover y focus.

**Formularios**
- Campos de texto.
- Listas desplegables.
- Áreas de descripción.
- Efectos visuales al recibir el foco.

**Tarjetas**
- `.tarjeta`
- `.tarjeta-alta`
- `.tarjeta-media`
- `.tarjeta-baja`

**Indicadores de prioridad**
- `.prioridad-alta`
- `.prioridad-media`
- `.prioridad-baja`

### 3. Diseño responsive

Se utilizaron CSS Grid y Media Queries para adaptar
los componentes a diferentes dispositivos:

- Escritorio: tres tarjetas por fila.
- Tabletas: dos tarjetas por fila.
- Celulares: una tarjeta por fila.

### 4. Estructura del UI Kit

- `ui-kit/index.html`: Página demostrativa.
- `ui-kit/style.css`: Estilos reutilizables.

### 5. Instrucciones de uso

1. Abrir el proyecto en Visual Studio Code.
2. Ejecutar `ui-kit/index.html` mediante Live Server.
3. Comprobar los componentes y estados interactivos.

Para reutilizar los estilos en las páginas principales,
agregar dentro de la etiqueta head:

<link rel="stylesheet" href="ui-kit/style.css">

Después, aplicar las clases CSS correspondientes
a los elementos HTML.