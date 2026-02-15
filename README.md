## vCard — Personal Portfolio (Vite + React)

A lightweight personal vCard/portfolio built with Vite and React. Includes components for a header, navbar, cards, and a simple routing setup.

## Features
- Fast development with Vite and HMR
- Component-based React UI (cards, navbar, sidebar)
- Simple routing and pages (About, Blog, Portfolio, Resume, Contact)
- PWA-ready: `site.webmanifest` and `robots.txt` included

## Tech Stack
- React
- Vite
- Plain CSS (project styles in `src`)

## Prerequisites
- Node.js (16+ recommended)
- npm or Yarn

## Setup
1. Install dependencies

```bash
npm install
```

2. Start development server

```bash
npm run dev
```

3. Build for production

```bash
npm run build
```

4. Preview production build locally

```bash
npm run preview
```

## Deployment
This project is compatible with static-hosting providers (Netlify, Vercel, GitHub Pages). Typical steps:

- Build: `npm run build`
- Upload the `dist/` folder or connect the repo to your provider and use the build command above.

Notes for deployment:
- `robots.txt` is present at project root allowing crawlers. Update if you need to restrict crawling.
- `site.webmanifest` is linked from `index.html`. Replace placeholder `icons` with real image files at `/src/assets/images/` (e.g. `icon-192.png`, `icon-512.png`).
- Update the `title`, `meta description`, and `author` in `index.html` to your name and description.

## PWA & Manifest
- `site.webmanifest` contains `name`, `short_name`, `description`, `start_url`, `display`, and icon references. Ensure the icon paths exist and are included in the build.

## Customization
- Replace placeholder text "Your Name" in `index.html` and `site.webmanifest`.
- Provide favicon and PWA icons in `src/assets/images/`.

## Contributing
Feel free to open issues or submit pull requests.

## License
This project does not include a license file. Add one if you plan to publish under a specific license.

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript and enable type-aware lint rules. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
