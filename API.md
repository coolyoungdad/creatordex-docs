# Creatordex API Reference

A REST endpoint and an MCP server. Same index, same creators, same key, same monthly cap.
Search 100,000+ TikTok and Instagram creators by plain-English query, pull full
profiles, and expand shortlists from a single anchor handle.

- **Base URL:** `https://creatordex.ai`
- **Auth:** `X-API-Key` header (generate at https://creatordex.ai/developers)
- **OpenAPI spec:** https://creatordex.ai/.well-known/openapi.json
- **MCP package:** [`@creatordex/mcp` on npm](https://www.npmjs.com/package/@creatordex/mcp)
- **Support:** support@creatordex.ai

---

## Authentication

Every request must include your API key in the `X-API-Key` header.

```bash
curl -H "X-API-Key: cd_live_xxxxxxxxxxxx" https://creatordex.ai/api/v1/stats
```

Keys are issued per-team. Pro and Agency plans bundle a key — Free plans get a
discovery key (100 calls/month, no contact email). Generate or revoke keys at
https://creatordex.ai/developers.

### Quota and rate-limit headers

Every successful response includes:

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Your monthly call cap. |
| `X-RateLimit-Remaining` | Calls left this month. |

The cap resets on the 1st of each month, UTC.

### Uncapped endpoints

Two endpoints don't count against your monthly cap and remain callable after
you hit the cap:

- `GET /api/v1/niches`
- `GET /api/v1/stats`

These are designed as session-primer queries so AI agents can ground themselves
in the catalog before running real searches.

---

## Errors

| Status | Meaning |
|---|---|
| `400` | Bad request — usually a missing or too-short `q` parameter on `/search`. |
| `401` | Missing or invalid API key. |
| `403` | Key was deactivated. |
| `404` | Creator not found (the handle isn't in our index, or `is_active=false`). |
| `402` | Monthly cap reached. Response body includes the reset date and an upgrade URL. |
| `500` | Server error — retry with backoff, then email support. |

A 402 looks like:

```json
{
  "error": "Monthly API cap reached (1000 calls). Upgrade at creatordex.ai/pricing for more. Cap resets 2026-06-01."
}
```

---

## Endpoints

### `GET /api/v1/search`

Search the catalog by plain-English query. Matches against name, handle, niche,
bio, location, follower range, and content style.

**Query parameters**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `q` | string | yes | — | Plain-English query, min 2 chars. |
| `limit` | integer | no | 15 | Max results, 1–50. |

**Example**

```bash
curl -G "https://creatordex.ai/api/v1/search" \
  -H "X-API-Key: cd_live_xxxxxxxxxxxx" \
  --data-urlencode "q=skincare creators in NYC under 50k followers" \
  --data-urlencode "limit=20"
```

**Response**

```json
{
  "data": [
    {
      "handle": "jenz_losangeles",
      "platform": "tiktok",
      "display_name": "Jen Z | LA Food & Fun",
      "bio": "LA food + lifestyle. DM for collabs.",
      "follower_count": 163800,
      "engagement_rate": 8.2,
      "primary_niche": "food",
      "secondary_niches": ["lifestyle", "travel"],
      "location_city": "Los Angeles",
      "location_country": "United States",
      "profile_image_url": "https://...",
      "sample_content_thumbnails": ["https://...", "https://..."],
      "contact_email": "jen@example.com",
      "instagram_handle": "jenz_la",
      "twitter_handle": null,
      "website": "https://jenz.la"
    }
  ],
  "meta": {
    "total": 20,
    "query": "skincare creators in NYC under 50k followers",
    "interpreted_as": "niche=skincare; city=New York; followers<=50000",
    "response_time_ms": 412
  }
}
```

> `contact_email` is `null` on the Free tier. Pro and Agency keys see the email
> when one is published in the creator's bio.

---

### `GET /api/v1/creators/{handle}`

Pull the full profile for a specific creator.

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `handle` | string | yes | Creator handle without the `@`. |

**Query parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `platform` | enum (`tiktok`\|`instagram`) | no | Required when the same handle exists on both platforms. Defaults to the higher-follower account. |

**Example**

```bash
curl "https://creatordex.ai/api/v1/creators/jenz_losangeles" \
  -H "X-API-Key: cd_live_xxxxxxxxxxxx"
```

**Response**

Returns the full creator object with these fields beyond the search response:

- `following_count`
- `follower_tier` (e.g. `nano`, `micro`, `mid`, `macro`, `mega`)
- `content_format_tags` (e.g. `["grwm", "haul", "review"]`)
- `posts_per_week`
- `last_posted_at`
- `avg_likes_per_post`
- `avg_comments_per_post`
- `brand_safety_score` (0–100)
- `is_verified`
- `recent_video_stats` (rolling window of recent post performance)
- `youtube_handle`

> Contact email is reserved for a future paid endpoint. Free, Pro, and Agency
> all currently see `contact_email: null` on this endpoint — use `/search` to
> get email on a paid tier.

---

### `GET /api/v1/creators/{handle}/similar`

Find creators with the same vibe, audience, and niche as a seed handle. Best
for expanding a shortlist when you've already found one good match.

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `handle` | string | yes | Seed creator handle. |

**Query parameters**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `limit` | integer | no | 12 | Max results, 1–50. |

**Example**

```bash
curl "https://creatordex.ai/api/v1/creators/jenz_losangeles/similar?limit=20" \
  -H "X-API-Key: cd_live_xxxxxxxxxxxx"
```

**Response**

```json
{
  "data": [ /* up to N creator objects, ranked by similarity */ ],
  "meta": {
    "mode": "embedding",
    "seed_handle": "jenz_losangeles",
    "total": 20
  }
}
```

`meta.mode` is either:

- `embedding` — vector similarity (preferred path; works for ~all admitted creators).
- `fallback` — niche + follower-tier matching, used only if the seed lacks an embedding.

---

### `GET /api/v1/niches` *(uncapped)*

Returns every niche in the index plus the active creator count per niche,
sorted largest-first.

**Example**

```bash
curl "https://creatordex.ai/api/v1/niches" \
  -H "X-API-Key: cd_live_xxxxxxxxxxxx"
```

**Response**

```json
{
  "data": {
    "total_niches": 84,
    "niches": [
      { "niche": "fashion", "count": 12410 },
      { "niche": "beauty", "count": 9783 },
      { "niche": "fitness", "count": 7842 }
    ]
  }
}
```

Cached for 1 hour at the CDN. Doesn't count against your monthly cap.

---

### `GET /api/v1/stats` *(uncapped)*

Returns the size of the catalog and the last-updated timestamp.

**Example**

```bash
curl "https://creatordex.ai/api/v1/stats" \
  -H "X-API-Key: cd_live_xxxxxxxxxxxx"
```

**Response**

```json
{
  "data": {
    "total_creators": 102413,
    "platform": "tiktok",
    "last_updated": "2026-05-01T00:00:00.000Z"
  }
}
```

Doesn't count against your monthly cap.

---

### `GET /api/v1/usage`

Returns your current month's call count, your monthly limit, and remaining
calls. Use this to drive a UI quota bar or short-circuit calls before hitting a
402.

**Example**

```bash
curl "https://creatordex.ai/api/v1/usage" \
  -H "X-API-Key: cd_live_xxxxxxxxxxxx"
```

**Response**

```json
{
  "data": {
    "tier": "pro",
    "monthly_usage": 372,
    "monthly_limit": 1000,
    "remaining": 628,
    "period_start": "2026-05-01T00:00:00.000Z"
  }
}
```

---

## MCP server

Drop Creatordex into Claude Desktop, Cursor, Windsurf, Zed, or any
MCP-compatible client. Five tools appear automatically.

**Install**

Add to your MCP client config:

```json
{
  "mcpServers": {
    "creatordex": {
      "command": "npx",
      "args": ["-y", "@creatordex/mcp"],
      "env": {
        "CREATORDEX_API_KEY": "cd_live_xxxxxxxxxxxx"
      }
    }
  }
}
```

Restart your client. The five tools below appear.

**Tools**

| Tool | Wraps | Purpose |
|---|---|---|
| `search_creators` | `GET /api/v1/search` | Plain-English creator search. |
| `get_creator` | `GET /api/v1/creators/:handle` | Full profile by handle. |
| `find_similar` | `GET /api/v1/creators/:handle/similar` | Expand a shortlist from one seed. |
| `list_niches` | `GET /api/v1/niches` | Full taxonomy with counts (uncapped). |
| `get_stats` | `GET /api/v1/stats` | Catalog size + freshness (uncapped). |

Every tool response includes a `meta.suggested_next` array hinting at the
logical next tool — keeps agent reasoning on-rails.

When the monthly cap is hit, the server returns a structured response with a
`human_message` field that well-behaved agents surface verbatim:

```json
{
  "error": "monthly_cap_reached",
  "human_message": "You've used your 1000 Creatordex MCP queries this month. The human can upgrade at https://creatordex.ai/pricing for more — or the quota resets on 2026-06-01.",
  "monthly_limit": 1000,
  "monthly_usage": 1000,
  "reset_at": "2026-06-01T00:00:00.000Z",
  "upgrade_url": "https://creatordex.ai/pricing?ref=mcp-cap"
}
```

---

## Plans

API and MCP access share the same monthly cap, regardless of which surface a
call comes through.

| Plan | Price | API/MCP calls / mo | Contact email | Notes |
|---|---|---|---|---|
| Free | $0 | 100 | not included | Discovery only. |
| Pro | $249/mo | 1,000 | included | 1 seat. |
| Agency | $599/mo | 10,000 | included | 5 seats, dedicated support. |
| Enterprise | custom | custom | included | Volume + custom endpoints. Email support@creatordex.ai. |

For NBCU-class volumes, custom endpoints, or single-tenant deployments, email
support@creatordex.ai with a one-paragraph description of what you're trying to
build and we'll come back with a tailored plan.

---

## Limits and caveats

- **Refresh cadence.** Follower counts, engagement, and last-posted dates are
  refreshed weekly. Real-time data is not currently offered.
- **Platforms.** TikTok and Instagram only today. YouTube is on the backlog.
- **Demographics.** Age, gender, and audience-country breakdowns are not
  exposed yet.
- **Brand collabs.** Past brand-mention data is on the roadmap, not shipped.
- **Free tier never sees `contact_email`**, even via API.

---

## Changelog

- **2026-05-01** — Initial public reference.
