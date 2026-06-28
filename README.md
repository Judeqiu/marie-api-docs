# Marie — API Dependencies & Token Reference

Marie integrates with 9 external APIs. This document lists each API, its purpose, required tokens, and setup instructions.

## Quick Reference

| # | API | Purpose | Required Token | Status |
|---|-----|---------|----------------|--------|
| 1 | DeepSeek V4 Pro | Primary LLM | `DEEPSEEK_API_KEY` | Required |
| 2 | MiniMax M3 | Brand QA (multimodal) | `MINIMAX_CN_API_KEY` | Required |
| 3 | Slack | User interface | `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN` + `SLACK_SIGNING_SECRET` | Required |
| 4 | fal | Video generation (Seedance 2.0) | `FAL_KEY` | Optional |
| 5 | BytePlus ModelArk | Image/video generation | `ARK_API_KEY` + `ARK_ENDPOINT` | Optional |
| 6 | Firecrawl | Web scraping & research | `FIRECRAWL_API_KEY` | Optional |
| 7 | Meta Graph API | Facebook/Instagram publishing | Page access token | Optional |
| 8 | TikTok Open API | TikTok publishing | Access token | Optional |
| 9 | SendGrid | Email/EDM delivery | `SENDGRID_API_KEY` | Optional |

---

## 1. DeepSeek V4 Pro

**Purpose**: Primary LLM for all agents (Planner, Copywriter, Visual Producer, Video Producer)  
**Endpoint**: `https://api.deepseek.com` (via pi-ai openai-completions)  
**Env var**: `DEEPSEEK_API_KEY`  
**Get key**: https://platform.deepseek.com  
**Cost**: ~$0.14/1M input tokens, ~$0.28/1M output tokens

```env
DEEPSEEK_API_KEY=sk-...
```

---

## 2. MiniMax M3

**Purpose**: Brand QA agent (multimodal review against brand kit)  
**Endpoint**: `https://api.minimaxi.com` (CN) or `https://api.minimax.io` (international)  
**Env var**: `MINIMAX_CN_API_KEY` (falls back to `MINIMAX_API_KEY`)  
**Get key**: https://platform.minimaxi.com  
**Cost**: Varies by plan

```env
MINIMAX_CN_API_KEY=...
```

---

## 3. Slack

**Purpose**: Primary user interface — DMs, slash commands, approval buttons, channel mentions  
**Env vars**:
- `SLACK_BOT_TOKEN` — Bot User OAuth Token (`xoxb-...`)
- `SLACK_APP_TOKEN` — App-Level Token for Socket Mode (`xapp-...`)
- `SLACK_SIGNING_SECRET` — Request signing verification

**Setup**: https://api.slack.com/apps → Create App → Socket Mode → Event Subscriptions → Install

```env
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
SLACK_SIGNING_SECRET=...
```

---

## 4. fal (Seedance 2.0 Video Generation)

**Purpose**: Generate short-form marketing videos (4–15s) via Seedance 2.0  
**Endpoint**: `https://fal.run/fal-ai/seedance`  
**Env var**: `FAL_KEY`  
**Get key**: https://fal.ai  
**Cost**: ~$0.30/s at 720p, ~$0.682/s at 1080p  
**Modes**: t2v (text-to-video), i2v (image-to-video), r2v (reference-to-video)

```env
FAL_KEY=...
```

---

## 5. BytePlus ModelArk

**Purpose**: Seedream image generation, Seedance video generation (alternative to fal)  
**Endpoint**: Configurable via `ARK_ENDPOINT`  
**Env vars**: `ARK_API_KEY`, `ARK_ENDPOINT`  
**Get key**: https://console.volcengine.com/ark  
**Note**: Overseas API access may be restricted (see Seedance integration docs)

```env
ARK_API_KEY=...
ARK_ENDPOINT=...
```

---

## 6. Firecrawl

**Purpose**: Web scraping, search, page interaction for trend research and competitor analysis  
**Endpoint**: `https://api.firecrawl.dev/v2`  
**Env var**: `FIRECRAWL_API_KEY`  
**Get key**: https://firecrawl.dev  
**Cost**: Free tier available

```env
FIRECRAWL_API_KEY=...
```

---

## 7. Meta Graph API (Facebook/Instagram)

**Purpose**: Publish content to Facebook pages and Instagram accounts  
**Endpoint**: `https://graph.facebook.com/v19.0`  
**Auth**: Page access token (via Facebook Login)  
**Required permissions**: `pages_manage_posts`, `pages_read_engagement`, `instagram_basic`, `instagram_content_publish`  
**Setup**: https://developers.facebook.com → Create App → Graph API → Generate page token

```env
META_PAGE_ID=...
META_ACCESS_TOKEN=...
```

---

## 8. TikTok Open API

**Purpose**: Publish videos to TikTok  
**Endpoint**: `https://open.tiktokapis.com/v2`  
**Auth**: OAuth 2.0 access token  
**Required scopes**: `video.upload`, `video.publish`  
**Setup**: https://developers.tiktok.com → Create App → Get access token  
**Status**: Partially implemented (upload init only)

```env
TIKTOK_ACCESS_TOKEN=...
```

---

## 9. SendGrid

**Purpose**: Email/EDM delivery  
**Endpoint**: `https://api.sendgrid.com/v3`  
**Env var**: `SENDGRID_API_KEY`  
**Get key**: https://sendgrid.com  
**Required permissions**: Mail Send  
**Cost**: Free tier: 100 emails/day

```env
SENDGRID_API_KEY=SG...
```

---

## Complete .env Template

```bash
# ─── Required ───
DEEPSEEK_API_KEY=sk-...
MINIMAX_CN_API_KEY=...
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
SLACK_SIGNING_SECRET=...

# ─── Optional: Video Generation ───
FAL_KEY=...
ARK_API_KEY=...
ARK_ENDPOINT=...

# ─── Optional: Web Research ───
FIRECRAWL_API_KEY=...

# ─── Optional: Publishing ───
SENDGRID_API_KEY=SG...

# ─── Optional: Database ───
DATABASE_URL=./data/marie.db
```

---

## Source Files

| API | Source File |
|-----|------------|
| DeepSeek | `src/llm/index.ts` |
| MiniMax | `src/llm/index.ts` |
| Slack | `src/slack/app.ts`, `src/slack/commands.ts` |
| fal | `src/tools/seedance.ts` |
| ModelArk | `src/config.ts` (config only, not yet wired) |
| Firecrawl | `src/tools/firecrawl.ts` |
| Meta | `src/tools/meta-graph.ts` |
| TikTok | `src/tools/tiktok.ts` |
| SendGrid | `src/tools/sendgrid.ts` |
