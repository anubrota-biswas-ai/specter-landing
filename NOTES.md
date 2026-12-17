# Part 3: Landing page

**Live link:** https://anubrota-biswas-ai.github.io/specter-landing/

**Persona: early-stage VC.** Partners, principals, associates and scouts at pre-seed to Series A funds. Their job is to meet founders before the round, which is what Specter's signals do. They also have Part 2's clearest gap: asked how to use ChatGPT or Claude for deal sourcing, ChatGPT and Perplexity cite how-to blogs, not tryspecter.com/mcp. This page is that answer.

**Why the page fits**
- The first line names them, and the headline is their goal: find founders before they raise, inside the assistant they already use.
- The hero shows the job: a chat that finds new stealth founders, then the investors already circling (Specter's own sample records).
- "Sound familiar?" names four moments they know, and one switch flips each to its fix in the same words: "Monday pipeline meeting. Same names as last week." becomes "Never the same name twice."
- One next step, "Book a 15-min demo", with the risk taken out: 15-minute call, free trial, MCP included with every seat. The email pre-fills Specter's demo form.
- Every fact is from tryspecter.com, with sources in fact-sheet.md.

**How it's built to show up**
- Title, H2s and FAQ cover all six Part 2 questions; each answer leads with a quotable sentence.
- Static HTML, so crawlers that skip JavaScript still read every answer and both sides of the switch.
- JSON-LD: FAQPage, HowTo, SoftwareApplication, and Organization (legal name, social profiles) to separate Specter from its namesakes.
- One customer count (400+ investment firms), and links into /mcp, comparisons and customer stories.
- Here it's noindex with a canonical to tryspecter.com, so it never gets cited instead of Specter. In production: remove noindex and swap UTMs for data-cta tracking.
