# Image Edit API

One to three images and an instruction in, one edited image out. Two models are available:

| Model | Endpoint | Sizes | Notes |
|-------|----------|-------|-------|
| `qwen-image-edit` | `https://api.pipelet.ai/fal/queue/qwen-image-edit` | up to 2048×2048 pixels in all | The default. Up to 3 input images. |
| [MiniMax-H3-Image](#h3-image-edit) | `https://batch.pipelet.net/queue/minimax-h3-image-edit` | 1 to 16 megapixels (4096×4096) | Up to 8 reference images, finer detail. |

Both follow the same flow: create a request, poll its status, cancel it while it is still queued, fetch the resulting image.

Note: All routes require an authenticated request (middleware `requireUser`).

**Image inputs are https URLs or base64 images.** A bucket path (`s3://…`, `r2://…`) in any input field is refused with a `400`.

---

# qwen-image-edit

## Base URL

- Production: `https://api.pipelet.ai`


## Endpoints (quick reference)

- Create request: `POST /fal/queue/qwen-image-edit`
- Check status: `GET /fal/queue/qwen-image-edit/requests/:requestId/status`
- Cancel request: `PUT /fal/queue/qwen-image-edit/requests/:requestId/cancel`
- Fetch result: `GET /fal/queue/qwen-image-edit/requests/:requestId`

---

## 1) Create a request

POST `https://api.pipelet.ai/fal/queue/qwen-image-edit`

Body: JSON inputs for the model.
- `width` and `height` for image resolution, at most 2048×2048 pixels in all (e.g. `1920`×`1080`, `2048`×`2048`, `2720`×`1536`).
- `prompt` for image edit prompt.
- `image_url` or `image_uri` (required) for first/main image. `image_url` is a public `https://` URL, e.g., a S3 Pre-signed URL. `image_uri` is a base64 encoded image.
- `second_image_url` or `second_image_uri` (optional) for second image. `second_image_url` is a public URL, e.g., a S3 Pre-signed URL. `second_image_uri` is a base64 encoded image.
- `third_image_url` or `third_image_uri` (optional) for third image. `third_image_url` is a public URL, e.g., a S3 Pre-signed URL. `third_image_uri` is a base64 encoded image.
- `nsfw` (optional, boolean, true/false, default is false) for enabling NSFW content.
- `priority` (optional, integer, default is 0) for priority in the queue, the bigger the number, the higher priority we have.

Example:
```bash
curl -XPOST https://api.pipelet.ai/fal/queue/qwen-image-edit -H "Authorization: Bearer <your-api-key>" -d '{
    "image_url": "https://resource.pipelet.net/images/instagram_test.jpeg",
    "second_image_url": "https://resource.pipelet.net/images/instagram_test2.jpeg",
    "width": "1280",
    "height": "720",
    "third_image_url": "https://resource.pipelet.net/images/ancient_table.jpg",
    "prompt": "The girl from first image is playing chess with the girl from second image, on the ancient table from third image.",
    "nsfw": true
}'

```
It will return something like below:
```json
{
  "request_id": "rn5r12q9pdu6yvb3nxty",
  "response_url": "https://api.pipelet.ai/fal/queue/qwen-image-edit/requests/rn5r12q9pdu6yvb3nxty",
  "status_url": "https://api.pipelet.ai/fal/queue/qwen-image-edit/requests/rn5r12q9pdu6yvb3nxty/status",
  "cancel_url": "https://api.pipelet.ai/fal/queue/qwen-image-edit/requests/rn5r12q9pdu6yvb3nxty/cancel"
}
```
Notes:
- `request_id` is your handle for this job.
- Use `status_url` to poll for progress.
- Use `response_url` to fetch the completed result.
- Use `cancel_url` to cancel if the job has not started yet.


We will query the status of the job using the `status_url`.
```bash
curl "https://api.pipelet.ai/fal/queue/qwen-image-edit/requests/rn5r12q9pdu6yvb3nxty/status" -H "Authorization: Bearer $API_GATEWAY_USER_TOKEN"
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
  "response_url": "https://api.pipelet.ai/fal/queue/qwen-image-edit/requests/rn5r12q9pdu6yvb3nxty"
}
```
When the status changes to "COMPLETED", we can fetch the result using the `response_url`.
```bash
curl "https://api.pipelet.ai/fal/queue/qwen-image-edit/requests/rn5r12q9pdu6yvb3nxty" -H "Authorization: Bearer $API_GATEWAY_USER_TOKEN"
```
Example response for result:
```json
{
  "image": {
    "data_uri": "https://prod-batch-files.ae2b0858dbcfcff39cc58bac85b7c66d.r2.cloudflarestorage.com/outputs/qwen_image_edit_api/2DPBix_qwen_image__00008_.png?X-Amz-Expires=7200&X-Amz-Date=20251025T051931Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=9ca0f6abba71e6073fe4c8a9b21997d5%2F20251025%2Fauto%2Fs3%2Faws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=1031cdf308033f8cd7f9600379d16b6ac969bdb412986bc310c138ef33e1f88f",
    "file_name": "2DPBix_qwen_image__00008_.png"
  }
}
```

---

# MiniMax-H3-Image {#h3-image-edit}

MiniMax-H3-Image edits with 1 to 8 reference images at 1 to 16 megapixels. It is served from `batch.pipelet.net` only (`api.pipelet.ai` does not carry it). The same model also draws from a prompt alone: see [Text To Image](./text-to-image-quickstart#h3-image-text-to-image).

## Base URL

- Production: `https://batch.pipelet.net`

## Endpoints (quick reference)

- Create request: `POST /queue/minimax-h3-image-edit`
- Check status: `GET /queue/minimax-h3-image-edit/requests/:requestId/status`
- Cancel request: `PUT /queue/minimax-h3-image-edit/requests/:requestId/cancel`
- Fetch result: `GET /queue/minimax-h3-image-edit/requests/:requestId`

**Free tier.** `minimax-h3-image-edit` is the paid queue. A request that carries `x-user-subscription: free` (or no subscription header at all) is moved to `minimax-h3-image-edit-free`: the same job on the same workers, scheduled on the free queue with its wait time. The URLs in the response then name the `-free` queue; use the URLs returned with the request.

## 1) Create a request

POST `https://batch.pipelet.net/queue/minimax-h3-image-edit`

Body: JSON inputs for the model.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `prompt` | string | required | The edit, at most 12000 characters. Name the references as `<Picture 1>`, `<Picture 2>`, … and say what to keep ("Put the cat from `<Picture 1>` on the sofa in `<Picture 2>`; keep the room unchanged"). The prompt is used exactly as written; it is not expanded. |
| `images` | string[] | required | 1 to 8 reference images, in `<Picture N>` order. Each is an `https://` URL or a base64 image (png, jpeg or webp). `image_url`, `second_image_url` and `third_image_url` are accepted instead of the list, not together with it. |
| `aspect_ratio` | string | `1:1` | Shape of the output, e.g. `16:9`, `4:3`, `1:1`, `3:4`, `9:16`. Used together with `megapixels`. It does not follow the input image: set it. |
| `megapixels` | number | `4` | Area of the output, in units of 2^20 pixels. `4` is the 2K tier (2048×2048 at `1:1`, 2720×1536 at `16:9`), `16` the 4K tier (4096×4096 at `1:1`, 5472×3072 at `16:9`). |
| `width`, `height` | integer | optional | An exact size instead of `aspect_ratio` + `megapixels`. Send both or neither; each is rounded to a multiple of 32. |
| `seed` | integer | random | Set it to reproduce an image. |
| `output_format` | string | `png` | `png` or `jpg`. |

With no size fields at all the output is 2048×2048. Whichever way the size is given, each side must be 512 to 8192 pixels, the aspect ratio within 1:4 to 4:1, and the area 1 to 16.8 megapixels.

A request that cannot be rendered is refused at once with a `400` that says why, and nothing is queued: a missing prompt, no reference image or more than 8, a reference that is neither a URL nor an image, a size outside the limits above, a `batch_size` other than 1 (submit one job per image), a non-integer `seed`, an unknown `output_format`. The content check reads the prompt and every reference; a refusal is a `422`.

Example:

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
    "aspect_ratio": "16:9",
    "megapixels": 16
  }'
```

Example response:

```json
{
  "request_id": "12",
  "response_url": "https://batch.pipelet.net/queue/minimax-h3-image-edit/requests/12",
  "status_url": "https://batch.pipelet.net/queue/minimax-h3-image-edit/requests/12/status",
  "cancel_url": "https://batch.pipelet.net/queue/minimax-h3-image-edit/requests/12/cancel"
}
```

## 2) Poll for status

GET `https://batch.pipelet.net/queue/minimax-h3-image-edit/requests/:requestId/status`

```bash
curl 'https://batch.pipelet.net/queue/minimax-h3-image-edit/requests/12/status' \
  -H 'Authorization: Bearer <api-key>'
```

Possible terminal states: `COMPLETED`, `FAILED`, `CANCELLED`. A request can be cancelled with `PUT` on its `cancel_url` while it is still `IN_QUEUE`.

## 3) Fetch the result

GET `https://batch.pipelet.net/queue/minimax-h3-image-edit/requests/:requestId`

```bash
curl 'https://batch.pipelet.net/queue/minimax-h3-image-edit/requests/12' \
  -H 'Authorization: Bearer <api-key>'
```

Example response (the field is named `video` on every `batch.pipelet.net` queue, whatever the output is; here it is the edited image):

```json
{
  "video": {
    "data_uri": "https://prod-batch-files.<account>.r2.cloudflarestorage.com/...png?X-Amz-Expires=14400&X-Amz-...",
    "data_url": "https://prod-batch-files.<account>.r2.cloudflarestorage.com/...png?X-Amz-Expires=14400&X-Amz-..."
  }
}
```

The URL is valid for 4 hours; fetch the result again for a fresh one.
