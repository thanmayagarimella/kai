# Grounding skincare chat in store content

A shopping assistant can sound confident while getting a product detail wrong. Kai handles that risk by asking Gemini to select from supplied store records, then rendering the selected record on the server instead of using model-written product facts as the answer.

## Assemble a small source set

The chat flow can provide a prepared guided recommendation, a matching help answer, the product currently being discussed, and retrieved catalogue or policy passages. Semantic retrieval embeds the query and asks Supabase pgvector for neighbors from the current corpus version. The server combines those results with keyword overlap and sends up to four retrieved passages into the source set.

The corpus is made from authored store documents. Chat messages are not added to the vector index. A corpus identity includes its model, dimensions, ordered text, and URLs so a result from an older index is not mistaken for a current one.

## Select first, render second

Gemini returns a constrained JSON object with an answer marker and source index. The index must point to an item in the assembled source list. For a product source, Kai reads the current product fields and formats the matching detail. For an FAQ, it returns the authored answer. For a guided recommendation, it returns the prepared step and preference state. The response includes the source URL, which the chat displays as a link.

If Gemini says the information is unknown, the request is blocked by a safety rule, or a human handoff is requested, those paths are handled explicitly. An unsupported question is not silently answered from general model knowledge.

## Degrade without changing the trust boundary

If the embedding call fails or returns an invalid vector, retrieval falls back to keyword ranking over the checked-in passages. If the hosted vector RPC is unavailable, the server can use its version-matched local vector cache. Gemini still selects the answer source, and the server still renders its content.

This design preserves useful search during a provider interruption, but it does not guarantee relevance. A valid source index can still be a poor match for the question. The CI fixture verifies routing and rendering behavior; it does not measure live Gemini answer quality.

## Code path

- `lib/search.ts` validates embeddings, merges vector and keyword scores, and applies local fallbacks.
- `lib/bot.ts` builds the source list, calls Gemini with a structured response schema, and renders selected content.
- `app/api/chat/route.ts` applies request limits and validation, runs safety and chat handling, then persists the sanitized result.
- `tests/provider.mjs` replaces provider calls in automated checks so routing tests do not consume provider quota.
