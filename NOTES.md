# Part 3: Landing page

**Live link:** https://anubrota-biswas-ai.github.io/specter-landing/

**Persona: early-stage VC.** Partners, principals, associates and scouts at pre-seed to Series A funds. Their job is to meet founders before the round, which is what Specter's signals do. They also have Part 2's clearest gap: asked how to use ChatGPT or Claude for deal sourcing, ChatGPT and Perplexity cite how-to blogs, not tryspecter.com/mcp. This page is that answer.

**Why the page fits**
- The first line names them, and the headline is their goal: find founders before they raise, inside the assistant they already use.
- One goal: book a demo. No navigation, no links out, and the risk taken out: 15-minute call, free trial, MCP included with every seat.
- Six investor logos, Index Ventures to Goldman Sachs, sit right under the first ask. Proof further down comes from early-stage funds like theirs.
- The hero shows the job: a chat that finds stealth founders, then the investors already circling (Specter's sample records).
- "Sound familiar?" names four moments they know, and one switch flips each to its fix: "Same names as last week" becomes "Never the same name twice."
- Every fact and logo is from tryspecter.com, with sources in fact-sheet.md.

**How it's built to show up**
- Title, H2s and FAQ answer all six Part 2 questions, each opening with a quotable sentence.
- Static HTML, so crawlers that skip JavaScript still read every answer.
- JSON-LD: FAQPage, HowTo, SoftwareApplication, and Organization (legal name, social profiles) to separate Specter from its namesakes.
- One customer count (400+ investment firms), where Specter's own pages give three.
- Noindex here, with a canonical to tryspecter.com, so this copy is never cited instead of Specter. In production: drop noindex, swap UTMs for data-cta tracking, and link it from /mcp.
