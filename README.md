# Kai

Kai is a guided skincare product finder. It helps shoppers find products that best fit their skin type, skincare goal, and budget. The chat narrows a fictional catalogue by those requirements, available sizes, and stock, then recommends a matching product and links back to its details.

[Try the live demo](https://kai-rho-coral.vercel.app)

## Chat recommendation demo

A shopper asks for more hydration for dry skin under Rs 2,000. Kai recommends Silver Mist Serum and links to its product page.

![Desktop chat recommending Silver Mist Serum](docs/media/kai-chat-recommendation-desktop.png)

![Mobile chat recommending Silver Mist Serum](docs/media/kai-chat-recommendation-mobile.png)

[Watch the core recommendation flow (WebM)](docs/media/kai-demo.webm). The recording uses a local offline fixture.

## The problem

Shoppers often have to compare products across pages to find one that suits their skin type, goal, and price range. Kai collects those requirements and turns them into a guided product match, with store-backed answers for follow-up questions.

## What it does

- Recommends in-stock products by skin type, skincare goal, and budget, with size and price details.
- Answers product and store questions from catalogue, help, and sample order data.
- Uses Gemini to select a relevant source; the server renders the source's verified content and links to it.
- Screens unsafe or unsupported requests and can record a handoff request.
- Includes a bag, payment review, synthetic order tracking, and a password-protected admin desk.

Ingredient lists are available for product questions. Recommendations do not calculate medical or ingredient compatibility, and Kai is not for medical decisions. Handoffs are recorded for the admin desk; no staffed support reply is promised.

## Run it locally

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Seed catalogue data is included. To configure optional services, copy `.env.example` to `.env.local` (PowerShell: `Copy-Item .env.example .env.local`).

- `ADMIN_PASSWORD` protects `/admin`; set a fresh random value.
- `GEMINI_API_KEY` enables shopping chat. Set `GEMINI_MODEL` and `GEMINI_FALLBACK` to models available to your project.
- `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` enable hosted storage and search. Configure them together; see [database and search setup](OPERATIONS.md).

Keep credentials in `.env.local`. It is ignored by Git. Use test credentials and offline mode for local verification; do not point tests at production services.

Run `npm run seed` after changing seed content. Rebuild the vector index when its source changes.

## How it works

1. Guided discovery keeps the shopper's goal, skin type, and budget in `lib/discovery.ts`.
2. Search gathers candidate catalogue and help records from `lib/search.ts`.
3. Gemini selects a source. The server returns the matching store content and source link instead of treating model text as product data.
4. Safety checks, refusal paths, and handoff handling run in the chat flow.

## Tech

- Next.js App Router, React, and TypeScript
- Gemini API for source selection
- Supabase, PostgreSQL, and pgvector for hosted data and semantic retrieval
- PGlite for isolated database checks
- Node test runner, Playwright, Oxlint, and Prettier

The code is grouped by responsibility: `app/` contains routes and UI, `lib/` contains shopping and assistant logic, `content/` contains the demo catalogue, and `tests/` contains unit and browser checks. `package.json` and `package-lock.json` define the dependency set; `.gitignore` excludes local credentials and generated files.

## Verification

```sh
npm run format:check
npm run lint
npm run typecheck
npm run test:db
npm test
npm run build
npm run e2e
npx tsx evaluate.ts ci
node audit.mjs ci
```

The GitHub Actions workflow runs these checks on pushes to `main` and pull requests. On Linux, install Chromium with `npx playwright install --with-deps chromium`; Windows tests use Edge. See [test scope](REPORT.md).

## Lessons and next steps

- Keeping answers tied to a selected source makes prices, ingredients, and instructions easier to verify.
- A stubbed provider makes routing and safety tests repeatable without spending API quota.
- Next: review live model relevance, add retrieval monitoring, set shared traffic limits and data retention, and build a staffed handoff workflow before using real customer data.

The catalogue and tracked orders are synthetic. Checkout stops at payment review: it does not collect payment, place an order, or change stock. Provider outages, quotas, and incorrect source selection remain possible.

## Technical articles

### From skincare requirements to a product match

Kai is built around a practical shopping problem: a shopper knows what they need from skincare but may not know which item in a catalogue fits. The assistant turns that request into a small, explainable set of constraints, then points to a product the store actually carries.

The discovery flow extracts a skincare goal, skin type, and optional budget from the message. It asks a short follow-up when a required preference is missing. Buttons carry the structured preferences between turns; the server validates those values before using them.

For example, “I want more hydration for dry skin under 2000” maps to the serum goal, dry skin, and a Rs 2,000 ceiling. `discover()` filters the catalogue to that goal and skin type, then keeps only products with an in-stock variant at or under the budget. It selects a matching size and price and returns the product ID with the explanation. The chat UI uses that ID to show a product card.

In the demo catalogue, that request resolves to Silver Mist Serum, 60 ml, Rs 1,892. The card links to the product page, where the shopper can inspect the listed ingredients, usage, cautions, and other sizes.

The model does not supply product facts. The application computes the candidate from catalogue fields. Gemini receives the proposed step as a source and returns a structured source selection. When that source is selected, the server returns the prepared product copy and preferences; the browser renders the card from the product ID.

Kai finds a catalogue match for goal, skin type, budget, size, and stock. Within matching products, the current implementation chooses the first eligible catalogue entry. It is not a clinical assessment, a personalized ingredient-compatibility model, or a quality ranking across the market. Ingredient text is available for factual follow-up questions, but the recommendation flow does not infer whether ingredients are medically suitable for a person. A useful next step is to evaluate matching quality against labeled shopper requests before claiming that one product is objectively “best.”

### Grounding skincare chat in store content

A shopping assistant can sound confident while getting a product detail wrong. Kai handles that risk by asking Gemini to select from supplied store records, then rendering the selected record on the server instead of using model-written product facts as the answer.

The chat flow can provide a prepared guided recommendation, a matching help answer, the product currently being discussed, and retrieved catalogue or policy passages. Semantic retrieval embeds the query and asks Supabase pgvector for neighbors from the current corpus version. The server combines those results with keyword overlap and sends up to four retrieved passages into the source set.

The corpus is made from authored store documents. Chat messages are not added to the vector index. A corpus identity includes its model, dimensions, ordered text, and URLs so a result from an older index is not mistaken for a current one.

Gemini returns a constrained JSON object with an answer marker and source index. The index must point to an item in the assembled source list. For a product source, Kai reads the current product fields and formats the matching detail. For an FAQ, it returns the authored answer. For a guided recommendation, it returns the prepared step and preference state. The response includes the source URL, which the chat displays as a link.

If Gemini says the information is unknown, the request is blocked by a safety rule, or a human handoff is requested, those paths are handled explicitly. An unsupported question is not silently answered from general model knowledge.

If the embedding call fails or returns an invalid vector, retrieval falls back to keyword ranking over the checked-in passages. If the hosted vector RPC is unavailable, the server can use its version-matched local vector cache. Gemini still selects the answer source, and the server still renders its content. This preserves a search path during provider interruption, but it does not guarantee relevance. A valid source index can still be a poor match for the question. The CI fixture verifies routing and rendering behavior; it does not measure live Gemini answer quality.

## Architecture

Kai has two related paths: guided product matching and source-grounded answers. Both run through the Next.js application, but only free-text lookup needs semantic retrieval.

### System components

```mermaid
flowchart LR
  shopper[Shopper browser]
  ui[Next.js pages and chat UI]
  api[POST /api/chat]
  rules[Input validation, limits, safety and handoff]
  chat[Chat orchestration]
  discovery[Guided discovery and catalogue constraints]
  retrieval[Embedding and passage retrieval]
  sources[Prepared steps and retrieved sources]
  fallback[Versioned local vector cache and keyword ranker]
  pg[Supabase PostgreSQL and pgvector]
  gemini[Gemini API]
  content[Authored catalogue, help and order examples]
  logs[Sanitized conversation records]

  shopper --> ui
  ui --> api
  api --> rules
  rules --> chat
  chat --> discovery
  chat --> retrieval
  discovery --> sources
  retrieval --> sources
  retrieval <--> pg
  retrieval --> fallback
  fallback --> sources
  sources --> gemini
  content --> discovery
  content --> retrieval
  gemini --> chat
  chat --> api
  chat --> logs
  api --> ui
```

The service role key is used by server code and is not sent to the browser. Supabase is optional for local demo mode; hosted catalogue, vectors, and conversation persistence depend on the target environment's configuration.

### Recommendation request sequence

```mermaid
sequenceDiagram
  actor Shopper
  participant UI as Chat UI
  participant Route as /api/chat
  participant Discover as discover()
  participant Gemini
  participant Catalogue

  Shopper->>UI: Describe goal, skin type, budget
  UI->>Route: Message plus bounded preferences
  Route->>Route: Rate limit and validate input
  Route->>Discover: Parse requirements
  Discover->>Catalogue: Filter goal, skin, stock and price
  Catalogue-->>Discover: Eligible products and variants
  Discover-->>Route: Prepared match, product ID and choices
  Route->>Gemini: Supplied step and source list
  Gemini-->>Route: Structured source selection
  Route->>Route: Render prepared store content
  Route-->>UI: Answer, source URL and preference state
  UI-->>Shopper: Explanation and product card
```

For a free-text message, the route also embeds the query and retrieves passages before asking Gemini to select a source. For a clicked guided choice, discovery already defines the next step, so semantic retrieval is not needed. Both paths validate the selected source and render store content on the server.

### Retrieval fallback

```mermaid
flowchart TD
  query[Free-text question] --> embed[Gemini query embedding]
  embed --> valid{Valid 768-value vector?}
  valid -- no --> keywords[Keyword ranking over authored passages]
  valid -- yes --> hosted{Hosted vector service configured?}
  hosted -- yes --> rpc[Supabase pgvector RPC]
  rpc -->|valid current-corpus hits| merge[Combine vector and keyword scores]
  rpc -->|error or invalid result| local[Version-matched local vector cache]
  hosted -- no --> local
  local -->|vectors available| merge
  local -->|no usable vector| keywords
  merge --> sources[Up to four source passages]
  keywords --> sources
```

Retrieval only supplies candidate sources. Gemini selects a source, and the server formats the answer from that source. Fallback search can still return an irrelevant candidate; source-selection quality needs live evaluation.

## Benchmark results

### Offline routing evaluation

Measured on 2026-12-28 with Node.js 24.15.0 on the local Windows development environment.

| Measure                              |         Result |
| ------------------------------------ | -------------: |
| Evaluation questions                 |             50 |
| Routing and expected-content matches | 50 / 50 (100%) |
| Offer or handoff scenarios routed    |             12 |
| Median `chat()` time                 |         4.3 ms |
| P95 `chat()` time                    |         6.9 ms |

The timing covers one in-process call to the serving `chat()` function for each question. The test provider intercepts Gemini requests and returns deterministic embeddings and source selections. `KAI_OFFLINE=1` keeps the run out of Supabase. This measures chat orchestration overhead with a fixture, not real Gemini latency, provider quality, HTTP response time, browser rendering, or production capacity.

The demo data has 48 products and 324 authored retrieval passages with 324 valid cached vectors of 768 dimensions. The CI evaluation contains 50 questions. The product descriptions and sample orders are synthetic.

To reproduce the evaluation:

```sh
npx tsx evaluate.ts ci
```

CI mode loads `tests/provider.mjs`, which replaces provider HTTP calls with a fixture. A passing case requires the expected route, source URL, and expected answer text to match. Percentiles are calculated from one sequential pass over the 50 questions; this is a functional latency snapshot, not a load test. Repeat the run on the target host and use a separately approved live evaluation to measure real provider latency and relevance.

## Debugging case studies

These are reproducible regression cases from the automated test suite, not claims of production incidents.

### Keep chat search available when an embedding fails

**Symptom.** A shopper asks a policy question, but the embedding provider returns an empty or malformed vector. A vector-only search path would have no valid query and could stop the chat from finding the authored answer.

**Investigation.** `retrieve()` validates the returned vector before using it. The unit case calls `retrieve("shipping", async () => [])` and compares the result with keyword ranking. A separate mocked path returns a pgvector hit for the parcel question and checks that Gemini receives the selected source.

**Resolution.** Empty and invalid embeddings take the keyword path. Errors from the hosted vector RPC fall back to a version-matched local vector index, then merge vector and keyword scores. The source-selection and server-rendering boundary stays the same.

**Regression evidence.** `unit.ts` test “semantic match reaches Gemini, failed embedding falls back to keywords” exercises both the mocked hosted result and invalid-vector fallback.

**Limit.** The fallback preserves a search path; it does not promise that the highest keyword match answers the question correctly.

### Isolate an invalid catalogue row without rolling back a valid edit

**Symptom.** A catalogue snapshot contains an invalid product row while another row has a valid price change. Falling back to the seed catalogue wholesale would discard the valid edit; accepting the malformed row could expose unusable inventory.

**Investigation.** The regression test builds a full snapshot, changes product 0's price, makes product 46's name empty, and creates a pair of colliding rename values. It checks the resulting storefront view and refreshed catalogue copy.

**Resolution.** `storefront()` validates rows individually and retains valid rows with their current fields. An invalid or missing row receives the seeded product copy with all variant stock flags turned off; the overall snapshot is marked non-live so the application cannot claim current prices or availability from an incomplete catalogue. `refreshCopy()` maps old authored product text to current copy in one replacement pass, avoiding chained rename substitutions.

**Regression evidence.** The unit case “unrelated invalid rows cannot roll back current prices or cascade names” confirms product 0's valid price remains, product 46 is unavailable, and a rename collision does not cascade.

**Limit.** This check does not replace a hosted migration test or an operator review of a real recovery snapshot.

## License

[ISC](LICENSE)

[Architecture](DECISIONS.md) · [Operations](OPERATIONS.md) · [Backlog](TASKS.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Changes](CHANGELOG.md)
