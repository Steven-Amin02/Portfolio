# Steven Amin — Developer Portfolio

Personal software engineering portfolio for **Steven Amin** (`Steven Amin Ramzy Nashed`), Software Engineer and Backend & Full-Stack .NET Developer based in Cairo, Egypt.

Live site: **[https://stevenamin.me](https://stevenamin.me)**

---

## Overview

A single-page React + Vite portfolio engineered with a default Light Editorial theme (plus user-togglable Dark Mode), static HTML pre-rendering at build time for SEO crawlers and fast First Contentful Paint, custom architecture diagrams, and automated GitHub Pages deployment.

### Key Highlights

- **Build-Time Pre-Rendering ([postbuild.mjs](scripts/postbuild.mjs)):** Renders `<App />` to static HTML via Vite SSR (`renderToString`) into `dist/index.html`, updates `sitemap.xml` `<lastmod>`, and mirrors a clean build into `docs/`.
- **Theme System (Light Default + Dark Toggle):** Inline FOUC-prevention script in [index.html](index.html) combined with CSS custom properties in [styles.css](src/styles.css) defaults first-time visitors to Light Mode (`#F8F9FC`) and persists explicit user toggles via `localStorage`.
- **SEO & Structured Data:** Includes canonical metadata, Open Graph / Twitter cards (`public/og-card.jpg`), `robots.txt`, image-annotated `sitemap.xml`, and Schema.org `@graph` JSON-LD (`Person`, `WebSite`, `ProfilePage`, `ItemList`, `FAQPage`).
- **Accessible Interactive UI:** Keyboard skip-to-content link, rAF-throttled scroll-spy navigation, `prefers-reduced-motion`-aware smooth scrolling ([scrollUtils.js](src/utils/scrollUtils.js)) and hero parallax, accessible project detail modals, filterable skills and projects grids, and expandable credentials.

---

## Sections & Navigation

The page follows a structured narrative mapped to the navigation bar (`About | Experience | Projects | Skills | Education | Contact`):

1. **Hero (`#home`)** — Professional positioning, short introduction, WebP portrait cutout, dual-degree & NBE/DEPI highlights, and quick actions.
2. **About (`#about`)** — Bento grid covering engineering focus, dual-degree academic status (Ain Shams University & University of East London, expected 2027), NBE deployment internship exposure, and summary metrics.
3. **Experience (`#experience`)** — Industry internship and structured training timeline (National Bank of Egypt, DEPI, Sprints).
4. **Projects (`#projects`)** — Filterable showcase (`All Projects`, `.NET & Backend`, `UiPath RPA`, `AI, ML & Mobility`, `Frontend & Web`) with interactive detail modals, GitHub repository links, and live deployment previews.
5. **Technical Skills & Focus (`#skills`, `#services`)** — Domain-filterable technology matrix and capability cards linked to filtered project views.
6. **Education, Scholarships & Certifications (`#education`, `#certifications`)** — Undergraduate dual-degree progress, scholarships, and a curated credentials view expandable to all 15 records.
7. **FAQ & Contact (`#faq`, `#contact`)** — Accordion aligned with Schema.org `FAQPage`, one-click email copy, and inquiry form with `mailto:`, Gmail Web, and clipboard fallbacks.

---

## Featured & Selected Projects

| Project | Stack / Domain | Status | Links |
| --- | --- | --- | --- |
| **MoveMint — Sustainable Mobility Platform** | Flutter, Routing, PostgreSQL/PostGIS (Planned) | Graduation Project (Deloitte-Sponsored, In Progress) | — |
| **Sany3y — Service Marketplace Platform** | ASP.NET Core 8 MVC, EF Core, SQL Server | Completed | [Live Preview](https://sany3y-web.vercel.app/) · [GitHub](https://github.com/Steven-Amin02/Sany3y) |
| **SMAS — Social Media Automation System** | UiPath Studio, Orchestrator Queues, Dispatcher–Performer | Completed | [GitHub](https://github.com/Steven-Amin02/Social-Media-Automation-System-SMAS-) |
| **AMS — Airline Management System** | ASP.NET Core 8 MVC, Identity, SQL Server, AR/EN Localization | Completed | [Live Preview](https://airline-management-system-ams-o95n.vercel.app/) · [GitHub](https://github.com/Steven-Amin02/Airline-Management-System-AMS-) |
| **Smart Phone Price Predictor** | Python, scikit-learn, Pandas, NumPy, Streamlit | Completed | [GitHub](https://github.com/Steven-Amin02/Smart-phones-prices) |
| **Route Posts — Social Media Web App** | React 19, TypeScript, Tailwind CSS 4, HeroUI, Axios | Completed | [Live Preview](https://social-media-olive-kappa.vercel.app/) · [GitHub](https://github.com/Steven-Amin02/Route-posts-Assignment2/tree/main/Route-posts) |
| **ExoVista — NASA Space Apps Challenge** | JavaScript, HTML5 Canvas, CSS Animations | Completed | [GitHub](https://github.com/Steven-Amin02/ExoVista) |
| **MagniSnap — Intelligent Scissors Tool** | C#, WinForms, Dijkstra's Algorithm | Completed | [GitHub](https://github.com/Steven-Amin02/MagniSnap-Algorithm) |
| **AI Accessibility Assistant** | Python, NLP, Computer Vision, Speech Synthesis | Vodafone AI Hackathon Prototype | — |

---

## Tech Stack

- **UI Framework:** React 18 (`react`, `react-dom`)
- **Build & Tooling:** Vite 5 (`@vitejs/plugin-react`), Node.js SSR pre-render script (`scripts/postbuild.mjs`), Sharp (image optimization)
- **Styling & Icons:** Modular Vanilla CSS (`src/styles.css`) with design tokens, `lucide-react`
- **CI/CD & Hosting:** GitHub Actions (`.github/workflows/deploy.yml`) deploying `./dist` to GitHub Pages with custom domain `stevenamin.me`

---

## Project Structure

```text
.
├── .github/workflows/
│   └── deploy.yml              # Split build & deploy GitHub Pages workflow
├── public/
│   ├── diagrams/               # Custom SVG architecture diagrams
│   ├── CNAME                   # Custom domain record (stevenamin.me)
│   ├── robots.txt              # Crawler directives & sitemap reference
│   ├── site.webmanifest        # PWA manifest & icon definitions
│   ├── sitemap.xml             # Page & image sitemap template
│   └── *.webp, *.png, *.jpg    # Optimized portraits, banners, OG card & favicons
├── scripts/
│   └── postbuild.mjs           # SSR pre-renderer, sitemap date stamp & docs sync
├── src/
│   ├── components/
│   │   ├── About.jsx
│   │   ├── DiscussionCTA.jsx
│   │   ├── FAQ.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── MarqueeTicker.jsx
│   │   ├── Navbar.jsx
│   │   ├── Projects.jsx
│   │   ├── Services.jsx
│   │   ├── Skills.jsx
│   │   ├── Testimonials.jsx
│   │   └── Timeline.jsx        # ExperienceSection & EducationAndCertifications
│   ├── data/
│   │   └── portfolioData.js    # Centralized profile, skills, projects & credentials data
│   ├── utils/
│   │   └── scrollUtils.js      # Eased smooth scrolling with user-input cancellation
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── index.html                  # HTML shell, theme bootstrap, meta tags & JSON-LD
├── package.json
└── vite.config.js
```

---

## Local Development

### Prerequisites

- Node.js 20+
- npm

### Commands

```bash
# Install dependencies
npm install

# Start Vite development server (http://localhost:3000)
npm run dev

# Build bundle, pre-render static HTML into dist/, update sitemap, and sync docs/
npm run build

# Preview production build locally
npm run preview
```

---

## Deployment

Pushes to `main` (or manual `workflow_dispatch` triggers) run [.github/workflows/deploy.yml](.github/workflows/deploy.yml):

1. **`build` job:** Checks out the repo, installs dependencies with `npm ci`, runs `npm run build`, verifies `./dist/index.html`, configures GitHub Pages, and uploads `./dist` via `actions/upload-pages-artifact@v5`.
2. **`deploy` job (`needs: build`):** Deploys the committed `github-pages` artifact using `actions/deploy-pages@v5`.

---

## Contact

- **Website:** [https://stevenamin.me](https://stevenamin.me)
- **Email:** [stevenameen02@gmail.com](mailto:stevenameen02@gmail.com)
- **LinkedIn:** [linkedin.com/in/steven-amin02](https://linkedin.com/in/steven-amin02)
- **GitHub:** [github.com/Steven-Amin02](https://github.com/Steven-Amin02)
