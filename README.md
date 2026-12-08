<p align="center">
  <img src="assets/banner.svg" alt="n8n-nodes-nano-banana-3 by BeatAPI" width="100%" />
</p>

# n8n-nodes-nano-banana-3 — Nano Banana 3.0 / Nano Banana 3 n8n Community Node (by BeatAPI)

[![CI](https://github.com/BeatAPI/n8n-nodes-nano-banana-3/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/n8n-nodes-nano-banana-3/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/n8n-nodes-nano-banana-3?style=flat-square&color=1258ff)](https://github.com/BeatAPI/n8n-nodes-nano-banana-3/releases)
[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/nano-banana-3-api)
[![n8n Community Node](https://img.shields.io/badge/n8n-Community%20Node-ff6d5a?style=flat-square)](https://github.com/BeatAPI/n8n-nodes-nano-banana-3)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Official Release:** **Launched Dec 8, 2026:** Google officially released **Nano Banana 3** (`gemini-nano-banana-3`) with native **transparent PNG backgrounds**, **layer decomposition & editable layered SVG**, **pixel-locked masked edits**, **precision HEX color & font controls**, and **up to 8K upscaling**. BeatAPI is rolling out live `nano-banana-3` gateway routing on **[beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)** — switch seamlessly between `nano-banana-3`, `nano-banana-2.1`, and `nano-banana-pro` on one BeatAPI key.

Automate **Google Nano Banana 3.0 / Nano Banana 3** (`nano-banana-3`) image generation, native transparent PNG cutouts, layered editable SVG exports, and batch upscaling directly inside **n8n** — includes both a compiled community node and a zero-install native HTTP Request workflow template with bounded retries.

- **Nano Banana 3.0 API Page:** [beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)
- **66+ Source-Attributed Prompt Gallery (EN/ZH/JA):** [beatapi.io/nano-banana-3-prompts](https://beatapi.io/nano-banana-3-prompts?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-nano-banana-3) · [BeatAPI/awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts)
- **Official Launch & SDK 3.8.0 Breakdown:** [What Is Nano Banana 3.0? Release Timeline, SDK 3.8.0 & Real Use Cases](https://beatapi.io/blog/what-is-nano-banana-3)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **Get a BeatAPI API Key:** [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys)

## Architecture

```mermaid
flowchart LR
  A["n8n Trigger & Workflow Items"] --> B["BeatAPI Nano Banana 3 n8n Node"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=nano-banana-3"| D["POST /v1/images/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["PNG / JPEG Image URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Supported Operations

| Operation | BeatAPI Endpoint | Description |
| --- | --- | --- |
| **Generate / Edit Image** (`generate`) | `POST /v1/images/tasks` | Generate 512–8K images, native `TRANSPARENT` PNG cutouts, layered editable SVGs (`SVG_LAYERING`), `UPSCALE`, or edit up to 14 reference URLs. |
| **Get Task Result** (`getTask`) | `GET /v1/tasks/{task_id}` | Fetch status, output PNG/JPEG/SVG URL, and billing metadata for an existing task ID. |

## Ready-to-Import n8n Workflows

1. **Zero-Install Native HTTP Workflow (Works on n8n Cloud & Self-Hosted):** Import [`workflows/nano-banana-3-native-http-workflow.json`](workflows/nano-banana-3-native-http-workflow.json) with a standard **HTTP Bearer Auth** credential and built-in bounded retry/polling logic.
2. **Community Node Quickstart:** Import [`workflows/quickstart-workflow.json`](workflows/quickstart-workflow.json) after installing the custom node below.

## Build & Install in Self-Hosted n8n

```bash
git clone https://github.com/BeatAPI/n8n-nodes-nano-banana-3.git
cd n8n-nodes-nano-banana-3
npm ci
npm run build
node tests/verify-package.mjs
node --test tests/native-workflow.test.mjs
```

## Credentials Setup

1. Create a BeatAPI API key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys).
2. In n8n, go to **Credentials → New Credential → BeatAPI API** (or **Bearer Auth** for the native HTTP workflow).
3. Paste your Bearer API key (Gateway Base URL defaults to `https://api.beatapi.io`).

## Official Nano Banana 3 Capabilities (Launched Dec 8, 2026)

Google officially launched **Nano Banana 3** (`gemini-nano-banana-3`) on December 8, 2026 as a precision-first image generation and layer-editing model. Explore **[beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)**, browse **[66+ verified Nano Banana 3 prompts](https://beatapi.io/nano-banana-3-prompts)**, and read our **[full launch & SDK 3.8.0 guide](https://beatapi.io/blog/what-is-nano-banana-3)**:

| Official Nano Banana 3 Capability | What It Unlocks in Production | BeatAPI Routing |
| --- | --- | --- |
| **Native `TRANSPARENT` PNG (RGBA)** | Direct alpha-channel product cutouts, icons, and stickers with no secondary background-removal API | `background: "TRANSPARENT"` + `output_format: "png"` |
| **Layer Decomposition & `SVG_LAYERING`** | Splits raster artwork into independent layers (background, graphic, image, text) or exports true vector SVG with **live editable text** for Figma/Illustrator | `task: "SVG_LAYERING"` / `output_format: "svg"` |
| **Granular Masked Editing (`BASE_IMAGE` + `MASK`)** | Redraws only white-masked pixels while keeping surrounding faces, labels, and lighting pixel-locked | Pass `images` + `mask_url` (exact same dimensions) |
| **Precision Brand Controls** | Enforces exact **HEX color codes** and swaps typography simply by naming the font in your prompt | Native prompt control in `nano-banana-3` |
| **512–8K, Custom `<width>x<height>` & `UPSCALE`** | Direct 8K print output, exact web slots (`1200x630`), and faithful 1K → 8K batch upscaling | `resolution: "8K"` or `task: "UPSCALE"` |

## Production Prompt & Workflow Cookbook (Nano Banana 3)

### Recipe 1: Native Transparent Product Cutout (E-Commerce Zero-Post-Processing)
> *"Studio hero shot of a frosted emerald glass serum bottle with brushed brass pump, crisp specular highlights, isolated on a clean transparent background for storefront overlay."*
- Recommended params: `model: "nano-banana-3"`, `resolution: "2K"`, `output_format: "png"`, `background: "TRANSPARENT"`.

### Recipe 2: Editable Layered SVG Brand Poster with Exact HEX & Font
> *"Modernist product launch poster in exact brand palette #1258FF and #0A1628 on #F8FAFC paper. Set the main headline 'BEATAPI 2026' in Inter Bold with clean geometric wave accents, exported as separate editable SVG layers."*
- Recommended params: `model: "nano-banana-3"`, `task: "SVG_LAYERING"`, `output_format: "svg"`.

### Recipe 3: 1K Rapid Concepting → 8K Faithful Upscaling
- Generate 10 layout candidates at `1K` (or on live `nano-banana-2.1` at **$0.016/img**), approve the winner, then run `task: "UPSCALE"` to `4K` or `8K` without altering composition or copy.

## Why Use BeatAPI for Nano Banana 3?

| Capability | BeatAPI (`nano-banana-3`) | Typical Third-Party Wrappers |
| --- | --- | --- |
| **Verified Pay-As-You-Go Rates** | 1K (nano-banana-2.1 live): **$0.016**/img · 2K (nano-banana-2.1 live): **$0.018**/img · 4K (nano-banana-2.1 live): **$0.035**/img | Often marked up or bundled into expiring credits |
| **Pricing Benchmark** | Google official list: standard 1K–4K from $0.0336/img & 8K $0.3402/img · BeatAPI pay-as-you-go with zero seat minimums | Opaque credit multipliers |
| **Failed / Moderated Jobs** | **100% automatic refund** to balance | Frequently non-refundable |
| **Idempotency & Retries** | Native `Idempotency-Key` header prevents duplicate charges | Rare or manual |
| **Unified Multi-Model Gateway** | One Bearer key unlocks image, video, audio, and LLM routes on `api.beatapi.io` | Separate keys & schemas per vendor |
| **Zero-Code Day-0 Upgrade** | Override `BEATAPI_MODEL` when next-gen model ID ships | Hardcoded routes require rewrites |

## Pricing & Reference Rates

| Tier | Rate | Notes |
| --- | --- | --- |
| `1K (nano-banana-2.1 live)` | **$0.016** / image | $0.016/img on BeatAPI (vs $0.0336 Google list) |
| `2K (nano-banana-2.1 live)` | **$0.018** / image | $0.018/img on BeatAPI (up to 14 free refs) |
| `4K (nano-banana-2.1 live)` | **$0.035** / image | $0.035/img on BeatAPI |
| `1K–4K (Google NB 3 list)` | **$0.0336** / image | Google official standard list (BeatAPI NB 3 rollout in progress) |
| `8K (Google NB 3 list)` | **$0.3402** / image | Google official 8K list (BeatAPI NB 3 rollout in progress) |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/images/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `nano-banana-3` (selectable live models: `nano-banana-3`, `nano-banana-2.1`, `nano-banana-pro`, `nano-banana-2`)
- Official Google release (Dec 8, 2026, `gemini-nano-banana-3`): supports **512–8K & custom `<width>x<height>`**, **native `TRANSPARENT` PNG**, **layer decomposition & editable `SVG_LAYERING`**, **pixel-locked `BASE_IMAGE` + `MASK` edits**, **exact HEX colors & named fonts**, and **content-preserving `UPSCALE`**.
- Contract rules: `TRANSPARENT` background requires PNG (incompatible with `image/jpeg`), and custom `<width>x<height>` cannot be combined with `aspect_ratio`.
- Defaults to `nano-banana-3` on BeatAPI `POST /v1/images/tasks`; while BeatAPI completes gateway rollout, pass `model: "nano-banana-2.1"` ($0.016/img) or `"nano-banana-pro"` ($0.039/img) anytime on the same key.
- Upload local reference images or masks via `POST /v1/files` (raw binary body + exact `Content-Type` & `Content-Length`).

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Verify resolution, aspect ratio, duration, and reference counts against the live model spec. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | Upstream render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## Frequently Asked Questions (FAQ)

### 1. Is Nano Banana 3 officially launched and available on BeatAPI?
Yes. Google officially launched **Nano Banana 3** (`gemini-nano-banana-3`) on December 8, 2026, introducing transparent PNG backgrounds, layer decomposition, layered editable SVG, masked editing, exact HEX color & font control, and 8K upscaling. BeatAPI is rolling out live `nano-banana-3` access at [beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api), alongside already-live `nano-banana-2.1` and `nano-banana-pro` on the exact same `POST /v1/images/tasks` endpoint.

### 2. How much does it cost to run Nano Banana 3 via BeatAPI?
Google official Nano Banana 3 list: standard 1K–4K from $0.0336/img · 8K $0.3402/img; BeatAPI verified NB 3 retail rates publish on beatapi.io/nano-banana-3-api (BeatAPI live NB 2.1: 1K $0.016 · 2K $0.018 · 4K $0.035/img). There is no monthly seat subscription—you only pay for succeeded output images.

### 3. How do I switch between `nano-banana-3`, `nano-banana-2.1`, and `nano-banana-pro`?
Pass the `model` parameter or set `BEATAPI_MODEL` (default `nano-banana-3`; live fallbacks `nano-banana-2.1` at $0.016/img and `nano-banana-pro` at $0.039/img). All variants share BeatAPI's exact same `POST /v1/images/tasks` and `GET /v1/tasks/{task_id}` contract.

### 4. Does Nano Banana 3 support transparent PNGs, layered SVG, masked edits, and 8K?
Yes. Official Nano Banana 3 (`gemini-nano-banana-3`) supports **native `TRANSPARENT` PNG cutouts**, **layer decomposition & editable `SVG_LAYERING` with live text**, **pixel-locked `BASE_IMAGE` + `MASK` editing**, **exact HEX colors & font naming**, and **512–8K / custom `<width>x<height>` outputs** alongside up to 14 reference images.

### 5. Do I get charged if a generation fails or hits content moderation?
No. BeatAPI automatically refunds 100% of the task charge when a job ends in `failed` or `canceled` status, and every `POST` request includes an `Idempotency-Key` to prevent duplicate billing on network retries.

### 6. Does the n8n node handle asynchronous polling automatically?
Yes. Leave **Wait Until Completed** enabled to poll `GET /v1/tasks/{task_id}` respecting `poll_after_seconds` until the final media URL is ready, or disable it to return immediately with `task_id` for webhook/split-batch flows.

## Related BeatAPI Projects

- **Live BeatAPI Model Page & Playground:** [beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)
- **66+ Nano Banana 3 Prompt Gallery (EN/ZH/JA):** [beatapi.io/nano-banana-3-prompts](https://beatapi.io/nano-banana-3-prompts)
- **Nano Banana 3.0 Launch & SDK 3.8.0 Guide:** [beatapi.io/blog/what-is-nano-banana-3](https://beatapi.io/blog/what-is-nano-banana-3)
- **Nano Banana 2.1 API ($0.016/img):** [beatapi.io/nano-banana-2-1-api](https://beatapi.io/nano-banana-2-1-api)
- **Nano Banana Pro API ($0.039/img):** [beatapi.io/nano-banana-pro-api](https://beatapi.io/nano-banana-pro-api)
- **BeatAPI/awesome-nano-banana-3-prompts:** [github.com/BeatAPI/awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/nano-banana-3-mcp](https://github.com/BeatAPI/nano-banana-3-mcp)
- **ComfyUI Custom Nodes:** [BeatAPI/nano-banana-3-comfyui](https://github.com/BeatAPI/nano-banana-3-comfyui)
- **Python / Node.js / cURL Starter Kit:** [BeatAPI/nano-banana-3-api](https://github.com/BeatAPI/nano-banana-3-api)
- **BeatAPI CLI & Agent Skill:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
