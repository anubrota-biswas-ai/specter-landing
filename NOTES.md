# Part 3: Landing page

**Live link:** https://anubrota-biswas-ai.github.io/specter-landing/

**Persona: early-stage VC.** Partners, principals, associates and scouts at pre-seed to Series A funds. Their job is to meet founders before the round, which is what Specter's signals do. They also have Part 2's clearest gap: asked how to use ChatGPT or Claude for deal sourcing, ChatGPT and Perplexity cite how-to blogs, not tryspecter.com/mcp. This page is that answer.

**Why the page fits**
- Their problem, in their words: a founder who left their job last week has no website, so a plain AI assistant can't see them. Customer quotes back it up.
- One next step, "Book a 15-min demo", four times, each with a risk reversal: 15-minute call, free trial, 100 free tool calls a day. The email field pre-fills Specter's own demo form.
- Then setup, prompts to copy, proof, a comparison, and "Is Specter MCP free?"
- Every fact is from tryspecter.com, with sources in fact-sheet.md.

**How it's built to show up**
- Title, H2s and FAQ match the Part 2 questions; each answer leads with a quotable sentence.
- Static HTML, so AI crawlers that skip JavaScript read everything.
- JSON-LD: FAQPage, HowTo, SoftwareApplication, and Organization (legal name, social profiles) to separate Specter from its namesakes.
- One customer count (400+ investment firms), and links into /mcp, comparisons and customer stories.
- Here it's noindex with a canonical to tryspecter.com, so it never gets cited instead of Specter. In production: remove noindex and swap UTMs for data-cta tracking.
