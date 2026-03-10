# CLAUDE.md - Aptiva Labs Peru

## Project Overview

**Aptiva Labs Peru** is a single-page marketing website for a Peruvian research peptide supplier. The entire frontend application is a self-contained React/TypeScript component packaged in `website_code.zip`.

- **Language:** Spanish (es-ES) — targeting the South American market
- **Type:** Static SPA (Single-Page Application) — no backend, no database
- **Purpose:** Product showcase for 5 research peptide products with educational content, certificates of analysis, injection guides, and WhatsApp/Instagram CTAs

---

## Repository Structure

```
aptivalabperu/
├── CLAUDE.md               # This file
└── website_code.zip        # Entire application source (492KB)
    └── remixed-00c15aa6.tsx  # Single-file React component (~977 lines)
```

There is no `package.json`, build config, or separate asset files — everything, including images, is embedded in the single TSX file.

---

## Technology Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Framework   | React (functional components, hooks)|
| Language    | TypeScript / TSX                    |
| Styling     | Inline CSS-in-JS (no library)       |
| State       | React `useState` / `useEffect`      |
| Images      | Base64-encoded data URIs in-file    |
| Fonts       | Google Fonts API (loaded via `<style>`) |
| Deployment  | Drop-in component for any React app |

**No dependencies beyond React/ReactDOM are required.**

---

## Source File: `remixed-00c15aa6.tsx`

### Top-Level Structure

```
Imports / types
Constants (base64 images)
Data arrays
  └── products[]       — 5 product definitions
  └── details{}        — per-product detail content
  └── certData{}       — certificate of analysis data
Component definitions
  ├── AptivaLogo        — brand logo (base64 image)
  ├── VialSVG           — product vial SVG with per-product theming
  ├── CheckIcon         — reusable check SVG icon
  ├── CertModal         — Certificate of Analysis modal
  ├── CertPickerModal   — modal to select which product's cert to view
  ├── InjectionGuideSVG — SVG diagram for injection instructions
  ├── PeptideModal      — tabbed modal with full product details
  ├── TermsModal        — legal/terms and conditions modal
  └── AptivaLabsWebsite — default export, root component
```

### Products

| Slug              | Name                     | Category   | Color   |
|-------------------|--------------------------|------------|---------|
| `wolverine`       | BPC-157 + TB-500         | Recovery   | #3a9aaa |
| `retatrutide`     | Retatrutide              | Metabolic  | #e07b39 |
| `ghk-cu`          | GHK-CU                   | Skin       | #a07adb |
| `bpc-157`         | BPC-157                  | Recovery   | #3a9aaa |
| `semax`           | Semax                    | Cognitive  | #4aaa6a |

### State Variables (in `AptivaLabsWebsite`)

| Variable         | Type    | Purpose                                  |
|------------------|---------|------------------------------------------|
| `openModal`      | string  | Which product's detail modal is open     |
| `menuOpen`       | boolean | Mobile hamburger menu state              |
| `openCert`       | string  | Which product's cert modal is open       |
| `certPickerOpen` | boolean | Certificate picker modal visibility      |
| `termsOpen`      | boolean | Terms & conditions modal visibility      |
| `loaded`         | boolean | Initial fade-in animation trigger        |

### Navigation Anchors

Smooth-scroll navigation targets inside the single page:

- `#productos` — Products section
- `#ciencia` — Why it works / science section
- `#nosotros` — About us section
- `#prod-recuperacion` — Recovery products
- `#prod-metabolico` — Metabolic products
- `#prod-cognitivo` — Cognitive products

---

## Coding Conventions

### Naming
- **Components:** PascalCase (`CertModal`, `PeptideModal`)
- **Functions/variables:** camelCase (`openModal`, `menuOpen`)
- **Image constants:** UPPER_SNAKE_CASE (`LOGO_B64`, `VIAL_IMG_BPC`)

### Styling
- All styles are inline style objects with camelCase properties
- **Primary color:** `#3a9aaa` (teal)
- **Dark background:** `#0a1a2a`
- **Light background:** `#fafcfd`
- CSS animations (`fadeUp`, `float`, `pulse`, `shimmer`, `scrollX`) are injected via a `<style>` tag inside the component

### Component Patterns
- All components are functional with hooks
- Modal visibility is controlled from root state and passed down as props
- Product theming is driven by the `color` property on each product object
- Image assets are base64 data URIs embedded directly in the source

### Content
- All user-facing text is in **Spanish**
- Educational/medical disclaimers are included for every product
- Each product has: benefits list, dosing schedule, side effects, injection guide, storage info, FAQs

---

## External Integrations

| Service      | URL / Usage                                              |
|--------------|----------------------------------------------------------|
| WhatsApp     | `https://wa.me/51963344043` (CTA contact button)         |
| Instagram    | `https://www.instagram.com/aptiva.labs/` (social link)  |
| Google Fonts | Loaded via `<style>` tag in component                    |

---

## Development Workflow

### Working with the Source

Since the project ships as a zip file, the typical workflow is:

```bash
# Extract to work on the source
unzip website_code.zip -d src/

# Edit the TSX file
# (all changes go into remixed-00c15aa6.tsx or rename it)

# Re-package for delivery
zip website_code.zip src/remixed-00c15aa6.tsx
```

### Integrating into a React App

The component is a standard default export. To use it:

```tsx
import AptivaLabsWebsite from './remixed-00c15aa6';

function App() {
  return <AptivaLabsWebsite />;
}
```

Minimum dependencies required:
```json
{
  "dependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "@types/react": "^18.0.0"
  }
}
```

### Refactoring Guidance

If splitting the monolithic file:
1. Extract data (`products`, `details`, `certData`) into `/src/data/`
2. Extract each component into `/src/components/`
3. Move base64 image constants to `/src/assets/`
4. Create a shared `theme.ts` for colors/styles

---

## Git Setup

| Item         | Value                                                                        |
|--------------|------------------------------------------------------------------------------|
| Remote       | `http://local_proxy@127.0.0.1:34831/git/ALCHEMISTMAK/aptivalabperu`         |
| Main branch  | `master`                                                                     |
| Dev prefix   | `claude/` branches for AI-assisted development                               |

### Branch Convention

AI development branches follow the pattern:
```
claude/<task-description>-<session-id>
```

Always push to the designated `claude/` branch and never directly to `master` without explicit permission.

---

## What This Project Does NOT Have

- No backend or API server
- No database or data persistence
- No test suite (unit, integration, or E2E)
- No build pipeline (Webpack, Vite, etc.) — component must be integrated externally
- No CI/CD configuration
- No environment variables or `.env` files
- No CSS Modules, Tailwind, or styled-components
- No accessibility audit (aria labels minimal)
- No i18n framework (content is hardcoded in Spanish)

---

## AI Assistant Guidelines

- **Do not refactor** the monolithic structure unless explicitly asked — the single-file design is intentional for portability
- **Content is in Spanish** — maintain Spanish when editing any user-facing strings
- **Inline styles only** — do not introduce CSS files or CSS-in-JS libraries without discussion
- **No new dependencies** — the component is dependency-free by design (beyond React)
- **Medical disclaimers** — always preserve the research-only disclaimers on all product content
- **Base64 images** — do not replace with external URLs unless the deployment environment guarantees asset availability
- **Color theming** — use the product's `color` property for consistent per-product theming; do not hardcode colors for individual products
- When adding a new product, follow the existing shape of entries in `products[]`, `details{}`, and `certData{}`
