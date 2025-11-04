# Design System & Visual Design Document

**Project**: tien-thanh-hua.github.io Redesign  
**Date**: November 4, 2025  
**Branch**: redesign-2025  
**Status**: Planning Phase

---

## Design Philosophy

### Core Principles

1. **Clarity Over Cleverness**
   - Information hierarchy is obvious at a glance
   - Typography prioritizes readability
   - Whitespace creates breathing room
   - No decorative elements without purpose

2. **Speed as a Feature**
   - Visual design supports instant comprehension
   - Progressive disclosure reveals complexity
   - Loading states are intentional
   - Performance is a design constraint

3. **Authenticity Through Restraint**
   - Design system reflects strategic thinking
   - Consistent patterns build trust
   - Personal voice emerges through content, not decoration
   - Professional without being corporate

4. **Accessibility as Foundation**
   - Design works for everyone, regardless of ability
   - Color is not the only information carrier
   - Touch targets exceed minimum sizes
   - Keyboard navigation is first-class

---

## Visual Strategy: "Strategic Minimalism"

### The Big Idea
Portfolio should feel like **a well-organized design artifact** — clean, intentional, showing mastery through restraint rather than ornamentation.

**Visual Metaphor**: Think Apple product pages meets Nielsen Norman Group — professional credibility + approachable clarity.

### Not Going For:
- ❌ Trendy/flashy (dates quickly, distracts from content)
- ❌ Overly minimal (cold, uninviting)
- ❌ Agency-style (too commercial)
- ❌ Academic (too dry)

### Target Aesthetic:
- ✅ Professional but warm
- ✅ Clean but not sterile
- ✅ Modern but timeless
- ✅ Confident but approachable

---

## Color System

### Strategy: Neutral Foundation + Purposeful Accent

**Rationale**: Recruiter attention should go to content and process, not competing colors. Accent color signals interactivity and important information.

### Light Mode (Primary)

```css
/* Neutrals - Semantic naming */
--color-background: #FFFFFF;          /* Page background */
--color-surface: #F9FAFB;             /* Card backgrounds */
--color-surface-elevated: #FFFFFF;    /* Elevated cards */

--color-text-primary: #111827;        /* Headings, primary content */
--color-text-secondary: #6B7280;      /* Body text, descriptions */
--color-text-tertiary: #9CA3AF;       /* Captions, metadata */

--color-border-subtle: #F3F4F6;       /* Dividers, card borders */
--color-border: #E5E7EB;              /* Interactive borders */

/* Accent - Strategic emphasis */
--color-accent: #3B82F6;              /* Primary CTA, links */
--color-accent-hover: #2563EB;        /* Hover states */
--color-accent-subtle: #EFF6FF;       /* Accent backgrounds */

/* Semantic colors */
--color-success: #10B981;             /* Positive outcomes */
--color-warning: #F59E0B;             /* Alerts */
--color-error: #EF4444;               /* Errors */
```

### Dark Mode (Future Enhancement)

**Note**: Not in V1 scope, but design with consideration for future dark mode.

```css
/* Dark Mode Variables (for reference) */
--color-background-dark: #0F172A;
--color-surface-dark: #1E293B;
--color-text-primary-dark: #F1F5F9;
--color-text-secondary-dark: #CBD5E1;
/* ... etc */
```

### Color Usage Rules

| Element | Color Variable | Rationale |
|---------|---------------|-----------|
| Page background | `--color-background` | Maximum readability |
| Headings | `--color-text-primary` | Strong hierarchy |
| Body text | `--color-text-secondary` | Comfortable long-form reading |
| Links | `--color-accent` | Clear affordance |
| Primary CTA | `--color-accent` (solid bg) | High visibility |
| Card backgrounds | `--color-surface` | Subtle differentiation |

**Contrast Requirements**:
- Text on background: Minimum 7:1 (AAA)
- Interactive elements: Minimum 4.5:1 (AA)
- Focus indicators: 3:1 against background

---

## Typography System

### Strategy: Hierarchy Through Scale + Weight

**Primary Goal**: Recruiter can skim and understand structure in seconds.

### Font Stack

```css
/* System font stack - no web fonts (performance) */
--font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', 
             Roboto, 'Helvetica Neue', Arial, sans-serif;

/* Monospace for code/technical content */
--font-mono: 'SF Mono', Monaco, 'Cascadia Code', 
             'Courier New', monospace;
```

**Rationale**: 
- ✅ Zero load time
- ✅ Optimal for each platform
- ✅ Excellent legibility
- ✅ Professional appearance

**Alternative** (if brand requires distinctiveness):
- Consider: Inter, Manrope, or DM Sans (1-2 weights max, subset heavily)

### Type Scale (Major Third - 1.25 ratio)

| Element | Size | Weight | Line Height | Usage |
|---------|------|--------|-------------|-------|
| `h1` | 48px (3rem) | 700 | 1.2 | Page titles |
| `h2` | 40px (2.5rem) | 700 | 1.3 | Section headers |
| `h3` | 32px (2rem) | 600 | 1.3 | Subsection headers |
| `h4` | 24px (1.5rem) | 600 | 1.4 | Card titles |
| `h5` | 20px (1.25rem) | 600 | 1.4 | Component headers |
| `body-large` | 18px (1.125rem) | 400 | 1.6 | Intro paragraphs |
| `body` | 16px (1rem) | 400 | 1.6 | Default text |
| `body-small` | 14px (0.875rem) | 400 | 1.5 | Captions, metadata |
| `label` | 14px (0.875rem) | 500 | 1.4 | Form labels, tags |
| `caption` | 12px (0.75rem) | 500 | 1.4 | Timestamps, footnotes |

### Responsive Typography

```css
/* Mobile-first approach */
h1 { font-size: clamp(2rem, 5vw, 3rem); }
h2 { font-size: clamp(1.75rem, 4vw, 2.5rem); }
h3 { font-size: clamp(1.5rem, 3vw, 2rem); }
/* Auto-scales between min/max based on viewport */
```

### Text Hierarchy Rules

1. **Maximum 3 levels** per section (avoid visual clutter)
2. **Consistent spacing**: Heading top margin = 1.5x bottom margin
3. **Paragraph spacing**: 1.5rem between paragraphs
4. **Measure (line length)**: 60-75 characters optimal
5. **Widow/orphan control**: Avoid single words on last line

---

## Spacing System

### 8px Base Grid

**Rationale**: Mathematical consistency creates visual rhythm; aligns with most UI frameworks.

```css
--space-1: 0.25rem;  /* 4px  - tight spacing */
--space-2: 0.5rem;   /* 8px  - component internal */
--space-3: 0.75rem;  /* 12px - small gaps */
--space-4: 1rem;     /* 16px - standard spacing */
--space-5: 1.25rem;  /* 20px - comfortable gaps */
--space-6: 1.5rem;   /* 24px - section spacing */
--space-8: 2rem;     /* 32px - large sections */
--space-10: 2.5rem;  /* 40px - page sections */
--space-12: 3rem;    /* 48px - major sections */
--space-16: 4rem;    /* 64px - page margins */
--space-20: 5rem;    /* 80px - hero sections */
--space-24: 6rem;    /* 96px - page breaks */
```

### Component Spacing Rules

| Component | Padding | Margin | Gap |
|-----------|---------|--------|-----|
| Buttons | `space-3` horizontal, `space-2` vertical | - | - |
| Cards | `space-6` | `space-4` bottom | - |
| Sections | `space-8` padding | `space-12` between | - |
| Grid items | - | - | `space-6` |
| Navigation | `space-4` | - | `space-6` between items |

### Responsive Spacing

```css
/* Example: Section padding scales with viewport */
.section {
  padding: var(--space-8) var(--space-4);
}

@media (min-width: 768px) {
  .section {
    padding: var(--space-12) var(--space-6);
  }
}

@media (min-width: 1024px) {
  .section {
    padding: var(--space-16) var(--space-8);
  }
}
```

---

## Layout System

### Grid Strategy: Content-First with Constraints

**Max Content Width**: 1200px (optimal for readability + visual impact)  
**Reading Width**: 680px (for long-form content)

### Breakpoint System

```css
/* Mobile-first breakpoints */
--breakpoint-sm: 640px;   /* Large phones */
--breakpoint-md: 768px;   /* Tablets */
--breakpoint-lg: 1024px;  /* Laptops */
--breakpoint-xl: 1280px;  /* Desktops */
--breakpoint-2xl: 1536px; /* Large displays */
```

### Page Layout Patterns

#### 1. Homepage Layout
```
┌─────────────────────────┐
│   Navigation (sticky)   │
├─────────────────────────┤
│   Hero Section          │
│   (full-width bg)       │
├─────────────────────────┤
│   Featured Work         │
│   (3-col grid → 1-col)  │
├─────────────────────────┤
│   About Preview         │
├─────────────────────────┤
│   CTA / Footer          │
└─────────────────────────┘
```

#### 2. Case Study Layout
```
┌─────────────────────────┐
│   Navigation            │
├─────────────────────────┤
│   Project Hero          │
│   (Title, Role, Meta)   │
├─────────────────────────┤
│   Sidebar │ Content     │
│   (TOC)   │ (680px max) │
│           │             │
│   [Sticky]│ [Scrolls]   │
└─────────────────────────┘
```

#### 3. Work Index Layout
```
┌─────────────────────────┐
│   Navigation            │
├─────────────────────────┤
│   Page Title + Filter   │
├─────────────────────────┤
│   ┌───┐ ┌───┐ ┌───┐    │
│   │ 1 │ │ 2 │ │ 3 │    │
│   └───┘ └───┘ └───┘    │
│   ┌───┐ ┌───┐ ┌───┐    │
│   │ 4 │ │ 5 │ │ 6 │    │
│   └───┘ └───┘ └───┘    │
└─────────────────────────┘
```

### Container Sizing

```css
.container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 var(--space-4);
}

.container--narrow {
  max-width: 680px; /* Reading-optimized */
}

.container--wide {
  max-width: 1440px; /* Full-bleed sections */
}
```

---

## Component Library

### Core Components (Astro + React)

#### 1. Navigation
- **Type**: Astro component (static)
- **States**: Default, scrolled (sticky with subtle shadow)
- **Mobile**: Hamburger menu (React for interactivity)
- **Items**: Logo/name, Work, About, Contact, Resume (external)

#### 2. Button
- **Variants**: Primary, secondary, ghost
- **Sizes**: Small (32px), medium (40px), large (48px)
- **States**: Default, hover, active, disabled, loading

```css
/* Primary button */
.btn-primary {
  background: var(--color-accent);
  color: white;
  padding: var(--space-2) var(--space-4);
  border-radius: 8px;
  transition: all 0.2s;
}
.btn-primary:hover {
  background: var(--color-accent-hover);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
}
```

#### 3. Card (Project Preview)
- **Layout**: Image (16:9 ratio) + content
- **Content**: Title, role, tags, excerpt
- **States**: Default, hover (lift + shadow)
- **Responsive**: Full-width mobile, 2-3 col desktop

#### 4. Tag/Badge
- **Use**: Skills, roles, project types
- **Style**: Subtle background, rounded, small text
- **Color**: Neutral (avoid rainbow tags)

#### 5. Image Container
- **Features**: Aspect ratio lock, lazy loading, blur placeholder
- **Formats**: WebP with JPEG fallback
- **Captions**: Optional figure caption below

#### 6. Section Header
- **Pattern**: Eyebrow (small label) → Title → Description
- **Alignment**: Left (easier to scan) or center (hero sections)

#### 7. Footer
- **Content**: Links, email, social (LinkedIn, GitHub), copyright
- **Style**: Subtle, minimal, doesn't compete with content

### Component Composition Rules

1. **Atomic Design**: Components compose from smallest to largest
2. **Props over variants**: Prefer flexible props to rigid variations
3. **Accessible by default**: ARIA labels, semantic HTML, keyboard support
4. **Performance-conscious**: No unnecessary React; Astro when possible

---

## Interaction Design

### Animation Principles

**Philosophy**: Subtle, purposeful, fast. Animation guides attention, never delays users.

#### Permitted Animations
- ✅ Hover states (buttons, cards) — 0.2s ease
- ✅ Page transitions — 0.3s ease-out
- ✅ Loading indicators — 1s loop
- ✅ Scroll-based reveals — 0.4s ease-out (progressive enhancement)
- ✅ Focus indicators — Instant (no delay)

#### Prohibited Animations
- ❌ Auto-playing carousels (accessibility nightmare)
- ❌ Parallax effects (performance hit, motion sickness)
- ❌ Delayed reveals (frustrates time-pressed users)
- ❌ Splash screens/loading overlays

### Interaction Patterns

| Element | Interaction | Feedback |
|---------|-------------|----------|
| Button | Click/tap | Hover lift, active press, focus ring |
| Link | Click/tap | Underline on hover, color change |
| Card | Click/tap | Lift + shadow on hover, entire card clickable |
| Form input | Focus | Border color change, label animation |
| Navigation | Click | Active state, smooth scroll to section |
| Image | Click | Optional: Lightbox modal (progressive enhancement) |

### Focus Management

```css
/* Custom focus ring - more visible than default */
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 4px;
  border-radius: 4px;
}

/* Remove default outline only when custom is present */
:focus:not(:focus-visible) {
  outline: none;
}
```

---

## Responsive Design Strategy

### Mobile-First Approach

**Philosophy**: Design for mobile (320px), enhance for desktop. 80% of recruiter portfolio views likely happen on desktop, but mobile must be flawless for on-the-go sharing.

### Content Priority by Breakpoint

#### Mobile (< 768px)
- ✅ Single column layout
- ✅ Stacked navigation (hamburger)
- ✅ Prominent CTA buttons
- ✅ Essential content only above fold
- ✅ Touch-friendly targets (min 44px)

#### Tablet (768px - 1023px)
- ✅ 2-column grids for projects
- ✅ Sidebar navigation option
- ✅ More whitespace
- ✅ Larger typography

#### Desktop (1024px+)
- ✅ 3-column grids
- ✅ Sticky navigation
- ✅ Sidebar table of contents (case studies)
- ✅ Optimal reading width enforced

### Image Responsiveness

```html
<!-- Responsive image pattern -->
<picture>
  <source 
    srcset="image-320w.webp 320w,
            image-640w.webp 640w,
            image-1024w.webp 1024w"
    type="image/webp"
  />
  <img 
    src="image-640w.jpg" 
    alt="Descriptive alt text"
    loading="lazy"
    decoding="async"
  />
</picture>
```

---

## Accessibility Guidelines

### WCAG 2.1 AA Compliance (Minimum)

#### Color & Contrast
- ✅ Text contrast ratio: 7:1 (AAA target)
- ✅ UI element contrast: 4.5:1 minimum
- ✅ Never rely on color alone for meaning
- ✅ Focus indicators visible against all backgrounds

#### Semantic HTML
- ✅ Proper heading hierarchy (no skipping levels)
- ✅ Landmarks: `<header>`, `<nav>`, `<main>`, `<footer>`
- ✅ Lists for navigation and project grids
- ✅ `<article>` for case studies

#### Keyboard Navigation
- ✅ All interactive elements reachable by Tab
- ✅ Logical tab order (matches visual order)
- ✅ Skip-to-content link (hidden until focused)
- ✅ Escape closes modals/menus
- ✅ Arrow keys for component navigation (where appropriate)

#### Screen Readers
- ✅ Alt text for all meaningful images
- ✅ Decorative images: `alt=""` or `aria-hidden="true"`
- ✅ ARIA labels for icon-only buttons
- ✅ Live regions for dynamic content updates
- ✅ Descriptive link text (no "click here")

#### Testing Checklist
- [ ] Test with VoiceOver (macOS) or NVDA (Windows)
- [ ] Test full keyboard navigation
- [ ] Run axe DevTools audit
- [ ] Verify Lighthouse accessibility score > 95
- [ ] Check color contrast with Stark plugin

---

## Design Deliverables

### Figma File Structure

```
📁 tien-thanh-hua.github.io Redesign
  ├── 📄 Cover (project overview, version history)
  ├── 🎨 Design System
  │   ├── Colors
  │   ├── Typography
  │   ├── Spacing & Grid
  │   ├── Components Library
  │   └── Icons
  ├── 📱 Wireframes (Low-fidelity)
  │   ├── Mobile
  │   ├── Tablet
  │   └── Desktop
  ├── 🎨 Visual Design (High-fidelity)
  │   ├── Homepage
  │   ├── Work Index
  │   ├── Case Study Template
  │   ├── About Page
  │   └── 404 Page
  ├── 🔄 Prototypes
  │   └── Interactive flows
  └── 📐 Dev Handoff
      └── Annotated specs
```

### Component Documentation

Each component in design system includes:
1. **Visual representation** (all states/variants)
2. **Props/API** (what's configurable)
3. **Usage guidelines** (when to use, when not to use)
4. **Accessibility notes** (ARIA requirements, keyboard behavior)
5. **Code reference** (link to implementation)

---

## Brand Guidelines (Minimal)

### Logo/Wordmark
- **Primary**: Full name "Tien-Thanh Hua" in primary font, 600 weight
- **Monogram** (optional): "TH" for favicon, small spaces
- **Color**: Text primary color (adapts to light/dark)
- **Usage**: Top-left of navigation, clickable to home

### Voice & Tone
- **Headlines**: Confident, clear, active voice
- **Body**: Conversational but professional
- **CTAs**: Action-oriented ("View case study", "Get in touch")
- **Avoid**: Jargon, buzzwords, excessive humility

### Photography/Imagery
- **Style**: Clean, high-contrast, well-lit
- **Format**: Mockups on neutral backgrounds, process diagrams, whiteboard photos
- **Avoid**: Stock photos, overly styled shots, busy backgrounds

---

## Implementation Priorities (Phased Approach)

### Phase 1: Foundation (Week 1-2)
- [ ] Set up design system in Figma
- [ ] Define color palette & test contrast
- [ ] Establish typography scale
- [ ] Create core component library (buttons, cards, inputs)

### Phase 2: Key Pages (Week 3-4)
- [ ] Homepage wireframe + visual design
- [ ] Case study template design
- [ ] Navigation design (mobile + desktop)
- [ ] Work index page

### Phase 3: Refinement (Week 5)
- [ ] About page design
- [ ] Footer design
- [ ] 404 page
- [ ] Loading/error states

### Phase 4: Prototype & Test (Week 6)
- [ ] Interactive Figma prototype
- [ ] Usability testing (5 users)
- [ ] Iterate based on feedback

---

## Design QA Checklist

Before handoff to development:

- [ ] All components have consistent spacing (8px grid)
- [ ] Typography follows defined scale
- [ ] Colors use design tokens (no hardcoded hex values)
- [ ] All interactive elements have hover/focus/active states
- [ ] Mobile designs for all pages
- [ ] Accessibility annotations present
- [ ] Image aspect ratios defined
- [ ] Loading states designed
- [ ] Error states designed
- [ ] Empty states designed (e.g., no projects)
- [ ] Design system documented in Figma
- [ ] Prototype tested by 2+ people
- [ ] Design approved by stakeholder (you!)

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-04 | Tien-Thanh Hua | Initial design document |

