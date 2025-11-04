# Testing & Quality Assurance Document

**Project**: tien-thanh-hua.github.io Redesign  
**Date**: November 4, 2025  
**Branch**: redesign-2025  
**Status**: Planning Phase

---

## Testing Philosophy

### Core Principle: "Test What Matters to Users"

Focus testing efforts on **user-facing functionality** and **business-critical paths**, not implementation details.

**Key Risks to Test For:**
1. **Recruiter can't find information** (navigation, IA)
2. **Content doesn't load** (performance, images)
3. **Site breaks on recruiter's device** (responsive, browser compat)
4. **Accessibility barriers** (screen readers, keyboard)
5. **SEO penalties** (broken links, missing meta tags)

---

## Testing Strategy Overview

### Testing Pyramid for Static Portfolio Site

```
        ┌──────────────┐
        │   Manual     │  ← User testing, visual QA
        │   Testing    │     (Low frequency, high value)
        ├──────────────┤
        │  Integration │  ← Lighthouse CI, E2E tests
        │   Testing    │     (Medium frequency, medium value)
        ├──────────────┤
        │     Unit     │  ← Component tests, utils
        │   Testing    │     (High frequency, low value for static site)
        └──────────────┘
```

**Rationale for Portfolio Site:**
- Static content = fewer integration points
- Most bugs will be visual/UX (caught by manual testing)
- Performance/accessibility = automated in CI
- Limited JS = fewer unit test opportunities

**Testing Budget:**
- 60% Manual/usability testing
- 30% Automated integration (Lighthouse, E2E)
- 10% Unit tests (critical utilities only)

---

## Test Types & Approach

### 1. Functional Testing

#### 1.1 Navigation Testing

**Goal**: Verify recruiters can reach key information in < 3 clicks.

| Test Case | Steps | Expected Result | Priority |
|-----------|-------|-----------------|----------|
| **TC-NAV-001**: Navigate to work page | 1. Load homepage<br>2. Click "Work" in nav | Work index page loads | P0 |
| **TC-NAV-002**: Access case study | 1. On work page<br>2. Click project card | Case study page loads | P0 |
| **TC-NAV-003**: Return to homepage | 1. On any page<br>2. Click logo/name | Homepage loads | P0 |
| **TC-NAV-004**: Open resume | 1. Click "Resume" link | PDF opens in new tab | P1 |
| **TC-NAV-005**: Mobile menu | 1. On mobile<br>2. Tap hamburger<br>3. Tap menu item | Menu opens, navigates, closes | P0 |
| **TC-NAV-006**: Keyboard navigation | 1. Tab through all links<br>2. Enter to activate | All links reachable, functional | P1 |

#### 1.2 Content Display Testing

| Test Case | Steps | Expected Result | Priority |
|-----------|-------|-----------------|----------|
| **TC-CONTENT-001**: Case study loads | 1. Navigate to case study | All sections render correctly | P0 |
| **TC-CONTENT-002**: Images load | 1. View page with images | All images load, no broken links | P0 |
| **TC-CONTENT-003**: Tags display | 1. View project card | Skills/tags visible and readable | P1 |
| **TC-CONTENT-004**: External links | 1. Click external links | Opens in new tab with rel="noopener" | P1 |
| **TC-CONTENT-005**: Markdown rendering | 1. View case study content | Headings, lists, code formatted correctly | P1 |

#### 1.3 Form Testing (if contact form exists)

| Test Case | Steps | Expected Result | Priority |
|-----------|-------|-----------------|----------|
| **TC-FORM-001**: Submit valid form | 1. Fill all fields<br>2. Submit | Success message, email sent | P0 |
| **TC-FORM-002**: Validation errors | 1. Submit empty form | Error messages display | P1 |
| **TC-FORM-003**: Email validation | 1. Enter invalid email<br>2. Submit | Email format error shown | P1 |

### 2. Visual/UI Testing

#### 2.1 Responsive Design Testing

**Devices to Test:**

| Device | Viewport | Browser | Priority |
|--------|----------|---------|----------|
| iPhone 12 Pro | 390x844 | Safari | P0 |
| iPhone SE | 375x667 | Safari | P1 |
| Samsung Galaxy S21 | 360x800 | Chrome | P1 |
| iPad Air | 820x1180 | Safari | P1 |
| iPad Pro 12.9" | 1024x1366 | Safari | P1 |
| MacBook Air | 1440x900 | Chrome | P0 |
| MacBook Pro 16" | 1728x1117 | Safari | P1 |
| Desktop 1080p | 1920x1080 | Chrome | P0 |
| Desktop 4K | 3840x2160 | Chrome | P2 |

**Test Checklist per Breakpoint:**
- [ ] All content visible (no overflow/cutoff)
- [ ] Typography readable (not too small/large)
- [ ] Touch targets min 44x44px (mobile)
- [ ] Images scale appropriately
- [ ] Navigation accessible (hamburger works on mobile)
- [ ] Cards/grids reflow correctly
- [ ] Whitespace looks intentional (not cramped/sparse)

#### 2.2 Visual Regression Testing

**Approach**: Baseline screenshots → Compare after changes

**Tools**:
- **Playwright** (automated screenshots)
- **Percy** or **Chromatic** (visual diff service)

**Critical Pages to Snapshot:**
- Homepage (desktop, tablet, mobile)
- Work index (desktop, mobile)
- Case study (desktop, mobile)
- About page (desktop, mobile)

**Trigger**: Run visual diff on every PR to main branch

#### 2.3 Cross-Browser Testing

**Browsers to Test:**

| Browser | Version | OS | Priority |
|---------|---------|----|----|
| Chrome | Latest | Windows | P0 |
| Chrome | Latest | macOS | P0 |
| Safari | Latest | macOS | P0 |
| Safari | Latest | iOS | P0 |
| Firefox | Latest | Windows | P1 |
| Edge | Latest | Windows | P1 |
| Chrome Android | Latest | Android | P1 |

**Test Checklist:**
- [ ] Layout renders correctly
- [ ] Fonts load (or fallback appropriately)
- [ ] Images display
- [ ] Animations work (or degrade gracefully)
- [ ] No console errors
- [ ] Dark mode toggle works (if applicable)

**Tools**:
- **BrowserStack** (free for open source) or
- **LambdaTest** (manual testing) or
- **Local VMs** (for Windows/Linux)

### 3. Performance Testing

#### 3.1 Lighthouse CI (Automated)

**Run on**: Every commit to redesign-2025 branch, every PR

**Minimum Scores:**
- Performance: **95+**
- Accessibility: **95+**
- Best Practices: **95+**
- SEO: **100**

**Setup**:
```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [push, pull_request]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run build
      - uses: treosh/lighthouse-ci-action@v9
        with:
          urls: |
            http://localhost:4321
            http://localhost:4321/work
            http://localhost:4321/work/foodaily
          uploadArtifacts: true
```

**Fail Build If:**
- Performance < 90
- Accessibility < 95
- SEO < 100

#### 3.2 Load Time Testing

**Target Metrics** (measured on 3G connection):

| Metric | Target | Measurement Tool |
|--------|--------|------------------|
| First Contentful Paint (FCP) | < 1.5s | Lighthouse |
| Largest Contentful Paint (LCP) | < 2.5s | Lighthouse |
| Time to Interactive (TTI) | < 3.0s | Lighthouse |
| Total Blocking Time (TBT) | < 200ms | Lighthouse |
| Cumulative Layout Shift (CLS) | < 0.1 | Lighthouse |
| Total Page Weight | < 500KB | DevTools Network tab |

**Test Scenarios:**
- Homepage (first visit, no cache)
- Homepage (repeat visit, cached)
- Case study page (image-heavy)
- Work index (multiple cards)

**Tools**:
- **WebPageTest** (3G, 4G profiles)
- **Chrome DevTools** (Network throttling)
- **Lighthouse** (Simulated throttling)

#### 3.3 Image Optimization Testing

**Checklist:**
- [ ] All images converted to WebP (with JPEG/PNG fallback)
- [ ] Lazy loading enabled (`loading="lazy"`)
- [ ] Responsive images (`srcset` with multiple sizes)
- [ ] Proper aspect ratios (no CLS)
- [ ] Alt text present for all content images
- [ ] Blur-up placeholders (optional enhancement)

**Validation**:
```bash
# Check image formats in build
ls -lh dist/assets/**/*.{webp,jpg,png}

# Verify lazy loading in HTML
grep 'loading="lazy"' dist/**/*.html
```

### 4. Accessibility Testing

#### 4.1 Automated Accessibility Audits

**Tools:**
- **axe DevTools** (Chrome extension) - Run on every page
- **Lighthouse Accessibility** - CI integration
- **WAVE** (web accessibility evaluation tool)

**Test Checklist:**
- [ ] No critical errors (fail build)
- [ ] No serious errors (fail build)
- [ ] Review moderate/minor warnings (fix when feasible)

#### 4.2 Manual Accessibility Testing

**Keyboard Navigation**:
| Test | Steps | Expected Result |
|------|-------|-----------------|
| Tab order | Tab through entire page | Logical order, all interactive elements reachable |
| Focus indicators | Tab to each element | Visible focus ring on all elements |
| Skip link | Tab once on page load | "Skip to content" link appears |
| Modal/menu | Open, Escape key | Closes, focus returns to trigger |
| Form fields | Tab to input, type, submit | Labels read, validation works |

**Screen Reader Testing** (NVDA/VoiceOver):
| Test | Steps | Expected Result |
|------|-------|-----------------|
| Heading structure | Navigate by headings | Logical hierarchy, no skipped levels |
| Landmark navigation | Navigate by landmarks | Header, nav, main, footer identifiable |
| Image alt text | Navigate images | Content images have descriptive alt |
| Link text | Navigate links | Links have descriptive text (no "click here") |
| Form labels | Navigate form | All inputs have associated labels |
| Dynamic content | Trigger content change | Live region announces change |

**Tools**:
- **NVDA** (Windows, free)
- **VoiceOver** (macOS, built-in)
- **JAWS** (Windows, trial available)

#### 4.3 Color Contrast Testing

**Process:**
1. Use **Stark plugin** (Figma) during design
2. Use **axe DevTools** during development
3. Manually test with **Contrast Checker** for edge cases

**Requirements:**
- Normal text (< 18px): 7:1 contrast (AAA target)
- Large text (≥ 18px): 4.5:1 contrast (AA minimum)
- UI components: 3:1 contrast (AA minimum)

### 5. SEO Testing

#### 5.1 Technical SEO Checklist

| Test | How to Verify | Priority |
|------|---------------|----------|
| **Title tags** | View source, check `<title>` unique per page | P0 |
| **Meta descriptions** | View source, check `<meta name="description">` | P0 |
| **Heading hierarchy** | Check H1 (one per page), H2-H6 logical | P0 |
| **Canonical URLs** | Check `<link rel="canonical">` present | P1 |
| **Sitemap.xml** | Visit `/sitemap.xml`, validate structure | P0 |
| **Robots.txt** | Visit `/robots.txt`, verify not blocking pages | P0 |
| **404 page** | Visit non-existent URL, check custom 404 | P1 |
| **301 redirects** | Test old URLs redirect to new (if applicable) | P0 |
| **Open Graph tags** | View source, check `og:title`, `og:image`, etc. | P1 |
| **Structured data** | Use Google Rich Results Test | P1 |
| **Mobile-friendly** | Use Google Mobile-Friendly Test | P0 |
| **Page speed** | Use PageSpeed Insights | P0 |

#### 5.2 Content SEO Review

**Per Page Checklist:**
- [ ] Unique, descriptive title (50-60 characters)
- [ ] Compelling meta description (150-160 characters)
- [ ] One H1 per page (contains primary keyword)
- [ ] Headings use semantic hierarchy
- [ ] Images have alt text (descriptive, not keyword-stuffed)
- [ ] Internal links use descriptive anchor text
- [ ] URLs are human-readable (no `/post?id=123`)

**Tools:**
- **Google Search Console** (post-launch monitoring)
- **Ahrefs Webmaster Tools** (free, detailed SEO audit)

#### 5.3 URL Preservation Testing (Critical for Migration)

**Test Plan:**
1. **Inventory old URLs**:
   ```bash
   # Extract URLs from current sitemap
   curl https://tien-thanh-hua.github.io/sitemap.xml > old-sitemap.xml
   ```

2. **Compare with new URLs**:
   - Map old → new URL structure
   - Document any changes

3. **Set up redirects** (if needed):
   ```javascript
   // astro.config.mjs
   export default defineConfig({
     redirects: {
       '/old-path': '/new-path',
       '/old-path/[slug]': '/new-path/[slug]'
     }
   })
   ```

4. **Test redirects**:
   ```bash
   # Test HTTP status codes
   curl -I https://tien-thanh-hua.github.io/old-path
   # Should return: HTTP/1.1 301 Moved Permanently
   # Location: https://tien-thanh-hua.github.io/new-path
   ```

### 6. Usability Testing

#### 6.1 Recruiter Task Testing (Most Critical)

**Participants**: 5 users (mix of recruiters, designers, developers)

**Test Scenario**:
> "You're a hiring manager looking for a UX/UI designer with frontend skills. You've landed on this portfolio. Your goal is to decide within 2 minutes if this candidate is worth interviewing."

**Tasks**:
| Task | Success Criteria | Time Limit |
|------|------------------|------------|
| **Task 1**: What does this person do? | Can state role (UX/UI + Frontend) | 10 seconds |
| **Task 2**: Find a project showing UX process | Navigates to case study, identifies process section | 30 seconds |
| **Task 3**: What tools/skills do they have? | Finds skills list or project tags | 20 seconds |
| **Task 4**: Contact this person | Finds email/contact form | 15 seconds |
| **Task 5**: View their resume | Opens resume PDF | 10 seconds |

**Metrics to Track**:
- Success rate (% completing task)
- Time on task
- Errors (wrong clicks, back button usage)
- Satisfaction rating (1-5 scale)
- Verbalized frustrations

**Questions After Tasks**:
1. What stood out to you about this portfolio?
2. What would you want to see that's missing?
3. How would you describe this person's skills?
4. Would you reach out for an interview? Why/why not?
5. On mobile (if tested): Was anything difficult to use?

**Tools**:
- **Zoom** (remote testing, screen recording)
- **UserTesting.com** (unmoderated tests)
- **Lookback.io** (moderated tests)
- **Simple screen recording** (Loom, QuickTime)

#### 6.2 Five-Second Test

**Goal**: Test first impression and information scent.

**Process**:
1. Show homepage for 5 seconds
2. Hide screen
3. Ask: "What do you remember? What does this person do?"

**Success**: User can state role/value prop in own words

**Tools**:
- **UsabilityHub** (free five-second tests)
- **Optimal Workshop**

#### 6.3 Navigation Tree Testing

**Goal**: Validate information architecture before building.

**Process**:
1. Present site structure as text outline
2. Ask users to find information (e.g., "Where would you find skills?")
3. Track path taken and success rate

**Example Tree**:
```
Home
├── Work
│   ├── FoodAIly
│   ├── PetPa
│   └── [Other projects]
├── About
│   └── [Process, skills, bio]
├── Contact
└── Resume (external)
```

**Tools**:
- **Optimal Workshop TreeJack**
- **UsabilityHub**

### 7. Content Quality Testing

#### 7.1 Readability Testing

**Target**: Grade 8-10 reading level (recruiter-friendly)

**Tools**:
- **Hemingway Editor** (highlights complex sentences)
- **Readable.com** (Flesch-Kincaid score)

**Test All**:
- Homepage copy
- About page
- Case study introductions
- Meta descriptions

**Checklist**:
- [ ] Short sentences (< 20 words average)
- [ ] Active voice preferred
- [ ] Simple words (avoid jargon without definition)
- [ ] Scannable (subheadings, bullets, whitespace)

#### 7.2 Content Completeness Review

**Per Case Study**:
- [ ] Role clearly stated (above fold)
- [ ] Problem/context explained (2-3 sentences)
- [ ] Process shown (not just final designs)
- [ ] Outcomes quantified (when possible)
- [ ] Skills/tools tagged
- [ ] Images have captions (where needed for context)
- [ ] Grammar/spelling checked (Grammarly)
- [ ] Links work (internal and external)

### 8. Security Testing (Minimal for Static Site)

#### 8.1 Basic Security Checklist

| Test | How to Verify | Priority |
|------|---------------|----------|
| **HTTPS enabled** | Visit site, check for lock icon | P0 |
| **No mixed content** | Check console for warnings | P0 |
| **External links** | Use `rel="noopener noreferrer"` | P1 |
| **No exposed secrets** | Search code for API keys, tokens | P0 |
| **Dependency vulnerabilities** | Run `npm audit` | P1 |
| **CSP headers** (optional) | Check response headers | P2 |

**Tools**:
- **npm audit** (dependency vulnerabilities)
- **GitHub Dependabot** (automated alerts)
- **SecurityHeaders.com** (header scanning)

---

## Test Execution Plan

### Pre-Development Testing

**Phase 1: Design Validation** (Before coding starts)
- [ ] Five-second test (homepage mockup)
- [ ] Tree testing (IA validation)
- [ ] Content readability (Hemingway)
- [ ] Color contrast audit (Stark plugin)

### During Development Testing

**Phase 2: Continuous Testing** (As features are built)
- [ ] Lighthouse CI on every commit
- [ ] Manual testing on local dev (Chrome DevTools)
- [ ] Accessibility audit (axe DevTools) per component
- [ ] Visual regression (Percy) on PR

### Pre-Launch Testing

**Phase 3: Comprehensive QA** (Before merging to main)
- [ ] Full functional test suite (all TCs in section 1)
- [ ] Cross-browser testing (BrowserStack)
- [ ] Responsive testing (all breakpoints)
- [ ] Usability testing (5 participants)
- [ ] Performance audit (WebPageTest)
- [ ] SEO audit (full checklist)
- [ ] Accessibility audit (NVDA + VoiceOver)
- [ ] Content review (all pages)
- [ ] URL redirect testing (if URLs changed)

### Post-Launch Testing

**Phase 4: Monitoring** (First 2 weeks after launch)
- [ ] Google Search Console (crawl errors)
- [ ] Google Analytics (traffic patterns, bounce rate)
- [ ] Real User Monitoring (Core Web Vitals)
- [ ] Feedback form responses
- [ ] Hotjar recordings (user behavior)

**Weekly Check (First Month)**:
- Search Console: Any new errors?
- Analytics: Bounce rate < 40%?
- Performance: LCP still < 2.5s?
- Accessibility: Any user complaints?

---

## Bug Tracking & Prioritization

### Severity Levels

| Severity | Definition | Example | Response Time |
|----------|------------|---------|---------------|
| **P0 - Critical** | Site unusable or major functionality broken | Navigation doesn't work, all images 404 | Fix immediately |
| **P1 - High** | Core feature broken, workaround exists | Contact form fails, resume link broken | Fix within 24h |
| **P2 - Medium** | Minor feature broken, cosmetic issue | Footer links wrong, image alt text missing | Fix within week |
| **P3 - Low** | Enhancement, nice-to-have | Animation stutters slightly, text could be clearer | Backlog |

### Bug Report Template

```markdown
### Bug Title
[Clear, concise description]

**Severity**: P0/P1/P2/P3

**Environment**:
- Browser: [Chrome 118, Safari 17, etc.]
- OS: [macOS 14, Windows 11, iOS 17]
- Device: [MacBook Pro, iPhone 12, etc.]
- Viewport: [1920x1080, 390x844, etc.]

**Steps to Reproduce**:
1. Go to [URL]
2. Click on [element]
3. Observe [issue]

**Expected Result**:
[What should happen]

**Actual Result**:
[What actually happens]

**Screenshot/Video**:
[Attach if applicable]

**Console Errors**:
[Paste any errors from DevTools console]
```

---

## Test Automation Setup

### Recommended Tools & Setup

```bash
# Install testing dependencies
npm install -D \
  playwright \
  @playwright/test \
  @axe-core/playwright \
  lighthouse \
  @lhci/cli
```

### Playwright E2E Test Example

```javascript
// tests/navigation.spec.js
import { test, expect } from '@playwright/test';

test.describe('Navigation', () => {
  test('should navigate to work page', async ({ page }) => {
    await page.goto('/');
    await page.click('nav a:has-text("Work")');
    await expect(page).toHaveURL(/\/work/);
    await expect(page.locator('h1')).toContainText('Work');
  });

  test('should navigate to case study', async ({ page }) => {
    await page.goto('/work');
    await page.click('article:first-child a');
    await expect(page.locator('h1')).toBeVisible();
  });

  test('should have accessible navigation', async ({ page }) => {
    await page.goto('/');
    
    // Tab to first nav link
    await page.keyboard.press('Tab');
    const focusedElement = await page.locator(':focus');
    await expect(focusedElement).toHaveAttribute('href');
  });
});
```

### Accessibility Test Example

```javascript
// tests/accessibility.spec.js
import { test, expect } from '@playwright/test';
import { injectAxe, checkA11y } from '@axe-core/playwright';

test.describe('Accessibility', () => {
  test('homepage should have no accessibility violations', async ({ page }) => {
    await page.goto('/');
    await injectAxe(page);
    await checkA11y(page, null, {
      detailedReport: true,
      detailedReportOptions: { html: true }
    });
  });

  test('case study should have no accessibility violations', async ({ page }) => {
    await page.goto('/work/foodaily');
    await injectAxe(page);
    await checkA11y(page);
  });
});
```

---

## Testing Checklist (Master)

### Design Phase
- [ ] Five-second test completed (n=5)
- [ ] Tree testing completed (n=10)
- [ ] Color contrast verified (all text > 7:1)
- [ ] Component states designed (hover, focus, active)
- [ ] Mobile designs finalized
- [ ] Content readability scored (Hemingway < Grade 10)

### Development Phase
- [ ] Lighthouse CI set up in GitHub Actions
- [ ] Playwright tests written for critical paths
- [ ] Accessibility tests automated (axe-core)
- [ ] Visual regression tests configured (Percy/Chromatic)
- [ ] Manual testing checklist followed per PR

### Pre-Launch Phase
- [ ] All P0/P1 bugs fixed
- [ ] Cross-browser testing completed (5 browsers)
- [ ] Responsive testing completed (9 devices)
- [ ] Usability testing completed (5 participants)
- [ ] Performance targets met (Lighthouse > 95)
- [ ] SEO checklist completed (100%)
- [ ] Accessibility audit passed (WCAG AA)
- [ ] Content review completed (all pages)
- [ ] URL redirects tested (if applicable)
- [ ] Stakeholder approval obtained

### Post-Launch Phase
- [ ] Google Search Console configured
- [ ] Google Analytics tracking verified
- [ ] Week 1 monitoring report reviewed
- [ ] Week 2 monitoring report reviewed
- [ ] Month 1 post-mortem completed

---

## Definition of Done

A feature/page is **"done"** when:

1. ✅ Functionally complete per requirements
2. ✅ Passes automated tests (Lighthouse, axe, Playwright)
3. ✅ Manually tested on 3 browsers + 3 devices
4. ✅ Accessibility audit passed (no critical/serious issues)
5. ✅ Performance budget met (LCP < 2.5s)
6. ✅ Content reviewed (spelling, grammar, accuracy)
7. ✅ Visually matches design (within reason)
8. ✅ Peer reviewed (code quality)
9. ✅ Documented (if needed for maintenance)
10. ✅ Deployed to production

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-04 | Tien-Thanh Hua | Initial testing document |

