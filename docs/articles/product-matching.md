# From skincare requirements to a product match

Kai is built around a practical shopping problem: a shopper knows what they need from skincare but may not know which item in a catalogue fits. The assistant should turn that request into a small, explainable set of constraints, then point to a product the store actually carries.

## Start with constraints

The discovery flow extracts a skincare goal, skin type, and optional budget from the message. It asks a short follow-up when a required preference is missing. Buttons carry the structured preferences between turns; the server validates those values before using them.

For example, “I want more hydration for dry skin under 2000” maps to the serum goal, dry skin, and a Rs 2,000 ceiling. `discover()` filters the catalogue to that goal and skin type, then keeps only products with an in-stock variant at or under the budget. It selects a matching size and price and returns the product ID with the explanation. The chat UI uses that ID to show a product card.

In the demo catalogue, that request resolves to Silver Mist Serum, 60 ml, Rs 1,892. The card links to the product page, where the shopper can inspect the listed ingredients, usage, cautions, and other sizes.

## Keep matching separate from explanation

The model is not allowed to invent a product, price, or size. The application computes the candidate from catalogue fields. Gemini receives the proposed guided step as a source and returns a structured source selection. When that source is selected, the server returns the prepared product copy and preferences; the browser renders the card from the product ID.

This division makes the result easier to inspect: goal and skin constraints can be checked against the catalogue, stock and budget are explicit, and the final answer points back to product details. It also means preference continuity does not require a shopper profile. The current flow carries preferences between chat turns but does not create a saved account history for them.

## What “best fit” means here

Kai finds a catalogue match for the requirements it can represent: goal, skin type, budget, size, and stock. Within matching products, the current implementation chooses the first eligible catalogue entry. It is not a clinical assessment, a personalized ingredient-compatibility model, or a quality ranking across the market. Ingredient text is available for factual follow-up questions, but the recommendation flow does not infer whether ingredients are medically suitable for a person.

That boundary is deliberate. A useful next step is to add human-reviewed product attributes and evaluate matching quality against labeled shopper requests before claiming that one product is objectively “best.”

## Code path

- `lib/discovery.ts` parses goals, skin type, and budget and applies in-stock variant constraints.
- `lib/bot.ts` combines the discovery step with the chat request and validates the selected source.
- `app/chat.tsx` carries preferences and renders the product card from the returned product ID.
- `tests/discovery.spec.ts` covers a dry-skin hydration request, budget handling, and the resulting product page.
