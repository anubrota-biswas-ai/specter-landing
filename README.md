# AI deal sourcing page for early-stage VCs (Specter concept)

A one-page landing page for the Specter Growth Marketer Challenge, Part 3. It's a concept page, not an official Specter page.

**Live:** https://anubrota-biswas-ai.github.io/specter-landing/

| File | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and a little JavaScript in one file. No build step. |
| `assets/` | Geist fonts (self-hosted, OFL licence), the Specter mark (favicon and hero badge), the home-screen icon, the link-preview image, six customer logos from tryspecter.com's homepage strip, four fund logos and five investor headshots for the quotes, and the CRM, AI-agent and company icons for the Workflow pictures. All are Specter's own files, resized. |
| `fact-sheet.md` | Every Specter claim on the page, with the exact source wording and URL. |
| `NOTES.md` | The half-page Part 3 notes. |

## How the page meets the brief

| The brief asks for | Where the page does it |
| --- | --- |
| One persona | Early-stage VCs at pre-seed to Series A funds. The pill says "For early-stage VCs", and the headline is their goal: "Meet founders before the round." |
| A real page at a live link, on a free host | GitHub Pages. The email forms work: they open Specter's own demo form with the email filled in. |
| Their problem | Four pain cards: sourcing, stealth, timing and outreach, each with its fix. |
| Their words | The pains are put the way VCs put them ("Warm intros only take you so far" is a Venture Stars principal's line, quoted in full on that card), Proof is investors talking about sourcing, and the FAQ asks the Part 2 questions word for word. |
| One clear next step | "Book a 15-min demo" is the only action: header, hero form, setup section and closing form. No other links. |
| Show up for the Part 2 questions | Question 1 is in the title, meta description, an H2 and the HowTo data. All six are FAQ questions (the pricing one split in two), with the same answers in FAQPage data. This practice copy is noindex, so it's never cited instead of Specter; on tryspecter.com it would be indexed. |
| Every fact from a public source | Each claim is in `fact-sheet.md`, with the exact source wording and URL. |

## Publish it for free

It's live on GitHub Pages, deployed from `main` (root). `.nojekyll` makes Pages serve the files as they are. To host it somewhere else, upload the whole folder (keep `assets/` next to `index.html`) to any static host:

- **Netlify Drop:** drag the folder onto app.netlify.com/drop, then sign in so the site stays up.
- **GitHub Pages:** push the folder to a public repo, then Settings → Pages → Deploy from a branch → `main`, root.
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Upload assets.

`og:url` and `og:image` point to the GitHub Pages address, because link previews on LinkedIn, Facebook and Slack expect a full URL. Change both if the page moves.

## How the page works

The page has one goal: book a demo. It has no navigation, no Log in and no links out. The only links are the skip link and "Book a 15-min demo", and both email forms go to the same demo form. It speaks to one reader, an investor at a pre-seed to Series A fund.

| Section | What it does for the reader | How it's built |
| --- | --- | --- |
| Header | Keeps the demo button in reach. | Sticky. Specter blue with a white logo while it sits on a blue band, and white with blur over the rest, like tryspecter.com. Just the Specter logo (not a link) and the demo button, which turns white while the header is blue and black again over white sections. A thin bar along its bottom edge shows how far you've read. |
| Hero | Names the reader, states their goal, shows the job being done. | A full-width band of Specter blue that gives way to white partway down the chat window. "For early-stage VCs" in a badge with the Specter mark, then "Meet founders before the round." The email form sends a GET request to `tryspecter.com/contact?email=…`, which pre-fills Specter's own demo form (tested). Hidden UTM fields tag it (`utm_content=hero`). Under it, "Trusted by 400+ investment firms" with six logos from tryspecter.com's homepage strip, turned white for the blue and set in a framed grid with thin lines between them, like the homepage's own logo strip. The chat is HTML, not an image: two tabs ("Who just left to build", "Who's already circling") that also work with arrow keys, a typed question, an answer that builds step by step, a Replay button, and Save and Not now buttons that respond. The window tilts up into place as you scroll to it, then plays once. On wide screens two signal cards from the same samples float in beside it as it settles. The records are Specter's public samples. On load the hero's lines rise in one after another, a soft light follows the pointer across the dot grid, and a sheen passes over the logos now and then. |
| Section labels | Tell the reader where they are. | Each section opens with a grey pill label and a small black icon disc, the same family as the hero badge. The icons are hidden from screen readers. |
| Sound familiar? | Four pains in the reader's words, each with its fix: sourcing, stealth, timing, outreach. | Each card is deep Specter navy, with the pain, a fix heading, one line of detail and a small product visual (hidden on phones). The outreach card ends with Raphael Budday's full quote, the line its pain comes from. The cards stick and stack as you scroll, and the ones behind shrink and darken a little. If a card is taller than the screen allows, they scroll normally instead. Signal rings pulse behind the cards, the parts of each picture appear in turn, and in the outreach card the list re-sorts so the 10/10 signal rises to the top. |
| How it works | Three setup steps from /mcp, what you get once connected, four example questions, then a demo button for anyone without an account. | One navy card laid out like a workflow: three linked boxes, each with an icon, the step and its number. The links fill white as you scroll, a dot runs along each one, and each box lights up in turn (on phones the boxes stack and the links run down). The server URL is plain text that selects in one click, and a copy button beside it copies it, shows "Copied" and tells screen readers. Above the example questions, a prompt bar types each one in turn and lights up its chip. In the example questions, the parts you'd swap are chips: white for examples ("OpenAI", "seed-stage AI"), outlined for placeholders ("[company]"). They aren't buttons. The demo button is tagged `utm_content=how`. |
| Workflow | Shows Specter fits the tools they already use: their CRM, their team's network, their browser and their AI. | Specter's own homepage section, in its words. Four tiles with moving pictures: records travel between Specter and a CRM whose logo changes; network alerts scroll up under a LinkedIn card; the Chrome extension slides its Specter panel over a page; wires pulse from Specter out to Claude, ChatGPT, Cursor, Windsurf and OpenCode. Two short tiles cover the API and bulk data. A note says the pictures use the homepage's sample records, and they're hidden from screen readers. |
| Proof | Results from early-stage funds. | Venture Stars leads: "around 5 hours" is struck through and "about 5 minutes" highlighted as it comes into view. Endurance Ventures (3 of 12, with Henry Cashin's photo) and Venture Stars (2 deals) sit beside it, their numbers rolling up like a counter. Then a wall of four investor quotes, from Underscore VC, Leaders Fund, Moonfire and Bonfire Ventures, taken from tryspecter.com's "Powering over 400 teams in VC, PE, M&A and GTM" section, with the phrase Specter highlights highlighted here too and each speaker's headshot beside their fund's logo, as on tryspecter.com. The wall sits on a navy stage like How it works: each card turns up into place, its opening quote mark pops in large and the highlight draws in and glows. Then a light runs round each card's edge and a sheen crosses it now and then. On a mouse, a card tilts toward the pointer under a soft spotlight and its headshot's ring lights up. All quoted exactly, with sources named but not linked. |
| FAQ | All six Part 2 questions, plus write access and CRM, each answered in the first sentence. | Native `<details>`, so it works without JavaScript. The same text is in the FAQPage structured data. |
| Final CTA | One last ask. | The hero's blue again, full width, with slow rings spreading up from below it. Second email form (`utm_content=final`), with MCP, free calls and pricing in one line under it. |
| Footer | Says it's a concept page. | One line: not an official Specter page, and every fact comes from tryspecter.com. The sources, with links, are in `fact-sheet.md`, so the page itself offers no way out. |

## Copy sources

Every Specter claim is Specter's own, with the exact wording and URL in `fact-sheet.md`. The shape of the fix lines borrows from Grata's solution pages (the reader's questions, "sooner") and Harmonic's VC page ("Find the best founders first"). No sentence or claim is taken from either: "Reach stealth founders before anyone else" and "Be in the conversation first" are lines from Specter's own signal pages. Three more ideas come from Harmonic's VC page, again with Specter's facts only: a customer's quote under the feature it backs (card 04), a line on what the agent can reach (How it works: "…without leaving the chat", which echoes Specter's MCP launch post), and query chips in the example questions. The quote wall is Specter's own homepage section, word for word. So is the Workflow section: each tile's line is the homepage's sentence, and only the heading's "your stack" became "your AI". The API tile uses the homepage's "250+ data points per call" line rather than its "most complete and best priced API" claim, which can't be checked.

## Under the hood

- **Design:** colours, type and spacing are copied from tryspecter.com's CSS: brand blue `#586EFF` and its 50–900 scale, the gray scale, Geist and Geist Mono, the large H1 with tight tracking, the 1px framed grid, and black pill buttons with a sliding arrow. Three layout ideas come from a reference SaaS page, redone in Specter's own colours: a full-width blue hero that the product window breaks out of, with the customer logos in white; deep navy cards (Specter's 800 and 900 shades) with a dot grid and signal rings; and the hero's blue again for the closing ask. Two more come from the same page: pill section labels with an icon disc, and How it works as a workflow card of linked boxes. The logo grid, the quote cards (highlighted phrase, headshot beside the fund's logo) and the Workflow tiles are tryspecter.com's own homepage patterns, with the quotes set on navy here so they stand out, and the query chips follow Harmonic's VC page. The other accents are Specter's own motifs: a dot grid and glow in the hero, and a highlight on the key phrase of a quote. Depth comes from layered navy shadows and the scroll effects, not from gradients on text.
- **Speed:** one HTML file (about 127 KB, all CSS and JavaScript inline), two font files (about 52 KB) and six customer logos (about 43 KB) up front. Headshots and fund logos (about 10 KB) and the Workflow icons (about 34 KB) load lazily. No framework, no tracking scripts, and nothing loads from another site.
- **Accessibility:** all text passes WCAG AA contrast at desktop and mobile widths, checked on the rendered pixels as well as the CSS. The blue bands use `#4459E8`, Specter's 600 shade, where white text is 5.5:1; the brand's `#586EFF` would be only 4.1:1. Small blue text and the step numbers use the same shade. On the bands, small text is white, and the lavender headline tint (`#DADFFF`) is only used at headline size. The tabs work by keyboard and announce their state to screen readers. Each customer logo's alt text is the firm's name. The headshots and fund logos beside the quotes are hidden from screen readers, because the name and fund are already in the text, and so are the Workflow pictures and the floating signal cards, which only illustrate. The copy button has a name and says when it has copied. There's a skip link, labelled inputs and visible focus rings.
- **Motion:** one scroll handler, run once per frame, sets the header's colour (and its button's) and drives the hero glow, the chat window's tilt and the floating cards, the card stack and the links between the setup steps. The rest is CSS animation, switched by three classes on the page: `motion` (set in the head unless reduced motion is on), `fx` (set once the second script has run, so starting states that wait on it never strand anything) and `run`, which a section only gets while it's on screen, so its loops (rings, wires, the alert feed, the moving records, the quote cards' edge lights and sheens) pause when it scrolls away. Words in headings rise in with a slight blur, figures roll up like a counter, and on a mouse the demo buttons lean towards the pointer and the quote cards tilt towards it. The scroll effects move only transform and opacity, so they stay smooth, and the looping ones never run off screen. Hidden starting states only apply once JavaScript has run, so nothing is ever stuck invisible, and without JavaScript the page is complete, just still. With reduced motion turned on, everything shows in its final state and nothing moves.
- **Search and AI answers:** the title, the setup H2 and the FAQ use the Part 2 questions. Answers come first. JSON-LD covers Organization, SoftwareApplication, WebPage, HowTo and FAQPage. The canonical points to the planned tryspecter.com URL, and `noindex` keeps this practice copy out of search.

## Moving it to tryspecter.com

1. Serve it at `/use-cases/ai-deal-sourcing`, the canonical URL.
2. Delete the `robots` noindex tag.
3. Remove the UTM parameters from links and forms, since UTMs on internal links restart GA4 sessions, and track clicks with the `data-cta` attributes.
4. Point `og:url` and `og:image` at tryspecter.com.
5. Add the page to `sitemap.xml` and `llms.txt`, and link to it from /mcp.
