# Text To Image API

One prompt in, one image out. Two models are available:

| Model | Endpoint | Sizes | Notes |
|-------|----------|-------|-------|
| `z-image-text-to-image` | `https://api.pipelet.ai/fal/queue/z-image-text-to-image` | up to 2048×2048 pixels in all | The default. Fast, up to 4 images per request. |
| [MiniMax-H3-Image](#h3-image-text-to-image) | `https://batch.pipelet.net/queue/minimax-h3-image-text-to-image` | 1 to 16 megapixels (4096×4096) | Finer detail and legible text; slower. Prompt only: for reference images use [its edit queue](./image-edit-quickstart#h3-image-edit). |

Both follow the same flow: create a request, poll its status, cancel it while it is still queued, fetch the resulting image.

Note: All routes require an authenticated request (middleware `requireUser`).

## Prompt enrichment {#t2i-prompt-enrichment}

On both models a prompt shorter than **400 characters** is expanded into a detailed description before it is drawn, so a short brief ("a red fox in fresh snow") still gives a composed picture. A longer prompt is drawn as written; send `"enrich_prompt": true` to have it expanded as well. The image is always drawn at the size you asked for.

---

# z-image-text-to-image

## Base URL

- Production: `https://api.pipelet.ai`

## Endpoints (quick reference)

- Create request: `POST /fal/queue/z-image-text-to-image`
- Check status: `GET /fal/queue/z-image-text-to-image/requests/:requestId/status`
- Cancel request: `PUT /fal/queue/z-image-text-to-image/requests/:requestId/cancel`
- Fetch result: `GET /fal/queue/z-image-text-to-image/requests/:requestId`

## 1) Create a request

POST `https://api.pipelet.ai/fal/queue/z-image-text-to-image`

Body: JSON inputs for the model.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `prompt` | string | required | What to draw. See [Prompt enrichment](#t2i-prompt-enrichment). |
| `width`, `height` | integer | `853` × `480` | Size of the image in pixels. At most **2048×2048 pixels in all** and 3072 on a side, so `2048`×`2048`, `2560`×`1440` and `2720`×`1536` all fit. A larger size is scaled down to that limit, keeping its aspect ratio. |
| `batch_size` | integer | `1` | Number of images to generate, 1 to 4. |
| `enrich_prompt` | boolean | optional | `true` expands a prompt of 400 characters or more as well. |
| `priority` | integer | `0` | Priority in the queue; the bigger the number, the higher the priority. |

Example:

```bash
curl -XPOST https://api.pipelet.ai/fal/queue/z-image-text-to-image -H "Authorization: Bearer <your-api-key>" -d '{
    "width": 1920,
    "height": 1080,
    "batch_size": 4,
    "prompt": "A red fox in fresh snow at dawn, telephoto"
}'
```

It will return something like below:

```json
{
  "request_id": "rn5r12q9pdu6yvb3nxty",
  "response_url": "https://api.pipelet.ai/fal/queue/z-image-text-to-image/requests/rn5r12q9pdu6yvb3nxty",
  "status_url": "https://api.pipelet.ai/fal/queue/z-image-text-to-image/requests/rn5r12q9pdu6yvb3nxty/status",
  "cancel_url": "https://api.pipelet.ai/fal/queue/z-image-text-to-image/requests/rn5r12q9pdu6yvb3nxty/cancel"
}
```

Notes:
- `request_id` is your handle for this job.
- Use `status_url` to poll for progress.
- Use `response_url` to fetch the completed result.
- Use `cancel_url` to cancel if the job has not started yet.

## 2) Poll for status

```bash
curl "https://api.pipelet.ai/fal/queue/z-image-text-to-image/requests/rn5r12q9pdu6yvb3nxty/status" -H "Authorization: Bearer <your-api-key>"
```

Example response for status:

```json
{
  "status": "IN_PROGRESS",
  "queue_position": 0,
  "statusMessages": {
    "message": "Progress: 10/12 Tasks done",
    "estimatedTotalTimeSeconds": 120
  },
  "response_url": "https://api.pipelet.ai/fal/queue/z-image-text-to-image/requests/rn5r12q9pdu6yvb3nxty"
}
```

## 3) Fetch the result

When the status changes to `COMPLETED`, fetch the result using the `response_url`.

```bash
curl "https://api.pipelet.ai/fal/queue/z-image-text-to-image/requests/rn5r12q9pdu6yvb3nxty" -H "Authorization: Bearer <your-api-key>"
```

Example response for result (`image` is the first image, `results` lists all of them when `batch_size` is above 1):

```json
{
  "image": {
    "data_uri": "https://prod-batch-files.<account>.r2.cloudflarestorage.com/outputs/z_image_text_to_image_api/2DPBix_ComfyUI_00001_.png?X-Amz-Expires=7200&X-Amz-...",
    "file_name": "2DPBix_ComfyUI_00001_.png"
  },
  "results": [
    "https://prod-batch-files.<account>.r2.cloudflarestorage.com/outputs/z_image_text_to_image_api/2DPBix_ComfyUI_00001_.png?X-Amz-Expires=7200&X-Amz-...",
    "https://prod-batch-files.<account>.r2.cloudflarestorage.com/outputs/z_image_text_to_image_api/2DPBix_ComfyUI_00002_.png?X-Amz-Expires=7200&X-Amz-...",
    "https://prod-batch-files.<account>.r2.cloudflarestorage.com/outputs/z_image_text_to_image_api/2DPBix_ComfyUI_00003_.png?X-Amz-Expires=7200&X-Amz-...",
    "https://prod-batch-files.<account>.r2.cloudflarestorage.com/outputs/z_image_text_to_image_api/2DPBix_ComfyUI_00004_.png?X-Amz-Expires=7200&X-Amz-..."
  ]
}
```

---

# MiniMax-H3-Image {#h3-image-text-to-image}

MiniMax-H3-Image draws at 1 to 16 megapixels, with finer detail and legible text in the picture. It is slower than `z-image-text-to-image`, and it is served from `batch.pipelet.net` only (`api.pipelet.ai` does not carry it). This queue takes a prompt and no images.

**Using reference images.** To draw from one or more input images (a character, a product, a room, a style), send the request to the model's other queue, `minimax-h3-image-edit`. It takes 1 to 8 references in an `images` list and the same size, `seed` and `output_format` fields as this queue; the prompt names them as `<Picture 1>`, `<Picture 2>`, … in list order. A reference image sent to `minimax-h3-image-text-to-image` is refused with a `400`.

```bash
curl 'https://batch.pipelet.net/queue/minimax-h3-image-edit' \
  -H 'Content-Type: application/json' \
  -H 'x-user-id: xy728e9er' \
  -H 'Authorization: Bearer <api-key>' \
  -d '{
    "prompt": "The girl in <Picture 1> plays chess at the table from <Picture 2>. Keep her face and outfit unchanged.",
    "images": [
      "https://resource.pipelet.net/images/instagram_test.jpeg",
      "https://resource.pipelet.net/images/ancient_table.jpg"
    ],
    "aspect_ratio": "16:9"
  }'
```

Two differences from this queue: the edit prompt is used exactly as written (it is never expanded), and `aspect_ratio` does not follow the input images, so set it. Full reference: [Image Edit, MiniMax-H3-Image](./image-edit-quickstart#h3-image-edit).

## Base URL

- Production: `https://batch.pipelet.net`

## Endpoints (quick reference)

- Create request: `POST /queue/minimax-h3-image-text-to-image`
- Check status: `GET /queue/minimax-h3-image-text-to-image/requests/:requestId/status`
- Cancel request: `PUT /queue/minimax-h3-image-text-to-image/requests/:requestId/cancel`
- Fetch result: `GET /queue/minimax-h3-image-text-to-image/requests/:requestId`

**Free tier.** `minimax-h3-image-text-to-image` is the paid queue. A request that carries `x-user-subscription: free` (or no subscription header at all) is moved to `minimax-h3-image-text-to-image-free`: the same job on the same workers, scheduled on the free queue with its wait time. The URLs in the response then name the `-free` queue; use the URLs returned with the request.

## 1) Create a request

POST `https://batch.pipelet.net/queue/minimax-h3-image-text-to-image`

Body: JSON inputs for the model.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `prompt` | string | required | What to draw, at most 12000 characters. See [Prompt enrichment](#t2i-prompt-enrichment). |
| `aspect_ratio` | string | `1:1` | Shape of the image, e.g. `16:9`, `4:3`, `1:1`, `3:4`, `9:16`. Used together with `megapixels`. |
| `megapixels` | number | `4` | Area of the image, in units of 2^20 pixels. `4` is the 2K tier, `16` the 4K tier (see the table below). |
| `width`, `height` | integer | optional | An exact size instead of `aspect_ratio` + `megapixels`. Send both or neither; each is rounded to a multiple of 32. |
| `seed` | integer | random | Set it to reproduce an image. |
| `output_format` | string | `png` | `png` or `jpg`. |
| `enrich_prompt` | boolean | optional | `true` expands a prompt of 400 characters or more as well. |

Sizes for the two usual `megapixels` values:

| `aspect_ratio` | `megapixels: 4` (2K) | `megapixels: 16` (4K) |
|----------------|----------------------|-----------------------|
| `1:1` | 2048×2048 | 4096×4096 |
| `4:3` | 2368×1760 | 4736×3552 |
| `16:9` | 2720×1536 | 5472×3072 |

With no size fields at all the image is 2048×2048. Whichever way the size is given, each side must be 512 to 8192 pixels, the aspect ratio within 1:4 to 4:1, and the area 1 to 16.8 megapixels.

A request that cannot be rendered is refused at once with a `400` that says why, and nothing is queued: a missing prompt, a size outside the limits above, reference images (those belong on [the edit queue](./image-edit-quickstart#h3-image-edit)), a `batch_size` other than 1 (submit one job per image), a non-integer `seed`, an unknown `output_format`. A prompt the content check refuses is a `422`.

Example:

```bash
curl 'https://batch.pipelet.net/queue/minimax-h3-image-text-to-image' \
  -H 'Content-Type: application/json' \
  -H 'x-user-id: xy728e9er' \
  -H 'Authorization: Bearer <api-key>' \
  -d '{"prompt": "A ginger cat sunbathing on a windowsill, warm afternoon light, film look", "aspect_ratio": "16:9", "megapixels": 16}'
```

Example response:

```json
{
  "request_id": "12",
  "response_url": "https://batch.pipelet.net/queue/minimax-h3-image-text-to-image/requests/12",
  "status_url": "https://batch.pipelet.net/queue/minimax-h3-image-text-to-image/requests/12/status",
  "cancel_url": "https://batch.pipelet.net/queue/minimax-h3-image-text-to-image/requests/12/cancel"
}
```

## 2) Poll for status

GET `https://batch.pipelet.net/queue/minimax-h3-image-text-to-image/requests/:requestId/status`

```bash
curl 'https://batch.pipelet.net/queue/minimax-h3-image-text-to-image/requests/12/status' \
  -H 'Authorization: Bearer <api-key>'
```

Possible terminal states: `COMPLETED`, `FAILED`, `CANCELLED`. A request can be cancelled with `PUT` on its `cancel_url` while it is still `IN_QUEUE`.

## 3) Fetch the result

GET `https://batch.pipelet.net/queue/minimax-h3-image-text-to-image/requests/:requestId`

```bash
curl 'https://batch.pipelet.net/queue/minimax-h3-image-text-to-image/requests/12' \
  -H 'Authorization: Bearer <api-key>'
```

Example response (the field is named `video` on every `batch.pipelet.net` queue, whatever the output is; here it is the image):

```json
{
  "video": {
    "data_uri": "https://prod-batch-files.<account>.r2.cloudflarestorage.com/...png?X-Amz-Expires=14400&X-Amz-...",
    "data_url": "https://prod-batch-files.<account>.r2.cloudflarestorage.com/...png?X-Amz-Expires=14400&X-Amz-..."
  }
}
```

The URL is valid for 4 hours; fetch the result again for a fresh one.
