# Shibbir Ahmed

> **Senior Full-Stack & AI Engineer** from Bangladesh, building software professionally since 2019.
>
> Senior Full-Stack Software Engineer building scalable web applications and backend systems, now focused on AI engineering with LLMs, RAG, and vector search.

[Website](https://shibbir.me) · [GitHub](https://github.com/shibbirweb) · [LinkedIn](https://www.linkedin.com/in/shibbirweb/) · [Facebook](https://www.facebook.com/shibbirweb) · [Codepen](https://codepen.io/shibbirweb) · [X](https://x.com/shibbirweb) · [npm](https://www.npmjs.com/~shibbirweb) · [Unsplash](https://unsplash.com/@shibbirweb)

## About me

- **Craft:** I turn complex problems into simple, maintainable software that teams can confidently build on for years.
- **Range:** 7+ years building production software across healthcare, e-commerce, SaaS, and the public sector.
- **Now:** Currently exploring AI agents, RAG, MCP, and developer tooling for AI-assisted software engineering.
- **End to end:** I take products from idea to production, owning architecture, APIs, and deployment while exploring self-hosting in my homelab.

## Experience

| Period | Role | Company |
| --- | --- | --- |
| Oct 2024 - Present | Senior Software Engineer (leading a two-person team) | [RoBenDevs](https://robendevs.com) |
| Mar 2023 - Oct 2024 | Senior Full Stack Developer (promoted from Full Stack Developer) | [Media365 Limited](https://media365.com.bd) |
| Oct 2018 - Feb 2023 | Senior Software Engineer (promoted from Intern, Junior Developer, Full Stack Developer) | [MAXSOP](https://www.maxsop.com) |

**RoBenDevs**

- Integrated 2 US congressional delivery systems (federal and state) routing constituent messages to legislators.
- Built an in-app Claude assistant on a custom MCP server (7 legislator-data tools), plus 4 MCP developer tools.
- Designed the Action Center subsystem end to end: 13 database tables, REST APIs and the full admin UI.
- Sped up mass email 8x with a queue-based pipeline that recovers automatically.
- Resolved 300+ production bugs from Sentry, including congressional delivery failures across 3 services.
- Hardened public flows with Twilio SMS OTP, OAuth2, reCAPTCHA and SQL-injection fixes.
- Named Top Performer twice (Feb 2025, Jul 2025).

**Media365 Limited**

- Promoted to Senior within 11 months; named Best Web Engineer (Aug 2023).
- Shipped Nuxt.js apps for healthcare users: DocTime (telehealth PWA) and Doctor PRO (prescription writing).
- Built RateHammer, a buy-now, pay-later gateway with WooCommerce integration and JavaScript SDKs.
- Set team UI standards and built reusable component libraries, cutting regression bugs and build time.

**MAXSOP**

- Shipped Laravel and Vue.js apps end to end, from requirements to production.
- Built Oporajito, an exam platform, owning its frontend, REST API, Android app and SSLCommerz payments.

**Education:** B.Sc. (Honours) in Mathematics, National University (2019).

## Skills

- **AI Engineering:** LLMs, AI Agents, MCP, RAG, Claude, OpenAI, Ollama, Embeddings, Vector Search, Qdrant, OpenClaw, n8n
- **Languages:** TypeScript, JavaScript, PHP, Kotlin, Java
- **Frontend:** React, Next.js, Vue.js, Nuxt.js, Tailwind CSS, Vite
- **Backend:** Laravel, Node.js, Express.js, REST APIs, WordPress
- **Data:** PostgreSQL, MySQL, SQLite, Redis, Prisma, Firebase
- **Infrastructure:** Docker, Linux, Nginx, Caddy, Cloudflare, Proxmox, CI/CD
- **Tooling & mobile:** Git, GitHub, GitHub Actions, Android Studio

## Open source

**Packages & Plugins**

- [MCP DB Read-Only](https://github.com/shibbirweb/mcp-db-read-only): A Model Context Protocol server that lets AI assistants like Claude query MySQL, MariaDB, PostgreSQL, SQLite, SQL Server, ClickHouse, MongoDB, Redis and Elasticsearch/OpenSearch safely, with read-only access enforced both by query validation and at the database level, plus named profiles for switching databases without a restart.
- [Split Plan](https://github.com/shibbirweb/split-plan-skill): An Agent Skill for Claude Code, Codex, Cursor, Copilot, Gemini CLI and OpenCode that plans a task too big for one session as a README plus short part files, runs each part in a fresh session that writes its results and a handoff back to the plan, and can chain every part automatically as an advisor.
- [Flow Trace](https://github.com/shibbirweb/flow-trace-skill): An Agent Skill for Claude Code, Codex, Cursor, Copilot, Gemini CLI and OpenCode that turns "how does this request work?" into an animated, step-through page: one hop per file, the real code with the executing lines highlighted, plain-language notes, and a validator that checks every referenced file and line.
- [Refactor Compare](https://github.com/shibbirweb/refactor-compare-skill): An Agent Skill for Claude Code, Codex, Cursor, Copilot, Gemini CLI and OpenCode that builds an interactive before and after page for a refactor: pick a real example, step through the old and new code side by side, and see which lines run, what the diff added or removed, and how the values change.
- [Architecture Diagram](https://github.com/shibbirweb/architecture-diagram-skill): An Agent Skill for Claude Code, Codex, Cursor, Copilot, Gemini CLI and OpenCode that draws cloud style architecture diagrams: dashed containers, coloured icon tiles, dotted labelled arrows and a legend, with an interactive mode that animates each flow end to end and a validator that checks every arrow, label and container.
- [Extra Cursor Caret Height](https://github.com/shibbirweb/vs-code-extra-cursor-caret-height): A Visual Studio Code extension that adds configurable extra height to the cursor caret, making it easier to track the caret while editing.
- [CKEditor 5 Image Remove Callback](https://github.com/shibbirweb/ckeditor5-image-remove-event-callback-plugin): A CKEditor 5 plugin that exposes an event callback when an image is removed from the editor, so applications can react (e.g. clean up uploaded files).
- [Advanced Laravel Vue Paginate](https://github.com/shibbirweb/advanced-laravel-vue-paginate): A Vue.js pagination component that renders Laravel paginator responses out of the box, with a customizable, ready-to-use paginate UI.
- [Shibbir CLI](https://github.com/shibbirweb/shibbir-cli): A Node.js command-line tool bundling helpful commands to run on your machine, packaging frequently used developer workflows.

**Hobby Projects**

- [DBTableSketch](https://github.com/shibbirweb/dbtablesketch): An open source, self-hostable database diagram tool, in early development: design a schema by drawing tables and relationships on a canvas or by writing DBML, with both kept in sync, on a Rust core compiled to WebAssembly and a Svelte 5 app that runs in the browser or on your own server.
- [SendMock](https://github.com/shibbirweb/sendmock): A local stand-in for the email, SMS, push notification and payment services an app talks to while you build and test it: the app sends over SMTP or the same Twilio, SendGrid, Stripe or FCM APIs it already uses, and SendMock keeps every message in a web UI, pulls out codes and links for tests, and sends realistic webhooks back, with a REST API, CLI and MCP server for AI agents.
- [Nibtree](https://github.com/shibbirweb/nibtree): A native desktop Git client for macOS, Windows and Linux with a 3-way merge tool, multi-folder workspaces, tabs, blame and history, plus a panel to run and watch AI coding agents such as Claude Code and Codex side by side in their own worktrees, built on Rust (Tauri 2) and Svelte 5 so it starts fast and stays light on memory.
- [On Air Record](https://github.com/shibbirweb/on-air-record): A cross-platform audio broadcast and DVR service in Rust with a React control room UI: it captures a microphone on the host, streams it live to any browser on the local network, records continuously to disk, and lets you scrub back to any moment on a CCTV-style timeline.
- [Al-Quran Quote](https://github.com/shibbirweb/rainmeter-skin-al-quran-quote): A Rainmeter desktop skin for Windows that displays Al-Quran verses with their reference on a customizable panel, working offline from bundled verse data with optional live fetching from the quran.com API.
- [Cloudflare DNS & Server Manager](https://github.com/shibbirweb/dns-manager): A Laravel and React (Inertia) control panel to manage remote servers over SSH with an in-browser terminal, provision sites, issue WordPress magic-login tokens, and manage Cloudflare DNS records.

## Writing

First-person stories about real problems from my work, on [shibbir.me/articles](https://shibbir.me/articles):

- [How I Reduced My AI Coding Usage by Splitting Big Tasks Into Small Sessions](https://shibbir.me/articles/how-i-reduced-my-ai-coding-usage-by-splitting-big-tasks)
- [Debugging Twilio SMS Webhooks Locally with SendMock](https://shibbir.me/articles/debugging-twilio-sms-webhooks-locally-with-sendmock)
- [Debugging Mailgun Webhooks Locally with SendMock](https://shibbir.me/articles/debugging-mailgun-webhooks-locally-with-sendmock)
- [Using Pi-hole Without Pinning My Whole Network to One DNS Server](https://shibbir.me/articles/using-pi-hole-without-pinning-my-whole-network-to-one-dns-server)
- [How git cherry-pick Rescued a Hotfix I Branched From the Wrong Place](https://shibbir.me/articles/how-git-cherry-pick-rescued-a-hotfix-branched-from-the-wrong-place)
- [The Hidden "firstOrCreate()" Case-Sensitivity Trap in Laravel](https://shibbir.me/articles/the-hidden-firstorcreate-case-sensitivity-trap-in-laravel)

## My setup

The full list is on [shibbir.me/uses](https://shibbir.me/uses).

### On the Desk

- **Development Workstation:** Tower: 8-core AMD Ryzen · NVIDIA GeForce RTX, 16GB · 32GB DDR5 · 1TB NVMe SSD; Displays: 24-inch IPS, 144Hz · 24-inch IPS, 100Hz
- **Keyboards:** Keychron K7, Royal Kludge R75
- **Mice:** Logitech MX Master 3S, A4TECH OP-730D
- **Audio:** Edifier R1280DBs, Edifier T5 Subwoofer

### Home Lab & Cloud

- **Home Lab:** Server: 8-core AMD Ryzen · 32GB DDR4 · 512GB NVMe SSD · Proxmox VE; Services: Docker, LXC Containers, Jellyfin, Radarr, Sonarr, Prowlarr, Bazarr, qBittorrent, SFTPGo, Pi-hole, Nginx Proxy Manager, WireGuard, WGDashboard
- **Cloud Infrastructure:** Platform: Hostinger VPS, Ubuntu Server; Services: Docker, Docker Compose, WireGuard VPN, Reverse Proxy, Cloudflare Tunnel, Personal APIs, Development environments, Self-hosted services
- **Infrastructure & DevOps:** Linux, Cloudflare, Nginx, Caddy, SSH, DNS Management, SSL/TLS

### Software & Workflow

- **Developer Tools:** Editor: Visual Studio Code, Cursor, PhpStorm; Package managers: npm, pnpm, Bun, Composer; API & local testing: Postman, Bruno, Requestly, SendMock; Terminal: Windows Terminal, PowerShell, WSL, iTerm2, Ghostty; Git & code review: Git, GitHub, GitLab, Bitbucket, Nibtree; Browser: Google Chrome, Firefox
- **AI:** Tools: ChatGPT, Claude Code, Google Gemini; Use cases: Architecture discussions, Brainstorming, Documentation, Refactoring, Code reviews, Debugging, Learning new technologies, Rapid prototyping
- **Development:** Languages: PHP, TypeScript, JavaScript (ES6+), SQL, Java, Kotlin; Frameworks: Laravel, Next.js, React, Vue.js, Nuxt.js, Express.js; Databases: PostgreSQL, MySQL, SQLite, Firebase Firestore, Redis, Qdrant (Vector Database)

## The site

[shibbir.me](https://shibbir.me) is my portfolio and blog: a Next.js and Tailwind CSS site, exported to static files and hosted on GitHub Pages. Besides the home page, it has [Articles](https://shibbir.me/articles), [Uses](https://shibbir.me/uses), [Now](https://shibbir.me/now) and [Resume](https://shibbir.me/resume). Every page also has a small macOS-style terminal, opened from the `>_` tab on the right edge or with `` Ctrl+` ``, that answers commands like `about`, `skills`, `projects` and `contact`.
