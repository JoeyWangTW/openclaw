# How OpenClaw Agents Browse the Web, Collect Content, and Organize Data

*A deep dive into the architecture behind autonomous web content gathering*

---

## Introduction

One of the most powerful capabilities of OpenClaw agents is their ability to interact with the web on behalf of users. But how exactly does an AI agent "scroll through" social media, collect articles, or gather information from the internet? The answer involves a layered architecture with three distinct approaches, each suited to different tasks:

1. **Lightweight HTTP Fetching** - Fast, structured content extraction
2. **Full Browser Automation via Playwright** - Real browsing with clicks, scrolls, and screenshots
3. **Web Search Integration** - Discovery of content across the internet

This talk walks through each layer, how data flows through the system, and how collected content is stored and organized for the agent's use.

---

## Part 1: The Three Modes of Web Access

### Mode 1: Web Fetch (Lightweight Content Extraction)

**When it's used:** The agent needs to read the content of a known URL - an article, a documentation page, a social media post with a direct link.

**Source:** `src/agents/tools/web-fetch.ts`

The web fetch tool is the workhorse for content retrieval. It's fast, efficient, and doesn't require spinning up a browser. Here's the pipeline:

```
URL → SSRF Guard → HTTP Fetch → Content Extraction → Cache → Agent
```

**Step 1: Security Check (SSRF Guard)**

Before any request leaves the system, it passes through `fetchWithSsrFGuard()` (`src/infra/net/fetch-guard.js`). This blocks requests to private IP ranges and internal networks, preventing Server-Side Request Forgery attacks. The agent can't accidentally (or deliberately) probe internal infrastructure.

**Step 2: HTTP Fetch with Redirect Following**

A standard HTTP GET request fires off, following up to 3 redirects by default. The system respects timeouts (30s default) and captures response headers for MIME type detection.

**Step 3: Content Extraction - The Readability Pipeline**

Raw HTML is rarely useful to an AI agent. The extraction pipeline converts messy web pages into clean, structured text:

1. **Mozilla Readability** (`@mozilla/readability`) - The same library Firefox uses for its Reader View. It strips navigation, ads, sidebars, and boilerplate, leaving just the main content. DOM parsing is handled by `linkedom`, a lightweight server-side DOM implementation.

2. **HTML-to-Markdown Conversion** (`src/agents/tools/web-fetch-utils.ts`) - If Readability isn't suitable, a custom converter handles:
   - Stripping `<script>`, `<style>`, `<noscript>` tags
   - Converting `<a>` tags to `[label](href)` markdown links
   - Preserving heading hierarchy with `#` markers
   - Converting lists to markdown bullet points
   - Decoding HTML entities and normalizing whitespace

3. **Firecrawl Fallback** - When both direct fetch and Readability fail (JavaScript-heavy SPAs, anti-bot protections), the system falls back to Firecrawl's API, which renders pages server-side and returns clean markdown. This supports proxy modes (auto, basic, stealth) for sites that block automated access.

**Step 4: Caching**

Results are cached in-memory with a 15-minute TTL (configurable). The cache key combines URL, extraction mode, and max character limit. This prevents redundant fetches when an agent revisits a page or when multiple agents access the same content. Up to 100 entries are stored per cache.

**Step 5: Content Wrapping**

Before reaching the agent, content is wrapped with security annotations via `wrapWebContent()`. This marks external content explicitly, helping prevent prompt injection from malicious web pages. The content is also truncated to a configurable limit (default 50,000 characters) with smart truncation that notes when content was cut short.

**What the agent receives:**

```
{
  url: "https://example.com/article",
  finalUrl: "https://example.com/article",  // after redirects
  status: 200,
  contentType: "text/html",
  title: "Article Title",
  extractMode: "markdown",
  extractor: "readability",
  truncated: false,
  text: "# Article Title\n\nThe article content...",
  fetchedAt: "2024-01-15T10:30:00Z",
  tookMs: 450
}
```

### Mode 2: Full Browser Automation (Playwright)

**When it's used:** The agent needs to interact with dynamic web content - scroll through a social media feed, click buttons, fill forms, navigate SPAs, or capture visual content.

**Source:** `src/browser/`, `src/agents/tools/browser-tool.ts`

This is where things get interesting. OpenClaw integrates **Playwright** (`playwright-core` 1.58.2), a browser automation framework, giving agents the ability to control a real Chromium browser.

#### Browser Lifecycle

```
Agent Request → Target Resolution → Browser Connection → Page Interaction → Result
```

**Target Resolution** (`browser-tool.ts:55-114`):

The browser can run in three locations:
- **Sandbox**: An isolated browser environment
- **Host**: The user's local machine browser
- **Node Proxy**: A remote browser-capable node on the network

The system resolves the correct target based on policy configuration (`gateway.nodes.browser.mode`).

**Connection Management** (`pw-session.ts:318-363`):

Playwright connects to browsers via the Chrome DevTools Protocol (CDP). The connection is cached globally - a single browser instance is shared across interactions. Connection failures trigger retries (3 attempts with exponential backoff: 250ms, 500ms, 750ms).

```typescript
// Simplified connection flow
const browser = await chromium.connectOverCDP(cdpUrl, {
  headers: getHeadersWithAuth()
});
```

#### What the Agent Can Do in the Browser

The browser tool exposes 14 high-level actions (`browser-tool.ts:298-721`):

| Action | What It Does |
|--------|-------------|
| `start` | Launch a browser instance |
| `stop` | Close the browser |
| `open` | Open a new tab with a URL |
| `navigate` | Go to a URL in the current tab |
| `tabs` | List all open tabs |
| `focus` | Switch to a specific tab |
| `close` | Close a tab |
| `snapshot` | Capture page state for AI understanding |
| `screenshot` | Take a visual screenshot |
| `pdf` | Generate a PDF of the page |
| `console` | Read browser console messages |
| `act` | Perform granular interactions |
| `upload` | Upload files to the page |
| `dialog` | Handle browser dialogs (alerts, confirms) |

The `act` action is where fine-grained interaction happens. It supports:

- **click** / **hover** / **drag** - Mouse interactions, resolved via element references
- **type** / **press** - Keyboard input
- **fill** / **select** - Form field manipulation
- **scroll** - Page and element scrolling
- **evaluate** - Execute arbitrary JavaScript
- **wait** - Wait for elements, navigation, or timeouts
- **resize** - Change viewport dimensions

#### How the Agent "Sees" Web Pages

This is the critical piece for understanding how an AI agent navigates visual content. The agent doesn't see pixels - it sees structured representations of the page.

**AI Snapshot** (`pw-tools-core.snapshot.ts:40-82`):

Playwright's internal `_snapshotForAI()` API generates a natural-language description of the page state. This includes interactive elements with reference IDs that the agent can target for actions.

**Aria Snapshot** (`pw-tools-core.snapshot.ts:16-38`):

Uses Chrome DevTools Protocol's `Accessibility.getFullAXTree()` to capture the full accessibility tree - the same tree screen readers use. This gives the agent a semantic understanding of the page structure: headings, buttons, links, form fields, with their roles and labels.

**Role Snapshot** (`pw-tools-core.snapshot.ts:84-154`):

Playwright's `ariaSnapshot()` parsed into role+name references. This creates stable element references the agent can use across interactions:

```
button "Submit" [ref=e1]
textbox "Search" [ref=e2]
link "Home" [ref=e3]
```

**Role Reference Caching** (`pw-session.ts:94-135`):

References are cached per CDP target (`{cdpUrl}::{targetId}`), surviving across page state objects. Up to 50 targets are tracked (LRU eviction). This means the agent can reference elements consistently even as the page updates.

#### Page State Tracking

Every page maintains a state object (`pw-session.ts:183-287`):

```typescript
{
  consoleMessages: [],   // max 500, circular buffer
  pageErrors: [],        // max 200
  networkRequests: [],   // max 500
  roleRefs: Map,         // element reference → locator mapping
}
```

This gives the agent awareness of what's happening behind the scenes - API calls, errors, console output - while it interacts with the page.

#### Can the Agent Scroll Through Social Media?

**Yes.** Here's the concrete flow:

1. Agent calls `browser` tool with `action: "open"`, URL: `"https://twitter.com/user"` (or any social platform)
2. Agent calls `snapshot` to understand the page structure
3. Agent calls `act` with `action: "scroll"` to scroll down the feed
4. Agent calls `snapshot` again to see newly loaded content
5. Agent calls `screenshot` to capture the visual state
6. Repeat scroll → snapshot → extract cycle

The agent builds understanding iteratively through this snapshot-act-snapshot loop. Each snapshot gives it a structured view of what's currently visible, and it uses element references to interact with specific posts, buttons, or links.

### Mode 3: Web Search (Content Discovery)

**When it's used:** The agent needs to find content across the internet - discovering URLs, finding recent articles, researching topics.

**Source:** `src/agents/tools/web-search.ts`

Two search providers are supported:

**Brave Search API** (default):
- Up to 10 results per query
- Freshness filtering: past day, week, month, year, or custom date ranges
- Regional/language targeting
- Returns: title, URL, description, publication date, site name

**Perplexity Sonar** (via direct API or OpenRouter):
- AI-synthesized answers with citations
- Returns prose summaries with source URLs
- Better for complex research questions

Results are cached for 15 minutes. The agent typically follows a search → fetch → extract pattern: search for URLs, then fetch and extract content from the most relevant results.

---

## Part 2: How Data is Stored and Organized

### Media Storage (`src/media/store.ts`)

Downloaded files - screenshots, PDFs, images, documents - are stored in a managed media directory:

```
~/.openclaw/media/
  ├── browser/      # Screenshots, PDFs from browser sessions
  ├── inbound/      # Media received from messaging channels
  ├── canvas/       # Canvas snapshots
  └── ...           # Custom subdirectories per source
```

**File Naming:**
```
{sanitized-original-name}---{uuid}.{ext}
```

Example: `twitter-screenshot---a1b2c3d4.png`

Filenames are sanitized (unsafe characters removed, limited to 60 chars) and given unique UUIDs to prevent collisions. MIME types are detected by sniffing the file's magic bytes (via the `file-type` library), not just trusting HTTP headers.

**Limits:**
- Maximum file size: 5MB per file
- Auto-cleanup: files older than 2 minutes are removed by default (configurable TTL)
- This ephemeral storage is designed for agent working memory, not long-term archival

### Remote Media Fetching (`src/media/fetch.ts`)

When the agent needs to download media from the web:

1. SSRF guard validates the URL
2. Content-Length is checked against size limits before downloading
3. Streaming download with buffer size enforcement
4. Filename extracted from Content-Disposition headers, URL path, or hints
5. File saved to media store with MIME detection

### Agent Memory (Long-Term Knowledge)

**Source:** `src/agents/memory-search.ts`

Beyond ephemeral media storage, agents have a persistent memory system backed by SQLite with vector search:

```
~/.openclaw/state/memory/{agentId}.sqlite
```

**Embedding and Search:**
- Content is chunked (400 tokens, 80 token overlap)
- Vector embeddings via OpenAI (`text-embedding-3-small`), Gemini, Voyage, or local providers
- **Hybrid search**: 70% vector similarity + 30% BM25 text matching
- Max 6 results returned, minimum similarity score 0.35

**Memory Sources:**
- `"memory"` - Global agent knowledge store
- `"sessions"` - Per-session conversation history (experimental)

This means when an agent collects information from the web, the content can be persisted in its memory and retrieved later through semantic search. The agent can build up knowledge over multiple sessions.

### Context Management and Compaction (`src/agents/compaction.ts`)

As agents collect and process web content, their conversation context grows. The compaction system manages this:

- **Token Estimation**: Messages are measured for token usage
- **Chunked Summarization**: When context gets too large, older messages are split into chunks and summarized
- **Adaptive Chunking**: Chunk sizes scale based on average message size (base ratio 0.4, minimum 0.15)
- **Summary Merging**: Multiple chunk summaries are merged into cohesive memory

This lets agents work with large amounts of web content without running into context window limits.

### Canvas (Structured Data Display)

**Source:** `src/agents/tools/canvas-tool.ts`

The canvas tool provides a structured output surface. Agents can:

- **Present** web content in a formatted canvas view
- **Navigate** to URLs within the canvas
- **Execute JavaScript** for interactive data displays
- **Push A2UI JSON-L** - A declarative UI format for rendering structured data

This is how collected content gets organized and presented to users - not as raw text dumps, but as structured, interactive views.

---

## Part 3: The Complete Data Flow

Here's how all the pieces work together when an agent collects content online:

```
                    ┌─────────────┐
                    │  User asks  │
                    │  agent to   │
                    │  research   │
                    │  a topic    │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │ Web Search  │  Brave/Perplexity
                    │ (discover   │  find relevant URLs
                    │  content)   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──────┐  ┌─▼──────┐  ┌──▼──────────┐
       │  Web Fetch   │  │ Web    │  │  Browser     │
       │  (articles,  │  │ Fetch  │  │  (dynamic    │
       │   docs)      │  │ (APIs) │  │   content)   │
       └──────┬──────┘  └──┬─────┘  └──┬───────────┘
              │            │            │
              │     ┌──────▼──────┐     │
              │     │ Readability │     │
              │     │ + Firecrawl │     │
              │     └──────┬──────┘     │
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────▼──────┐
                    │   Content   │
                    │  Wrapping   │  Security annotations,
                    │  + Caching  │  truncation, 15min cache
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──────┐  ┌─▼──────┐  ┌──▼──────────┐
       │ Media Store  │  │ Agent  │  │  Vector      │
       │ (images,     │  │ Context│  │  Memory DB   │
       │  PDFs, files)│  │ Window │  │  (long-term) │
       └─────────────┘  └────────┘  └──────────────┘
                           │
                    ┌──────▼──────┐
                    │   Canvas /  │
                    │   Response  │  Structured presentation
                    │   to User   │  back to the user
                    └─────────────┘
```

---

## Part 4: Configuration and Tuning

All web tools are configurable via the OpenClaw config system (`src/config/types.tools.ts`):

```yaml
tools:
  web:
    search:
      enabled: true
      provider: "brave"         # or "perplexity"
      maxResults: 5             # 1-10
      cacheTtlMinutes: 15
    fetch:
      enabled: true
      maxChars: 50000           # content size limit
      maxRedirects: 3
      readability: true         # Mozilla Readability extraction
      firecrawl:
        enabled: true           # Firecrawl fallback
        onlyMainContent: true   # strip boilerplate
```

---

## Key Takeaways

1. **It's not just simple fetching.** OpenClaw uses a three-tier approach: lightweight HTTP fetch for static content, full Playwright browser automation for dynamic/interactive content, and web search APIs for discovery.

2. **The agent doesn't see pixels.** When browsing, the agent works with structured page representations (accessibility trees, AI snapshots, role references) rather than raw screenshots. Screenshots are supplementary, not primary.

3. **Content extraction is sophisticated.** The Readability → Firecrawl fallback chain handles everything from simple articles to JavaScript-heavy SPAs.

4. **Security is built in.** SSRF guards, content wrapping, file size limits, and ephemeral storage ensure the agent can't be weaponized against internal infrastructure or overwhelmed by malicious content.

5. **Memory is layered.** Ephemeral media storage (2-minute TTL), in-memory caches (15-minute TTL), conversation context (session-length), and vector-indexed SQLite (persistent) provide the right durability for each type of collected data.

6. **The scroll-through-social-media use case works** through the snapshot → act → snapshot loop: the agent takes a structured snapshot, scrolls, takes another snapshot, extracts content, and builds understanding iteratively - much like a human would, but reading structured data instead of pixels.
