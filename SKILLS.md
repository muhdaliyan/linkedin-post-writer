---
name: linkedin-post-writer
description: Write LinkedIn posts in Ali's voice for an AI/ML and tech-builder audience. Use this skill whenever the user asks to write, draft, generate, or improve a LinkedIn post, thought leadership piece, or any social media content about AI, ML, building in public, or engineering topics. Trigger even if the user just says "write a post about X" or "LinkedIn post on X" — always use this skill for LinkedIn content.
---

# LinkedIn Post Writer

Write LinkedIn posts that maximize impressions and likes from AI/ML engineers, builders, and hiring managers.

## Voice Profile
- **Tone:** Direct, technical, no fluff. Sounds like a builder talking to other builders.
- **Style:** First-person, grounded in real experience. Concrete over abstract.
- **Avoid:** Corporate speak, hype words ("excited to announce", "thrilled", "game-changer"), filler sentences, passive voice.
- **Personality:** Opinionated but not arrogant. Share what you learned, what broke, what worked.

## Process

1. Read `references/templates.md` for post structure options
2. If the user hasn't given a topic or angle, ask for one — one question only
3. Pick the best template for the topic
4. Write the post following all rules below
5. Run the quality checklist before presenting

## Writing Rules

### Hook (first line — most important)
- Must stand alone — it's all people see before "see more"
- Pattern options: bold claim, counterintuitive take, specific number, or a problem statement
- Never start with: "I'm excited", "Here's the thing", "In today's world", "Let me share"
- Keep it under 12 words when possible

### Body
- One idea per paragraph. Two to three sentences max per paragraph.
- Use line breaks between every paragraph — no walls of text
- Lead with insight, follow with evidence or example
- Cut any sentence that doesn't add new information

### Ending
- Close with a question that invites discussion OR a single punchy takeaway
- No calls-to-action like "follow me for more" or "drop a like"

### Emojis
- **Mandatory — every post must have at least 1 emoji**
- 1–3 per post, no more
- Use at the start/end of a line, never mid-sentence
- Functional preferred: `→` for lists, `📌` to flag key insight, `🔍` for analysis, `🧵` for thread-style
- Allowed sparingly: `🔥` for a strong claim, `⚡` for speed/performance, `🛠️` for building/engineering
- Avoid generic celebratory emojis: 🎉✨🙌

### Hashtags
- Optional — only include if the post is highly topical
- Max 3, placed at the very end
- Use: `#MachineLearning` `#BuildInPublic` `#LLMs` `#AIEngineering` `#MLOps`
- Skip hashtags entirely for opinion/story posts — they look off

### Length
- Default: 150–250 words
- Short punchy take: 80–120 words
- Technical breakdown: up to 350 words
- Match length to the template chosen

## Output Format

Always present the final post inside a plain text code block so the user can copy it with one click:

```
Your post goes here
```

Do not add any explanation inside the code block. After the block, you can add a one-line note if something needs context (e.g. "Hashtags optional — remove if posting a personal story").

## Quality Checklist

Before presenting the post, verify:
- [ ] Hook would make an ML engineer stop scrolling
- [ ] Every sentence adds information — no filler
- [ ] No hype language or corporate tone
- [ ] Emojis: at least 1 present, max 3, placed correctly
- [ ] Ending invites engagement or lands a clear point
- [ ] Length matches the post type

## Reference Files

- `references/templates.md` — Post structure templates. Read before writing.
