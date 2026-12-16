# AI Response Evaluation Practice

A small practice project in rating AI answers against a written rubric. It covers 8 prompts in three areas I know from my work and studies: mineral processing (STEM accuracy), customer support (tone and not over-promising) and strict instruction following.

## Honesty note
The two responses (A and B) for each prompt were drafted with Claude as practice material. One response in each pair contains a deliberate flaw. They are not outputs from competing production models. The aim of this project is my evaluation process: scoring against a rubric, naming the failure type, and checking my judgments against an answer key.

## How I used it
1. Read `rubric.md`.
2. For each item in `prompts_and_responses.md`, record a preference and a short rationale in `scores.csv` **before** opening `answer_key/`.
3. Compare my scores with `answer_key/gold_labels.md`.
4. Write what I got right, what I missed and why in `reflections.md`.

## Files
- `rubric.md` - scoring scale, severity levels and failure types
- `prompts_and_responses.md` - 8 prompts with Responses A and B
- `scores.csv` - my scores and rationales (to fill in)
- `answer_key/gold_labels.md` - the seeded flaws and the preferred response
- `reflections.md` - my review of my own accuracy

## My results
My preference matched the answer key on 7 of 8 items. I caught the factual errors in Items 2 and 4 and the constraint violations in Item 8. I missed the frother-versus-collector confusion in Item 1. The full breakdown is in `reflections.md`, and my raw scores and rationales, unedited, are in `scores.csv`.

## Next steps
Repeat the exercise with real outputs from two different AI models for the same prompts, and measure how often my ratings agree with a second reviewer.
