# meme-ranker

A vector function that ranks a collection of memes from best to worst by evaluating humor, relatability, and originality.

## Overview

`meme-ranker` accepts a set of memes and produces a ranked ordering from strongest to weakest. Rather than scoring memes in isolation, it compares them against one another to determine which are the most effective overall. The function's output is a probability distribution across the input memes, where higher values indicate higher-ranked memes.

## Input

The function accepts an **array of memes** with a minimum of 2 items. Each item in the array can be either:

- **Image** — A static image meme (e.g., image macro, screenshot, captioned photo)
- **Video** — A video meme (e.g., short clip, animated format)

```
Input: [meme_1, meme_2, ..., meme_n]   (n ≥ 2)
```

## Output

The function outputs an array of numbers with the same length as the input, where each number represents the relative ranking weight of the corresponding meme. The values sum to 1, forming a probability distribution. Higher values indicate better-ranked memes.

```
Output: [0.45, 0.35, 0.12, 0.08]   (sums to 1.0)
```

In this example, the first meme ranks highest and the fourth meme ranks lowest.

## Evaluation Criteria

The function evaluates memes across three core dimensions, each handled by a dedicated sub-task:

### 1. Humor (Vector Ranking)

Memes are ranked relative to each other by comedic effectiveness. The evaluation considers:

- **Surprise and subversion** — Does the meme defy expectations in a way that delights?
- **Timing and economy** — Is the joke delivered with precision, without over-explaining?
- **Comedic devices** — Does it use irony, exaggeration, or absurdity effectively?
- **Juxtaposition** — Are the visual and textual elements combined cleverly?

A meme that provokes a stronger, more immediate comedic reaction ranks higher.

### 2. Relatability (Individual Scoring)

Each meme is scored independently on how broadly it resonates with shared human experiences. The evaluation considers:

- **Universality** — Does it tap into feelings and situations most people recognize?
- **Emotional resonance** — Does it shift the reaction from "that's funny" to "that's literally me"?
- **Breadth of appeal** — Is it rooted in common experiences rather than niche scenarios?

Memes connected to widely felt experiences score higher because relatability drives sharing and virality.

### 3. Originality (Vector Ranking)

Memes are ranked relative to each other by freshness and creativity. The evaluation considers:

- **Novel presentation** — Does it introduce a surprising visual choice or unconventional format?
- **Creative twists** — Does it use a familiar template in an unexpected way?
- **Freshness** — Does it feel like a new discovery rather than a rehash?

Memes that push creative boundaries rank higher than those recycling widely circulated jokes or formats.

## How Rankings Are Produced

The three evaluation dimensions are combined into a single holistic ranking through weighted averaging. This means:

- A meme that is hilarious but niche may rank below one that is moderately funny but universally relatable.
- A meme that is highly original but not particularly funny may rank below a well-executed twist on a familiar format.
- The highest-ranked memes succeed across multiple dimensions simultaneously.

## Use Cases

- **Social media management** — Select the most impactful meme from a batch before posting to a brand's account.
- **Meme contests** — Provide structured, consistent judging for community competitions.
- **Content curation** — Surface the highest-quality memes in feeds and aggregation platforms.
- **Marketing** — Pre-screen meme-based creative assets before committing ad spend.
- **Cultural research** — Analyze what qualities drive meme virality and engagement.
- **Casual debates** — Settle group chat arguments about which meme is best.
