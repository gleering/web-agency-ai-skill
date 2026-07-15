# 💻 Prompts para Crear Componentes

## Prompt: Componente Hero Section

```markdown
Crea un componente Hero Section profesional para una landing page.

**ESPECIFICACIONES:**
- Nombre: HeroSection
- Props:
  * title: string (máximo 12 palabras)
  * subtitle: string
  * primaryCTA: { text: string; onClick: () => void }
  * secondaryCTA?: { text: string; onClick: () => void }
  * backgroundImage?: string
  * badgeText?: string (optional)

**REQUISITOS:**
- Responsive (mobile, tablet, desktop)
- Altura mínima: 100vh
- Animaciones: Fade in + stagger effect
- Layout: Flexbox centered
- Dark mode compatible
- Accesible (aria labels, semantic HTML)

**ESTILOS:**
- Headline: text-6xl md:text-7xl font-bold
- Subheadline: text-xl md:text-2xl text-gray-600
- CTAs: Primary y secondary buttons
- Badge: Subtle, small, rounded

**ANIMACIONES:**
- Container: Fade in duration 0.6s
- Children: Stagger 0.1s delay
- On hover buttons: Scale 105%

**EXPORT:**
default export con memo()

**EJEMPLO DE USO:**
```jsx
<HeroSection
  title="Build faster, ship smarter"
  subtitle="The only platform you need to launch products"
  primaryCTA={{ text: 'Get Started', onClick: () => {} }}
  badgeText="Used by 1000+ companies"
/>
```
```

## Prompt: Componente Portfolio Grid

```markdown
Crea un componente Portfolio Grid con filtrado dinámico.

**ESPECIFICACIONES:**
- Nombre: PortfolioGrid
- Props:
  * projects: Project[] (con id, title, description, image, category, link, tech)
  * columns?: number (default: 3)
  * showFilter?: boolean (default: true)

**TYPE: Project**
```typescript
type Project = {
  id: string;
  title: string;
  description: string;
  image: string;
  category: string;
  technologies: string[];
  link: string;
};
```

**REQUISITOS:**
- Grid responsive: 1 col mobile, 2 tablet, 3 desktop
- Filtros por categoría (con botones)
- Smooth animations al filtrar
- Image hover: Scale 110% + overlay
- Link abre en nueva pestaña
- Lazy loading de imágenes

**ESTILOS:**
- Cards: Rounded-xl, shadow-md hover:shadow-lg
- Images: Aspect ratio 16:9
- Tech badges: Pequeños, gris claro

**ANIMACIONES:**
- Al entrar: Stagger fade in
- Al cambiar filtro: Cross-fade
- Hover imagen: Zoom smooth
- Hover card: Lift up 10px

**ESTRUCTURA:**
1. Botones de filtro (si showFilter)
2. Grid de proyectos
3. Cada proyecto: imagen, título, desc, tecnologías, link
```

## Prompt: Componente Testimonial Card

```markdown
Crea un componente de Testimonial Card que sea reutilizable.

**ESPECIFICACIONES:**
- Nombre: TestimonialCard
- Props:
  * quote: string
  * author: string
  * role: string
  * company: string
  * image: string (URL)
  * rating: number (1-5)
  * variant?: 'light' | 'dark' (default: 'light')

**REQUISITOS:**
- Card con fondo blanco/gris
- Contenedor de quote con comillas
- Rating con estrellas (use Lucide icons)
- Foto del autor (48px avatar)
- Info del autor: nombre + rol + empresa
- Responsive
- Hover effect subtle

**LAYOUT:**
```
⭐⭐⭐⭐⭐ (rating)
"Quote aquí..."

[Avatar] Nombre
         Rol @ Company
```

**ESTILOS:**
- Card: p-6 rounded-lg shadow-md
- Quote: text-lg italic gray-700
- Stars: text-yellow-400
- Author section: flex items-center gap-3

**ANIMACIONES:**
- On mount: Fade in + slide up
- On hover: Subtle lift

**EXPORT:**
default export con memo()
```

## Prompt: Componente Contact Form

```markdown
Crea un componente Contact Form profesional con validación.

**ESPECIFICACIONES:**
- Nombre: ContactForm
- Props:
  * onSubmitSuccess?: (data: ContactFormData) => void
  * redirectTo?: string (URL after success)

**FIELDS:**
- name (required, min 2 chars)
- email (required, valid email)
- phone (optional, valid format)
- subject (optional, max 100 chars)
- message (required, min 10 chars, max 1000 chars)
- consent checkbox (required) - "I agree to be contacted"
- Honeypot field (hidden) para anti-spam

**REQUISITOS:**
- React Hook Form + Zod validation
- Show field-level errors
- Disabled submit button while loading
- Loading state con spinner
- Success message después de envío
- Envía a /api/contact
- Maneja errores con mensajes claros

**VALIDACIONES:**
```typescript
const schema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  phone: z.string().optional(),
  subject: z.string().max(100),
  message: z.string().min(10).max(1000),
  consent: z.boolean().refine(val => val === true),
});
```

**LAYOUT:**
- Label encima de input
- Errores en rojo debajo
- Submit button full-width mobile, auto desktop
- Success message con check icon

**ANIMACIONES:**
- Form entry: Fade in + stagger
- Error appearance: Shake animation
- Success: Confetti o celebration animation

**EXPORT:**
default export
```

## Prompt: Componente Pricing Cards

```markdown
Crea componente de Pricing con 3 tiers.

**ESPECIFICACIONES:**
- Nombre: PricingCards
- Props:
  * plans: Plan[] (con id, name, price, description, features, popular, cta)
  * currency?: string (default: '$')

**TYPE: Plan**
```typescript
type Plan = {
  id: string;
  name: string;
  price: number;
  period: string; // '/mo' o '/year'
  description: string;
  features: string[]; // Features que incluye
  popular?: boolean; // Destaca este plan
  cta: {
    text: string;
    onClick: () => void;
  };
};
```

**REQUISITOS:**
- Grid 3 columnas (1 mobile, 2 tablet, 3 desktop)
- Card popular: Más grande, diferente color
- Checkmarks para features incluidas
- X para features NO incluidas
- CTA buttons con acciones claras
- Responsive y accesible

**ESTILOS:**
- Normal cards: bg-white
- Popular card: bg-gradient, más sombra
- Features: Pequeño checkmark verde
- Price: text-4xl font-bold

**LAYOUT:**
```
[Plan Name]
$99/mo

Feature 1 ✓
Feature 2 ✓
Feature 3 ✗

[Button]
```

**ANIMACIONES:**
- Entry: Stagger fade in
- Popular card: Subtle pulse animation
- Hover: Lift 10px
```

---

**Actualizado**: 2026-07-15
