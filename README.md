# Demy Landing

[English](./README.md) | [Español](./README.es.md)

![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000)

The public website for **Demy**, Nistra's multiplatform academy-management product. It introduces the product, explains how it works, presents pricing and the team, and gives academies a direct path to get in touch.

## Experience

- Responsive desktop and mobile layouts.
- English and Spanish content with an in-page language selector.
- Product features, workflow, testimonials, pricing, FAQ, team, and contact sections.
- Accessible navigation, mobile menu, modals, and interactive cards.
- Vite development workflow with Tailwind CSS styling.

## Product preview

![Demy landing page hero in English](./docs/screenshots/hero-desktop.png)

<table>
  <tr>
    <td><img src="./docs/screenshots/features-desktop.png" alt="Demy feature overview" /></td>
    <td><img src="./docs/screenshots/pricing-desktop.png" alt="Demy pricing plans" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="./docs/screenshots/hero-mobile.png" alt="Demy mobile landing page" width="320" /></td>
  </tr>
</table>

## Run locally

### Requirements

- Node.js 20+
- npm

```bash
npm ci
npm run dev
```

Vite prints the local development URL. To test from another device on the same network:

```bash
npm run dev -- --host 0.0.0.0
```

## Production build

```bash
npm run build
npm run preview
```

The production output is written to `dist/`.

## Project structure

```text
src/
├── assets/       # Product imagery, logos, and icons
├── css/          # Global styles and section components
├── js/           # UI behavior and i18n helpers
└── locales/      # English and Spanish content
```

## Demy ecosystem

- [Backend API](https://github.com/nistrahq/demy-api)
- [Administrator app](https://github.com/nistrahq/demy-admins)
- [Teacher app](https://github.com/nistrahq/demy-teachers)
- [Student app](https://github.com/nistrahq/demy-students)

Explore the complete product through the [Nistra organization profile](https://github.com/nistrahq).
