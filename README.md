# Noah Owen — Portfolio

Personal portfolio focused on technical support engineering, enterprise SaaS, identity and access management, Linux, Docker, APIs, and automation.

My work connects customer support, systems administration, and engineering: investigating complex issues, finding root causes, and communicating clear solutions.

[LinkedIn](https://www.linkedin.com/in/nowen99/) · [GitHub](https://github.com/Nowen99) · [Email](mailto:noahpowen@gmail.com)

## What you'll find

- Professional experience across enterprise software support and IT operations.
- A featured Kubernetes troubleshooting lab and historical Active Directory and Microsoft Sentinel learning labs.
- Visible certifications with concise coverage summaries, plus an expandable list of tools.
- Existing LinkedIn recommendations displayed directly, with full text available in native disclosures.
- A service industry background, continued learning in IT, and life outside work: Brazilian Jiu-Jitsu, family, fatherhood, and chess.

## Built with

Static HTML, CSS, and JavaScript, hosted on Cloudflare Pages. The design uses off-white and white surfaces, navy text, restrained teal accents, and DM Sans.

- **BrowserSync** for local development and live reload.

The site has no framework or production build requirement. It includes responsive layouts, keyboard focus styles, a skip link, and reduced-motion support. DM Sans loads from Google Fonts with a local sans-serif fallback. All content, navigation, and native disclosures remain available without external browser libraries.

## Local development and preview

Install Node.js LTS (including npm), then run these commands from the repository directory:

```powershell
npm ci
npm run dev
```

Open http://localhost:3000 in your browser. BrowserSync watches HTML, CSS, and JavaScript: saving HTML or JavaScript reloads the page, while CSS changes are injected automatically. Keep the terminal running during iteration; press Ctrl+C to stop it. Run `npm ci` on initial setup or after dependencies change, not before every preview.

The preview server binds to localhost only. It does not deploy anything or open a public tunnel. BrowserSync is a development dependency; the production website still requires no Node runtime or build step. DM Sans loads from Google Fonts; there are no browser JavaScript dependencies.

For visual changes, check desktop and mobile browser layouts, keyboard navigation, and reduced motion before approval. Use browser responsive mode to check narrow screens and the existing 1000px, 760px, and 430px breakpoints.

## Git review and Cloudflare Pages deployment

- `main` is the production branch. Work on a separate `codex/<descriptive-name>` feature branch for each reviewable change.
- Iterate locally, preview, request refinements, and review the diff before publication.
- No branch is pushed, no pull request is merged, and no deployment is initiated without explicit user approval for that action.
- After approval to push, publish the feature branch to `Nowen99/nowen-portfolio` and open a pull request targeting `main`. Cloudflare may create a hosted preview on branch pushes if preview deployments are enabled.
- After explicit approval to merge, merge the pull request into `main`. The existing Cloudflare Pages Git integration should then deploy production automatically; check the deployment result before calling it published.

Keep Cloudflare's framework preset as `None`, the build command empty, and the output directory at the repository root (`/`). Adding local npm tooling does not require a production build. In the Cloudflare dashboard, verify that the production branch is `main` and check preview-branch settings; these account-side settings are not recorded in this repository.

See [AGENTS.md](AGENTS.md) for the project standards and approval boundaries.

## Branding and interaction

- Off-white background: `#F8F9F7`; white surfaces: `#FFFFFF`
- Navy text: `#172B3A`; teal accent: `#467D79`; neutral sections: `#E5EBE8`
- DM Sans with a sans-serif fallback
- Responsive navigation with keyboard access, Escape to close, and accurate ARIA state
- A muted blue About section (`#234D65`) and native disclosure for tools and certifications
- Reduced-motion support, visible keyboard focus, and no framework or production build

## Resume and content

The resume PDF stays outside the repository and website. The hero and contact sections use email links to request a copy directly. Do not add the private PDF to public site assets without Noah's explicit approval.

Only completed labs and coursework appear in the project grid. Kubernetes, Active Directory, and Microsoft Sentinel retain their existing repository links; CS50 exercises are not part of the portfolio showcase. Recommendations use the existing quotations, names, relationships, and dates from the original site. Excerpts appear directly on the page; longer recommendations include native disclosures for the full text.

## Project documentation

Project cards currently provide overviews; detailed case studies will be added as they are ready. Professional examples are kept sanitized and non-confidential.
