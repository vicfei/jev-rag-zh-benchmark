# Use case: the cheap pre-filter gate — RAG initial screening

> Where a decision model sits in a RAG pipeline, how to word the gate question,
> which way the threshold leans, and what this benchmark measured for each
> primitive. Companion patterns: [awesome-jev-prompts](https://github.com/vicfei/awesome-jev-prompts)
> — RAG filtering and RAG relevance entries. Numbers below are this repo's S1
> measurements (n=100, single run, pinned engines; see the S1 results section
> and `logs/` for full per-call records).

## Where the gate sits

```
recall (~100 passages per query)
   → [decision-model gate]  keep / drop per passage
        → heavy reranker / generator on the survivors
```

The gate is a cheap first cut, not the final ranking: it exists so the expensive
stages see fewer passages. Two wording rules carry most of the quality:

1. **Split the state by field.** `user_question` and `passage` go in as separate
   fields — never concatenated into one blob; the model scores the relationship,
   and the fields are what make the relationship addressable.
2. **Write the decision boundary into the question.** E.g. "topically related
   but does not answer the question counts as false." Whatever the boundary is,
   it lives in the question text — not in the model's discretion.

## Threshold direction: low, not high

The error costs are asymmetric in the opposite direction from a tool-approval
gate: a dropped passage is recall the pipeline never recovers; a passed passage
only costs one more reranker call. So the threshold leans low — over-keep and
let the heavy stages be the judge. (Same meta-rule as every other gate: the bias
follows whichever side's error is irreversible, and routing code owns it.)

## What this benchmark measured

| Primitive | nDCG@5 (S1) | vs BM25 | Separation AUC | Use it for |
|---|---:|---|---:|---|
| Jev **Score** (`score-zh`) | 0.546 [0.481, 0.611] | +13.3 pts, paired CI excludes 0 | ≈ 0.715 | ordering **and** gating |
| Jev **Noul** (`noul-zh`) | statistically tied with Score | — | ≈ 0.715 | gating only |
| BM25 (jieba) | 0.413 [0.353, 0.477] | baseline | 0.690 | free fallback |

Score and Noul come out nearly tied on pure ranking — **when you only need a
gate, Noul is the cheaper shape (binary); when you need an order, Score's
continuous value earns its keep.** The threshold sweep behind the gate lives in
`results/` (`s1_noul-zh_sweep.csv` and the 3-way / 4-way variants).

Open-weight options verified on the same sample: [StartLux-Decision 27B
AutoThink](https://github.com/StartLuxLabs/Startlux-Decision) statistically ties
hosted Jev (Noul AUC 0.727, the highest measured here); [minimind-jev](https://github.com/vicfei/minimind-jev)
v0.1 (frozen encoder + 660K head, laptop-trainable) lands at 0.488 — still
significantly ahead of BM25.

## Checklist

1. Split `user_question` / `passage` into separate state fields.
2. Write the keep/drop boundary into the question text.
3. Fit the threshold on your logged score distribution (start from the sweeps
   in `results/`), and lean low — the reranker is the recoverable side.
4. Pin the engine version. The 1.13 → 1.14 spot check in this repo found
   ranking stable but p50 latency drifting 0.47 s → 0.66 s — and the alias had
   moved silently while the docs still said 1.13.
5. The gate is initial screening only — final ordering quality belongs to the
   reranker behind it.
