# Icebreaker library

Curated opener prompts grouped by meeting type. Each is designed to be answered
in one word or a couple of taps, and lists the recommended CrowdHum
visualization. All are work-safe and inclusive: anyone can answer without being
put on the spot or sharing personal details.

Default visualization for open prompts is `word-cloud`. Use `rising-bubbles` or
`ranking` where the prompt offers a small fixed set of options, and `grid-2x2` when
the prompt plots people on two dimensions (it needs `axisLabels`).

## Standup / daily sync (fast, low-key)

- "One word for how today's going." — `word-cloud`
- "One word for your focus today." — `word-cloud`
- "Energy check: one word." — `word-cloud`
- "Blocked or flowing?" — `rising-bubbles` (Blocked / Flowing / Somewhere between)

## Retro (reflective)

- "One word for how last sprint felt." — `word-cloud`
- "What should we do more of?" — `word-cloud`
- "Sprint in one emoji." — `word-cloud`
- "How confident are we in the plan?" — `grid-2x2` (axisLabels: Confident / Unsure, Early / Late)

## Kickoff / project start (energizing)

- "One word for what success looks like." — `word-cloud`
- "What are you most excited to build?" — `word-cloud`
- "Pick our team spirit animal." — `rising-bubbles` (offer 4–5 fun options)
- "One word for how you're feeling about this project." — `word-cloud`

## All-hands / town hall (broad, inclusive)

- "One word for this quarter so far." — `word-cloud`
- "What's on your mind heading into today?" — `word-cloud`
- "What do you want leadership to address?" — `qa` (upvoting on)
- "Where should we focus next?" — `ranking` (seed with 3–4 real options)

## Training / workshop (prime the topic)

- "One word for how familiar you are with <topic>." — `word-cloud`
- "What do you most want to learn today?" — `word-cloud`
- "Rate your comfort with <topic>." — `rising-bubbles` (New / Getting there / Confident / Expert)
- "Which example should we work through first?" — `ranking`

## Offsite / team building (playful)

- "If our team were a city, which one?" — `word-cloud`
- "One word for what makes this team work." — `word-cloud`
- "Pick our walk-on song vibe." — `rising-bubbles` (offer a few options)
- "Coffee, tea, or chaos?" — `rising-bubbles`

## External / mixed audience (safe, universal)

- "Where are you joining from? (one word)" — `word-cloud`
- "One word for what brought you here today." — `word-cloud`
- "How are you feeling about <topic>?" — `word-cloud`
- "What do you hope to take away?" — `word-cloud`

## Usage notes

- Offer ONE strong pick matched to the meeting, not the whole list.
- Swap in the meeting's real topic/options where a prompt has `<topic>` or asks
  for options — a specific prompt beats a generic one.
- Keep choices to 2–6 for `rising-bubbles`/`ranking`; open prompts need none.
- The presenter controls the reveal — never auto-reveal.
