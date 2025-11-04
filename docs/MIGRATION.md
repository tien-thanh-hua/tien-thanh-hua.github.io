# Migration & Salvage Assessment Document

**Project**: tien-thanh-hua.github.io Redesign  
**Date**: November 4, 2025  
**Branch**: redesign-2025 (new) vs main (old)  
**Status**: Planning Phase

---

## Executive Summary

This document assesses the existing portfolio website (main branch) to determine what code, patterns, and assets should be preserved, adapted, or discarded for the redesign.

**Key Finding**: While the original site is template-derived and partially understood, several foundational elements are worth salvaging—primarily the **Material Design 3 color system**, **content structure**, and **deployment infrastructure**.

**Recommendation**: **Selective salvage** (~30% preservation) rather than full migration or complete rebuild.

---

## Assessment Methodology

### Evaluation Criteria

Each component/pattern assessed against:

1. **Code Quality**: Is it clean, maintainable, well-documented?
2. **Alignment with Requirements**: Does it support new UX goals?
3. **Technical Debt**: Does it introduce unnecessary complexity?
4. **Effort to Migrate**: Is it easier to rebuild or adapt?
5. **Business Value**: Does it provide measurable benefit?

### Scoring System

| Rating | Meaning | Action |
|--------|---------|--------|
| ⭐⭐⭐⭐⭐ **Keep As-Is** | High quality, well-aligned, minimal debt | Copy directly, minor adaptations |
| ⭐⭐⭐⭐ **Adapt & Improve** | Good foundation, needs refinement | Use as reference, rebuild with improvements |
| ⭐⭐⭐ **Salvage Concepts** | Solid idea, poor execution | Extract pattern/approach, reimplement |
| ⭐⭐ **Reference Only** | Limited value, high cost | Document approach, don't migrate code |
| ⭐ **Discard** | Misaligned, outdated, or technical debt | Start fresh |

---

## Detailed Component Assessment

### 1. Design System & Styling

#### 1.1 Material Design 3 Color System

**Location**: `src/styles/global.css` (lines 1-400)

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is**

**What It Is**:
- Comprehensive M3 color palette (primary, secondary, tertiary, neutral, error)
- Full light/dark mode support via CSS custom properties
- Semantic tokens (--primary-light, --on-primary-light, etc.)
- 100 color values per palette (0-100 scale)

**Why Salvage**:
- ✅ **Exceptional quality**: Complete, well-structured, accessible
- ✅ **Significant upfront effort**: Would take hours to recreate
- ✅ **Aligns with design philosophy**: Professional, systematic approach
- ✅ **Accessible by default**: Contrast ratios baked in
- ✅ **Scalable**: Supports light/dark modes, future themes

**How to Salvage**:
```bash
# Copy entire color system
cp src/styles/global.css redesign/src/styles/material-colors.css

# Extract only color variables (lines 1-400)
# Keep semantic tokens, may adjust specific hue values if rebrand needed
```

**Adaptation Needed**:
- Remove non-color variables (fonts, spacing) — rebuild those
- Audit accent colors (`--accent-light`, `--accent-regular`, `--accent-dark`) — decide if keeping or moving fully to M3 primary
- Verify contrast ratios against new typography choices

**Estimated Time Savings**: 4-6 hours

---

#### 1.2 Legacy Accent Colors

**Location**: `src/styles/global.css`, `tailwind.config.cjs`

**Rating**: ⭐⭐⭐ **Salvage Concepts**

**What It Is**:
```css
--accent-light: #97DAD0;
--accent-regular: #51C2B1;
--accent-dark: #31746A;
```

**Assessment**:
- ⚠️ **Redundant**: Overlaps with M3 primary palette
- ⚠️ **Inconsistent naming**: Mix of "accent" and M3 semantic tokens
- ✅ **Established brand colors**: May have SEO/brand recognition value

**Recommendation**:
- **Option A**: **Discard**, use M3 primary palette exclusively (cleaner system)
- **Option B**: **Map to M3**, e.g., `--accent-regular = --primary50`

**Action**: Decide during design phase based on brand continuity needs.

---

#### 1.3 Typography System

**Location**: `src/styles/global.css` (font variables, heading styles)

**Rating**: ⭐⭐ **Reference Only**

**What It Is**:
```css
--font-body: 'Manrope', var(--font-system);
--font-brand: 'Manrope', var(--font-system);
--text-sm: 0.875rem;
--text-5xl: 4.5rem;
/* etc. */
```

**Assessment**:
- ❌ **Web font dependency**: Manrope adds load time (performance cost)
- ❌ **Scale not aligned**: Doesn't match new design (Major Third scale)
- ❌ **Unclear semantic naming**: `--text-xl` vs `--text-2xl` not intuitive

**Why Not Salvage**:
- New design uses **system font stack** (zero load time)
- New **type scale** based on Major Third (1.25 ratio)
- Better semantic naming in new design

**Action**: **Discard**, rebuild per DESIGN.md typography section.

---

#### 1.4 Spacing System

**Location**: `src/styles/global.css` (utility classes)

**Rating**: ⭐⭐⭐ **Salvage Concepts**

**What It Is**:
```css
.gap-2 { gap: 0.5rem; }
.gap-4 { gap: 1rem; }
.gap-8 { gap: 2rem; }
/* etc. */
```

**Assessment**:
- ✅ **8px base grid**: Solid foundation, aligns with new design
- ❌ **Utility class approach**: Redundant with Tailwind (which we're keeping)
- ❌ **Inconsistent scale**: Jumps from 20 → 30 → 48 (not logical progression)

**Recommendation**:
- **Salvage concept** (8px base), **discard classes** (use Tailwind's spacing scale)
- New design uses Tailwind's default scale + custom values where needed

**Action**: **Reference for spacing values**, don't copy code.

---

#### 1.5 Tailwind Configuration

**Location**: `tailwind.config.cjs`

**Rating**: ⭐⭐⭐⭐ **Adapt & Improve**

**What It Is**:
- Extends Tailwind with M3 color tokens
- Custom breakpoints (sm: 320px, md: 768px, lg: 1024px)
- Typography plugin enabled
- Dark mode via class toggle

**Why Salvage**:
- ✅ **Solid M3 integration**: Color mappings work well
- ✅ **Typography plugin**: Useful for prose content (keep)
- ✅ **Dark mode setup**: Correct approach (class-based)

**Issues**:
- ⚠️ **Breakpoint override**: `sm: 320px` unusual (Tailwind default sm: 640px is better)
- ⚠️ **Legacy accent colors**: Duplicates M3 system

**Recommendation**:
```javascript
// Keep structure, refine values
module.exports = {
  content: ['./src/**/*.{astro,html,js,jsx,md,mdx,ts,tsx}'],
  darkMode: 'class', // ✅ Keep
  theme: {
    extend: {
      colors: {
        // ✅ Keep M3 mappings, refine if needed
        primary: 'var(--primary)',
        'on-primary': 'var(--on-primary)',
        // ... (all M3 tokens)
        
        // ❌ Remove legacy accent colors (or map to M3)
      },
      typography: { /* ✅ Keep typography plugin config */ }
    },
    screens: {
      // ⚠️ Revert to Tailwind defaults or justify overrides
      sm: '640px', // Change from 320px
      md: '768px',
      lg: '1024px',
      xl: '1280px',
      '2xl': '1536px'
    }
  },
  plugins: [require('@tailwindcss/typography')] // ✅ Keep
}
```

**Action**: **Adapt** — Use as template, clean up inconsistencies.

**Estimated Time Savings**: 1-2 hours

---

### 2. Component Architecture

#### 2.1 Path Alias System

**Location**: `tsconfig.json`

**Rating**: ⭐⭐⭐⭐ **Adapt & Improve**

**What It Is**:
```json
{
  "@components/*": ["src/components/*"],
  "@sections/*": ["src/components/sections/*"],
  "@imports/*": ["src/components/imports/*"],
  "@layouts/*": ["src/layouts/*"],
  "@pages/*": ["src/pages/*"],
  "@styles/*": ["src/styles/*"],
  "@assets/*": ["public/assets/*"]
}
```

**Assessment**:
- ✅ **Clean imports**: No `../../` spaghetti
- ✅ **Scalable**: Easy to refactor without breaking imports
- ⚠️ **Too many aliases**: 8 aliases may be overkill

**Recommendation**:
```json
// Simplified alias system (fewer, more general)
{
  "@/*": ["src/*"],              // Covers all src files
  "@components/*": ["src/components/*"], // Keep (commonly used)
  "@assets/*": ["public/assets/*"]       // Keep (public files)
}
```

**Why Simplify**:
- `@layouts/*` → `@/layouts/*` (reduce cognitive load)
- `@sections/*` → `@components/sections/*` (logical nesting)
- Fewer aliases = easier mental model

**Action**: **Adapt** — Keep concept, simplify to 3-4 aliases.

**Estimated Time Savings**: 30 minutes

---

#### 2.2 Component Organization Structure

**Location**: `src/components/` directory

**Rating**: ⭐⭐⭐⭐ **Adapt & Improve**

**Structure**:
```
src/components/
├── CallToAction.astro
├── Grid.astro
├── Icon.astro
├── Pill.astro
├── PortfolioPreview.astro
├── ThemeToggle.astro
├── sections/
│   ├── ContactCTA.astro
│   ├── Footer.astro
│   ├── Hero.astro
│   ├── MainHead.astro
│   ├── Nav.astro
│   └── Skills.astro
└── imports/
    ├── GoogleTagManager.astro
    └── MicrosoftClarity.astro
```

**Assessment**:
- ✅ **Logical separation**: Atomic components vs. sections vs. imports
- ✅ **Clear naming**: Purpose obvious from filename
- ❌ **Flat atomic structure**: Could benefit from subcategories

**Recommendation**:
```
src/components/
├── ui/                    # Atomic UI components
│   ├── Button.astro
│   ├── Card.astro
│   ├── Tag.astro
│   └── Icon.astro
├── sections/              # ✅ Keep as-is
│   ├── Nav.astro
│   ├── Hero.astro
│   └── Footer.astro
├── integrations/          # Rename from "imports" (clearer)
│   ├── GoogleTagManager.astro
│   └── MicrosoftClarity.astro
└── layouts/               # Move from src/layouts/
    └── BaseLayout.astro
```

**Why Improve**:
- `ui/` folder scales better (10+ atomic components get messy in flat structure)
- `integrations/` more descriptive than `imports/`
- Layouts closer to components (related concepts)

**Action**: **Adapt** — Use as foundation, refine structure.

**Estimated Time Savings**: 1 hour (structure decisions pre-made)

---

#### 2.3 Astro Components (Individual)

##### Hero.astro

**Rating**: ⭐⭐⭐⭐ **Adapt & Improve**

**Current Code**:
```astro
interface Props {
  title: string;
  tagline?: string;
  align?: 'start' | 'center';
}
const { align = 'center', tagline, title } = Astro.props;
```

**Assessment**:
- ✅ **TypeScript props**: Good pattern
- ✅ **Flexible alignment**: Useful API
- ✅ **Scoped styles**: Clean separation
- ⚠️ **Limited slots**: Could support more content types

**Recommendation**: **Keep pattern**, enhance with additional props:
```typescript
interface Props {
  title: string;
  tagline?: string;
  align?: 'start' | 'center';
  size?: 'default' | 'large'; // New: Control heading size
  background?: 'none' | 'subtle'; // New: Background variant
}
```

**Action**: **Adapt** — Reference interface, rebuild with enhancements.

---

##### Nav.astro

**Rating**: ⭐⭐⭐ **Salvage Concepts**

**Assessment**:
- ✅ **Sticky navigation**: Good UX pattern
- ⚠️ **Hamburger menu**: Likely React (interactivity) — review implementation
- ❌ **Hardcoded links**: Should be data-driven for easy updates

**Recommendation**:
```astro
---
const navLinks = [
  { label: 'Work', href: '/work' },
  { label: 'About', href: '/about' },
  { label: 'Contact', href: '/contact' },
  { label: 'Resume', href: '/resume.pdf', external: true }
];
---
<nav>
  {navLinks.map(link => (
    <a href={link.href} target={link.external ? '_blank' : undefined}>
      {link.label}
    </a>
  ))}
</nav>
```

**Action**: **Salvage concept** (sticky nav, mobile toggle), **rebuild** with data-driven approach.

---

##### ThemeToggle.astro

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is** (if dark mode needed)

**Assessment**:
- ✅ **Web Components API**: Excellent pattern (no React overhead)
- ✅ **Accessible**: Button with ARIA, keyboard support
- ✅ **Clean implementation**: Script encapsulated
- ✅ **Performance**: Zero runtime cost

**Current Status**: Dark mode **NOT in V1 scope** (per REQUIREMENTS.md)

**Recommendation**:
- **Save for future**: Don't delete, exclude from V1 build
- When dark mode is added, this is production-ready

**Action**: **Archive** in `src/components/_archive/` for future use.

---

##### PortfolioPreview.astro

**Rating**: ⭐⭐⭐ **Salvage Concepts**

**Current Code**:
```astro
<a class="card" href={`/work/${slug}`}>
  <img src={data.img} alt={data.img_alt || ''} loading="lazy" />
</a>
```

**Assessment**:
- ✅ **Image lazy loading**: Good performance practice
- ✅ **Dynamic routing**: Works with content collections
- ❌ **No content preview**: Just image (doesn't meet recruiter needs)
- ❌ **No metadata**: Missing role, tags, excerpt

**New Requirements** (from REQUIREMENTS.md):
- Must show: Title, role, tags, excerpt
- Must load in < 30 seconds to understand project

**Recommendation**: **Rebuild** with enhanced structure:
```astro
<article class="project-card">
  <a href={`/work/${slug}`}>
    <img src={data.img} alt={data.img_alt} loading="lazy" />
    <div class="content">
      <h3>{data.title}</h3>
      <p class="role">{data.role}</p>
      <p class="excerpt">{data.description}</p>
      <ul class="tags">
        {data.tags.map(tag => <li>{tag}</li>)}
      </ul>
    </div>
  </a>
</article>
```

**Action**: **Salvage concept** (card pattern), **rebuild** with recruiter-focused content.

---

##### CallToAction.astro

**Rating**: ⭐⭐⭐⭐ **Adapt & Improve**

**Assessment**:
- ✅ **Reusable button component**: Good pattern
- ⚠️ **Unclear if flexible**: Need to see full implementation

**Recommendation**: Ensure it supports:
- Primary, secondary, ghost variants
- Icon support (e.g., arrow-right)
- Loading/disabled states

**Action**: **Adapt** — Use as base, enhance with variants.

---

### 3. Content System

#### 3.1 Content Collections Schema

**Location**: `src/content/config.ts`

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is** (with enhancements)

**Current Schema**:
```typescript
work: defineCollection({
  schema: z.object({
    title: z.string(),
    description: z.string(),
    publishDate: z.coerce.date(),
    tags: z.array(z.string()),
    img: z.string(),
    img_alt: z.string().optional(),
    href: z.string().optional(),
  }),
}),
```

**Assessment**:
- ✅ **Zod validation**: Type-safe, catches errors at build time
- ✅ **Clean structure**: All essential fields present
- ✅ **Flexible**: Optional fields for different use cases
- ⚠️ **Missing recruiter-critical fields**: No "role", "company", "timeline"

**Enhancement for New Requirements**:
```typescript
work: defineCollection({
  schema: z.object({
    // ✅ Keep existing
    title: z.string(),
    description: z.string(),
    publishDate: z.coerce.date(),
    tags: z.array(z.string()),
    img: z.string(),
    img_alt: z.string().optional(),
    href: z.string().optional(),
    
    // ✨ Add recruiter-focused fields
    role: z.string(), // "Lead UX/UI Designer"
    company: z.string().optional(), // "FoodAIly"
    timeline: z.string().optional(), // "Nov 2024 - May 2025"
    outcomes: z.array(z.string()).optional(), // Key metrics
    featured: z.boolean().default(false), // Homepage highlight
  }),
}),
```

**Action**: **Keep & enhance** — Add new fields, keep validation approach.

**Estimated Time Savings**: 2-3 hours

---

#### 3.2 Existing Content (Markdown Files)

**Location**: `src/content/work/foodaily.md`, `petpa.md`

**Rating**: ⭐⭐⭐⭐ **Adapt & Improve**

**Assessment**:
- ✅ **High-quality content**: Detailed case studies (5000+ words)
- ✅ **Good structure**: Context → Challenge → Approach → Solution → Impact
- ✅ **Process-focused**: Shows thinking, not just final designs
- ⚠️ **Formatting inconsistencies**: Some sections verbose
- ⚠️ **Missing quick-scan elements**: No TL;DR, role not above fold

**Recommendation for Migration**:
1. **Keep core content** (90% of writing is solid)
2. **Add frontmatter fields**: role, company, timeline, outcomes
3. **Restructure for scanning**:
   ```markdown
   ---
   title: "FoodAIly"
   role: "Lead UX/UI Designer & Frontend Developer"
   company: "Capstone Project"
   timeline: "Nov 2024 - May 2025"
   outcomes: 
     - "Designed 20+ responsive pages"
     - "Integrated AI-powered search"
     - "Lighthouse performance: 95+"
   ---
   
   ## Quick Overview
   [2-3 sentence TL;DR for recruiters]
   
   ## The Challenge
   [Existing content...]
   ```

**Action**: **Adapt** — Keep content, restructure for recruiter scanning.

**Estimated Time Savings**: 6-8 hours (content writing already done)

---

### 4. Layouts & Page Structure

#### 4.1 BaseLayout.astro

**Location**: `src/layouts/BaseLayout.astro`

**Rating**: ⭐⭐⭐ **Salvage Concepts**

**What It Provides**:
- MainHead (SEO, meta tags)
- Nav inclusion
- Slot for page content
- Footer inclusion
- Background system (layered images)

**Assessment**:
- ✅ **Layout wrapper pattern**: Excellent architecture
- ✅ **Consistent structure**: Nav → Content → Footer
- ⚠️ **Complex background system**: Lazy-loaded images, noise overlay (may be overkill)
- ❌ **No SEO prop passing**: Title/description hardcoded in MainHead

**Recommendation**:
```astro
---
interface Props {
  title: string;
  description: string;
  image?: string; // OG image
  noindex?: boolean; // For draft pages
}
const { title, description, image, noindex } = Astro.props;
---
<html>
  <head>
    <MainHead {title} {description} {image} {noindex} />
  </head>
  <body>
    <Nav />
    <main>
      <slot />
    </main>
    <Footer />
  </body>
</html>
```

**Action**: **Salvage pattern**, **simplify** background system (likely don't need 6 layered images).

---

#### 4.2 Background Image System

**Location**: `BaseLayout.astro` (CSS custom properties)

**Rating**: ⭐⭐ **Reference Only**

**What It Does**:
- 6 background images (main, subtle-1, subtle-2, footer, curves, noise)
- Lazy-loads below-fold images via `.loaded` class
- Swaps images for light/dark mode
- Responsive images (800w, 1440w)

**Assessment**:
- ✅ **Performance-conscious**: Lazy loading good
- ❌ **Overly complex**: 6 images adds 500KB+ to page weight
- ❌ **Maintenance burden**: Need to maintain 12+ image variants
- ❌ **Doesn't match new design**: "Strategic minimalism" = fewer decorative elements

**Recommendation**: **Discard** — New design uses subtle gradients/solid colors, not photo backgrounds.

**Action**: **Reference technique** (lazy loading pattern), **don't migrate assets**.

---

### 5. Integrations & Third-Party

#### 5.1 Analytics (GTM + Clarity)

**Location**: `src/components/imports/GoogleTagManager.astro`, `MicrosoftClarity.astro`

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is**

**Assessment**:
- ✅ **Production-ready**: Already configured
- ✅ **Privacy-conscious**: Scripts loaded properly
- ✅ **Component pattern**: Easy to include in layouts

**Current Code** (Google Tag Manager):
```astro
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){...})(window,document,'script','dataLayer','GTM-T7VGSRDB');</script>
```

**Action**: **Copy directly** to new site. Zero changes needed.

**Estimated Time Savings**: 1 hour (setup + testing)

---

#### 5.2 SEO Component (MainHead)

**Location**: `src/components/sections/MainHead.astro`

**Rating**: ⭐⭐⭐⭐ **Adapt & Improve**

**What It Includes**:
- Charset, viewport
- Title, description
- Favicon links
- Open Graph tags
- Google Analytics integration

**Assessment**:
- ✅ **Comprehensive**: All essential meta tags
- ⚠️ **Props needed**: Currently static, should accept dynamic values

**Recommendation**:
```astro
---
interface Props {
  title: string;
  description: string;
  image?: string;
  canonicalURL?: string;
  noindex?: boolean;
}
const { title, description, image, canonicalURL, noindex } = Astro.props;
const siteURL = 'https://tien-thanh-hua.github.io';
---
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width" />
  <title>{title}</title>
  <meta name="description" content={description} />
  <link rel="canonical" href={canonicalURL || Astro.url.href} />
  {noindex && <meta name="robots" content="noindex" />}
  
  <!-- Open Graph -->
  <meta property="og:title" content={title} />
  <meta property="og:description" content={description} />
  <meta property="og:image" content={image || `${siteURL}/og-image.png`} />
  
  <!-- ... rest of tags -->
</head>
```

**Action**: **Adapt** — Use as template, make dynamic.

**Estimated Time Savings**: 1-2 hours

---

### 6. Build & Deployment

#### 6.1 Astro Configuration

**Location**: `astro.config.mjs`

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is**

**Current Config**:
```javascript
export default defineConfig({
  integrations: [tailwind(), react()],
  site: 'https://tien-thanh-hua.github.io'
});
```

**Assessment**:
- ✅ **Minimal & correct**: Exactly what's needed
- ✅ **Integrations match stack**: Tailwind + React
- ✅ **Site URL configured**: Needed for sitemap, canonical URLs

**Recommendation**: **Copy directly**, add sitemap integration:
```javascript
import sitemap from '@astrojs/sitemap';

export default defineConfig({
  integrations: [
    tailwind(), 
    react(),
    sitemap() // ✨ Add for SEO
  ],
  site: 'https://tien-thanh-hua.github.io',
  // Optional: Add redirects if URL structure changes
  redirects: {
    '/old-path': '/new-path'
  }
});
```

**Action**: **Keep**, enhance with sitemap plugin.

**Estimated Time Savings**: 30 minutes

---

#### 6.2 Package.json Scripts

**Location**: `package.json`

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is**

**Current Scripts**:
```json
{
  "dev": "astro dev",
  "build": "astro build",
  "preview": "astro preview"
}
```

**Assessment**:
- ✅ **Standard Astro commands**: Industry best practice
- ✅ **Simple & clear**: No unnecessary complexity

**Recommendation**: **Keep**, optionally add quality checks:
```json
{
  "dev": "astro dev",
  "build": "astro build",
  "preview": "astro preview",
  "check": "astro check", // Type checking
  "lint": "prettier --check .", // Code formatting
  "format": "prettier --write ." // Fix formatting
}
```

**Action**: **Keep base scripts**, add linting/formatting.

---

#### 6.3 GitHub Pages Deployment

**Location**: Implicit (gh-pages branch or GitHub Actions)

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is**

**Current Setup**:
- Deploys to `tien-thanh-hua.github.io`
- Likely uses GitHub Actions or manual `gh-pages` branch

**Assessment**:
- ✅ **Free hosting**: Zero cost
- ✅ **Automatic HTTPS**: Handled by GitHub
- ✅ **CDN included**: Fast global delivery

**Recommendation**: **Keep deployment target**, add GitHub Actions workflow:
```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

**Action**: **Keep infrastructure**, formalize with Actions workflow.

---

### 7. Assets & Media

#### 7.1 Project Images

**Location**: `public/assets/work/foodaily/`, `public/assets/work/petpa/`

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is**

**What's There**:
- Case study cover images
- Project screenshots
- Process diagrams (possibly)

**Assessment**:
- ✅ **Already optimized**: WebP format (assumed)
- ✅ **Organized**: Grouped by project
- ✅ **Necessary**: Can't rebuild without these assets

**Recommendation**: **Migrate all project images** to new site.

**Action**:
```bash
# Copy entire work assets directory
cp -r public/assets/work/ redesign/public/assets/work/
```

**Optimization Check**:
- Ensure WebP format (if not, convert)
- Add responsive sizes (320w, 640w, 1024w, 1440w)
- Audit file sizes (should be < 200KB per image)

---

#### 7.2 Background Images

**Location**: `public/assets/backgrounds/`

**Rating**: ⭐ **Discard**

**What's There**:
- 12+ background images (light/dark × multiple sections)
- Noise texture overlay
- Decorative SVG curves

**Recommendation**: **Discard** — New design doesn't use photo backgrounds.

**Exception**: Keep `noise.png` if subtle texture is desired (< 5KB file).

---

#### 7.3 Favicon & Brand Assets

**Location**: `public/favicon.svg`, `public/portrait.png`

**Rating**: ⭐⭐⭐⭐⭐ **Keep As-Is**

**Assessment**:
- ✅ **Personal brand assets**: Can't recreate
- ✅ **Already optimized**: SVG for favicon (scalable)

**Action**: **Migrate all brand assets**.

---

## Migration Priority Matrix

### High Priority (Migrate First)

| Asset/Code | Rating | Estimated Time Savings | Migration Effort |
|------------|--------|------------------------|------------------|
| Material Design 3 Color System | ⭐⭐⭐⭐⭐ | 4-6 hours | 30 min (copy + audit) |
| Content Collections Schema | ⭐⭐⭐⭐⭐ | 2-3 hours | 15 min (enhance) |
| Existing Content (Markdown) | ⭐⭐⭐⭐ | 6-8 hours | 2 hours (restructure) |
| Analytics Components | ⭐⭐⭐⭐⭐ | 1 hour | 10 min (copy) |
| Project Images | ⭐⭐⭐⭐⭐ | N/A (required) | 20 min (copy) |
| Astro Configuration | ⭐⭐⭐⭐⭐ | 30 min | 10 min (copy + sitemap) |

**Total Time Savings**: ~15-20 hours  
**Total Migration Effort**: ~4 hours

---

### Medium Priority (Adapt & Improve)

| Asset/Code | Rating | Action | Estimated Effort |
|------------|--------|--------|------------------|
| Tailwind Config | ⭐⭐⭐⭐ | Adapt, clean up breakpoints | 1 hour |
| Path Aliases | ⭐⭐⭐⭐ | Simplify to 3-4 aliases | 30 min |
| Component Structure | ⭐⭐⭐⭐ | Use as foundation, refine | 1 hour |
| BaseLayout Pattern | ⭐⭐⭐ | Salvage pattern, simplify | 1 hour |
| MainHead Component | ⭐⭐⭐⭐ | Make dynamic | 1 hour |
| Hero Component | ⭐⭐⭐⭐ | Enhance with props | 30 min |

**Total Effort**: ~5 hours

---

### Low Priority (Reference or Discard)

| Asset/Code | Rating | Action | Reason |
|------------|--------|--------|--------|
| Typography System | ⭐⭐ | Discard | Rebuilding with system fonts |
| Spacing Utilities | ⭐⭐⭐ | Reference only | Tailwind handles this |
| Background System | ⭐⭐ | Discard | New design uses solid colors |
| Background Images | ⭐ | Discard | Not aligned with new aesthetic |
| Legacy Accent Colors | ⭐⭐⭐ | Decide | May map to M3 or discard |
| ThemeToggle | ⭐⭐⭐⭐⭐ | Archive for V2 | Dark mode not in V1 scope |
| Nav Component | ⭐⭐⭐ | Salvage concept | Rebuild with data-driven approach |
| PortfolioPreview | ⭐⭐⭐ | Salvage concept | Rebuild with more metadata |

---

## Migration Workflow

### Phase 1: Foundation (Day 1)

```bash
# 1. Create new Astro project in redesign/ directory
npm create astro@latest redesign

# 2. Copy high-priority assets
cp src/styles/global.css redesign/src/styles/material-colors.css
cp src/content/config.ts redesign/src/content/config.ts
cp astro.config.mjs redesign/astro.config.mjs
cp tailwind.config.cjs redesign/tailwind.config.cjs

# 3. Copy integrations
cp -r src/components/imports/ redesign/src/components/integrations/

# 4. Copy project images
cp -r public/assets/work/ redesign/public/assets/work/
cp public/favicon.svg redesign/public/
cp public/portrait.png redesign/public/

# 5. Copy content
cp -r src/content/work/ redesign/src/content/work/
```

**Outcome**: Foundation established, ~50% of reusable code migrated.

---

### Phase 2: Adaptation (Day 2-3)

```bash
# 1. Refine Tailwind config
# - Remove legacy accent colors (or map to M3)
# - Audit breakpoints
# - Test typography plugin

# 2. Enhance content schema
# - Add role, company, timeline fields
# - Update Markdown frontmatter

# 3. Create dynamic MainHead component
# - Accept title, description, image props
# - Update BaseLayout to pass props

# 4. Simplify path aliases in tsconfig.json
# - Reduce from 8 to 3-4 aliases

# 5. Restructure component directory
# - Move atomic components to ui/ folder
# - Rename imports/ to integrations/
```

**Outcome**: Code adapted to new requirements, technical debt reduced.

---

### Phase 3: New Development (Day 4+)

Build new components per DESIGN.md:
- Button (variants, states)
- Card (project preview with metadata)
- Tag (skills, roles)
- Navigation (data-driven)
- Hero (enhanced with size/background props)
- Footer
- Section headers

Build new pages per REQUIREMENTS.md:
- Homepage (hero + featured work + about preview + CTA)
- Work index (filterable grid)
- Case study template (sidebar TOC)
- About page
- 404 page

---

## Risk Assessment

### Risks of Over-Migration

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Inheriting technical debt** | Medium | Audit each component before migration |
| **Misaligned with new design** | High | Only migrate if explicitly supports new UX goals |
| **Wasted effort on discarded code** | Low | Focus on high-priority assets first |

### Risks of Under-Migration

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Recreating wheel** | Medium | Documented assessment prevents this |
| **Lost time on color system** | High | **Definitely migrate M3 colors** (high value) |
| **Content rewriting** | High | **Migrate existing case studies** (6-8 hours saved) |

---

## Final Recommendation

### What to Salvage (Summary)

**✅ Definitely Migrate**:
1. Material Design 3 color system (complete)
2. Content collections schema (enhance with new fields)
3. Existing case study content (restructure for scanning)
4. Analytics components (GTM, Clarity)
5. Project images & brand assets
6. Astro configuration & deployment setup
7. Tailwind configuration (with refinements)

**🔄 Adapt & Improve**:
8. Path alias system (simplify)
9. Component organization structure
10. BaseLayout pattern (simplify backgrounds)
11. MainHead component (make dynamic)
12. Select components (Hero, CallToAction)

**📚 Reference Only**:
13. Typography system (concept, not code)
14. Spacing utilities (concept, not code)
15. Navigation pattern (data-driven approach)
16. Card component (enhanced metadata structure)

**❌ Discard**:
17. Background image system (too complex, not aligned)
18. Decorative background assets
19. Legacy accent colors (unless mapped to M3)
20. Template-derived boilerplate

---

### Expected Outcomes

**Time Saved by Salvaging**: 15-20 hours  
**Time Spent on Migration**: 4-9 hours  
**Net Benefit**: 10-15 hours saved  

**Code Quality**: Improved (removing tech debt, enhancing patterns)  
**Alignment with Requirements**: High (adapted to new UX goals)  
**Maintainability**: Significantly better (cleaner structure, better docs)

---

## Next Steps

1. ✅ **Approve migration plan** (this document)
2. 🔄 **Execute Phase 1** (foundation migration, Day 1)
3. 🔄 **Execute Phase 2** (adaptation, Day 2-3)
4. 🔄 **Begin new development** (components, pages, Day 4+)
5. 📋 **Track progress** in TESTING.md checklist

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-04 | Tien-Thanh Hua | Initial migration assessment |

