# AI deal sourcing page for early-stage VCs (Specter concept)

A one-page landing page for the Specter Growth Marketer Challenge, Part 3. It's a concept page, not an official Specter page.

**Live:** https://anubrota-biswas-ai.github.io/specter-landing/

| File | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and a little JavaScript in one file. No build step. |
| `assets/` | Geist fonts (self-hosted, OFL licence), the Specter mark (favicon), the home-screen icon, the link-preview image, and six customer logos from tryspecter.com's homepage strip (resized). |
| `fact-sheet.md` | Every Specter claim on the page, with the exact source wording and URL. |
| `NOTES.md` | The half-page Part 3 notes. |
| `audit/` | The tryspecter.com homepage as one annotated screenshot: 15 numbered parts to change, each with why and what to change it to. Open `audit/index.html`. |

## Publish it for free

It's live on GitHub Pages, deployed from `main` (root). `.nojekyll` makes Pages serve the files as they are. To host it somewhere else, upload the whole folder (keep `assets/` next to `index.html`) to any static host:

- **Netlify Drop:** drag the folder onto app.netlify.com/drop, then sign in so the site stays up.
- **GitHub Pages:** push the folder to a public repo, then Settings → Pages → Deploy from a branch → `main`, root.
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Upload assets.

`og:url` and `og:image` point to the GitHub Pages address, because link previews on LinkedIn, Facebook and Slack expect a full URL. Change both if the page moves.

## How the page works

The page has one goal: book a demo. It has no navigation, no Log in and no links out. The only links are the skip link and "Book a 15-min demo", and the three email forms go to the same demo form.

| Section | What it does for the reader | How it's built |
| --- | --- | --- |
| Header | Keeps the demo button in reach. | Sticky, white with blur, like tryspecter.com. Just the Specter logo (not a link) and the demo button. A thin blue bar along its bottom edge shows how far you've read. |
| Hero | Says who it's for and shows the job being done. | The pill cycles through investors, partners, principals, associates and scouts; screen readers hear the full list once. The email form sends a GET request to `tryspecter.com/contact?email=…`, which pre-fills Specter's own demo form (tested). Hidden UTM fields tag it (`utm_content=hero`). Right under it, "Trusted by 400+ investment firms" with six logos from tryspecter.com's homepage strip: Index Ventures, Bessemer Venture Partners, Felicis, Peak XV Partners, Bain Capital and Goldman Sachs. They're grayscale at 60% opacity, like Specter shows them, with their tones evened out. The chat is HTML, not an image: two tabs ("Who just left to build", "Who's already circling") that also work with arrow keys, a typed question, an answer that builds step by step, a Replay button, and Save and Not now buttons that respond. It plays once when it scrolls into view. The records are Specter's public samples. Four stat cards count up on wide screens. |
| Sound familiar? | Four moments the reader knows, each flipped to what Specter changes. | A real switch (`role="switch"`) crossfades the rows. Without JavaScript, both lines show. |
| How it works | Three setup steps from /mcp, four example questions, then a demo button for anyone without an account. | The server URL is plain text that selects in one click. The example questions look like chat messages but aren't buttons, so nothing sends the reader off before they've booked. The demo button is tagged `utm_content=how`. |
| Proof | Results from early-stage funds. | Endurance Ventures, Venture Stars and Underscore VC, quoted exactly. Captions name the source without linking to it. Numbers count up once, and "5 hrs" is struck through as it comes into view. |
| Pricing | Answers "Is Specter MCP free?" in the first line, then what happens after you book. | Second email form (`utm_content=pricing`). |
| FAQ | All six Part 2 questions, plus write access and CRM, each answered in the first sentence. | Native `<details>`, so it works without JavaScript, and it animates open where the browser supports it. The same text is in the FAQPage structured data. |
| Final CTA | One last ask. | Third email form (`utm_content=final`). |
| Footer | Says it's a concept page. | One line: not an official Specter page, and every fact comes from tryspecter.com. The sources, with links, are in `fact-sheet.md`, so the page itself offers no way out. |

## Under the hood

- **Design:** colours, type and spacing are copied from tryspecter.com's CSS: brand blue `#586EFF` and its scale, the gray scale, Geist and Geist Mono, the 76px H1 with tight tracking, the 1px framed grid, and black pill buttons with a sliding arrow. The blue accents are Specter's own motifs, kept faint: a dot grid and glow behind the hero, a highlight behind the key phrase of a quote, diagonal hatching on the "today" rows, and rings behind the quote and the final ask. Cards pick up a soft blue glow under the cursor.
- **Speed:** one HTML file (about 75 KB), two font files and six logo files (about 42 KB together). No framework, no tracking scripts, and nothing loads from another site.
- **Accessibility:** all text passes WCAG AA contrast at desktop and mobile widths. Small blue text uses `#4459E8`, because `#586EFF` is only 4.1:1 on white. The headline gradient's lightest blue is `#586EFF`, which is fine there: it only appears at 32px and up, where large-text contrast (3:1) applies. The tabs and the switch work by keyboard and announce their state to screen readers. Each logo's alt text is the firm's name, and the list is labelled by the line above it. There's a skip link, labelled inputs and visible focus rings.
- **Motion:** sections fade in as you scroll, and the chat plays once it's in view. Hidden starting states only apply once JavaScript has run, so nothing is ever stuck invisible. With reduced motion turned on, everything shows in its final state straight away.
- **Search and AI answers:** the title, H1, H2s and FAQ use the Part 2 questions. Answers come first. JSON-LD covers Organization, SoftwareApplication, WebPage, HowTo and FAQPage. The canonical points to the planned tryspecter.com URL, and `noindex` keeps this practice copy out of search.

## Moving it to tryspecter.com

1. Serve it at `/use-cases/ai-deal-sourcing`, the canonical URL.
2. Delete the `robots` noindex tag.
3. Remove the UTM parameters from links and forms, since UTMs on internal links restart GA4 sessions, and track clicks with the `data-cta` attributes.
4. Point `og:url` and `og:image` at tryspecter.com.
5. Add the page to `sitemap.xml` and `llms.txt`, and link to it from /mcp.
