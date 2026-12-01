# Talking-head yap

They talk straight to the camera in a real setting (kitchen, car, backyard). The edit makes it feel quick and alive without changing what they said.

## What the finished video looks like

- **No dead air.** Every pause longer than about a quarter second is cut. Their words stay exactly as they said them.
- **Hook on top for the first 3 seconds.** Dark text on a soft white box near the top of the frame. Under 10 words.
- **Captions underneath.** White, bold, capital letters, 1-3 words at a time, sitting at chest height so they don't cover the face or the app buttons.
- **Length:** whatever they said, minus the pauses. 30-75 seconds is normal. Don't cut lines just to make it shorter unless they ask.

## Writing hook options

The hook is what stops the scroll. Build it from their first sentence or their strongest line, in their words.

Good hook patterns:
- Their opening line, tightened: "Nobody warned me about this part"
- The moment: "I walked into a room and forgot why. Again."
- The surprise: "I didn't expect this to be the hardest part"
- The question: "Is this actually worth it? Here's what I found"

Rules:
- Under 10 words. Sentence case, not all capitals.
- About their experience, not a sales line. "I couldn't finish a sentence" beats "Buy this today."
- Must pass `posting-rules.md` and their brand file, the same as anything they say.
- Make the hook different from the closing line, so the ending still lands.
- No prices or discounts in the hook.

## When to change the defaults

- **Captions already burned in** (you see words on the `frame` image that they didn't add): use `--no-captions` so there aren't two sets.
- **They talk very fast and it feels breathless after cutting:** re-run with `--max-pause 0.4`.
- **They want a line gone** (a stumble, a risky claim, an old offer): find its seconds in `sentences` and add `--remove START-END`. You can add `--remove` more than once.
- **Horizontal video:** it still works, but tell them vertical (phone held upright) works much better and ask if they can re-film.
- **Hook should stay up longer** (a long hook): `--hook-seconds 4`.
