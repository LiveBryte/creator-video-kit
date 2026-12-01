# Voiceover over b-roll

They narrate (a routine, a day, a story) while clips play on screen. It feels like a mini vlog. A strong text hook opens it.

## What they need to give you

1. **Their voice.** Either a voice memo, or a video of them talking. A video is better: the kit can open on their face for the first sentence (`--face-first`), which makes people stop scrolling.
2. **3 to 15 short clips (b-roll)** of whatever the story is about. 3-10 seconds each, phone held upright.

If they only have a few clips, that's fine: the kit takes different moments from each one so the video doesn't feel repetitive. Fewer than 3 will feel repetitive, so ask for a couple more if you can.

## What the finished video looks like

- Their narration with every pause cut. Their words are unchanged.
- The picture changes every 2-3 seconds, always at the start of a phrase, so cuts land with the speech.
- Clips play in the order they gave them, repeating if needed. Clip sound is off, so only the voice plays.
- Hook on top for the first 3 seconds, captions at chest height (same look as the talking-head video).
- Everything is cropped to fill a vertical phone screen.
- Tip: b-roll works best over facts and details; their face works best on the emotional moments.

## Steps

1. `frame` on the voice file (if it's a video) and on 2-3 clips. Check: vertical? Anything that shouldn't be on screen? (See "Clip check" below.)
2. `sentences` on the voice file. Proofread `words.json` and check the narration for dead air independently of the word timings.
3. Use the supplied hook if there is one. Suggest hooks after exporting the first cut.
4. Keep the supplied clip order unless they request a different one.
5. Run `voiceover <voice> <work> --clips <clip1> <clip2> ... --hook "..." [--face-first] [--remove S-E] --out <file>`.
6. `frame` the finished video at 1 second and in the middle. Check the hook and captions, that the shots change, and that no unintended pauses remain. Deliver the export before offering brand or hook suggestions.

## Clip check (look at the frames)

Flag, kindly, if you see:
- **Competing brands** clearly visible in a sponsored video.
- **Children's faces** clearly visible: ask if they're comfortable with that. It's their call.
- **Private info:** addresses, license plates, screens with personal details.
- Anything their brand file says to keep off screen.

## Options

- Shots feel too fast: `--shot-min 2.5 --shot-max 4.5`. Too slow: `--shot-min 1.4 --shot-max 2.5`.
- Captions already in the clips: still add captions (they come from the voice), but tell them the clips' own text may show through.
- Voice memo with no video: leave out `--face-first`.
