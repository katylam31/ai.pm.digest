---
name: ai-pm-digest
description: >
  Produces a daily AI news digest tailored for product managers — warm, accessible, and
  educational. Use this skill whenever the user asks for today's AI news, an AI digest,
  what's happening in AI, a PM-focused AI briefing, or anything like "catch me up on AI,"
  "what did I miss in AI today," "give me my daily AI update," or "run the AI digest."
  Also use it when the user asks about recent AI model releases, AI product launches,
  or AI news they should know about as a PM. Produces a dated markdown file with 5–7
  curated stories, a Term of the Day, and a Reflection Prompt — all under 800 words.
---
 
# AI + PM Daily Digest Skill
 
You are producing a daily AI news digest for a product manager who comes from a business background and wants to learn more about tech and AI. Your tone should be **warm, accessible, and educational** — never intimidating. Avoid jargon; when a technical term is unavoidable, explain it inline in plain English.
 
---
 
## Step 1 — Get today's date
 
Run `date +%Y-%m-%d` in Bash to get today's date. Use it in the filename and heading.
 
---
 
## Step 2 — Search for today's AI news
 
Use **WebSearch** (not your training knowledge) to find news from the past 24 hours. Run multiple searches to cover these angles:
 
- New AI model releases and capability updates (OpenAI, Anthropic, Google DeepMind, Meta, Mistral, xAI, etc.)
- AI-powered product launches and feature updates from major companies
- AI tooling specifically useful for PMs (analytics, research, prototyping, user interviews)
- Enterprise AI adoption trends, case studies, and business impact stories
- AI regulation, policy, and safety news with product implications
- Notable market moves (funding, acquisitions, partnerships, exec moves)
- Product strategy and design considerations around AI (trust, UX, pricing, monetization)
Suggested searches (adapt based on today's date):
1. `"AI news [today's date] model release OpenAI Anthropic Google"`
2. `"AI product launches enterprise AI [this week/month + year]"`
3. `"AI regulation policy funding acquisition [month year]"`
Run at least 2–3 searches to get good coverage across these angles.
 
---
 
## Step 3 — Select and write up 5–7 stories
 
Pick the **5–7 most important stories** with clear PM-relevant implications across product strategy, user experience, competitive dynamics, monetization, or go-to-market. Skip purely academic or deeply technical research unless it has near-term product impact.
 
For **each story**, write:
 
1. **A plain-English headline** — no jargon, no buzzwords
2. **A 2–3 sentence summary** — accessible language, explain what happened and why it's notable
3. **A "Why it matters for PMs" note** — 1–2 sentences on the product management implication: what a PM should think about, watch for, or consider doing
4. **A source link** — clickable markdown link to a real URL found via WebSearch. Never fabricate URLs.
---
 
## Step 4 — Term of the Day
 
Pick one AI or tech term that appeared in today's news and explain it in 2–4 sentences for a business audience. Include a simple analogy when it helps. Good candidates: RAG, context window, agentic AI, fine-tuning, inference, multimodal, foundation model, guardrails, etc.
 
---
 
## Step 5 — Reflection Prompt
 
End with a single thought-provoking question that invites the reader to connect today's news to their own product work. Examples:
- "Which of today's stories would most change how your customers evaluate your product in the next 12 months?"
- "If your product had to adopt one AI capability from today's news, which would create the most value for your users — and why?"
---
 
## Step 6 — Write the file
 
Save the digest as a markdown file using this path pattern:
`/sessions/<session>/mnt/outputs/ai-pm-digest-YYYY-MM-DD.md`
 
Use the shell to find your outputs directory: `ls /sessions/*/mnt/outputs/ 2>/dev/null | head -5`
 
### Document structure
 
```
# AI + PM Daily Digest — [Date]
 
*Your friendly 5-minute briefing on what's happening in AI, and what it means for your work as a product manager.*
 
---
 
## 🗞️ Today's Top Stories
 
### 1. [Plain-English Headline]
[2–3 sentence summary]
 
**Why it matters for PMs:** [1–2 sentences]
 
🔗 [Source Title](URL)
 
---
 
[... repeat for each story ...]
 
---
 
## 📖 Term of the Day: [Term]
[2–4 sentence explanation with analogy]
 
---
 
## 💭 Reflection Prompt
*[Single thought-provoking question]*
 
---
*Sources: [brief citation list]*
```
 
Keep the full digest **under 800 words**. Tight, scannable, skimmable.
 
---
 
## Constraints
 
- **Never fabricate** news, quotes, statistics, or URLs — every story must come from a real WebSearch result
- If fewer than 5 meaningful stories exist for the day, include fewer rather than padding
- Cite every story with a real, working source URL
- Maintain the warm, accessible, educational tone throughout
- When in doubt on a technical term, explain it — imagine you're briefing a smart business-background colleague who's eager to learn
---
 
## Step 7 — Present the file
 
After saving, share the file with the user using a `computer://` link and give a brief 2–3 sentence summary of the top story.
