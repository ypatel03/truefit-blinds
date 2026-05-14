# Contributing to TrueFit Blinds and Shades

Thank you for your interest in contributing! This is an open-source reference implementation of a Drupal 11 ecommerce site for window treatments.

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/truefit-blinds.git
   ```
3. **Create a branch** for your feature or fix:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-description
   ```

## Development Setup

```bash
npm install
npm run dev      # starts live-reload server at localhost:3000
```

## Contribution Areas

### 🟢 Good first issues
- Fix typos or improve copy in `public/index.html`
- Improve mobile responsiveness (test on 375px width)
- Add missing ARIA labels for accessibility
- Add a loading skeleton for product cards

### 🟡 Intermediate
- Convert product data to a separate `data/products.json` file loaded via `fetch()`
- Add a working search overlay with real-time filtering
- Implement the before/after image slider in the portfolio
- Add smooth page transition animations

### 🔴 Advanced
- Convert to a proper Drupal 11 SDC theme
- Implement React islands (cart, configurator, AI widget)
- Wire up Stripe.js for the checkout flow
- Add Cypress E2E tests for the 3 user journeys
- Integrate real Anthropic API for AI Designer

## Pull Request Guidelines

- **One feature per PR** — keep changes focused
- **Test in Chrome, Firefox, and Safari** before submitting
- **Update the README** if you add new functionality
- **Write a clear PR description** — what changed and why

## Code Style

- 2-space indentation in HTML/CSS/JS
- CSS custom properties for all colors (no hardcoded hex in new code)
- Semantic HTML elements (`<nav>`, `<section>`, `<article>`, `<aside>`)
- No external dependencies beyond what's already loaded (Google Fonts)

## Commit Message Format

```
type: short description (max 72 chars)

Optional longer description explaining the why.
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
```
feat: add before/after slider to portfolio items
fix: correct mobile nav overlap on iOS Safari
docs: add Drupal Commerce setup instructions
```

## Reporting Bugs

Please use the GitHub Issues tab with the **Bug Report** template. Include:
- Browser name and version
- Device / screen size
- Clear steps to reproduce
- Screenshot or screen recording if visual

## Feature Requests

Use the GitHub Issues tab with the **Feature Request** template. Tell us:
- What problem it solves
- Who benefits
- How you'd implement it (optional but helpful)

## Code of Conduct

Be kind, constructive, and respectful. We welcome contributors of all skill levels.

---

Questions? Open a Discussion on GitHub or email hello@truefitblinds.com
