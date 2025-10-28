# Botón Animado con Transiciones Suaves

Este proyecto contiene un botón con animaciones CSS avanzadas que incluye efectos de hover suaves, expansión de fondo y transiciones de elementos.

## 📁 Estructura del Proyecto

```text
botones/
├── index.html          # Estructura HTML del botón
├── style.css           # Estilos y animaciones CSS
└── README.md          # Documentación (este archivo)
```

## 🎨 Características del Botón

### Estado Normal (Reposo)

- Texto "Saber más" con flecha circular (🡢) a la izquierda
- Fondo transparente
- Borde transparente
- Color de texto: `#2B2B2B` (gris oscuro)

### Estado Hover

- Texto "SABER MÁS" (mayúsculas) alineado a la izquierda
- Fondo rojo (`#C30001`) que se expande de izquierda a derecha
- Color de texto: `#FFF` (blanco)
- Nueva flecha (🡥) que aparece desde la izquierda
- Efecto de elevación con sombra

## 🔧 Componentes CSS Explicados

### 1. Botón Base (`.more-btn`)

```css
.more-btn {
    position: relative;          /* Necesario para posicionar pseudo-elementos */
    overflow: hidden;            /* Oculta elementos que se salen del contenedor */
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);  /* Transición suave */
}
```

**Propiedades clave:**

- `position: relative` - Permite posicionar los pseudo-elementos `::before` y `::after`
- `overflow: hidden` - Asegura que las animaciones no se salgan del botón
- `transition` - Curva de animación profesional para cambios suaves

### 2. Flecha Original (`.more-btn::before`)

```css
.more-btn::before {
    content: "🡢";               /* Flecha que apunta a la derecha */
    display: inline-flex;        /* Permite centrar el contenido */
    border: #2B2B2B solid 1px;   /* Borde circular */
    border-radius: 600px;        /* Hace el elemento completamente circular */
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);  /* Animación suave */
}
```

**Comportamiento en hover:**

```css
.more-btn:hover::before:first-child {
    opacity: 0;                           /* Se vuelve invisible */
    transform: scale(0.3) translateX(-20px);  /* Se encoge y mueve a la izquierda */
}
```

### 3. Fondo de Expansión (`.more-btn::after`)

```css
.more-btn::after {
    content: '';                 /* Elemento vacío usado como fondo */
    position: absolute;          /* Posicionamiento absoluto dentro del botón */
    top: 0; left: 0;            /* Alineado al borde superior izquierdo */
    width: 0;                   /* Inicialmente invisible (sin ancho) */
    height: 100%;               /* Altura completa del botón */
    background-color: #C30001;   /* Color rojo del fondo */
    z-index: -1;                /* Detrás del texto */
    transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1);  /* Animación del ancho */
}
```

**Expansión en hover:**

```css
.more-btn:hover::after {
    width: 100%;  /* Se expande al 100% del ancho del botón */
}
```

### 4. Nueva Flecha en Hover

```css
.more-btn:hover::before {
    content: '🡥';              /* Nueva flecha diagonal */
    position: absolute;         /* Posicionamiento exacto */
    top: 30%; left: 115px;     /* Posición después del texto */
    animation: slideInFromLeft 0.3s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}
```

### 5. Animación de Entrada de la Flecha

```css
@keyframes slideInFromLeft {
    0% {
        opacity: 0;                              /* Invisible al inicio */
        transform: translateX(-30px) scale(0.8); /* 30px a la izquierda, más pequeña */
    }
    100% {
        opacity: 1;                              /* Completamente visible */
        transform: translateX(0) scale(1);       /* Posición y tamaño final */
    }
}
```

## ⚡ Secuencia de Animación

### Al hacer Hover

1. **Flecha original (🡢)**: Se desvanece y mueve hacia la izquierda
2. **Fondo rojo**: Se expande de izquierda a derecha (0.4s)
3. **Texto**: Cambia a blanco y se posiciona a la izquierda
4. **Nueva flecha (🡥)**: Aparece desde la izquierda siguiendo la expansión

### Al quitar el Hover

1. **Nueva flecha**: Desaparece suavemente
2. **Fondo rojo**: Se contrae de derecha a izquierda
3. **Texto**: Vuelve al color original
4. **Flecha original**: Reaparece desde la izquierda

## 🎯 Curvas de Animación

Todas las animaciones usan `cubic-bezier(0.4, 0, 0.2, 1)`:

- **Inicio lento**: `0.4, 0` - La animación comienza gradualmente
- **Final rápido**: `0.2, 1` - Acelera hacia el final
- **Resultado**: Movimiento natural y profesional

## 🔄 Tiempos de Transición

- **Elementos generales**: `0.3s` (flecha original, nueva flecha, texto)
- **Fondo de expansión**: `0.4s` (ligeramente más lento para efecto visual)

## 📝 Estructura HTML

```html
<div class="more-btn-container">
    <a class="more-btn" href="portfolio/americanExpress/index.html">
        Saber más
    </a>
</div>
```

## 🎨 Variables de Color

```css
/* Colores principales */
#2B2B2B  /* Gris oscuro - texto y bordes normales */
#C30001  /* Rojo - fondo en hover */
#FFF     /* Blanco - texto en hover */
```

## 🔧 Modificaciones Comunes

### Cambiar velocidad de animación

```css
transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);  /* Más lento */
transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);  /* Más rápido */
```

### Cambiar color del fondo

```css
.more-btn::after {
    background-color: #your-color;  /* Cambia #C30001 por tu color */
}
```

### Cambiar dirección de expansión

```css
.more-btn::after {
    right: 0;  /* Cambiar left: 0 por right: 0 */
}
```

### Cambiar las flechas

```css
.more-btn::before { content: "→"; }      /* Flecha simple */
.more-btn:hover::before { content: "↗"; } /* Flecha diagonal simple */
```

## 🐛 Solución de Problemas

### El texto no se ve completo

- Verifica el `padding` en `.more-btn:hover`
- Ajusta el `width` del botón si es necesario

### Las animaciones no son suaves

- Asegúrate de que todos los elementos tengan `transition`
- Usa `opacity` en lugar de `display: none` para animaciones

### La flecha no aparece en la posición correcta

- Ajusta `left` y `top` en `.more-btn:hover::before`
- Verifica que el texto tenga el espaciado correcto

## 📚 Recursos Adicionales

- [CSS Transitions](https://developer.mozilla.org/es/docs/Web/CSS/CSS_Transitions)
- [CSS Animations](https://developer.mozilla.org/es/docs/Web/CSS/CSS_Animations)
- [Cubic Bezier Generator](https://cubic-bezier.com/)

---

## 🖼️ Efectos de Hover para Imágenes

Este proyecto también incluye dos tipos de efectos de hover para galerías de imágenes que crean experiencias visuales atractivas e interactivas.

## 📁 Estructura de Imágenes

```text
assets/
├── img/
│   ├── autoworker.png
│   ├── madrid.jpg
│   └── microbridge.png
└── styles/
    └── img/
        └── style.css
```

## 🎨 Efecto 1: Transición Individual a Blanco y Negro

### Implementación CSS

```css
.img-item {
    width: 300px;
    height: 300px;
    transition: filter 0.4s ease-in-out;
    cursor: pointer;
}

.img-item:hover {
    filter: grayscale(100%);
}
```

### Estructura HTML

```html
<div class="row img-galery">
    <div class="col-4">
        <img src="assets/img/autoworker.png" alt="Auto Worker" class="img-item"/>
    </div>
    <div class="col-4">
        <img src="assets/img/madrid.jpg" alt="Madrid" class="img-item"/>
    </div>
    <div class="col-4">
        <img src="assets/img/autoworker.png" alt="autoworker" class="img-item"/>
    </div>
</div>
```

### 🔧 Características del Efecto Individual

- **Estado normal**: Imagen a todo color
- **Al hacer hover**: La imagen se desatura gradualmente a blanco y negro
- **Transición**: 0.4 segundos con curva `ease-in-out`
- **Cursor**: Cambia a pointer para indicar interactividad

## 🎨 Efecto 2: Galería con Enfoque Selectivo

### Código CSS del Efecto Selectivo

```css
.custom-img-item {
    width: 300px;
    height: 300px;
    transition: filter 0.4s ease-in-out;
    cursor: pointer;
}

/* Cuando el contenedor tiene hover, todas las imágenes se ponen en escala de grises */
.custom-img-galery:hover .custom-img-item {
    filter: grayscale(100%);
}

/* Excepto la imagen sobre la que específicamente se hace hover, que mantiene el color */
.custom-img-galery:hover .custom-img-item:hover {
    filter: grayscale(0%);
}
```

### Estructura HTML del Efoque Selectivo

```html
<div class="custom-img-galery">
    <div class="col-4">
        <img src="assets/img/imagen1.png" alt="Imagen 1" class="custom-img-item"/>
    </div>
    <div class="col-4">
        <img src="assets/img/imagen2.jpg" alt="Imagen 2" class="custom-img-item"/>
    </div>
    <div class="col-4">
        <img src="assets/img/imagen3.png" alt="Imagen 3" class="custom-img-item"/>
    </div>
</div>
```

### 🔧 Características del Efecto de Enfoque

- **Estado normal**: Todas las imágenes a todo color
- **Al hacer hover sobre cualquier imagen**:
  - Todas las imágenes de la galería se desaturan (blanco y negro)
  - La imagen con hover permanece a color, creando un efecto de enfoque
- **Transición**: 0.4 segundos suave para todos los cambios
- **Efecto visual**: Crea contraste dramático que destaca la imagen seleccionada

## ⚡ Funcionamiento Técnico

### Efecto Individual (`.img-item`)

```css
/* Transición base para suavidad */
transition: filter 0.4s ease-in-out;

/* Aplicación del filtro en hover */
filter: grayscale(100%);  /* 100% = blanco y negro completo */
```

### Efecto de Enfoque (`.custom-img-item`)

```css
/* Selector descendiente: afecta todas las imágenes cuando hay hover en el contenedor */
.custom-img-galery:hover .custom-img-item {
    filter: grayscale(100%);
}

/* Selector específico: la imagen con hover mantiene el color */
.custom-img-galery:hover .custom-img-item:hover {
    filter: grayscale(0%);  /* 0% = color completo */
}
```

## 🎯 Propiedades CSS Utilizadas

### `filter: grayscale()`

- **`grayscale(0%)`**: Imagen a todo color (estado normal)
- **`grayscale(100%)`**: Imagen completamente en blanco y negro
- **Valores intermedios**: `grayscale(50%)` para efectos parciales

### `transition: filter`

- **Duración**: `0.4s` (tiempo de transición)
- **Curva**: `ease-in-out` (inicio lento, aceleración en el medio, final lento)
- **Propiedad**: `filter` (solo anima cambios en filtros)

### `cursor: pointer`

- Indica al usuario que el elemento es interactivo
- Mejora la experiencia de usuario (UX)

## 🔄 Flujo de Animación

### Efecto Individual

1. **Mouse entra**: `grayscale(0%)` → `grayscale(100%)` en 0.4s
2. **Mouse sale**: `grayscale(100%)` → `grayscale(0%)` en 0.4s

### Efecto de Enfoque

1. **Mouse entra en galería**: Todas las imágenes → `grayscale(100%)`
2. **Mouse sobre imagen específica**: Esa imagen → `grayscale(0%)`
3. **Mouse cambia de imagen**: Nueva imagen → `grayscale(0%)`, anterior → `grayscale(100%)`
4. **Mouse sale de galería**: Todas las imágenes → `grayscale(0%)`

## 🎨 Modificaciones Comunes

### Cambiar velocidad de transición

```css
transition: filter 0.2s ease-in-out;  /* Más rápido */
transition: filter 0.6s ease-in-out;  /* Más lento */
```

### Cambiar tipo de transición

```css
transition: filter 0.4s ease;        /* Aceleración al final */
transition: filter 0.4s linear;      /* Velocidad constante */
transition: filter 0.4s ease-out;    /* Desaceleración al final */
```

### Efecto parcial de desaturación

```css
.img-item:hover {
    filter: grayscale(50%);  /* Solo 50% de desaturación */
}
```

### Combinar múltiples filtros

```css
.img-item:hover {
    filter: grayscale(100%) brightness(0.8) contrast(1.2);
}
```

## 🔧 Compatibilidad de Navegadores

### Soporte para filtros CSS

- ✅ **Chrome**: 53+
- ✅ **Firefox**: 35+
- ✅ **Safari**: 9.1+
- ✅ **Edge**: 12+

### Fallback para navegadores antiguos

```css
.img-item:hover {
    filter: grayscale(100%);
    -webkit-filter: grayscale(100%);  /* Webkit prefix para Safari antiguo */
}
```

## � Solución de Problemas de Imágenes

### Las transiciones no son suaves

- Verifica que `transition` esté en el elemento base, no en `:hover`
- Asegúrate de que la duración sea suficiente (mínimo 0.2s)

### El efecto de enfoque no funciona

- Verifica que las imágenes estén dentro del contenedor `.custom-img-galery`
- Asegúrate de que las clases CSS coincidan exactamente

### El cursor no cambia

- Añade `cursor: pointer` al elemento base, no al estado hover
- Verifica que no haya elementos superpuestos bloqueando el hover

## 💡 Ideas de Extensión

### Efectos adicionales que se pueden combinar

```css
/* Zoom + desaturación */
.img-item:hover {
    filter: grayscale(100%);
    transform: scale(1.05);
}

/* Desenfoque de las otras imágenes */
.custom-img-galery:hover .custom-img-item {
    filter: grayscale(100%) blur(2px);
}

/* Rotación sutil */
.img-item:hover {
    filter: grayscale(100%);
    transform: rotate(2deg);
}
```

### Diferentes tipos de filtros

```css
/* Sepia (tono vintage) */
.img-item:hover { filter: sepia(100%); }

/* Inversión de colores */
.img-item:hover { filter: invert(100%); }

/* Cambio de brillo */
.img-item:hover { filter: brightness(0.5); }
```

---
