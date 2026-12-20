# Pedro Pizzi - Portfolio

Personal portfolio of Pedro Pizzi, a full-stack software engineer working with financial systems, distributed back ends and applied AI.

Live site: https://www.pedropizzi.com

## What is in it

- About me, work experience and tech stack
- Projects, including GenGuardian (LLM-based DDoS detection, my bachelor's thesis)
- Research and engineering write-ups
- Certificates
- Resume page
- Available in English, Portuguese, Spanish and French

## Tech stack

- React 19 and TypeScript, built with Vite
- Tailwind CSS v4 for styling
- React Router v7 for client-side routing
- Framer Motion for animations
- i18next with browser language detection (en, pt, es, fr)
- Deployed on Vercel, with Vercel Analytics for page views

## How it works

- Content lives in the locale JSON files (src/locale), not in the components, so every language shares the same pages.
- The build runs a prerender step after the Vite build, so pages ship as static HTML.
- vercel.json rewrites non-asset paths to index.html so routes keep working on refresh.

## Running locally

```bash
npm install
npm run dev
```

Other scripts:

- `npm run build`: type-check, production build and prerender
- `npm run lint`: ESLint
- `npm run preview`: serve the production build locally

There is no test runner configured yet.

## Contact

- LinkedIn: https://www.linkedin.com/in/pedrocarneiropizzi/
- GitHub: https://github.com/P3dream
