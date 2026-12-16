# Crisp Studio — Free Starter Kit

**Free SVG icons and SaaS UI components from [Crisp Studio](https://crisp-studio.a27685608.workers.dev/) — MIT-licensed and ready to paste into any project — plus the studio's free tools: the [AI Chat Vault](https://crisp-studio.a27685608.workers.dev/ai-chat-vault/) Chrome extension and the [300-icon live SVG catalog](https://crisp-svg-icons-300.pages.dev/).**

15 line icons from Crisp Studio's 300-icon set and 30 editable SaaS & Mobile UI components, plus the complete light + dark design-token file and an offline gallery. Every file is framework-free SVG on a strict grid — no build step, no attribution required.

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Free SVG icons: 15](https://img.shields.io/badge/Free%20SVG%20icons-15-6366f1?style=for-the-badge)](#free-svg-icons-15)
[![Free UI components: 30](https://img.shields.io/badge/Free%20UI%20components-30-0ea5e9?style=for-the-badge)](#free-ui-components-30)
[![AI Chat Vault — free Chrome extension](https://img.shields.io/badge/Chrome%20extension-AI%20Chat%20Vault-4285f4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://crisp-studio.a27685608.workers.dev/ai-chat-vault/)
[![300-icon live catalog](https://img.shields.io/badge/Live%20demo-300--icon%20catalog-22d3ee?style=for-the-badge)](https://crisp-svg-icons-300.pages.dev/)
[![All-Access Bundle $29](https://img.shields.io/badge/All--Access%20Bundle-%2429%20%C2%B7%208%20packs-8b5cf6?style=for-the-badge)](https://buy.polar.sh/polar_cl_W7M253sSyfA5kXAizPZqppqkE8uy84Ubs86nM4JS3C7)

## Free tools & live demos

| Free tool | What it does | Link |
|---|---|---|
| **AI Chat Vault** — free Chrome extension | Save the ChatGPT, Claude or Gemini conversation you have open into your own browser, search everything you saved in one box, and export Markdown, JSON or PDF. Free core, no account, no server. | [Landing page](https://crisp-studio.a27685608.workers.dev/ai-chat-vault/) · [Chrome Web Store](https://chromewebstore.google.com/detail/ai-chat-vault/gbcnkembjeagdimibonhlbebeaggnebo) |
| **Crisp UI SVG Icons — 300-icon live catalog** | Search, filter, resize and recolour all 300 line SVG icons; click any icon to copy it as SVG, React (JSX), Vue or HTML. No sign-up. | <https://crisp-svg-icons-300.pages.dev/> |
| **CrispChart Studio** | Turn CSV data into charts and infographics in your browser — free, with an optional $7 Pro licence. | <https://crisp-chart.a27685608.workers.dev> |
| **Crisp Studio Hub** | Every Crisp Studio product, API and bundle in one place. | <https://crisp-studio.a27685608.workers.dev/> |

## AI Chat Vault — free Chrome extension

[**AI Chat Vault**](https://crisp-studio.a27685608.workers.dev/ai-chat-vault/) saves the ChatGPT, Claude or Gemini conversation you have open into your browser's local storage (IndexedDB), searches everything you saved in one box, and exports it as Markdown, JSON or PDF.

- **Landing page:** <https://crisp-studio.a27685608.workers.dev/ai-chat-vault/>
- **Install from the Chrome Web Store:** <https://chromewebstore.google.com/detail/ai-chat-vault/gbcnkembjeagdimibonhlbebeaggnebo>
- **Price:** free core — unlimited saving, search and Markdown/JSON/PDF export. Pro is a one-time $9.99 purchase that adds Notion export (up to 2 devices).
- **Privacy:** no account, no server, no analytics. The tab is read only when you press Save; everything stays in your Chrome profile.

![Crisp Studio Free Starter Kit preview](assets/preview.png)

## What's inside

| Path | What it is | Count |
|---|---|---|
| [`preview/icons/`](preview/icons) | Line SVG icons — 24×24 grid, `currentColor`, 2px round stroke | **15** |
| [`preview/ui-kit/components/`](preview/ui-kit/components) | Editable SaaS & mobile UI components — buttons, forms, navigation, data, cards, feedback | **30** |
| [`preview/ui-kit/tokens.json`](preview/ui-kit/tokens.json) | Complete light + dark design tokens — colour, radius, spacing, typography | — |
| [`preview/ui-kit/tokens.css`](preview/ui-kit/tokens.css) | The same colours, radii and spacing as CSS custom properties (auto dark mode) | — |
| [`preview/ui-kit/components.json`](preview/ui-kit/components.json) | Component manifest: size, auto-layout padding, gap, radius and fill token per file | 30 |
| [`preview/index.html`](preview/index.html) | Offline preview gallery — open it in any browser to see every free sample | — |

## Quick start

### 1. Use an icon

Every icon is a standalone 24×24 SVG drawn with `currentColor`, so it takes the colour of the surrounding text:

```html
<!-- Reference the file directly -->
<img src="preview/icons/navigation/search.svg" width="24" height="24" alt="Search">

<!-- Or paste the svg inline: it inherits CSS color -->
<a class="icon-btn" href="#">
  <!-- contents of preview/icons/navigation/search.svg -->
</a>
```

```css
.icon-btn { color: #475569; }
.icon-btn:hover { color: #4f46e5; }        /* currentColor follows automatically */
.icon-btn svg { stroke-width: 2.5; }        /* bolder weight from the same file */
```

### 2. Use a UI component in Figma

1. Drag any `.svg` from [`preview/ui-kit/components/`](preview/ui-kit/components) onto a Figma canvas — it arrives as editable vectors.
2. Press <kbd>Ctrl/Cmd + Alt + G</kbd> to wrap it in auto layout, then apply the padding, gap and radius listed in [`components.json`](preview/ui-kit/components.json).
3. Import [`tokens.json`](preview/ui-kit/tokens.json) with the free **Tokens Studio** plugin to get every light and dark colour as a variable, then bind fills to variables instead of hex values.

### 3. Use the design tokens (CSS / Tailwind)

[`tokens.css`](preview/ui-kit/tokens.css) exposes the palette as custom properties for light and dark (via `prefers-color-scheme` or `data-theme="dark"`), ready for plain CSS or Tailwind 3/4:

```css
.card {
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border-default);
  border-radius: var(--size-radius-lg);
  color: var(--color-text-default);
}
```

## Free SVG icons (15)

15 of the 300 icons in the [Crisp Line & Solid UI SVG Icon Pack](https://calmguide.itch.io/crisp-svg-icons-300) — each file is ~250 bytes of clean SVG, drawn on a 24×24 grid with `stroke="currentColor"`, `stroke-width="2"`, round caps and joins.

| Category | Free icons |
|---|---|
| **Navigation** | [`home`](preview/icons/navigation/home.svg) · [`search`](preview/icons/navigation/search.svg) |
| **Media** | [`play`](preview/icons/media/play.svg) |
| **Commerce** | [`cart`](preview/icons/commerce/cart.svg) · [`credit-card`](preview/icons/commerce/credit-card.svg) |
| **Files** | [`file-text`](preview/icons/files/file-text.svg) |
| **User** | [`user-check`](preview/icons/user/user-check.svg) |
| **Alerts** | [`bell`](preview/icons/alerts/bell.svg) |
| **Charts** | [`bar-chart`](preview/icons/charts/bar-chart.svg) · [`trending-up`](preview/icons/charts/trending-up.svg) |
| **Dev & Code** | [`code`](preview/icons/dev/code.svg) · [`terminal`](preview/icons/dev/terminal.svg) · [`rocket`](preview/icons/dev/rocket.svg) |
| **Social** | [`globe`](preview/icons/social/globe.svg) |
| **Weather & Time** | [`clock`](preview/icons/weather-time/clock.svg) |

## Free UI components (30)

30 of the 120 components in the [Crisp SaaS & Mobile UI Kit](https://calmguide.itch.io/crisp-saas-ui-kit) ($9 on itch.io — 120 light + 120 dark components, tokens and 6 composed screens). These 30 light-theme components are MIT-licensed here:

| Category | Count | Components |
|---|---|---|
| **Buttons** | 4 | Primary, Secondary, With Icon, Icon Square |
| **Forms & fields** | 6 | Text, Search, Validation Error, Select, Checkbox Group, Switch Row |
| **Navigation** | 6 | Top Bar, Breadcrumbs, Tabs Underline, Tabs Pill, Pagination, Mobile Tab Bar |
| **Data display** | 8 | Table, KPI Card, Bar Chart, Progress Bars, Avatars, Badges, List Item, Empty State |
| **Feedback & overlays** | 3 | Modal, Toast Success, Inline Alert |
| **Cards** | 3 | Pricing, Testimonial, Feature |

![Crisp SaaS & Mobile UI Kit preview sheet](assets/ui-kit-sheet.png)

*A preview of components from the full Crisp SaaS & Mobile UI Kit (120 components). Open [`preview/index.html`](preview/index.html) to see all 30 free components and 15 icons included in this starter.*

## All-Access Mega Bundle — $29

> **8 packs in one download — $29 instead of $77 (save $48, 62%).**
> Landing pages, Tailwind components, portfolios, Excel dashboards, OBS overlays, 300 SVG icons, pixel fonts and an AI coding toolkit. One payment, one ZIP, commercial licence on every pack.

[**Get the All-Access Mega Bundle — $29 →**](https://buy.polar.sh/polar_cl_W7M253sSyfA5kXAizPZqppqkE8uy84Ubs86nM4JS3C7)

| # | Pack | What's inside | Sold separately |
|---|---|---|---|
| 01 | **AI Builder's Cursor & Claude Code Pro Toolkit** | 3 zero-dependency MCP servers, 6 Cursor rules, 4 Claude Code commands, `CLAUDE.md` template | $12 |
| 02 | **Solo Founder SaaS Landing Templates 5-in-1** | Five complete landing pages in plain HTML/CSS | $12 |
| 03 | **Tailwind UI Kit: 15 Production Components** | 15 standalone HTML files with Tailwind 3.4 bundled offline | $12 |
| 04 | **Modern Portfolio + Resume HTML 5-in-1** | Engineer, designer, indie hacker, AI researcher and dark terminal CVs | $9 |
| 05 | **Solo Business & Budget Excel Dashboards 2-in-1** | P&L with tax set-aside + monthly budget dashboard — 318 formulas | $9 |
| 06 | **Neon Stream & Study OBS Overlay Pro Pack** | 5 animated OBS widgets, 4 PNG frames, 2 seamless WebM loops | $9 |
| 07 | **Crisp Line & Solid UI SVG Icon Pack — 300 Icons** | 300 icons on a 24px grid, sprite sheet, `icons.json`, offline catalogue | $7 |
| 08 | **Retro Pixel Font 3-in-1 Bundle** | ArcadeByte, PixelQuest and MicroHUD (.TTF) with specimen sheet | $7 |
| | **Bundle total** | **8 packs · 380+ files · commercial licence** | **~~$77~~ → $29** |

## Full catalog — 40 products & APIs

Everything Crisp Studio publishes: **18 products** (UI kits, templates, tools, spreadsheets, fonts, games) and **22 APIs & bots** on RapidAPI and Apify.

### UI kits, templates & fonts (7)

| # | Product | Platform | Price | What it is |
|---|---|---|---|---|
| 1 | **[Crisp Line & Solid UI SVG Icon Pack — 300 Icons](https://calmguide.itch.io/crisp-svg-icons-300)** · [Live demo](https://crisp-svg-icons-300.pages.dev) | itch.io | $7 · one-time | 300 icons on a 24px grid, in a line set and a solid set, drawn with currentColor. Ten categories, a sprite sheet, icons.json and an offline catalogue page. |
| 2 | **[Crisp SaaS & Mobile UI Kit — 120 Components, Tokens & Screens](https://calmguide.itch.io/crisp-saas-ui-kit)** | itch.io | $9 · one-time | 120 editable SVG components in 10 categories (+120 dark variants), light & dark tokens, 6 composed screens and auto-layout specs — built for Figma. |
| 3 | **[Tailwind UI Kit: 15 Production Components](https://calmguide.itch.io/tailwind-ui-kit-15-components)** | itch.io | $12 · one-time | Fifteen production blocks — hero, pricing, dashboard, command palette — with an index.html showcase and Tailwind 3.4 bundled so it works offline. |
| 4 | **[Modern Developer & Creator Portfolio + Resume Pack](https://calmguide.itch.io/portfolio-resume-html-5in1)** | itch.io | $9 · 5-in-1 HTML | Five single-file layouts: minimal engineer, creative studio, indie hacker, AI researcher CV and dark terminal. Responsive, A4 print and PDF ready. |
| 5 | **[Solo Founder SaaS Landing Templates](https://calmguide.itch.io/solo-founder-saas-landing-templates-5in1)** | itch.io | $12 · 5-in-1 HTML/CSS | Five landing pages for a product built by one person — hero, features, pricing, FAQ and footer — with a commercial licence and quickstart README. |
| 6 | **[Cozy Pixel UI & HUD Kit](https://calmguide.itch.io/cozy-pixel-ui-hud-kit)** | itch.io | $3.99 · 180 files | A complete pixel interface for RPG and farm games: 40 UI pieces and 30 icons across 180 files, ready to drop into a HUD. |
| 7 | **[Crisp Icons & UI Kit](https://8563461999652.gumroad.com/l/crisp-icons)** | Gumroad | $5 · Gumroad edition | 152 SVG icons, 912 PNG exports and 35 CSS components in one kit — the Gumroad edition of the icon set. |

### Developer tools & AI (7)

| # | Product | Platform | Price | What it is |
|---|---|---|---|---|
| 1 | **[AI Chat Vault v2.0.0](https://chromewebstore.google.com/detail/ai-chat-vault/gbcnkembjeagdimibonhlbebeaggnebo)** · [Landing page](https://crisp-studio.a27685608.workers.dev/ai-chat-vault/) · [Buy Pro — $9.99](https://buy.polar.sh/polar_cl_01Yjns0CcCp0Z1JzDXh5kjxvV7SJtCyebfZ5t3jWe12) | Chrome Web Store | $9.99 · Pro licence | Saves your ChatGPT, Claude and Gemini conversations locally as Markdown, JSON, PDF or Notion pages. Version 2.0.0 is live in the Chrome Web Store. |
| 2 | **[AI Builder's Cursor & Claude Code Pro Toolkit](https://calmguide.itch.io/ai-builder-cursor-claude-mcp-toolkit)** | itch.io | $12 · one-time | Three MCP servers, six Cursor rules, four Claude Code commands and a CLAUDE.md template — the setup a solo builder needs on day one. |
| 3 | **[WebClip MD](https://buy.polar.sh/polar_cl_22pc89Z66mFvHHjTSaXreJwE7EiubFBpGZUQ73iswfa)** · [Visit site](https://webclip-md.pages.dev) | Web | $7.99 · lifetime | Turns any page or a selection into clean Markdown. The Pro lifetime licence is on sale now; the Chrome Web Store listing is in review. |
| 4 | **[DevToolkit Hub](https://devtoolkit-hub.pages.dev)** | Free tool | Free · browser only | Five developer tools that run entirely in your browser: JSON formatter, colour and contrast checker, regex tester, encoder/JWT decoder and CSS generators. |
| 5 | **[CrispChart Studio](https://crisp-chart.a27685608.workers.dev)** | Web | Free · + $7 Pro | CSV to chart & infographic maker in your browser. Pro adds high-res PNG export, watermark removal and brand colours. |
| 6 | **[QuickBill Studio](https://quickbill-studio.pages.dev/)** | Subscription | from $3.99 · / month | Invoice, quote and receipt generator with live preview and print-to-PDF. Pro removes the watermark and adds your logo, five currencies, tax and discounts. |
| 7 | **[CreatorKit Studio](https://creatorkitstudio.pages.dev/)** | Subscription | from $4.99 · / month | Thumbnail, title, hashtag and revenue calculators for creators. Pro unlocks the sponsor pitch deck as a PDF. |

### Spreadsheets, stream & games (4)

| # | Product | Platform | Price | What it is |
|---|---|---|---|---|
| 1 | **[Solo Business & Budget Excel Dashboards](https://calmguide.itch.io/solo-business-budget-excel-dashboards)** | itch.io | $9 · 2-in-1 .XLSX | A solo-business P&L with tax set-aside plus a monthly budget dashboard. 318 formulas, checked, and it opens in both Excel and Google Sheets. |
| 2 | **[Neon Stream & Study OBS Overlay Pro Pack](https://calmguide.itch.io/neon-stream-study-obs-pro-pack)** | itch.io | $9 · one-time | Five animated OBS HTML widgets, four transparent PNG frames and two WebM loops for streamers and study channels. |
| 3 | **[Retro Pixel Font 3-in-1 Bundle](https://calmguide.itch.io/retro-pixel-font-3in1-bundle)** | itch.io | $7 · .TTF | ArcadeByte, PixelQuest and MicroHUD — three pixel typefaces, each with a commercial licence. |
| 4 | **[NEON DRIFT: Orbit Breaker](https://calmguide.itch.io/neon-drift-orbit-breaker)** | itch.io | Free · + $2.99 PC build | An arcade orbit-breaker you can play in the browser for nothing, with a $2.99 deluxe PC build and source for people who want to keep it. |

### APIs & bots — RapidAPI 15 · Apify 7 (22)

| # | Product | Platform | Price | What it is |
|---|---|---|---|---|
| 1 | **[Store Insights API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/store-insights-api)** | RapidAPI | $4.99–$14.99 · / month | App Store and Play Store listing, ranking and review data from one endpoint. |
| 2 | **[Web Metadata & Link Preview API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/web-metadata-link-preview-api)** | RapidAPI | $4.99–$14.99 · / month | OpenGraph, Twitter cards, favicons and canonical URLs for any link. |
| 3 | **[QR & Barcode Studio API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/qr-barcode-studio-api)** | RapidAPI | $4.99–$14.99 · / month | QR codes and barcodes as SVG or PNG — batch requests, colours, error correction, EAN-13 and CODE 128. |
| 4 | **[Crypto & Currency All-in-One API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/crypto-currency-all-in-one-api)** | RapidAPI | $4.99–$14.99 · / month | Fifty fiat currencies and ten coins, cross-converted, with fee calculation. |
| 5 | **[CleanExtract & Document Utility API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/cleanextract-document-utility-api)** | RapidAPI | $4.99–$14.99 · / month | Any URL into clean Markdown or text, with keywords and a summary in the same answer. |
| 6 | **[Email, Phone & Domain Validator API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/email-phone-domain-validator-api)** | RapidAPI | $4.99–$14.99 · / month | Disposable-mail blocklist of 3,947 domains, live MX/SPF/DMARC checks, typo repair and phone formatting. |
| 7 | **[Global Business Day & Holiday API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/global-business-day-holiday-api)** | RapidAPI | $4.99–$14.99 · / month | Public holidays, substitute days and working-day maths for 19 countries, 2025 to 2027. |
| 8 | **[Client Intelligence API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/client-intelligence-api)** | RapidAPI | $4.99–$14.99 · / month | Bot and AI-crawler detection, browser and OS parsing, edge IP country and ASN. |
| 9 | **[LedgerMath API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/ledgermath-api)** | RapidAPI | $4.99–$14.99 · / month | VAT and GST across 97 jurisdictions, subscription proration and exact invoice maths. |
| 10 | **[SiteAudit — SEO, Sitemap & Broken Link API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/siteaudit-seo-meta-sitemap-broken-link-api)** | RapidAPI | $4.99–$14.99 · / month | SEO meta, sitemap and broken-link audits run in parallel, with SSRF protection built in. |
| 11 | **[Hacker News & Tech Trends API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/hacker-news-tech-trends-api)** | RapidAPI | $4.99 · / month | Top, new, best, ask and show stories plus Algolia search and comment trees. |
| 12 | **[Podcast & RSS Feed Extractor API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/podcast-rss-feed-extractor-api)** | RapidAPI | $4.99 · / month | Podcast search, RSS and Atom parsing and episode JSON in one call. |
| 13 | **[NPM & PyPI Package Intelligence API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/npm-pypi-package-intelligence-api)** | RapidAPI | $4.99–$14.99 · / month | Package health scores, download trends and TypeScript support for npm and PyPI. |
| 14 | **[TextScore API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/textscore-api1)** | RapidAPI | $4.99–$14.99 · / month | Readability and SEO scoring from 0 to 100, with keyword density, heading checks and Korean word-spacing support. |
| 15 | **[Cron & Timezone Schedule Parser API](https://rapidapi.com/%EB%B0%95%EB%B3%B4%EC%84%9D/api/cron-timezone-schedule-parser-api)** | RapidAPI | $4.99–$14.99 · / month | Cron to plain English, next run times, 50 IANA zones, DST gaps and duplicates, and English sentences back to cron. |
| 16 | **[Chrome Web Store Scraper & Review Extractor](https://apify.com/calmguide/chrome-web-store-scraper)** | Apify | $3 · / 1,000 results | Listings and reviews from the Chrome Web Store. |
| 17 | **[Apple App Store Scraper & Review Extractor](https://apify.com/calmguide/apple-app-store-scraper)** | Apify | $3 · / 1,000 results | App Store listings and reviews, ready for comparison work. |
| 18 | **[Google Play Store & Reviews Scraper](https://apify.com/calmguide/google-play-store-scraper)** | Apify | $3 · / 1,000 results | Play Store listings and reviews across regions. |
| 19 | **[YouTube Transcript, Metadata & Comments Scraper](https://apify.com/calmguide/youtube-transcript-metadata-comments-scraper)** | Apify | $3 · / 1,000 results | Transcripts, metadata and comments for any video you point it at. |
| 20 | **[Webpage to Clean Markdown & LLM Scraper](https://apify.com/calmguide/webpage-to-markdown)** | Apify | $3 · / 1,000 results | Pages turned into clean Markdown for LLM pipelines and RAG stores. |
| 21 | **[Website SEO, OpenGraph & Sitemap Auditor](https://apify.com/calmguide/website-seo-auditor)** | Apify | $3 · / 1,000 results | SEO, OpenGraph and sitemap checks for any site, in one run. |
| 22 | **[GitHub Trending & Repository Insights Scraper](https://apify.com/calmguide/github-trending-scraper)** | Apify | $3 · / 1,000 results | Trending repositories with stars, language and repo insights. |

### Storefronts

| Store | Handle | What's there | Link |
|---|---|---|---|
| **itch.io** | `calmguide.itch.io` | 14 game assets, UI kits, templates and fonts — the studio's main storefront. | <https://calmguide.itch.io> |
| **Gumroad** | `8563461999652.gumroad.com` | Icon kit, audio pack, wallpaper pack and the photo-map series. | <https://8563461999652.gumroad.com> |
| **Ko-fi Shop** | `ko-fi.com/crispstudio` | Four digital packs, paid straight through PayPal. | <https://ko-fi.com/crispstudio/shop> |
| **Redbubble** | `crisp-studio` | Six print-on-demand designs on apparel, stickers and prints. | <https://www.redbubble.com/people/crisp-studio/shop> |
| **Cults3D** | `CalmGuide` | Two 3D-printable models — a free desk organiser and a paid phone stand. | <https://cults3d.com/en/users/CalmGuide> |

## License

- **This repository (free samples, preview page, tokens): MIT** — see [LICENSE](LICENSE). Use the icons and components in personal and commercial projects, modify them, ship them in products you sell.
- **Paid packs** on itch.io, Gumroad, Ko-fi, Polar, RapidAPI and Apify keep their own commercial licences — the free samples here are only a subset (15 of 300 icons, 30 of 120 UI components).

## About Crisp Studio

Crisp Studio is an independent digital studio building sharp UI kits, developer toolkits, spreadsheets, stream packs and data APIs — and sharing a free slice of them here.

- AI Chat Vault (free Chrome extension): <https://crisp-studio.a27685608.workers.dev/ai-chat-vault/> · [Chrome Web Store](https://chromewebstore.google.com/detail/ai-chat-vault/gbcnkembjeagdimibonhlbebeaggnebo)
- Hub: <https://crisp-studio.a27685608.workers.dev/>
- 300-icon live catalog: <https://crisp-svg-icons-300.pages.dev/>
- CrispChart Studio: <https://crisp-chart.a27685608.workers.dev>
- Storefront: <https://calmguide.itch.io>
- Contact: a27685608@gmail.com

*If these free samples save you time, a ⭐ star helps more developers find the kit.*
