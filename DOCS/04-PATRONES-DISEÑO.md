# 🎨 Patrones de Diseño UI/UX

## Paleta de Colores

### Sistema de Colores Base
```typescript
// tailwind.config.ts
const colors = {
  // Brand Colors
  primary: '#6366f1',      // Indigo - Primary actions
  secondary: '#8b5cf6',    // Purple - Secondary actions
  accent: '#06b6d4',       // Cyan - Highlights
  
  // Neutrals
  white: '#ffffff',
  black: '#000000',
  
  // Grays
  gray: {
    50: '#f9fafb',
    100: '#f3f4f6',
    200: '#e5e7eb',
    300: '#d1d5db',
    400: '#9ca3af',
    500: '#6b7280',
    600: '#4b5563',
    700: '#374151',
    800: '#1f2937',
    900: '#111827',
  },
  
  // Status Colors
  success: '#10b981',
  warning: '#f59e0b',
  error: '#ef4444',
  info: '#3b82f6',
};
```

### Combinaciones Recomendadas

| Uso | Color Primario | Color Secundario | Fondo |
|-----|----------------|------------------|-------|
| Buttons | primary | secondary | white |
| Links | primary | - | white |
| Hover | primary/80 | - | white |
| Success | success | - | success/10 |
| Error | error | - | error/10 |
| Cards | white | - | gray-50 |
| Dark Theme | gray-900 | gray-800 | gray-950 |

## Tipografía

### Familia de Fuentes
```typescript
// Recomendado para agencias
theme: {
  fontFamily: {
    sans: ['Inter', 'sans-serif'],           // Body text
    serif: ['Playfair Display', 'serif'],    // Headings premium
    mono: ['Fira Code', 'monospace'],        // Code
  }
}
```

### Escala de Tamaños
```typescript
const typography = {
  // Headings
  h1: 'text-5xl md:text-6xl font-bold leading-tight',
  h2: 'text-4xl md:text-5xl font-bold leading-tight',
  h3: 'text-3xl md:text-4xl font-bold leading-snug',
  h4: 'text-2xl md:text-3xl font-semibold leading-snug',
  h5: 'text-xl md:text-2xl font-semibold',
  h6: 'text-lg md:text-xl font-semibold',
  
  // Body
  body_lg: 'text-lg leading-relaxed',
  body_md: 'text-base leading-relaxed',
  body_sm: 'text-sm leading-relaxed',
  
  // Special
  caption: 'text-xs uppercase tracking-wide',
  label: 'text-sm font-medium',
};
```

### Line Height
```
Headings: 1.1 (tight)
Body: 1.6 (relaxed)
Labels: 1.5
```

## Espaciado

### Sistema de Escala (basado en 4px)
```typescript
const spacing = {
  xs: '0.25rem',   // 4px
  sm: '0.5rem',    // 8px
  md: '1rem',      // 16px
  lg: '1.5rem',    // 24px
  xl: '2rem',      // 32px
  2xl: '3rem',     // 48px
  3xl: '4rem',     // 64px
  4xl: '6rem',     // 96px
};
```

### Espaciado de Secciones
```css
/* Section padding */
section {
  @apply py-12 md:py-20 lg:py-32;
}

/* Container */
.container {
  @apply px-4 md:px-8 lg:px-16;
}
```

## Componentes Base

### Buttons

#### Primary Button
```css
.btn-primary {
  @apply bg-primary text-white px-6 py-3 rounded-lg font-semibold
         hover:bg-primary/90 active:bg-primary/80
         transition-all duration-200 cursor-pointer
         disabled:opacity-50 disabled:cursor-not-allowed;
}
```

#### Secondary Button
```css
.btn-secondary {
  @apply bg-gray-100 text-gray-900 px-6 py-3 rounded-lg font-semibold
         hover:bg-gray-200 active:bg-gray-300
         transition-all duration-200;
}
```

#### Outline Button
```css
.btn-outline {
  @apply border-2 border-primary text-primary px-6 py-3 rounded-lg font-semibold
         hover:bg-primary/10 transition-all duration-200;
}
```

### Cards

```css
.card {
  @apply bg-white rounded-xl shadow-sm hover:shadow-md
         transition-shadow duration-200 p-6;
}

.card-elevated {
  @apply card shadow-lg hover:shadow-xl;
}
```

### Inputs

```css
.input {
  @apply w-full px-4 py-2 border border-gray-300 rounded-lg
         focus:ring-2 focus:ring-primary focus:border-transparent
         transition-all duration-200 font-base;
}

.input:disabled {
  @apply bg-gray-100 cursor-not-allowed;
}
```

## Iconografía

### Tamaños Estándar
```typescript
const iconSizes = {
  xs: '16px',    // Inline with text
  sm: '20px',    // Small buttons
  md: '24px',    // Standard
  lg: '32px',    // Large buttons
  xl: '48px',    // Hero sections
  2xl: '64px',   // Backgrounds
};
```

### Estilos
```css
/* Filled */
.icon-filled {
  @apply text-primary;
}

/* Outline */
.icon-outline {
  @apply text-gray-600 hover:text-primary transition-colors;
}

/* Gradient */
.icon-gradient {
  @apply bg-gradient-to-r from-primary to-secondary bg-clip-text text-transparent;
}
```

## Bordes y Radios

```typescript
const borderRadius = {
  none: '0',
  sm: '0.375rem',   // 6px - Small elements
  md: '0.5rem',     // 8px - Default
  lg: '1rem',       // 16px - Cards
  xl: '1.5rem',     // 24px - Large components
  full: '9999px',   // Pills, avatars
};
```

## Sombras

```css
.shadow-soft {
  @apply shadow-sm;
}

.shadow-elevation {
  @apply shadow-md;
}

.shadow-lifted {
  @apply shadow-lg;
}

.shadow-floating {
  @apply shadow-2xl;
}
```

## Efectos de Hover

### Lift Effect
```css
.hover-lift {
  @apply transition-transform duration-200 hover:-translate-y-1 hover:shadow-lg;
}
```

### Color Shift
```css
.hover-shift {
  @apply transition-colors duration-200 hover:text-primary;
}
```

### Scale Effect
```css
.hover-scale {
  @apply transition-transform duration-200 hover:scale-105;
}
```

### Underline Effect
```css
.hover-underline {
  position: relative;
  transition: color 0.2s;
}

.hover-underline::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: currentColor;
  transition: width 0.3s;
}

.hover-underline:hover::after {
  width: 100%;
}
```

## Accesibilidad

### Focus States
```css
.focus-ring {
  @apply focus:outline-none focus:ring-2 focus:ring-primary focus:ring-offset-2;
}
```

### Skip Links
```html
<a href="#main-content" class="skip-link">
  Skip to main content
</a>
```

### Color Contrast
- Normal text: 4.5:1 minimum
- Large text (18px+): 3:1 minimum
- UI components: 3:1 minimum

## Responsive Design

### Breakpoints
```typescript
const breakpoints = {
  sm: '640px',   // Mobile
  md: '768px',   // Tablet
  lg: '1024px',  // Desktop
  xl: '1280px',  // Wide desktop
  '2xl': '1536px', // Ultra wide
};
```

### Mobile First Pattern
```css
/* Mobile first */
.grid {
  @apply grid-cols-1;
}

/* Tablet and up */
@media (min-width: 768px) {
  .grid {
    @apply md:grid-cols-2;
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .grid {
    @apply lg:grid-cols-3;
  }
}
```

## Componentes Complejos

### Navigation Bar
- Height: 64px (desktop), sticky
- Logo: 32px height
- Links: Regular weight, 16px
- CTA Button: Primary style
- Mobile: Hamburger menu at 768px

### Hero Section
- Min height: 100vh
- Padding: 80px vertical
- Content area: max-width 1200px
- Headline: h1 (responsive)
- Subheadline: body_lg
- CTA: Primary button

### Card Grid
- Gap: 24px
- Columns: 3 (desktop), 2 (tablet), 1 (mobile)
- Card padding: 24px
- Image aspect ratio: 16:9

### Form
- Label: 14px, gray-700
- Input: 16px, 44px height (touch-friendly)
- Error: 12px, error color
- Helper: 12px, gray-500

---

**Actualizado**: 2026-07-15
