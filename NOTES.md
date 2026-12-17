# Part 3: Landing page

**Live link:** https://anubrota-biswas-ai.github.io/specter-landing/

**Persona: early-stage VC.** Investors at pre-seed to Series A funds. Their job is to meet founders before the round, which is what Specter's signals do, and Specter's comparison pages list them first under "Choose Specter". They also have Part 2's clearest gap: asked how to use ChatGPT or Claude for deal sourcing, ChatGPT and Perplexity cite how-to blogs, not tryspecter.com/mcp. This page is that answer.

**Why the page fits**
- The pill names them, and the headline is their goal: "Meet founders before the round."
- One goal: book a demo. No navigation, no links out. A 15-minute call, then a free trial.
- Four pains in their words, each with its fix: their AI lists companies everyone knows (live data), the best founders are in stealth (talent signals), they hear about rounds late (interest signals), and warm intros run out (scored signals to reach out cold).
- Proof comes from funds like theirs, quoted exactly: Venture Stars and Endurance Ventures with numbers, then four investors from Specter's homepage (Underscore VC, Leaders Fund, Moonfire, Bonfire Ventures). Six investor logos sit under the first ask.
- Fix lines borrow Grata's and Harmonic's shape ("find the best founders first"); every claim is Specter's own, sourced in fact-sheet.md.

**How it's built to show up**
- The title, the setup section's H2 and the FAQ answer all six Part 2 questions, each opening with a quotable sentence.
- Static HTML, so crawlers that skip JavaScript still read every answer.
- JSON-LD: FAQPage, HowTo, SoftwareApplication, and Organization (legal name, social profiles) to separate Specter from its namesakes.
- One customer count (400+ investment firms), where Specter's own pages give three.
- Noindex here, with a canonical to tryspecter.com, so this copy is never cited instead of Specter. In production: drop noindex, swap UTMs for data-cta tracking, and link it from /mcp.
