# ✨ Animaciones con Framer Motion

## Configuración Base

### Variantes Comunes

```typescript
// lib/animations.ts

export const fadeIn = {
  hidden: { opacity: 0 },
  show: { opacity: 1 },
};

export const slideUp = {
  hidden: { opacity: 0, y: 40 },
  show: { opacity: 1, y: 0 },
};

export const slideInLeft = {
  hidden: { opacity: 0, x: -40 },
  show: { opacity: 1, x: 0 },
};

export const slideInRight = {
  hidden: { opacity: 0, x: 40 },
  show: { opacity: 1, x: 0 },
};

export const scaleIn = {
  hidden: { opacity: 0, scale: 0.9 },
  show: { opacity: 1, scale: 1 },
};

export const rotateIn = {
  hidden: { opacity: 0, rotate: -10 },
  show: { opacity: 1, rotate: 0 },
};
```

## Transiciones

### Timing por Tipo

```typescript
export const transitions = {
  // Entrada rápida
  fast: {
    type: 'spring',
    stiffness: 300,
    damping: 30,
    duration: 0.3,
  },
  
  // Entrada estándar
  normal: {
    type: 'spring',
    stiffness: 100,
    damping: 15,
    duration: 0.5,
  },
  
  // Entrada lenta (dramática)
  slow: {
    type: 'spring',
    stiffness: 50,
    damping: 20,
    duration: 0.8,
  },
  
  // Easing personalizado
  easeInOut: {
    ease: 'easeInOut',
    duration: 0.4,
  },
};
```

## Componentes Animados

### 1. Fade In on Mount

```typescript
import { motion } from 'framer-motion';

const FadeInComponent = () => (
  <motion.div
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    transition={{ duration: 0.6 }}
  >
    Content here
  </motion.div>
);
```

### 2. Slide Up on Scroll

```typescript
import { motion } from 'framer-motion';
import { useInView } from 'react-intersection-observer';

const SlideUpOnScroll = () => {
  const { ref, inView } = useInView({
    triggerOnce: true,
    threshold: 0.1,
  });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, y: 40 }}
      animate={inView ? { opacity: 1, y: 0 } : { opacity: 0, y: 40 }}
      transition={{ duration: 0.6 }}
    >
      Content
    </motion.div>
  );
};
```

### 3. Stagger Children

```typescript
const container = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1,
      delayChildren: 0.2,
    },
  },
};

const item = {
  hidden: { opacity: 0, y: 20 },
  show: {
    opacity: 1,
    y: 0,
    transition: { type: 'spring', stiffness: 100 },
  },
};

const StaggerList = () => (
  <motion.ul
    variants={container}
    initial="hidden"
    animate="show"
  >
    {items.map((item) => (
      <motion.li key={item.id} variants={item}>
        {item.name}
      </motion.li>
    ))}
  </motion.ul>
);
```

### 4. Hover Effects

#### Button Hover
```typescript
const HoverButton = () => (
  <motion.button
    whileHover={{ scale: 1.05 }}
    whileTap={{ scale: 0.95 }}
    className="btn btn-primary"
  >
    Click Me
  </motion.button>
);
```

#### Card Hover Lift
```typescript
const HoverCard = () => (
  <motion.div
    whileHover={{ y: -10, boxShadow: '0 20px 40px rgba(0,0,0,0.1)' }}
    transition={{ type: 'spring', stiffness: 200 }}
    className="card"
  >
    Card content
  </motion.div>
);
```

### 5. Parallax Effect

```typescript
import { useScroll, useTransform, motion } from 'framer-motion';

const ParallaxSection = () => {
  const { scrollY } = useScroll();
  const y = useTransform(scrollY, [0, 300], [0, -100]);

  return (
    <motion.div
      style={{ y }}
      className="relative"
    >
      Parallax content
    </motion.div>
  );
};
```

### 6. SVG Animation

```typescript
const strokeDraw = {
  hidden: {
    pathLength: 0,
    opacity: 0,
  },
  show: {
    pathLength: 1,
    opacity: 1,
    transition: {
      pathLength: { type: 'spring', duration: 2 },
      opacity: { duration: 0.01 },
    },
  },
};

const SVGAnimation = () => (
  <motion.svg
    initial="hidden"
    animate="show"
    viewBox="0 0 100 100"
  >
    <motion.path
      d="M 20,50 Q 50,20 80,50"
      variants={strokeDraw}
      stroke="currentColor"
      strokeWidth="2"
      fill="none"
    />
  </motion.svg>
);
```

## Patrones Avanzados

### 1. Scroll Progress Bar

```typescript
import { useScroll } from 'framer-motion';

const ScrollProgress = () => {
  const { scrollYProgress } = useScroll();

  return (
    <motion.div
      style={{ scaleX: scrollYProgress }}
      className="h-1 bg-primary origin-left"
    />
  );
};
```

### 2. Rotating Icon

```typescript
const RotatingIcon = ({ children }) => (
  <motion.div
    animate={{ rotate: 360 }}
    transition={{
      repeat: Infinity,
      duration: 2,
      ease: 'linear',
    }}
  >
    {children}
  </motion.div>
);
```

### 3. Pulsing Animation

```typescript
const PulsingDot = () => (
  <motion.div
    animate={{ scale: [1, 1.2, 1] }}
    transition={{
      repeat: Infinity,
      duration: 2,
    }}
    className="w-4 h-4 bg-primary rounded-full"
  />
);
```

### 4. Counter Animation

```typescript
import { useMotionValue, useTransform, motion } from 'framer-motion';

const Counter = ({ value }: { value: number }) => {
  const count = useMotionValue(0);
  const rounded = useTransform(count, Math.round);

  useEffect(() => {
    const animation = animate(count, value, {
      duration: 2,
      ease: 'easeOut',
    });
    return animation.stop;
  }, [value]);

  return <motion.span>{rounded}</motion.span>;
};
```

## Best Practices

### ✅ Recomendado

1. **Use `triggerOnce` en scroll animations**
   ```typescript
   useInView({ triggerOnce: true }) // Anima una sola vez
   ```

2. **Respeta `prefers-reduced-motion`**
   ```typescript
   const prefersReducedMotion = useMediaQuery('(prefers-reduced-motion: reduce)');
   
   animate={prefersReducedMotion ? false : true}
   ```

3. **Keep animations under 500ms for UI interactions**
   ```typescript
   transition={{ duration: 0.3 }} // Rápido para interacciones
   ```

4. **Use spring for natural feel**
   ```typescript
   transition={{ type: 'spring', stiffness: 100 }}
   ```

5. **Optimize re-renders**
   ```typescript
   export default memo(MyComponent); // Previene re-renders
   ```

### ❌ Evitar

1. ❌ Demasiadas animaciones simultáneas
2. ❌ Animaciones en componentes heavy (listas largas)
3. ❌ Durations > 1s para interacciones
4. ❌ Animaciones que bloqueen interacción
5. ❌ Sin considerar accesibilidad

## Performance Tips

### Layout Animations
```typescript
// ❌ Malo - anima propiedades que causan reflow
<motion.div animate={{ width: 100 }} />

// ✅ Bueno - anima propiedades baratas
<motion.div animate={{ x: 100 }} />
```

### GPU Acceleration
```typescript
// ✅ Usa transform para GPU acceleration
animate={{
  x: 100,           // transform: translateX()
  rotate: 45,       // transform: rotate()
  scale: 1.1,       // transform: scale()
}}
```

### Debouncing Scroll Events
```typescript
const { scrollY } = useScroll();
const transform = useTransform(
  scrollY,
  [0, 300],
  [0, -100],
  { clamp: true } // Evita cálculos fuera de rango
);
```

## Testing Animations

```typescript
// Disable animations in tests
const skipAnimation = process.env.NODE_ENV === 'test';

<motion.div
  initial={skipAnimation ? false : { opacity: 0 }}
  animate={skipAnimation ? false : { opacity: 1 }}
>
  Content
</motion.div>
```

---

**Actualizado**: 2026-07-15
