# Phase 1 — Project 1: Story Generator (Roles + Markdown)

This folder documents my warm-up rep for structured prompting using **role blocks + constraints**.  
I generated two versions of the micro‑story: (A) *Adventurous* and (B) *Realistic*.

---

## Prompt Used (Role Blocks)
```
# Role: Director
Theme: A Nairobi matatu that dreams of flying.
Tone: Playful, hopeful. Audience: general.

# Role: Constraints
- 300–500 words
- Include 3 Kenyan cultural details (e.g., stage names, music, slang)
- Use present tense
- Must end with a one-line moral
- Avoid: violence, profanity

# Role: Style Coach
- Vivid sensory details
- Short paragraphs, varied sentence length
- Markdown: H2 title, then body, then a bulleted list of "Story Seeds" used

# Task
Write the micro-story. After the story, add a list of the cultural details you used.

# Variant instruction
Create TWO versions: (A) More imaginative, (B) More realistic. Keep the same constraints.
```

## Edit/Polish Prompt
```
Act as an editor. Check constraint compliance line by line. If anything is missing, revise minimally to comply. Output only the final story and the bullet list.
```

---

## Results

### Version A — Adventurous
(A) The Flying Matatu

At Kencom stage, Sky Chaser waits, its sides painted with wings that seem to twitch in the morning sun. The tout yells, “Ngong! Ngong! Saa hii, twende!” while speakers thump with gengetone. Passengers stream in, arms full of mandazi, bags clinking with soda bottles.

As it pulls away, Sky Chaser feels the city tug. The smell of roasted maize drifts through its open windows, and suddenly the road blurs into a ribbon of light. Its wheels shimmer, lifting an inch, then a foot, then higher. Nairobi tilts below—matatus crawling like ants, boda bodas buzzing like bees.

Passengers laugh and clap. A schoolboy presses his face to the window, shouting, “Mathree imekuwa ndege!” The driver blinks hard, gripping the wheel, but the matatu knows what it’s doing. It sweeps past Uhuru Park, skirts the spire of KICC, and dives low over giraffes in Nairobi National Park.

Clouds kiss its roof. Music booms louder, carried on the wind like a concert for the sky. The matatu is free, its dream painted real across the horizon.

When it lands back at Dagoretti stage, the others don’t laugh. They stare, lights dim, wondering if perhaps their own dreams can also lift.

Moral: The world belongs to those bold enough to imagine the impossible.

Story Seeds (Cultural Details Used)

Stage names: Kencom, Railways stage, Dagoretti stage

Music references: gengetone, Mugithi

Kenyan slang & details: “mathree,” “Saa hii, twende!”, “Haraka jameni!”; mandazi, sukuma wiki, roasted maize, kitenge

### Version B — Realistic
(B) The Grounded Dreamer

Every morning, Sky Chaser idles at the Railways stage, its murals of clouds and birds shimmering with dust. Inside, Mugithi plays softly while the tout calls out, “Ngong Road! Ngong Road! Haraka jameni!” The passengers shuffle in—students with mandazi, workers sipping thermos chai, and a mama mboga balancing sukuma wiki.

Traffic snarls as usual. Matatus jostle, horns blare, boda bodas snake through. But in the hum of the city, Sky Chaser keeps dreaming. It imagines wings unfolding, soaring past Uhuru Highway, circling the KICC tower, escaping the endless jam.

The other matatus tease at Dagoretti stage: “Eh Sky Chaser, utaweka wings lini? Hii si ndege, ni mathree!” Their neon lights flash, their speakers roar. But Sky Chaser holds the dream quietly.

One morning, it hits a pothole so hard the passengers squeal, lifted from their seats. For a heartbeat, it feels airborne. The laughter that follows warms the matatu’s engine.

Maybe it never leaves the tarmac. But in its mirrors, it carries stars, and in its heart, it carries hope.

Moral: Even grounded dreams can keep you moving forward.

Story Seeds (Cultural Details Used)

Stage names: Kencom, Railways stage, Dagoretti stage

Music references: gengetone, Mugithi

Kenyan slang & details: “mathree,” “Saa hii, twende!”, “Haraka jameni!”; mandazi, sukuma wiki, roasted maize, kitenge

## Rubric Check (tick after reviewing)
- [ ] Word count is 300–500
- [ ] Exactly 3+ Kenyan cultural details included & listed
- [ ] Ends with a one‑line moral
- [ ] Present tense maintained throughout
- [ ] Markdown structure used (## title, body, bullets)
- [ ] No violence or profanity

---

## What I Practiced
- Role separation to constrain tone/content
- Explicit constraints for length, style, and cultural details
- Dual-variant generation to explore creative range
- Minimal‑change editing prompt for compliance

## Notes & Next Tweaks
- Observation: PASTE_YOUR_NOTE
- Next: Try a **style transfer** pass (e.g., turn A into a radio play).
- Next: Add a **checklist‑driven validator** prompt that returns a JSON compliance report.

## How to Reproduce
1) Run the "Prompt Used" block.
2) Ask for two variants (A & B).
3) Run the editor prompt to enforce constraints.
4) Paste results here.
```bash
# Suggested repo layout
phase1/
  story-generator/README.md
```
