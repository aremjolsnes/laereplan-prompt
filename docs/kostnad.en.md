# What does it cost to use `--kall`?

Here is a rough estimate of what it costs to send the prompt to a language model. The numbers are based on four calls made on 12.11.2026, and on the API prices that applied then. The pupil numbers are round estimates. The numbers are meant as a basis for discussion and are not a budget.

## One call

One call covers one pupil in one subject at one point in time. The model was `claude-opus-5-5` with effort `medium`.

| Example | Tokens in | Tokens out | Cost |
|---|---|---|---|
| Pupil A, mathematics year 10 (1st run) | 11,622 | 4,964 | 0.15 USD |
| Pupil A, mathematics year 10 (2nd run) | 11,723 | 4,213 | 0.13 USD |
| Pupil C, mathematics 1T (1st run) | 9,423 | 4,283 | 0.12 USD |
| Pupil C, mathematics 1T (2nd run) | 9,524 | 3,813 | 0.11 USD |

In other words, around 10,500 tokens go in and around 4,300 tokens come out per call, and the cost is **about 0.13 USD**.

- **The answer is the largest cost.** What the model writes, including the thinking, makes up around two thirds of the cost. Shorter answers or lower effort therefore save the most per call.
- **The excerpt is most of what is sent in.** The curriculum excerpt makes up about 85% of the prompt, and it is the same for all pupils in the same subject on the same date. The assessment data for the pupil is only a small part.

## Prices

The prices are in USD per million tokens and were retrieved on 12.11.2026. See [platform.claude.com/pricing](https://platform.claude.com/docs/en/about-claude/pricing) for current prices.

| Model | In | Out | In, reused from cache |
|---|---|---|---|
| Claude Opus 5.5 | 4.00 | 20.00 | 0.20 |
| Claude Sonnet 5.5 | 2.00 | 10.00 | 0.10 |
| Claude Haiku 5.5 | 0.10 | 0.50 | (not included) |

Two ways to save:

- **Reusing the excerpt (prompt caching).** The system prompt and the excerpt are placed first in the prompt and marked for reuse. Call number two onwards for the same subject then costs 5% of the normal input price for that part. The first call costs a little more (1.25 times), but that matters little when many pupils have the same subject.
- **Running in batches (Batch API).** The calls are sent together and come back within a day, at half price. This suits cases where nobody needs the answer right away, for example when an assessment round is processed overnight.

The script uses neither today. The model is chosen with `--modell opus|sonnet|haiku`, and the default is `opus`. See the [README](../README.en.md#choosing-a-model).

## Per call, with and without savings

| Model | As today | With reuse of the excerpt | With reuse and batches |
|---|---|---|---|
| Opus 5.5 | 0.13 USD | 0.09 USD | **0.05 USD** |
| Sonnet 5.5 | 0.06 USD | 0.05 USD | **0.02 USD** |
| Haiku 5.5 | 0.003 USD | – | **0.002 USD** |

The costs for Sonnet and Haiku in the table are calculated with answers as long as those from Opus. The test below showed that Sonnet writes shorter answers, so Sonnet is a little cheaper than the table shows.

## Test of cheaper models (12.11.2026)

Pupil A and pupil C were run with all three models, with the same prompt and effort `medium`. The answers are in `demo/` (`*.svar.md`, `*.sonnet.svar.md` and `*.haiku.svar.md`).

| Model | Tokens out (A / C) | Cost per call | Assessment |
|---|---|---|---|
| Opus 5.5 | 4,213 / 3,813 | 0.11–0.13 USD | The most thorough. Reads the verbs precisely, distinguishes well between data and interpretation, and has good reservations. |
| Sonnet 5.5 | 2,966 / 2,771 | about 0.05 USD | Almost as good as Opus. Has the same structure, finds the same gaps and uses «Bygger på» (builds on) correctly. A little shorter. |
| Haiku 5.5 | 4,742 / 5,827 | under 0.005 USD | Usable, but less precise. It has one factual error: it says that the test on KM13322 covered two aims, but it covered one. It repeats itself more, and the answer for pupil C has no title. |

All three models referred only to competence aims that exist in the prompt. This was checked automatically for all KM codes in the answers.

Preliminary assessment: **Sonnet seems to be a good choice at half the price or less.** Haiku is so cheap that it may be interesting at scale, but it needs a more thorough test, and preferably a check of the answers. Two pupils are a small basis for drawing conclusions.

## What it comes to in practice

How many calls there will be depends on how the solution is to be used. That has not been decided. The table shows some hypothetical examples for **one assessment round**, for example once per term:

| Use | Calls | Opus, as today | Opus, with reuse and batches | Sonnet, with reuse and batches | Haiku, with batches |
|---|---|---|---|---|---|
| One teacher, one class in one subject (25 pupils) | 25 | 3 USD | 1 USD | 0.60 USD | 0.05 USD |
| One lower secondary school, all graded subjects (300 pupils × 12 subjects) | 3,600 | 460 USD | 170 USD | 80 USD | 6 USD |
| The whole country, years 8–10 (about 190,000 pupils × 12 subjects) | about 2.3 million | about 300,000 USD | about 110,000 USD | about 50,000 USD | about 4,000 USD |

If it is also used during the year and not just at the end of term, the numbers must be multiplied by the number of rounds.

## What matters most for the price

1. **How often, and for how many pupils.** This is the question that must be clarified first.
2. **The model.** The price difference between Opus and Haiku is about 40 times. The quality must be tested.
3. **How long the answer is.** The answer is the largest cost. A shorter answer format or lower effort has a direct effect.
4. **Reuse of the excerpt and running in batches.** Together they give about 60% lower price for Opus, without the answers getting worse.

The excerpt from Grep costs nothing to fetch. It is a SPARQL query against the sandbox, and it takes less than a second.
