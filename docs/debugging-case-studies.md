# Debugging case studies

These are reproducible regression cases from the automated test suite, not claims of production incidents.

## 1. Keep chat search available when an embedding fails

**Symptom.** A shopper asks a policy question, but the embedding provider returns an empty or malformed vector. A vector-only search path would have no valid query and could stop the chat from finding the authored answer.

**Investigation.** `retrieve()` validates the returned vector before using it. The unit case calls `retrieve("shipping", async () => [])` and compares the result with keyword ranking. A separate mocked path returns a pgvector hit for the parcel question and checks that Gemini receives the selected source.

**Resolution.** Empty and invalid embeddings take the keyword path. Errors from the hosted vector RPC fall back to a version-matched local vector index, then merge vector and keyword scores. The source-selection and server-rendering boundary stays the same.

**Regression evidence.** `unit.ts` test “semantic match reaches Gemini, failed embedding falls back to keywords” exercises both the mocked hosted result and invalid-vector fallback.

**Limit.** The fallback preserves a search path; it does not promise that the highest keyword match answers the question correctly.

## 2. Isolate an invalid catalogue row without rolling back a valid edit

**Symptom.** A catalogue snapshot contains an invalid product row while another row has a valid price change. Falling back to the seed catalogue wholesale would discard the valid edit; accepting the malformed row could expose unusable inventory.

**Investigation.** The regression test builds a full snapshot, changes product 0's price, makes product 46's name empty, and creates a pair of colliding rename values. It checks the resulting storefront view and refreshed catalogue copy.

**Resolution.** `storefront()` validates rows individually and retains valid rows with their current fields. An invalid or missing row receives the seeded product copy with all variant stock flags turned off; the overall snapshot is marked non-live so the application cannot claim current prices or availability from an incomplete catalogue. `refreshCopy()` maps old authored product text to current copy in one replacement pass, avoiding chained rename substitutions.

**Regression evidence.** The unit case “unrelated invalid rows cannot roll back current prices or cascade names” confirms product 0's valid price remains, product 46 is unavailable, and a rename collision does not cascade.

**Limit.** This check does not replace a hosted migration test or an operator review of a real recovery snapshot.
