# Project Notes for Agents

This is a dependency-free static Netlify site. The application lives in `index.html` and contains the markup, styles, and browser-side JavaScript in one file.

## Architecture

- `index.html` renders the full Nepali literature app.
- There is no build step, package manager configuration, framework, database, or serverless function layer.
- Literature data is stored in in-page JavaScript arrays because the current experience is static and does not require persistence.

## Coding Conventions

- Keep user-facing Nepali text in Devanagari.
- Preserve the single-file structure unless a change introduces enough complexity to justify separating CSS or JavaScript.
- Avoid adding build tooling unless the requested feature specifically needs it.
- Do not introduce local JSON persistence for durable user data. If future changes require persistence, use Netlify platform primitives and the relevant Netlify database or blobs skill.

## Deployment

Netlify can deploy this repository as a static site from the repository root. No build command is required.

