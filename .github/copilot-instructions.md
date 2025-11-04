# Copilot Instructions for tien-thanh-hua.github.io

## Project Overview
Personal portfolio website built with **Astro 5**, **React 18**, **TypeScript**, and **Tailwind CSS**. The site showcases UX/UI and frontend development work through a blog-style content collection system with Material Design 3-inspired theming.

## Tech Stack
- **Framework**: Astro 5.15+ (Static Site Generation)
- **UI Library**: React 18.3+ (for interactive components only)
- **Styling**: Tailwind CSS 3.4+ with custom Material Design 3 color system
- **Icons**: @phosphor-icons/react 2.1+
- **Content**: Astro Content Collections (Markdown with frontmatter)
- **TypeScript**: Strict mode enabled
- **Build/Deploy**: GitHub Pages (site: `https://tien-thanh-hua.github.io`)

## Architecture & Key Patterns

### File Structure Philosophy
```
src/
├── components/          # Reusable UI components
│   ├── sections/        # Page sections (Nav, Hero, Footer, etc.)
│   └── imports/         # Third-party integrations (GTM, Clarity)
├── content/             # Content collections (Markdown files)
│   └── work/            # Portfolio project case studies
├── layouts/             # Page layouts (BaseLayout.astro)
├── pages/               # Route pages (index, about, work, etc.)
└── styles/              # Global CSS and Material theme system
    └── material-theme/  # M3-inspired CSS custom properties
```

### Path Aliases (tsconfig.json)
Always use these aliases for imports:
- `@components/*` → `src/components/*`
- `@sections/*` → `src/components/sections/*`
- `@imports/*` → `src/components/imports/*`
- `@layouts/*` → `src/layouts/*`
- `@pages/*` → `src/pages/*`
- `@styles/*` → `src/styles/*`
- `@assets/*` → `public/assets/*`

Example: `import Hero from '@sections/Hero.astro';`

### Component Guidelines

#### Astro Components (.astro files)
- **Prefer Astro over React** unless interactivity is needed
- Use scoped `<style>` blocks for component-specific styles
- Leverage Astro's `Props` interface for type safety:
  ```typescript
  interface Props {
    title: string;
    align?: 'start' | 'center';
  }
  const { title, align = 'center' } = Astro.props;
  ```

#### React Components
- Only use React for interactive features (theme toggle, dynamic UI)
- Import from `@phosphor-icons/react` for icons
- Example: `<MoonStars size={16} />` from ThemeToggle.astro

#### Component Organization
- **Atomic components**: `src/components/` (Pill, Icon, Grid, CallToAction)
- **Section components**: `src/components/sections/` (Nav, Hero, Footer, ContactCTA)
- **Layout wrappers**: `src/layouts/` (BaseLayout.astro)

### Content Collections Pattern

#### Work Portfolio Entries
Located in `src/content/work/*.md` with schema defined in `src/content/config.ts`:
```typescript
{
  title: string;
  description: string;
  publishDate: Date;
  tags: string[];
  img: string;           // Path to cover image
  img_alt?: string;
  href?: string;         // Optional external link
}
```

**Fetching pattern**:
```typescript
import { getCollection } from 'astro:content';
const projects = await getCollection('work');
// Sort by date descending
projects.sort((a, b) => b.data.publishDate.valueOf() - a.data.publishDate.valueOf());
```

**Dynamic routing**: `src/pages/work/[...slug].astro` handles `/work/{slug}` routes

### Styling System

#### Material Design 3 Color Variables
Defined in `src/styles/global.css` with light/dark mode support:
- **Primary palette**: `--primary{0-100}`, `--primary-light`, `--primary-dark`
- **Secondary/Tertiary**: Same pattern with `secondary*`, `tertiary*`
- **Semantic tokens**: `--on-primary`, `--surface`, `--background`, etc.
- **Legacy accent colors**: `--accent-light`, `--accent-regular`, `--accent-dark`

**Theme switching**: `.dark` class on `<html>` toggles between light/dark modes

#### Tailwind Configuration
- Custom colors extend from CSS variables: `bg-primary-light`, `text-on-surface-dark`
- Custom screens: `sm: 320px`, `md: 768px`, `lg: 1024px`, `xl: 1280px`
- **Typography plugin** enabled for prose styling (`@tailwindcss/typography`)
- **Dark mode**: `class`-based (toggle via `<theme-toggle>` web component)

#### Utility Classes in global.css
- `.wrapper`: Max-width container (83rem) with padding
- `.stack`: Flexbox column layout
- Gap utilities: `.gap-{2,4,8,10,15,20,30,48}` (rem-based spacing)
- Responsive variants: `.lg\:gap-*` for 50em+ screens

### Layout & Background System

#### BaseLayout.astro
- Includes MainHead (SEO/meta), Nav, Footer, and slot for page content
- **Layered backgrounds** using CSS custom properties:
  - `--bg-image-main`: Hero section background
  - `--bg-image-subtle-{1,2}`: Mid-page backgrounds (lazy-loaded via `.loaded` class)
  - `--bg-image-footer`: Footer background
  - Noise texture overlay for depth
- Backgrounds auto-swap for dark mode via `:root.dark` selector

#### Responsive Background Loading
Light/dark backgrounds load different images at 800w/1440w breakpoints:
```css
:root.loaded {
  --bg-image-subtle-1: url('/assets/backgrounds/bg-subtle-1-light-800w.jpg');
}
:root.loaded.dark {
  --bg-image-subtle-1: url('/assets/backgrounds/bg-subtle-1-dark-800w.jpg');
}
```

## Development Workflow

### Commands
```bash
npm run dev      # Start dev server at localhost:3000
npm run build    # Build for production (outputs to ./dist/)
npm run preview  # Preview production build locally
```

### Adding New Work Portfolio Items
1. Create `src/content/work/{slug}.md` with required frontmatter
2. Add cover image to `public/assets/work/{slug}/`
3. Update `img` path in frontmatter: `/assets/work/{slug}/cover.png`
4. Content auto-appears on `/work` page (sorted by date)

### Code Conventions
- **Prefer Astro components** unless client-side JS is needed
- Use **TypeScript interfaces** for component props
- **Path aliases** are mandatory (never use relative `../../` imports)
- **Scoped styles** in Astro files, **Tailwind classes** for layout/spacing
- **CSS custom properties** for colors (never hardcode hex values)

### Analytics Integration
- Google Tag Manager: `<GoogleTagManager />` in MainHead.astro
- Microsoft Clarity: `<MicrosoftClarity />` in MainHead.astro
- Both components in `src/components/imports/`

## Common Patterns

### Creating a New Page
1. Add `.astro` file to `src/pages/` (e.g., `blog.astro`)
2. Wrap in `<BaseLayout>` for consistent nav/footer
3. Use `<Hero>` component for page headers
4. Follow responsive patterns from `index.astro`

### Adding Icons
```astro
import { IconName } from '@phosphor-icons/react';
<IconName size={24} />
```

### Content-Heavy Pages
Use Tailwind's typography plugin:
```html
<article class="prose dark:prose-invert">
  <!-- Markdown content renders here -->
</article>
```

### Custom Web Components
Example: `<theme-toggle>` uses Web Components API for theme switching without React overhead

## Deployment
- **Target**: GitHub Pages (`https://tien-thanh-hua.github.io`)
- **Build output**: `dist/` (static files)
- Site config in `astro.config.mjs`: `site: 'https://tien-thanh-hua.github.io'`

## Key Files to Reference
- **Color system**: `src/styles/global.css` (lines 1-400)
- **Tailwind config**: `tailwind.config.cjs` (M3 color mappings)
- **Content schema**: `src/content/config.ts`
- **Main layout**: `src/layouts/BaseLayout.astro`
- **Homepage example**: `src/pages/index.astro` (demonstrates all patterns)

## Design Philosophy
- **Progressive enhancement**: Static by default, interactive when needed
- **Component reusability**: Atomic design with clear separation of concerns
- **Design system consistency**: Material Design 3 tokens drive all color decisions
- **Performance-first**: Lazy-load backgrounds, optimize images, minimal client JS
