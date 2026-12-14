# João Pedro Cardozo

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img src="./assets/hero-light.svg" width="1100" alt="jpcardozx — Backend Engineer · C#/.NET · PostgreSQL · TypeScript" />
  </picture>
</p>

<p align="center">
  <a href="https://consultingarco.com/jpcardozx"><b>Portfolio</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/arco-agency"><b>Arco on GitHub</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://consultingarco.com/contato"><b>Contact</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-building%20skillchain-0F766E?style=flat-square&labelColor=1F2937" alt="Status: building skillchain" />
  <img src="https://img.shields.io/github/actions/workflow/status/arco-agency/skillchain/ci.yml?branch=main&style=flat-square&label=skillchain%20CI" alt="skillchain CI status" />
  <img src="https://img.shields.io/github/license/arco-agency/skillchain?style=flat-square&label=license" alt="skillchain license" />
</p>

Backend engineer in Rio de Janeiro. I work on APIs, data and delivery systems in **C#/.NET** and **PostgreSQL**, and on web products with **TypeScript**, Next.js, technical SEO and GEO. I also build CI/CD gates, distributed runners and coding-agent harnesses, and maintain [skillchain](https://github.com/arco-agency/skillchain) at [@arco-agency](https://github.com/arco-agency), a CLI that audits Agent Skills and MCP servers before a coding agent loads them.

Recent backend work includes ASP.NET Core services on .NET 11 with OpenAPI contracts, health checks and queue consumers backed by PostgreSQL fencing and a dead-letter queue; PostgreSQL migrations with row-level security and schema/parity gates; and TypeScript/Bun CLIs with strict types, offline scanners and deterministic lockfiles. I also use Go, Rust and Zig for lower-level tools, and previously worked on enterprise .NET integrations and a production real-estate platform.

## CI/CD & agent harnesses

For delivery, I build CI/CD gates and runners rather than only pipeline YAML: hermetic typecheck/build/test steps, TypeScript 7 and .NET/Roslyn checks, parallel jobs, contract gates between TypeScript and C#, and distributed workers on Cloudflare Workers, Durable Objects, Queues and D1.

For coding agents, I work on the harness layer: skill routing and catalogs, hooks and permission boundaries, MCP server configuration, subagent delegation, session and handoff tooling, and isolated worktrees, maintained across Codex, Claude Code and OpenCode.

## Technical SEO & GEO

I treat technical SEO and GEO as engineering constraints tested in CI, not post-launch clean-up. Crawlability gates run against the plain HTTP response with JavaScript disabled, checking status codes and soft 404s, canonical URLs, titles and descriptions, a semantic H1, internal links, JSON-LD and sitemaps. I also build Search Console URL Inspection audits with explicit denominators, production smoke tests for sitemap and robots, and structured-data and `llms.txt` coverage for AI answer engines.

## Selected work

| Project | What it does | Stack |
|---|---|---|
| **[skillchain](https://github.com/arco-agency/skillchain)** | Audits Agent Skills and MCP servers before a coding agent loads them: spec checks, security scanning, token budgets, a deterministic `skills.lock.json` and drift verification. Runs offline and exits non-zero on findings, so it works as a CI gate. | TypeScript · Bun |
| **[Seyro](https://concursos.consultingarco.com)** | Study workspace for Brazilian public exams: edital-driven study plans, lessons, questions and review, with an immutable history of attempts. | Next.js · TypeScript · PostgreSQL |
| **[ARCO](https://consultingarco.com)** | Web applications, landing pages and lead capture for small and mid-sized businesses, with crawlability and indexation gates in CI. | Next.js · TypeScript · PostgreSQL · GSC |
| **[skills](https://github.com/arco-agency/skills)** | A small, curated set of Agent Skills, validated and locked with skillchain. | Agent Skills |

## Toolbox

<p>
  <img src="https://img.shields.io/badge/C%23%2F.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#/.NET" />
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <br />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Zig-F7A41D?style=flat-square&logo=zig&logoColor=black" alt="Zig" />
  <img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white" alt="Bun" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
</p>

<sub>Also working with: GitHub Actions · Cloudflare Workers/Durable Objects · Google Search Console · GA4 · JSON-LD</sub>
