# Kai architecture

Kai has two related paths: guided product matching and source-grounded answers. Both run through the Next.js application, but only free-text lookup needs semantic retrieval.

## System components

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

The service role key is used by server code and is not sent to the browser. Supabase is optional for local demo mode; production catalogue, vectors, and conversation persistence depend on hosted configuration.

## Recommendation request sequence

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

## Retrieval fallback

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

Retrieval only supplies candidate sources. Gemini selects a source, and the server formats the answer from that source. Fallback search can still return an irrelevant candidate; source selection quality needs live evaluation.
