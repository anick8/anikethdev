# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

Personal freelance developer website for **Aniketh A Keshava** — full-stack engineer (7+ yrs, MERN/mobile/AI-augmented). The site's job is to convert visitors into clients: showcase work, establish credibility, and make it easy to get in touch.

**Primary goals (in priority order):**
1. Fast load + great Lighthouse / Core Web Vitals scores.
2. SEO-ready (this is a lead-gen site — discoverability matters).
3. Clear conversion path: hero → proof → contact.
4. Easy to update (new projects, testimonials) without touching layout code.

## Tech Stack

Frontend-only static site — no backend, no database. Content lives in local data files; the contact form posts to a third-party form service.

- **Framework:** React (Vite) + JavaScript (JSX)
- **Styling:** Tailwind CSS
- **Routing:** React Router
- **Content:** local JS data files (and/or Markdown) — no CMS, no DB
- **Contact form:** third-party service (Formspree / Web3Forms / Getform) — no server code
- **Deployment:** Railway, Netlify, or Vercel (static hosting)
- **Package manager:** npm

> Why no backend: a portfolio is essentially read-only to visitors. The only piece that needs server logic is the contact form, and a form service handles that without running a server or database. If a real need appears later (admin dashboard, blog with comments, storing submissions), add a serverless function or backend then — not pre-emptively.

## Repository Layout

\`\`\`
/
├── src/
│   ├── components/      # reusable UI components
│   ├── pages/          # route-level components (Home, Work, Contact)
│   ├── sections/       # homepage sections (Hero, Projects, Testimonials, Contact)
│   ├── data/           # projects.js, testimonials.js — site content
│   ├── lib/            # helpers
│   ├── hooks/          # custom React hooks
│   ├── App.jsx
│   └── main.jsx
├── public/             # static assets, og images, robots.txt, sitemap.xml
├── index.html
└── CLAUDE.md
\`\`\`

## Commands

\`\`\`bash
npm install
npm run dev          # vite dev server (http://localhost:5173)
npm run build        # production build — MUST pass before deploy
npm run preview      # serve production build locally
npm run lint         # eslint
\`\`\`

Before considering any task done: run \`lint\` and \`build\`. Both must pass.

## Conventions

**React**
- Functional components with hooks only — no class components.
- One component per file; named exports for components.
- Document component props with JSDoc \`@param\` annotations and/or \`prop-types\` so intent is clear without type checking.
- Split homepage into \`sections/\` (Hero, Projects, Testimonials, Contact); compose them in the page.
- Co-locate component-specific helpers; promote to \`lib/\` only when reused.
- Mobile-first: build the small-screen layout first, then add \`md:\`/\`lg:\` overrides.

**Styling**
- Tailwind utility classes inline. No inline \`style={}\` except for genuinely dynamic values.
- Extract repeated class strings into a component, not a global CSS class.

**JavaScript**
- Modern ES modules (\`import\`/\`export\`), \`const\`/\`let\` — never \`var\`.
- Since there's no compiler safety net: guard against undefined/null before access, and keep functions small and predictable.
- Use JSDoc on non-trivial functions to document expected inputs/outputs.

**Content / data**
- Projects and testimonials live in \`src/data/\` — never hardcoded into JSX.
- Each entry typed loosely via a documented shape (JSDoc) so new entries stay consistent.
- Adding a project = adding an object to the data array, not editing layout components.

## Contact Form

- Posts to a third-party form service (Formspree / Web3Forms / Getform) via their endpoint — no backend.
- Keep the service endpoint/key in an env var (\`VITE_FORM_ENDPOINT\`), not hardcoded.
- Validate inputs client-side (required fields, email format) and show clear success/error states.
- Add a honeypot field for basic spam protection.
- This is the site's core conversion action — keep it reliable and obvious.

## SEO & Performance (non-negotiable for this site)

- This is an SPA — handle meta tags per route (react-helmet-async or equivalent). If SEO proves hard to get right client-side, raise SSR/Next.js as an option before shipping.
- Ship a real \`sitemap.xml\` and \`robots.txt\` in \`public/\`.
- Optimise and lazy-load images; provide width/height and meaningful \`alt\`.
- Generate an OG image for link sharing.
- Code-split routes with \`React.lazy\` + \`Suspense\`.
- Keep the bundle lean — ask before adding heavy dependencies.

## Accessibility

- Semantic HTML (\`<nav>\`, \`<main>\`, \`<section>\`, \`<button>\` vs \`<a>\`).
- All interactive elements keyboard-reachable with visible focus states.
- Color contrast meets WCAG AA.
- Forms have associated labels and clear error states.

## Git Conventions

- Conventional commits: \`feat:\`, \`fix:\`, \`chore:\`, \`style:\`, \`refactor:\`, \`docs:\`.
- Small, focused commits — one logical change each.
- Never commit \`.env\`, \`node_modules\`, or build output.

## Do / Don't

**Do**
- Ask before adding a new dependency — keep the bundle lean.
- Match the existing pattern in neighboring files before introducing a new one.
- Run lint + build before declaring work complete.

**Don't**
- Don't add a backend, database, or server — this is a static site by design. If a real need appears, propose a serverless function first and confirm before building.
- Don't add TypeScript — this is a JavaScript project by choice.
- Don't introduce a new styling system (CSS-in-JS, etc.) — Tailwind only.
- Don't hardcode content that belongs in \`src/data/\`.
- Don't leave \`console.log\` or commented-out code in committed files.
