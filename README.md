# Javad Ghased

**Frontend Developer · Angular and Svelte** · Building for the web since 2019.

[Portfolio](https://djawadg.ir/) · [Resume / PDF download](https://djawadg.ir/resume/) · [LinkedIn](https://www.linkedin.com/in/javad-ghased/) · [Medium](https://medium.com/@ghased) · [Email](mailto:hi@djawadg.ir)

I build interfaces and the architecture behind them. My work spans Angular-to-Svelte migrations, domain-driven design, reactive state, and AI agents that connect real tools and workflows. I care about predictable code, fast pages, and fewer steps between an idea and a working product.

## Experience

- **Frontend Developer · OMPFinex · June 2022–present** — Gradual framework migration, domain boundaries, RxJS state management, and 200+ merge requests reviewed.
- **Frontend Developer · Iliasystem academy · August 2019–February 2022** — Custom build tools and rendering-performance improvements across 20+ personal and enterprise websites.
- **Independent work** — Full-stack products, AI-assisted workflows, and accessible interfaces.

## Selected projects

| Project | What it demonstrates | Explore |
| --- | --- | --- |
| **Layered → DDD** | Angular/Nx wallet features with facades, domain rules, DTO mapping, and checked dependency boundaries | [Demo repo](https://github.com/djawad98/angular-layered-to-ddd) · [Walkthrough](https://djawadg.ir/work/architecture-refactor/#walkthrough) |
| **Project Manhattan** | Gradual Angular-to-Svelte migration with Single-SPA microfrontends | [Repo](https://github.com/djawad98/medium-sspa) · [Walkthrough](https://djawadg.ir/work/project-manhattan/#walkthrough) |
| **Iconix** | Generate typed Svelte 5 components from SVG files; watch changes and keep exports in sync | [Repo](https://github.com/djawad98/iconix) · [Walkthrough](https://djawadg.ir/work/iconix/#walkthrough) |
| **AI SEO agent team** | PostgreSQL jobs and audit records, MySQL-compatible WordPress queries, and Telegram approvals | [Article](https://medium.com/@ghased/seo-agents-with-claude-agent-sdk-telegram-and-wordpress-af54f778539b) |
| **Hesabman** | Voice and chat for personal accounting, with editable transaction cards | [Live app](https://hesabman.pages.dev/) |
| **Jettrip** | Conversational hotel discovery with results on an interactive map | [Live app](https://jettrip2.pages.dev/) |
| **RxJS state management** | A small, framework-agnostic Redux-style store | [Article](https://medium.com/@ghased/you-do-not-need-complex-state-management-use-my-framework-agnostic-version-of-redux-5924730c0c79) |

[System One image app](https://github.com/djawad98/system-one-image-app) · [Walkthrough](https://djawadg.ir/work/system-one-image-app/#walkthrough)

## Tools I use

| Area | Tools |
| --- | --- |
| Interfaces | TypeScript, JavaScript, Angular, Svelte, React, Astro, CSS |
| Architecture & quality | Domain-driven design, Nx, RxJS, Single-SPA |
| Backend & delivery | Node.js, PostgreSQL, MySQL-compatible SQL, Docker, pnpm |
| AI & performance | Claude Agent SDK, MCP server development, n8n, SEO, Critical Rendering Path |

## Try the code

<details>
<summary><strong>Run the Angular/Nx wallet refactor</strong></summary>

Node 22.12+ or Node 24:

```sh
git clone https://github.com/djawad98/angular-layered-to-ddd.git
cd angular-layered-to-ddd
npm ci
npm run check
npm run demo
```

The demo loads **12,500 cents**, withdraws **2,500 cents**, then rejects an excessive withdrawal. Checks compile Angular templates, test behavior, and reject invalid library imports.

</details>

<details>
<summary><strong>Use a generated Iconix component</strong></summary>

Place `bell.svg` in Iconix’s `src/icons/` directory. The generator creates a typed Svelte 5 component:

```svelte
<script lang="ts">
  import { Bell } from '@omp/iconix';
</script>

<Bell width="32px" class="notification-icon" />
```

Use through a local workspace or package archive; Iconix is not published to npm. Svelte 5 is supported today; React, Angular, and Solid generators are planned. [Setup and checks](https://github.com/djawad98/iconix#readme).

</details>

Outside work: coffee, trying new tools, and building side projects with AI.
