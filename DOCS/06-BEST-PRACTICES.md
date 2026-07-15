# ✅ Best Practices & Conventions

## Código

### TypeScript

✅ **Always use strict mode**
```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true
  }
}
```

✅ **Type exports and props**
```typescript
export interface ComponentProps {
  title: string;
  onClick: (value: string) => void;
  isActive?: boolean;
}

export const MyComponent: FC<ComponentProps> = ({
  title,
  onClick,
  isActive = false,
}) => { /* ... */ };
```

✅ **Use generics when appropriate**
```typescript
interface ApiResponse<T> {
  data: T;
  status: 'success' | 'error';
}

const fetchData = async <T>(
  endpoint: string
): Promise<ApiResponse<T>> => { /* ... */ };
```

### Naming Conventions

```typescript
// Components - PascalCase
function HeroSection() { }
const Button = () => { }

// Functions - camelCase
const handleClick = () => { }
const fetchUserData = async () => { }

// Constants - UPPER_SNAKE_CASE
const MAX_RETRIES = 3;
const API_ENDPOINT = 'https://api.example.com';

// Private functions - _camelCase prefix
const _formatDate = (date: Date) => { }

// Boolean props - is/has prefix
interface Props {
  isActive: boolean;
  hasError: boolean;
  isLoading: boolean;
}
```

## Components

### File Organization

```typescript
// 1. Imports
import { FC, useState, useEffect } from 'react';
import { motion } from 'framer-motion';
import { Button } from '@/components/ui/button';

// 2. Types
interface Props {
  title: string;
  onClose: () => void;
}

// 3. Component
const Modal: FC<Props> = ({ title, onClose }) => {
  // State
  const [isOpen, setIsOpen] = useState(false);

  // Effects
  useEffect(() => {
    // Side effects
  }, []);

  // Handlers
  const handleSubmit = () => { };

  // Render
  return <div>{/* JSX */}</div>;
};

// 4. Export with memo for performance
export default memo(Modal);
```

### Props Destructuring

✅ **Destructure in function signature**
```typescript
const Card: FC<{ title: string; description: string }> = ({
  title,
  description,
}) => { /* ... */ };
```

✅ **Or use interface for complex props**
```typescript
interface CardProps {
  title: string;
  description: string;
  onClick?: () => void;
  className?: string;
}

const Card: FC<CardProps> = ({ /* ... */ }) => { /* ... */ };
```

### Memoization

✅ **Memoize expensive components**
```typescript
const HeavyList: FC<{ items: Item[] }> = memo(({
  items,
}) => {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
});
```

✅ **Use useMemo for expensive calculations**
```typescript
const Component = ({ data }: Props) => {
  const processedData = useMemo(
    () => expensiveCalculation(data),
    [data]
  );

  return <div>{processedData}</div>;
};
```

## Performance

### Image Optimization

✅ **Always use Next.js Image**
```typescript
import Image from 'next/image';

<Image
  src="/image.jpg"
  alt="Description"
  width={400}
  height={300}
  priority // Para above-the-fold
  quality={75}
  placeholder="blur"
  blurDataURL="..."
/>
```

❌ **Avoid native img tag**
```typescript
// ❌ NO - Sin optimización
<img src="/image.jpg" alt="..." />
```

### Bundle Size

✅ **Code splitting with dynamic imports**
```typescript
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(
  () => import('@/components/HeavyComponent'),
  { loading: () => <Skeleton /> }
);
```

✅ **Check bundle size**
```bash
npm install -D @next/bundle-analyzer
```

### Lighthouse Scores

**Target:**
- Performance: 90+
- Accessibility: 95+
- Best Practices: 90+
- SEO: 100

## Accessibility (A11y)

### Semantic HTML

✅ **Use semantic tags**
```html
<header><nav>...</nav></header>
<main>
  <article>
    <h1>Title</h1>
    <p>Content</p>
  </article>
</main>
<footer>...</footer>
```

❌ **Avoid div-itis**
```html
<!-- ❌ NO -->
<div class="header">
  <div class="nav">...</div>
</div>
```

### ARIA Labels

✅ **Provide meaningful labels**
```html
<button aria-label="Close menu">×</button>
<nav aria-label="Main navigation">...</nav>
<div role="status" aria-live="polite">{message}</div>
```

### Keyboard Navigation

✅ **Support keyboard navigation**
```typescript
const handleKeyDown = (e: React.KeyboardEvent) => {
  if (e.key === 'Escape') {
    onClose();
  }
  if (e.key === 'Enter') {
    onSubmit();
  }
};
```

### Color Contrast

✅ **Maintain 4.5:1 minimum contrast**
```css
/* ✅ Good */
color: #333; /* On white background */

/* ❌ Poor */
color: #ccc; /* On white background */
```

## SEO

### Metadata

✅ **Add metadata to pages**
```typescript
export const metadata: Metadata = {
  title: 'Page Title | Site Name',
  description: 'Page description (150-160 chars)',
  keywords: 'keyword1, keyword2',
  robots: 'index, follow',
  openGraph: {
    title: 'Page Title',
    description: 'Description',
    url: 'https://example.com',
    image: 'https://example.com/og-image.jpg',
  },
};
```

### Structured Data

✅ **Add JSON-LD schema**
```typescript
const schemaData = {
  '@context': 'https://schema.org',
  '@type': 'Organization',
  'name': 'Company Name',
  'url': 'https://example.com',
  'logo': 'https://example.com/logo.png',
};

<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify(schemaData) }}
/>
```

### Sitemap

✅ **Generate sitemap.xml**
```typescript
// next-sitemap config
export default {
  siteUrl: 'https://example.com',
  generateRobotsTxt: true,
  sitemapSize: 5000,
};
```

## Testing

### Unit Tests

✅ **Test component behavior**
```typescript
import { render, screen } from '@testing-library/react';
import Button from '@/components/Button';

test('renders button with text', () => {
  render(<Button>Click me</Button>);
  expect(screen.getByRole('button')).toHaveTextContent('Click me');
});
```

### E2E Tests

✅ **Test user flows**
```typescript
// playwright.config.ts
test('user can fill and submit form', async ({ page }) => {
  await page.goto('/contact');
  await page.fill('input[name="email"]', 'test@example.com');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/success');
});
```

## Security

### Environment Variables

✅ **Keep secrets secure**
```bash
# .env.local (never commit)
DATABASE_URL=postgres://...
API_SECRET_KEY=...

# .env.example (for documentation)
DATABASE_URL=
API_SECRET_KEY=
```

✅ **Use NEXT_PUBLIC_ prefix for client-side only**
```bash
NEXT_PUBLIC_API_URL=https://api.example.com
```

### Input Validation

✅ **Always validate server-side**
```typescript
import { z } from 'zod';

const contactSchema = z.object({
  email: z.string().email(),
  message: z.string().min(10),
});

export async function POST(request: NextRequest) {
  const data = contactSchema.parse(await request.json());
  // Process validated data
}
```

### XSS Prevention

✅ **Use React's built-in escaping**
```typescript
// React escapes by default
<div>{userInput}</div> // Safe
```

❌ **Avoid dangerouslySetInnerHTML**
```typescript
// ❌ Only use for trusted content
<div dangerouslySetInnerHTML={{ __html: userContent }} />
```

## Git Workflow

### Commit Messages

✅ **Use conventional commits**
```bash
feat: add contact form validation
fix: correct navigation button alignment
docs: update README with setup instructions
style: format code with prettier
refactor: simplify animation logic
test: add unit tests for Button component
chore: update dependencies
```

### Branch Naming

✅ **Clear branch names**
```bash
git checkout -b feature/contact-form
git checkout -b fix/navigation-bug
git checkout -b docs/update-readme
```

## Documentation

### JSDoc Comments

✅ **Document complex functions**
```typescript
/**
 * Fetches user data from the API
 * @param userId - The user ID to fetch
 * @returns Promise resolving to User object
 * @throws Error if user not found
 */
const fetchUser = async (userId: string): Promise<User> => {
  // Implementation
};
```

### README

✅ **Include essential information**
- Project description
- Tech stack
- Setup instructions
- Environment variables
- Deployment guide
- Contributing guidelines

---

**Actualizado**: 2026-07-15
