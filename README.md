# TrueFit — Custom Blinds, Shades & Curtains

> A production-grade, full-featured ecommerce website for a window treatments business. Built as a Drupal 11 CMS reference architecture with AI-powered design tools, a portfolio manager, and an SDC + React component system.

![TrueFit Preview](docs/preview.png)

---

## 🌐 Live Demo

Open `public/index.html` directly in your browser — **no build step required** for the frontend prototype.

---

## ✨ Features

| Feature | Details |
|---|---|
| **6 full pages** | Home, Shop, Portfolio, AI Designer, Blog, Contact |
| **Ecommerce** | Product grid, filters, PDP modal, cart drawer, wishlist |
| **Portfolio manager** | 12 projects, live filter tabs by category/type |
| **AI Design Assistant** | Room photo upload → style analysis → product recommendations |
| **Product configurator** | Custom dimensions, fabric swatches, mount type, motor options |
| **Blog / Journal** | 6 articles with tags, excerpts, and imagery |
| **Contact & showrooms** | Consultation form, two showroom locations, trade account CTA |
| **Responsive** | Mobile-first, works across all screen sizes |
| **Accessible** | Semantic HTML, keyboard navigable, ARIA labels |

---

## 🏗 Architecture

This project is a **frontend prototype** of the full Drupal 11 site specification. It demonstrates:

```
truefit-blinds/
├── public/
│   └── index.html          # Full site — single-file HTML/CSS/JS prototype
├── docs/
│   ├── SITEMAP.md          # All 32 pages with URL hierarchy
│   ├── USER_FLOWS.md       # 3 primary user journeys
│   ├── DATA_MODELS.md      # Drupal content types & field definitions
│   ├── API.md              # 15 REST/JSON:API endpoints
│   ├── COMPONENTS.md       # 34-component inventory
│   └── TECH_STACK.md       # Full Drupal 11 stack recommendation
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── CONTRIBUTING.md
├── package.json
├── .gitignore
└── README.md
```

### Full Drupal 11 Stack (production build)

| Layer | Technology |
|---|---|
| **CMS** | Drupal 11 + PHP 8.3 + PostgreSQL 16 |
| **Ecommerce** | Drupal Commerce 3 + Stripe |
| **AI** | Drupal AI module + Anthropic Claude API |
| **Components** | Single Directory Components (SDC) built-in |
| **Frontend** | React 18 islands + Vite + Tailwind CSS 4 |
| **Search** | Algolia + Drupal Search API |
| **Cache** | Redis + Varnish + Cloudflare CDN |
| **Hosting** | Pantheon or Acquia Cloud |
| **Email** | SendGrid via Symfony Mailer |
| **Analytics** | GA4 + GTM via drupal/google_tag |

---

## 🚀 Quick Start

### Option 1 — Open directly (zero setup)

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/truefit-blinds.git
cd truefit-blinds

# Open in browser
open public/index.html          # macOS
start public/index.html         # Windows
xdg-open public/index.html      # Linux
```

### Option 2 — Local dev server (recommended)

Requires **Node.js 18+**

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/truefit-blinds.git
cd truefit-blinds

# Install dev dependencies
npm install

# Start local server with live reload
npm run dev
# → http://localhost:3000
```

### Option 3 — Static file server (production preview)

```bash
npm run preview
# → http://localhost:3000
```

---

## 📄 Pages

| Page | Route | Description |
|---|---|---|
| **Home** | `/` | Hero, categories, featured products, portfolio teaser, AI CTA, testimonials |
| **Shop** | `/shop` | Product grid with sidebar filters (category, price, opacity, room, material) |
| **Portfolio** | `/portfolio` | 12 projects, filterable by type, room, and treatment style |
| **AI Designer** | `/design-assistant` | Upload room photo → AI style match → personalized product recommendations |
| **Blog** | `/blog` | 6 editorial articles with tags and excerpts |
| **Contact** | `/contact` | Consultation form, showroom locations, trade account application |

---

## 🎨 Design System

### Typography
- **Display / Headlines** — [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) — luxury serif, weights 300–600
- **Body / UI** — [DM Sans](https://fonts.google.com/specimen/DM+Sans) — clean humanist sans, weights 300–500

### Colour Palette

| Token | Hex | Usage |
|---|---|---|
| `--warm-white` | `#FDFAF6` | Page background |
| `--cream` | `#F7F3EE` | Section backgrounds |
| `--sand` | `#EDE5D8` | Cards, imagery |
| `--tan` | `#C9B99A` | Secondary elements |
| `--bronze` | `#8B6F47` | Accents, links |
| `--espresso` | `#3D2B1F` | Primary dark |
| `--charcoal` | `#2A2420` | Body text |
| `--gold` | `#B8963E` | CTAs, highlights |
| `--sage` | `#7A8C6E` | Success states |
| `--dusty-rose` | `#C4917A` | Sale badges |

---

## 🤖 AI Features

The AI Design Assistant is simulated in this prototype. In the full Drupal 11 build, it connects to:

- **Drupal AI module** (`drupal/ai`) with Anthropic Claude provider plugin
- **Anthropic Claude API** (Vision + text completion) for room analysis
- **Custom REST endpoint** `POST /api/v1/ai/style-match` — accepts base64 image, returns product recommendations
- **Redis cache** — AI responses cached per image hash (TTL 7 days)

To wire up real AI in the prototype, replace `triggerAI()` in `index.html` with a `fetch()` call to your Drupal backend.

---

## 🧩 Component Inventory

34 components across 6 categories:

**Global / Layout (SDC)** — Global header, Mega menu, Footer, Cookie banner, Toast notification, Search overlay

**Homepage / Marketing** — Hero with video bg, AI CTA banner, Category tiles, Testimonials slider, Portfolio teaser grid, Trust badges strip, Email signup

**Product / Ecommerce (React)** — Product card, Facet filter panel, Sort/view toggle, Image gallery zoom, Fabric swatch picker, Dimension configurator, Price calculator, Add-to-cart button, Wishlist toggle, Cart drawer, Checkout stepper, Order confirmation, Sample request form

**Portfolio (SDC)** — Masonry grid, Filter tags, Before/after slider, PDF spec sheet download, Mood board builder, AI style match widget

**AI-powered (React + Drupal AI)** — AI chat bubble, Room photo upload, Room visualizer, AI recommendations list

**Content / Paragraphs** — Testimonial block, Feature list, FAQ accordion, Embed video, Comparison table, Location map, CTA banner

---

## 📊 Performance Targets

| Metric | Target |
|---|---|
| LCP | ≤ 2.5 s |
| INP | ≤ 200 ms |
| CLS | ≤ 0.1 |
| TTFB | ≤ 600 ms |
| Page weight (home) | ≤ 800 KB |
| JS bundle | ≤ 150 KB gzip |

---

## 🗺 SEO Structure

- **URL patterns**: `/shop/[cat]/[product-name]-[sku]`, `/portfolio/[style]/[project]`, `/blog/[year]/[slug]`
- **Meta tags**: Drupal Metatag module with token templates per content type
- **Structured data**: Product, BreadcrumbList, LocalBusiness, FAQPage, HowTo, Review schemas
- **Sitemap**: Auto-generated via `drupal/simple_sitemap`
- **Local SEO**: Programmatic city pages for 50+ Atlanta metro locations

---

## 🤝 Contributing

We welcome contributions! Please read [CONTRIBUTING.md](.github/CONTRIBUTING.md) before submitting a pull request.

### Areas for contribution

- [ ] Convert to a proper Drupal 11 theme with SDC components
- [ ] Implement the React islands (dimension configurator, cart, AI widget)
- [ ] Wire up Drupal Commerce 3 integration
- [ ] Add Algolia InstantSearch for product/portfolio search
- [ ] Build out the full checkout flow (Stripe integration)
- [ ] Add before/after slider to portfolio items
- [ ] Implement real Anthropic API calls in the AI Designer
- [ ] Add accessibility improvements (skip links, focus traps in modal)
- [ ] Write Cypress E2E tests for the 3 primary user journeys
- [ ] Add dark mode support

---

## 🐛 Reporting Issues

Use the GitHub Issues tab. Please include:
- Browser and version
- Steps to reproduce
- Screenshot if visual

---

## 📝 License

MIT License — free to use, modify, and distribute. See [LICENSE](LICENSE) for details.

---

## 👤 Author

Built by **TrueFit Blinds and Shades** as a reference implementation for the Drupal 11 ecommerce + AI architecture specification.

---

*Made with ☕ and Cormorant Garamond*
