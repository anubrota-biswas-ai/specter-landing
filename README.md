# AI deal sourcing page for early-stage VCs (Specter concept)

A one-page landing page for the Specter Growth Marketer Challenge, Part 3. It's a concept page, not an official Specter page.

**Live:** https://anubrota-biswas-ai.github.io/specter-landing/

| File | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and a little JavaScript in one file. No build step. |
| `assets/` | Geist fonts (self-hosted, OFL licence), the Specter mark (favicon), the home-screen icon and the link-preview image. |
| `fact-sheet.md` | Every Specter claim on the page, with the exact source wording and URL. |
| `NOTES.md` | The half-page Part 3 notes. |

## Publish it for free

It's live on GitHub Pages, deployed from `main` (root). `.nojekyll` makes Pages serve the files as they are. To host it somewhere else, upload the whole folder (keep `assets/` next to `index.html`) to any static host:

- **Netlify Drop:** drag the folder onto app.netlify.com/drop, then sign in so the site stays up.
- **GitHub Pages:** push the folder to a public repo, then Settings → Pages → Deploy from a branch → `main`, root.
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Upload assets.

`og:url` and `og:image` point to the GitHub Pages address, because link previews on LinkedIn, Facebook and Slack expect a full URL. Change both if the page moves.

## How the page works

| Section | What it does for the reader | How it's built |
| --- | --- | --- |
| Header | Keeps the demo button in reach. | Sticky, white with blur, like tryspecter.com. Anchor links hide on mobile; the button stays. |
| Hero | Says who it's for and what they get, in the words of the Part 2 question. | The email form sends a GET request to `tryspecter.com/contact?email=…`, which pre-fills Specter's own demo form (tested). Hidden UTM fields tag the form (`utm_content=hero`). The chat window is HTML and CSS, not an image, and uses records from Specter's public demo. The four stat cards show only on wide screens. |
| The problem | Names the pain: new founders aren't on the public web, so a plain assistant can't see them. | Three quotes from Specter's customer stories, credited exactly as Specter credits them. |
| How it works | Three setup steps, taken from /mcp. | The Copy button copies the server URL with the Clipboard API, falls back to an older method, and announces "Copied" to screen readers. |
| What to ask | Six prompts an investor can paste straight into their assistant. | Each card names the Specter feature behind it and has its own Copy button. |
| Proof | Results from early-stage funds. | Endurance Ventures quote, Venture Stars numbers and quotes. |
| Still deciding? | Compares an assistant on its own, your network, and an assistant with Specter. | A real `<table>`. On phones each row becomes a card, using `data-label` attributes. |
| Pricing | Answers "Is Specter MCP free?" in the first line, then what happens after you book. | Second email form (`utm_content=pricing`). It stacks when its column gets narrow, using a container query. |
| FAQ | The Part 2 questions, each answered in the first sentence. | Native `<details>`, so it works without JavaScript. The same text is in the FAQPage structured data. |
| Final CTA | One last ask. | Third email form (`utm_content=final`). |
| Footer | Links back into tryspecter.com, plus where every fact comes from. | "Ask AI" links follow tryspecter.com's own footer pattern. The outlined wordmark is the Specter logo drawn as a stroke. |

## Under the hood

- **Design:** colours, type and spacing are copied from tryspecter.com's CSS: brand blue `#586EFF` and its scale, the gray scale, Geist and Geist Mono, the 72px H1 with tight tracking, the 1px framed grid, black pill buttons with a sliding arrow, and highlighted key phrases in quotes.
- **Speed:** one 73 KB HTML file plus two font files. No framework, no tracking scripts, and nothing loads from another site.
- **Accessibility:** all text passes WCAG AA contrast at desktop and mobile widths. Small blue text uses `#4459E8`, because `#586EFF` is only 4.1:1 on white. There's a skip link, labelled inputs, visible focus rings and reduced-motion support.
- **Motion:** headings fade in as you scroll, as on tryspecter.com. The hidden starting state only applies once JavaScript has run, so no content is ever stuck invisible.
- **Search and AI answers:** the title, H1, H2s and FAQ use the Part 2 questions. Answers come first. JSON-LD covers Organization, SoftwareApplication, WebPage, HowTo and FAQPage. The canonical points to the planned tryspecter.com URL, and `noindex` keeps this practice copy out of search.

## Moving it to tryspecter.com

1. Serve it at `/use-cases/ai-deal-sourcing`, the canonical URL.
2. Delete the `robots` noindex tag.
3. Remove the UTM parameters from links and forms, since UTMs on internal links restart GA4 sessions, and track clicks with the `data-cta` attributes.
4. Point `og:url` and `og:image` at tryspecter.com.
5. Add the page to `sitemap.xml` and `llms.txt`, and link to it from /mcp.
