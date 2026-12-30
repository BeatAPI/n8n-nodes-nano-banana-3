<p align="center">
  <img src="assets/banner.svg" alt="n8n-nodes-nano-banana-3" width="100%" />
</p>

# Nano Banana 3 n8n Community Node and HTTP Workflow

[![CI](https://github.com/BeatAPI/n8n-nodes-nano-banana-3/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/n8n-nodes-nano-banana-3/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/n8n-nodes-nano-banana-3?style=flat-square&color=1258ff)](https://github.com/BeatAPI/n8n-nodes-nano-banana-3/releases)
[![n8n Community Node](https://img.shields.io/badge/n8n-Community%20Node-ff6d5a?style=flat-square)](https://github.com/BeatAPI/n8n-nodes-nano-banana-3)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

Nano Banana 3 is Google's image generation and editing model for 1K–8K output, transparent PNGs, raster layers and upscaling.

The n8n community node and native HTTP workflow automate image generation, transparent cutouts and upscaling.

[Nano Banana 3 API](https://beatapi.io/nano-banana-3-api) · [Nano Banana 3 image examples and prompts](https://beatapi.io/nano-banana-3-prompts) · [API pricing](https://beatapi.io/pricing) · [Nano Banana 3 API reference](https://beatapi.io/docs/api-reference/image-api/nano-banana-3)

[Create an API key](https://beatapi.io/dashboard/apikeys)

## Architecture

```mermaid
flowchart LR
  A["n8n Trigger & Workflow Items"] --> B["BeatAPI Nano Banana 3 n8n Node"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=nano-banana-3-beta"| D["POST /v1/images/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["PNG / JPEG Image URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Supported Operations (4 Operations)

| Operation | BeatAPI Endpoint | Description |
| --- | --- | --- |
| **Generate / Edit Image** (`generate`) | `POST /v1/images/tasks` | Generate 1K–8K images, `background: "transparent"` PNGs, edit up to 14 images, or ground on 1–3 PDF `documents` / 1 MP4 or YouTube `videos` link. |
| **Upscale Image (2K–8K)** (`upscale`) | `POST /v1/images/tasks` (`upscale: true`) | Enlarge 1 image to 2K ($0.025), 4K ($0.035), or 8K ($0.05) without redrawing. |
| **Split Image Layers (PNG)** (`layers`) | `POST /v1/images/tasks` (`layers: true`) | Split 1 image into a background layer + transparent PNG foreground layers at 1K/2K. |
| **Get Task Result** (`getTask`) | `GET /v1/tasks/{task_id}` | Fetch status, output URLs/layers, and usage receipt for an existing task ID. |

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

1. Create a BeatAPI API key at [API key dashboard](https://beatapi.io/dashboard/apikeys).
2. In n8n, go to **Credentials → New Credential → BeatAPI API** (or **Bearer Auth** for the native HTTP workflow).
3. Paste your Bearer API key (Gateway Base URL defaults to `https://api.beatapi.io`).

## Nano Banana 3 image controls

| Parameter | What It Does on `POST /v1/images/tasks` | Contract Rules |
| --- | --- | --- |
| **`background: "transparent"`** | Generates native alpha-channel PNG cutouts, icons, and product stickers in one call | Requires `output_format: "png"` (cannot combine with `jpeg`) |
| **`upscale: true`** | Enlarges 1 image in `images` to `2K`, `4K`, or `8K` without redrawing composition | Send **no `prompt`** and omit `aspect_ratio` |
| **`layers: true`** | Splits 1 image in `images` into a background layer + transparent PNG foreground layers | `prompt` optional; `resolution` `1K`/`2K`; `output_format: "png"` |
| **`documents: [pdf_url]`** | Reads 1–3 public HTTPS PDF files before drawing (e.g. report-to-infographic) | Public HTTPS PDF links |
| **`videos: [video_url]`** | Watches 1 public MP4 or YouTube URL before drawing (e.g. trailer-to-poster) | 1 HTTPS MP4 or public YouTube URL |
| **`resolution: "8K"`** | Ultra-high-res 8K output for **$0.05/img** (85% off Google’s `$0.3402` list) | Defaults to `jpeg` at 8K; send `output_format: "png"` for PNG |

## Production Prompt & Workflow Cookbook (`nano-banana-3-beta`)

### Recipe 1: Transparent PNG Product Cutout (**$0.025 at 2K** - 50% off Google)
> *"A glass water bottle sticker with crisp highlights and frosted label, clean edges on transparent background."*
- Params: `model: "nano-banana-3-beta"`, `resolution: "2K"`, `background: "transparent"`, `output_format: "png"`.

### Recipe 2: Content-Preserving 8K Upscale (**$0.05** - 85% off Google’s $0.3402)
- Pass `model: "nano-banana-3-beta"`, `images: ["https://..."]`, `upscale: true`, `resolution: "8K"` (send **no `prompt`** and omit `aspect_ratio`).

### Recipe 3: Layer Split (`layers: true`) & Multimodal PDF/Video Grounding
- **Layer Split:** `images: [product_url]`, `layers: true`, `resolution: "2K"`, `output_format: "png"`, optional `prompt: "Separate the bottle, the label, and the background."`.
- **PDF Infographic / Video Poster:** pass `documents: ["https://.../report.pdf"]` with `aspect_ratio: "9:16"`, or `videos: ["https://.../trailer.mp4"]` with `aspect_ratio: "2:3"`.

## Nano Banana 3 pricing

| Tier | BeatAPI Rate | Savings vs Google Official List |
| --- | --- | --- |
| `1K (nano-banana-3-beta)` | **$0.025** / image | 26% off Google list ($0.0336/img) |
| `2K (nano-banana-3-beta)` | **$0.025** / image | 50% off Google list ($0.0504/img) |
| `4K (nano-banana-3-beta)` | **$0.035** / image | 69% off Google list ($0.1130/img) |
| `8K (nano-banana-3-beta)` | **$0.05** / image | 85% off Google list ($0.3402/img · defaults to jpeg) |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/images/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `nano-banana-3-beta` (selectable live models: `nano-banana-3-beta`, `nano-banana-2.1`, `nano-banana-pro`, `nano-banana-2`)
- Live BeatAPI gateway model ID: **`nano-banana-3-beta`** (`POST /v1/images/tasks`, strict OpenAPI schema `additionalProperties: false`).
- **Transparent PNG:** set `background: "transparent"` + `output_format: "png"` (combining `transparent` with `jpeg` is rejected).
- **Upscale (`upscale: true`):** enlarges 1 image in `images` without redrawing - send **no `prompt`**, omit `aspect_ratio`, and set `resolution` to `2K`, `4K`, or `8K`.
- **Layer Split (`layers: true`):** splits 1 image in `images` into a background layer + transparent PNG foreground layers (`prompt` optional, `resolution` `1K` or `2K`, `output_format: "png"`).
- **Multimodal Grounding:** pass 1–3 public HTTPS PDF URLs in `documents` (e.g. PDF-to-infographic) or 1 MP4 / YouTube URL in `videos` (e.g. trailer-to-poster).
- **8K Default Format:** at `8K`, `output_format` defaults to `jpeg` - pass `output_format: "png"` explicitly if you need PNG.

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [API key dashboard](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Verify resolution, aspect ratio, duration, and reference counts against the live model spec. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## License

MIT - see [LICENSE](LICENSE).

## Companion repositories

| Repository | Use case |
| --- | --- |
| [nano-banana-3-api](https://github.com/BeatAPI/nano-banana-3-api) | Python client and API examples |
| [nano-banana-3-mcp](https://github.com/BeatAPI/nano-banana-3-mcp) | MCP tools for AI assistants |
| [n8n-nodes-nano-banana-3](https://github.com/BeatAPI/n8n-nodes-nano-banana-3) | n8n workflow automation |
| [nano-banana-3-comfyui](https://github.com/BeatAPI/nano-banana-3-comfyui) | ComfyUI nodes and workflows |
| [awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts) | Prompts and credited image examples |
