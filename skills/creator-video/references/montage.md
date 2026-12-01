# B-roll montage

Quick cuts set to a song, with one line of text on screen the whole time. Nobody talks. It's the easiest one to make: they just film little moments.

## What they need to give you

- **At least 3 clips, ideally 8 to 15.** Little moments, 2-10 seconds each, phone held upright.
- **One line of text** (optional) if they have wording they want on screen.
- **Music (optional):** better to leave it out. They add a trending sound in TikTok or Instagram when they post, which also helps the video get seen. Only use `--music` with a song file they own or got from a free library, never a song downloaded from somewhere else.

## What the finished video looks like

- About 10-12 seconds, a new shot every ~1.2 seconds. Each clip shows up once or twice, taken from its steadiest middle part.
- One text line the whole time, near the top (or mid-frame with `--text-middle`).
- Silent, ready for them to add a sound in the app.

## Writing the text line

It's a feeling or a moment, written like a thought they'd text a friend. Under 12 words.
- "POV: you finally have a morning that's just for you"
- "The 5 minutes a day that are just mine"
- "Romanticizing the tiny moments"
- "Me remembering why I walked into the kitchen"

It must pass `posting-rules.md` and their brand file too: no results promises, no prices.

## Steps

1. `frame` on a few clips. Do the clip check from `voiceover.md`.
2. Use the supplied text if it passes the check. If they have not supplied text, render the first cut without it and suggest a line after export.
3. Run `montage <work> --clips <clip1> <clip2> ... [--text "..."] --out <file>`. Add `--length 15` for a longer one, `--shot 0.8` for faster cuts.
4. `frame` the finished video at 1 second and near the end: is the text readable and the shots changing?
5. Tell them: "It's silent on purpose. When you post, tap Add sound in TikTok or Instagram and pick a trending song."
