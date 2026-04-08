# Feynman Technique Skill

Socratic tutoring that builds deep, transferable understanding of any topic using the Feynman Technique — explain simply, have the learner explain back, diagnose gaps, repeat until mastery.

## Usage

```
/feynman "<what you want to learn>"
/feynman "value streams"
```

Pass any topic as the argument. If no topic is provided, Claude will ask what you want to learn.

## How It Works

1. **Claude explains** the topic in plain language (~150 words, one analogy, no jargon)
2. **You explain it back** in your own words
3. **Claude scores you 1-10** and identifies only what you got wrong or missed
4. **Claude re-teaches just the gaps** (~100 words) and asks you to try again
5. **Loop** until you score 9+
6. **Completion** — Claude gives you a one-sentence definition you could use to teach someone else

After mastery, you can ask to go deeper on any sub-topic and the cycle repeats.

## What Makes It Different

- **One layer at a time.** It won't pile on new concepts before you've demonstrated understanding of the current one.
- **No re-teaching what you know.** If you nailed something, it moves on.
- **Analogies are flagged.** Every analogy is labeled as an analogy so you don't confuse the metaphor for the real thing.
- **Scoring is calibrated.** 9-10 means you could teach it. 5-6 means partial understanding. Below 4 means fundamental gaps.

## Tips

- Don't try to be precise on your first attempt — just say what you think it means in your own words
- If you score 7-8, focus your retry on just the bullets Claude listed
- Ask "go deeper" after completion to layer on more advanced concepts
- Works for any domain — technical, business, design, strategy