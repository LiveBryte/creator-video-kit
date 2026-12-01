# Setting up their brand

Do this when they say "set up my brand", or want videos checked against their brand and `~/.creator-video-kit/my-brand.md` doesn't exist. It takes about five minutes. Ask one question at a time, in plain words. Skip any question they don't care about.

## Questions

1. "What's the brand or product, in a sentence or two?" (If they're just posting for themselves, ask what their page is about.)
2. "How do you want it to sound? Give me three words." (e.g. warm, funny, calm)
3. "Is there anything you should never say about it?" Offer examples that fit what they told you:
   - Supplements, skincare, wellness, food: claims that it treats, cures or prevents anything, or names a disease or condition.
   - Money, coaching, courses: promised income or results.
   - Anything: competitor names, swearing, prices that change often.
4. "Is it a product someone pays you to talk about, or gives you for free?" If yes, they need to disclose it when they post (see `posting-rules.md`).
5. "Are there names or words I might spell wrong when I write down what you say?" (brand name, product names, their own name)
6. "Anything you want me to flag but not block?" (e.g. discount codes, prices, specific results)

## What to save

Write `~/.creator-video-kit/my-brand.md` using their answers, in this shape:

```markdown
# My brand

## What it is
<one or two sentences>

## Voice
<their three words, plus one line on what that sounds like>

## Must fix: never say
- <each item, with an example line>

## Worth a look: flag, don't block
- <each item>

## Safe and great
- <what they want more of>

## When posting
- <disclosure needs, required captions or disclaimers>
```

Write `~/.creator-video-kit/word-fixes.json` from question 5: each way Whisper might mishear a name, mapped to the right spelling, e.g. `{"Kway Coffee": "Quay Coffee", "Kway": "Quay"}`. Lowercase or capitals don't matter on the left side.

Read the brand file back to them in a short summary and ask "Anything to change?" Tell them they can say "update my brand" any time.

If their product is a supplement, food, skincare, medical or financial product, tell them once, kindly: "I'll catch the common risky lines, but I'm not a lawyer. For ads you're paying to run, have someone who knows the rules for your product look at your claims."
