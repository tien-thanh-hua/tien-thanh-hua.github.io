# Portfolio Website Requirements Document

**Project**: tien-thanh-hua.github.io Redesign  
**Date**: November 4, 2025  
**Branch**: redesign-2025  
**Status**: Planning Phase

---

## Executive Summary

Redesign personal portfolio website to serve two distinct user types with conflicting needs: time-pressured recruiters requiring instant clarity, and the portfolio owner needing authentic self-expression and long-term maintainability.

### Problem Statement

**How do I create a portfolio website that quickly demonstrates strategic thinking, process clarity, and design capability to time-pressured recruiters, while authentically representing my own design approach and remaining maintainable as I grow?**

---

## User Research & Personas

### User Type 1: Recruiters/Hiring Managers

**Core Pain Point**: Decision-making under cognitive load

**Key Behaviors & Frustrations:**
- **Time scarcity** — Review hundreds of portfolios; zero tolerance for friction
- **Fatigue** — Portfolios blur together; need clear differentiation
- **Information anxiety** — 80% of portfolios incomplete/unstructured; forced to hunt for info
- **Risk aversion** — Making hiring bets; need evidence of thinking, not just aesthetics

**User Stories:**
```
AS A recruiter
I WANT TO assess thinking in under 2 minutes
SO THAT I can efficiently evaluate candidates

AS A hiring manager
I WANT TO see clear evidence of UX process, not just final designs
SO THAT I can validate problem-solving skills

AS A recruiter
I WANT TO feel confident the candidate understands users and constraints
SO THAT I can recommend them for interviews

AS A time-pressed evaluator
I WANT easy navigation without frustration
SO THAT I can find information quickly
```

**Jobs to Be Done:**
1. Quickly determine if candidate matches role requirements
2. Validate UX/UI skills through process documentation
3. Assess strategic thinking and problem-solving approach
4. Confirm candidate can articulate design decisions

### User Type 2: Portfolio Owner (Tien-Thanh Hua)

**Core Need**: Authentic representation + sustainable maintenance

**Key Requirements:**
- **Authenticity** — Portfolio reflects true identity and thinking style
- **Scalability** — Easy to update and improve with experience
- **Usability** — Mobile-friendly, fast-loading, on-the-go accessible
- **Sustainability** — Tech stack comfortable to maintain long-term

**User Stories:**
```
AS A designer
I WANT the site to communicate my unique value (designer + frontend developer)
SO THAT I attract roles that match my skills

AS A portfolio owner
I WANT mobile-responsive and fast performance
SO THAT I can confidently share it anywhere

AS A content creator
I WANT to easily update with new projects
SO THAT my portfolio stays current without friction

AS A designer
I WANT the site itself to demonstrate design thinking
SO THAT it serves as a meta case study of my approach
```

**Jobs to Be Done:**
1. Showcase dual expertise (UX/UI + Frontend Development)
2. Tell authentic story without friction
3. Update content efficiently as career progresses
4. Demonstrate design thinking applied to self

---

## Key Insight: Speed vs. Story

**The Challenge**: Recruiters need instant clarity (2-minute assessment); Owner needs space to tell story.

**Design Principle**: The portfolio must reconcile both speeds through progressive disclosure and strategic information architecture.

---

## Critical Success Metrics

### User-Facing Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **Time to understand role/project** | < 30 seconds per project | User testing, analytics (time on page) |
| **Interview request rate** | Increase from baseline | Track contact form submissions |
| **Mobile load time** | < 3 seconds | Lighthouse, WebPageTest |
| **Bounce rate** | < 40% on case studies | Google Analytics |
| **Navigation success rate** | > 90% | User testing, hotjar recordings |

### Technical Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **Lighthouse Performance** | > 95 | CI/CD integration |
| **Accessibility Score** | > 95 | axe DevTools, Lighthouse |
| **SEO Score** | 100 | Lighthouse, Search Console |
| **Build time** | < 30 seconds | CI/CD logs |
| **Content update time** | < 5 minutes | Documented workflow |

### Meta Metric
**The site itself is a case study of design thinking** — Portfolio demonstrates:
- User research application
- Problem-solving methodology
- Design system thinking
- Performance optimization
- Accessibility best practices

---

## Functional Requirements

### FR-1: Core Pages & Navigation
- **FR-1.1**: Homepage with clear value proposition (< 5 seconds to understand)
- **FR-1.2**: Work/Projects page with filterable case studies
- **FR-1.3**: About page with process/approach explanation
- **FR-1.4**: Contact/Resume access (max 2 clicks from any page)
- **FR-1.5**: Individual case study pages with consistent structure
- **FR-1.6**: Global navigation persistent across all pages

### FR-2: Case Study Structure (Critical for Recruiter Success)
Each project page must include (visible within 30 seconds):
- **FR-2.1**: Your role & responsibilities (above fold)
- **FR-2.2**: Problem statement (clear, concise)
- **FR-2.3**: Process overview (visual timeline/diagram)
- **FR-2.4**: Key outcomes/metrics (quantified when possible)
- **FR-2.5**: Visual artifacts (mockups, prototypes, deliverables)
- **FR-2.6**: Skills/tools used (tags/badges)

### FR-3: Content Management
- **FR-3.1**: Markdown-based content system (Astro Collections)
- **FR-3.2**: Frontmatter schema for consistent metadata
- **FR-3.3**: Image optimization pipeline (automatic WebP/AVIF)
- **FR-3.4**: Code syntax highlighting for technical content
- **FR-3.5**: Draft/published content states

### FR-4: Performance & Optimization
- **FR-4.1**: Static site generation (SSG) for all pages
- **FR-4.2**: Lazy loading for below-fold images
- **FR-4.3**: Critical CSS inlining
- **FR-4.4**: Font subsetting & preloading
- **FR-4.5**: Service worker for offline capability (progressive enhancement)

### FR-5: Responsive Design
- **FR-5.1**: Mobile-first approach (320px+)
- **FR-5.2**: Tablet optimization (768px+)
- **FR-5.3**: Desktop experience (1024px+)
- **FR-5.4**: Touch-friendly targets (44px minimum)
- **FR-5.5**: Readable typography (16px base, 1.5 line-height minimum)

### FR-6: Accessibility (WCAG 2.1 AA)
- **FR-6.1**: Semantic HTML structure
- **FR-6.2**: ARIA labels where appropriate
- **FR-6.3**: Keyboard navigation support
- **FR-6.4**: Color contrast ratio > 4.5:1
- **FR-6.5**: Focus indicators visible
- **FR-6.6**: Screen reader tested

---

## Non-Functional Requirements

### NFR-1: Maintainability (Critical Business Need)
- **NFR-1.1**: Low tech debt — Clean, documented code
- **NFR-1.2**: Component-driven architecture
- **NFR-1.3**: Clear file/folder structure
- **NFR-1.4**: Comprehensive inline documentation
- **NFR-1.5**: Automated testing where feasible
- **NFR-1.6**: Version-controlled design system

**Rationale**: Higher upfront effort acceptable for long-term sustainability

### NFR-2: Developer Experience
- **NFR-2.1**: Fast dev server (< 2s hot reload)
- **NFR-2.2**: TypeScript for type safety
- **NFR-2.3**: Prettier/ESLint for code consistency
- **NFR-2.4**: Clear README with setup instructions
- **NFR-2.5**: Git hooks for pre-commit checks

### NFR-3: Deployment & CI/CD
- **NFR-3.1**: Zero-downtime deployments
- **NFR-3.2**: Automated build on push to main
- **NFR-3.3**: Preview deployments for PRs
- **NFR-3.4**: Rollback capability
- **NFR-3.5**: Build status notifications

### NFR-4: SEO & Discoverability
- **NFR-4.1**: Preserve existing URL structure (301 redirects if changed)
- **NFR-4.2**: Semantic meta tags per page
- **NFR-4.3**: Open Graph & Twitter Card support
- **NFR-4.4**: Sitemap.xml generation
- **NFR-4.5**: robots.txt configuration
- **NFR-4.6**: Structured data (JSON-LD for projects)

### NFR-5: Analytics & Monitoring
- **NFR-5.1**: Google Analytics 4 integration
- **NFR-5.2**: Google Search Console monitoring
- **NFR-5.3**: Error tracking (optional: Sentry)
- **NFR-5.4**: Performance monitoring (Lighthouse CI)
- **NFR-5.5**: Privacy-compliant tracking (GDPR considerations)

---

## Technical Constraints

### TC-1: Technology Stack (Preserved from Main Branch)
- **Framework**: Astro 5.x (SSG)
- **UI Library**: React 18.x (minimal, for interactive components only)
- **Styling**: Tailwind CSS 3.x
- **TypeScript**: Strict mode
- **Icons**: Phosphor Icons (or similar)
- **Hosting**: GitHub Pages
- **Domain**: tien-thanh-hua.github.io

**Rationale**: Maintain stack familiarity; proven performance; zero hosting cost

### TC-2: Browser Support
- **Modern browsers**: Last 2 versions (Chrome, Firefox, Safari, Edge)
- **Mobile**: iOS Safari 14+, Chrome Android 90+
- **No IE11 support** (use modern CSS/JS freely)

### TC-3: File Size Budgets
- **Initial HTML**: < 50KB (gzipped)
- **CSS bundle**: < 30KB (gzipped)
- **JS bundle**: < 100KB (gzipped)
- **Images**: Optimized WebP/AVIF, lazy-loaded
- **Total page weight**: < 500KB (first load)

---

## Content Strategy Requirements

### CS-1: Tone & Voice
- **Professional yet personable** — Confidence without arrogance
- **Clear over clever** — Prioritize comprehension
- **Process-focused** — Show thinking, not just results
- **Evidence-based** — Data and outcomes over opinions

### CS-2: Case Study Template
Standardized structure for all projects:
1. **Hero** — Project title, role, timeline, company
2. **Context** — Problem, constraints, stakeholders (2-3 sentences)
3. **Challenge** — Specific problem statement
4. **Approach** — Process/methodology (visual preferred)
5. **Solution** — Key deliverables and decisions
6. **Impact** — Metrics, outcomes, learnings
7. **Artifacts** — Visuals, prototypes, links

### CS-3: Homepage Content
- **Above fold** — Name, role, 1-sentence value prop
- **Projects section** — 3-4 featured case studies (visual cards)
- **About preview** — 2-3 sentences on approach/philosophy
- **CTA** — Clear next action (View Work / Contact)

---

## Out of Scope (V1)

The following are explicitly **NOT** included in initial redesign:
- ❌ Blog/articles section (future enhancement)
- ❌ Dark mode toggle (can add later if brand allows)
- ❌ Interactive playground/experiments
- ❌ Multi-language support
- ❌ User accounts/authentication
- ❌ Comment system
- ❌ AI-powered features
- ❌ Video content (focus on images/text)

---

## Risks & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| SEO drop during migration | High | Medium | Zero-downtime deployment via branch strategy |
| Content migration time | Medium | High | Audit existing content; prioritize top 3-4 projects |
| Scope creep (perfectionism) | High | High | Define MVP clearly; ship iteratively |
| Accessibility gaps | High | Low | Automated testing + manual audit |
| Performance regression | Medium | Medium | Lighthouse CI in deployment pipeline |
| Browser compatibility issues | Low | Low | Test on BrowserStack/real devices |

---

## Acceptance Criteria

The redesign is **complete and shippable** when:

✅ All pages load in < 3 seconds on 3G mobile  
✅ Lighthouse scores: Performance 95+, Accessibility 95+, SEO 100  
✅ 5 users can find specific project info in < 30 seconds (usability test)  
✅ All URLs from old site redirect properly (if structure changes)  
✅ Content updates require < 5 minutes (add new project test)  
✅ Site passes WCAG 2.1 AA audit  
✅ No console errors in production build  
✅ Google Search Console shows no crawl errors  
✅ Design system documented (color, typography, components)  
✅ README includes clear setup/deployment instructions  

---

## Approval & Sign-off

| Role | Name | Date | Status |
|------|------|------|--------|
| Product Owner | Tien-Thanh Hua | 2025-11-04 | ✅ Approved |
| Designer | Tien-Thanh Hua | 2025-11-04 | ✅ Approved |
| Developer | Tien-Thanh Hua | 2025-11-04 | ✅ Approved |

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-04 | Tien-Thanh Hua | Initial requirements document |

