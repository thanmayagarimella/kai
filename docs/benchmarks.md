# Benchmark results

## Offline routing evaluation

Measured on 2026-12-28 with Node.js 24.15.0 on the local Windows development environment.

| Measure                              |         Result |
| ------------------------------------ | -------------: |
| Evaluation questions                 |             50 |
| Routing and expected-content matches | 50 / 50 (100%) |
| Offer or handoff scenarios routed    |             12 |
| Median `chat()` time                 |         4.3 ms |
| P95 `chat()` time                    |         6.9 ms |

The timing covers one in-process call to the serving `chat()` function for each question. The test provider intercepts Gemini requests and returns deterministic embeddings and source selections. `KAI_OFFLINE=1` keeps the run out of Supabase. This measures chat orchestration overhead with a fixture, not real Gemini latency, provider quality, HTTP response time, browser rendering, or production capacity.

## Corpus size

| Data                        |     Count |
| --------------------------- | --------: |
| Demo products               |        48 |
| Authored retrieval passages |       324 |
| Valid cached embeddings     | 324 / 324 |
| Embedding dimensions        |       768 |
| CI evaluation questions     |        50 |

These counts were read from the checked-in demo catalogue, corpus, vector cache, and evaluation set. The product descriptions and sample orders are synthetic.

## Reproduce

```sh
npx tsx evaluate.ts ci
```

The CI mode loads `tests/provider.mjs`, which replaces provider HTTP calls with a fixture. A passing case requires the expected route, source URL, and expected answer text to match. Percentiles are calculated from one sequential pass over the 50 questions; this is a functional latency snapshot, not a load test. Repeat the run on the target host and use a separately approved live evaluation to measure real provider latency and relevance.
