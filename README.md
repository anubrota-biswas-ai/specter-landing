# AI deal sourcing page for early-stage VCs (Specter concept)

A one-page landing page for the Specter Growth Marketer Challenge, Part 3. It's a concept page, not an official Specter page.

**Live:** https://anubrota-biswas-ai.github.io/specter-landing/

| File | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and a little JavaScript in one file. No build step. |
| `assets/` | Geist fonts (self-hosted, OFL licence), the Specter mark (favicon and hero badge), the home-screen icon, the link-preview image, six customer logos from tryspecter.com's homepage strip, and four fund logos for the quote wall (all resized). |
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
| Hero | Names the reader, states their goal, shows the job being done. | A full-width band of Specter blue that gives way to white partway down the chat window. "For early-stage VCs" in a badge with the Specter mark, then "Meet founders before the round." The email form sends a GET request to `tryspecter.com/contact?email=…`, which pre-fills Specter's own demo form (tested). Hidden UTM fields tag it (`utm_content=hero`). Under it, "Trusted by 400+ investment firms" with six logos from tryspecter.com's homepage strip, turned white for the blue and set in a framed grid with thin lines between them, like the homepage's own logo strip. The chat is HTML, not an image: two tabs ("Who just left to build", "Who's already circling") that also work with arrow keys, a typed question, an answer that builds step by step, a Replay button, and Save and Not now buttons that respond. The window tilts up into place as you scroll to it, then plays once. The records are Specter's public samples. |
| Section labels | Tell the reader where they are. | Each section opens with a grey pill label and a small black icon disc, the same family as the hero badge. The icons are hidden from screen readers. |
| Sound familiar? | Four pains in the reader's words, each with its fix: sourcing, stealth, timing, outreach. | Each card is deep Specter navy, with the pain, a fix heading, one line of detail and a small product visual (hidden on phones). The outreach card ends with Raphael Budday's full quote, the line its pain comes from. The cards stick and stack as you scroll, and the ones behind shrink and darken a little. If a card is taller than the screen allows, they scroll normally instead. |
| How it works | Three setup steps from /mcp, what you get once connected, four example questions, then a demo button for anyone without an account. | One navy card laid out like a workflow: three linked boxes, each with an icon, the step and its number. The links fill white as you scroll and each box lights up in turn (on phones the boxes stack and the links run down). The server URL is plain text that selects in one click. In the example questions, the parts you'd swap are chips: white for examples ("OpenAI", "seed-stage AI"), outlined for placeholders ("[company]"). They aren't buttons. The demo button is tagged `utm_content=how`. |
| Proof | Results from early-stage funds. | Venture Stars leads: "around 5 hours" is struck through and "about 5 minutes" highlighted as it comes into view. Endurance Ventures (3 of 12) and Venture Stars (2 deals) sit beside it. Then a wall of four investor quotes, from Underscore VC, Leaders Fund, Moonfire and Bonfire Ventures, taken from tryspecter.com's "Powering over 400 teams in VC, PE, M&A and GTM" section and styled the same way: white cards on a hatched panel, with the phrase Specter highlights highlighted here too. Each speaker gets their initials beside their fund's logo, not a headshot. All quoted exactly, with sources named but not linked. |
| FAQ | All six Part 2 questions, plus write access and CRM, each answered in the first sentence. | Native `<details>`, so it works without JavaScript. The same text is in the FAQPage structured data. |
| Final CTA | One last ask. | The hero's blue again, full width. Second email form (`utm_content=final`), with MCP, free calls and pricing in one line under it. |
| Footer | Says it's a concept page. | One line: not an official Specter page, and every fact comes from tryspecter.com. The sources, with links, are in `fact-sheet.md`, so the page itself offers no way out. |

## Copy sources

Every Specter claim is Specter's own, with the exact wording and URL in `fact-sheet.md`. The shape of the fix lines borrows from Grata's solution pages (the reader's questions, "sooner") and Harmonic's VC page ("Find the best founders first"). No sentence or claim is taken from either: "Reach stealth founders before anyone else" and "Be in the conversation first" are lines from Specter's own signal pages. Three more ideas come from Harmonic's VC page, again with Specter's facts only: a customer's quote under the feature it backs (card 04), a line on what the agent can reach (How it works: "…without leaving the chat", which echoes Specter's MCP launch post), and query chips in the example questions. The quote wall is Specter's own homepage section, word for word.

## Under the hood

- **Design:** colours, type and spacing are copied from tryspecter.com's CSS: brand blue `#586EFF` and its 50–900 scale, the gray scale, Geist and Geist Mono, the large H1 with tight tracking, the 1px framed grid, and black pill buttons with a sliding arrow. Three layout ideas come from a reference SaaS page, redone in Specter's own colours: a full-width blue hero that the product window breaks out of, with the customer logos in white; deep navy cards (Specter's 800 and 900 shades) with a dot grid and signal rings; and the hero's blue again for the closing ask. Two more come from the same page: pill section labels with an icon disc, and How it works as a workflow card of linked boxes. The logo grid and the hatched quote wall are tryspecter.com's own homepage patterns, and the query chips follow Harmonic's VC page. The other accents are Specter's own motifs: a dot grid and glow in the hero, and a highlight on the key phrase of a quote. Depth comes from layered navy shadows and the scroll effects, not from gradients on text.
- **Speed:** one HTML file (about 80 KB), two font files (about 51 KB), six customer logos (about 42 KB) and four tiny fund logos (3 KB, loaded lazily). No framework, no tracking scripts, and nothing loads from another site.
- **Accessibility:** all text passes WCAG AA contrast at desktop and mobile widths, checked on the rendered pixels as well as the CSS. The blue bands use `#4459E8`, Specter's 600 shade, where white text is 5.5:1; the brand's `#586EFF` would be only 4.1:1. Small blue text and the step numbers use the same shade. On the bands, small text is white, and the lavender headline tint (`#DADFFF`) is only used at headline size. The tabs work by keyboard and announce their state to screen readers. Each customer logo's alt text is the firm's name; the fund logos and initials beside the quotes are hidden from screen readers, because the name and fund are already in the text. There's a skip link, labelled inputs and visible focus rings.
- **Motion:** one scroll handler, run once per frame, sets the header's colour (and its button's) and drives the hero glow, the chat window's tilt, the card stack and the links between the setup steps. The header changes colour with a class, and the scroll effects move only transform and opacity, so they stay smooth. Hidden starting states only apply once JavaScript has run, so nothing is ever stuck invisible. With reduced motion turned on, everything shows in its final state and nothing moves.
- **Search and AI answers:** the title, the setup H2 and the FAQ use the Part 2 questions. Answers come first. JSON-LD covers Organization, SoftwareApplication, WebPage, HowTo and FAQPage. The canonical points to the planned tryspecter.com URL, and `noindex` keeps this practice copy out of search.

## Moving it to tryspecter.com

1. Serve it at `/use-cases/ai-deal-sourcing`, the canonical URL.
2. Delete the `robots` noindex tag.
3. Remove the UTM parameters from links and forms, since UTMs on internal links restart GA4 sessions, and track clicks with the `data-cta` attributes.
4. Point `og:url` and `og:image` at tryspecter.com.
5. Add the page to `sitemap.xml` and `llms.txt`, and link to it from /mcp.
