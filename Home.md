# Developer wiki

> **In short:** This is the personal site and blog of Shibbir Ahmed, live at https://shibbir.me. It is a Next.js 16 app, written in TypeScript with Tailwind CSS v4, built into static files, and hosted on GitHub Pages.

New here? Read [Getting started](Getting-Started), then [Project structure](Project-Structure).

## The big picture

```mermaid
flowchart LR
    subgraph Sources
        C[src/config/constants.ts]
        MD[content/articles/*.md]
        DATA[contents.ts files]
    end
    subgraph Build["pnpm build"]
        GEN[scripts: covers, OG, giscus, resume]
        NEXT[next build: static export]
        OFF[offline fallback]
    end
    subgraph Browser
        HTML[static HTML]
        ISL[client islands: diagrams, search, comments]
        SW[service worker]
    end
    C --> NEXT
    MD --> GEN
    MD --> NEXT
    DATA --> NEXT
    GEN --> NEXT
    NEXT --> OFF
    OFF --> OUT[./out]
    OUT --> GP[GitHub Pages]
    GP --> HTML
    HTML --> ISL
    HTML --> SW
```

1. **Content** comes from three places: `constants.ts` (who, links, keys), `contents.ts` files (lists shown on pages), and markdown articles.
2. **The build** runs helper scripts, then Next.js renders every route to HTML in `./out`.
3. **GitHub Pages** serves those files. There is no server.
4. **In the browser**, small React "islands" add the interactive parts, and a service worker makes the site work offline.

## Pages of the site

| URL                                    | What it is                                       | Wiki page                                                   |
| -------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------- |
| `/`                                    | Hero, about, skills, projects, articles, contact | [Home page](Home-Page)                                   |
| `/articles`                            | Article list with tags, pages, and search        | [Article listing and search](Article-Listing-and-Search) |
| `/articles/series`                     | Every multi-part series, filterable by topic     | [Series page](Series-Page)                               |
| `/articles/<slug>`                     | One article                                      | [Article page](Article-Page)                             |
| `/resume`                              | Printable resume                                 | [Resume page](Resume-Page)                               |
| `/now`, `/uses`                        | Now and gear pages                               | [Now and uses pages](Now-and-Uses-Pages)                 |
| `/network-status`                      | Offline and reconnect page                       | [Offline page](Offline-Page)                             |
| `/feed.xml`, `/atom.xml`, `/feed.json` | Article feeds                                    | [Feeds](Feeds)                                           |
| `/studio/article-editor`               | Writing tool, dev only                           | [Article editor studio](Article-Editor-Studio)           |

## All wiki pages

**Start here**

- [Getting started](Getting-Started): install, commands, dev vs production
- [Project structure](Project-Structure): folders and import rules
- [Configuration](Configuration): constants and environment values
- [Build and deploy](Build-and-Deploy): the build steps and GitHub Pages
- [Local preview](Local-Preview): test the real export locally
- [Testing](Testing): every test suite and the PR checks
- [Tooling](Tooling): lint, format, OpenSpec, git rules

**Layout and design**

- [Root layout](Root-Layout) · [Theme system](Theme-System) · [Navigation and scroll](Navigation-and-Scroll)
- [Design system](Design-System) · [Page backgrounds](Page-Backgrounds)

**Pages**

- [Home page](Home-Page) · [Contact form](Contact-Form)
- [Resume page](Resume-Page) · [Now and uses pages](Now-and-Uses-Pages)
- [Error pages](Error-Pages)

**Articles**

- [Articles overview](Articles-Overview) · [Article markdown](Article-Markdown) · [Article page](Article-Page)
- [Article listing and search](Article-Listing-and-Search) · [Series page](Series-Page)
- [Mermaid diagrams](Mermaid-Diagrams) · [Flow diagrams](Flow-Diagrams) · [Reading mode](Reading-Mode)
- [Comments](Comments) · [Feeds](Feeds) · [Covers and OG images](Covers-and-OG-Images)
- [Article editor studio](Article-Editor-Studio)

**Platform**

- [SEO and structured data](SEO-and-Structured-Data)
- [PWA and offline](PWA-and-Offline) · [App updates](App-Updates) · [Offline page](Offline-Page)
- [Analytics](Analytics)

**About this wiki**

- [Wiki guide](Wiki-Guide): page template, size rule, and how it is published
