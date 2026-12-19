# Short Music Video API

One request returns a finished 10–15 second vertical music video: an original singing character, a two-line song written for it, and the performance lip-synced to that song. With no input everything is drawn at random. An optional `theme`, a few free words such as `Shiba` or `rainy jazz bar, sad lo-fi`, steers the singer, the setting, the art style and the music.

This is a different product from the [Music Video](./music-video-quickstart) workflow, which animates a song and images that you supply. Here you supply no media.

## Base URL

- Production: `https://batch.pipelet.net`

## Endpoints (quick reference)

- Create request: `POST /queue/music-short-video`
- Check status: `GET /queue/music-short-video/requests/:requestId/status`
- Cancel request: `PUT /queue/music-short-video/requests/:requestId/cancel`
- Fetch result: `GET /queue/music-short-video/requests/:requestId`

The product is for paid accounts only. A request with `x-user-subscription: free`, or with no subscription header, is answered with `403` and `{"error": "paid_only"}`.

## 1) Create a request

POST `https://batch.pipelet.net/queue/music-short-video`

Headers:
- `Content-Type: application/json`
- `Authorization: Bearer <api-key>`
- `x-user-id: <your end user's id>`
- `x-user-subscription: pro`

Body: a JSON object. Both fields are optional, and `{}` asks for a fully random video. Any other field is rejected with `400`: the workflow accepts no media and no prompt.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `theme` | string, 1–200 characters | none | Free text in any language that steers the video. See [Theme](#theme). |
| `duration_seconds` | integer, 10–15 | random | Target length. The clip follows the song that gets written, so the finished length can differ. |

Example:
```bash
curl -XPOST https://batch.pipelet.net/queue/music-short-video \
  -H 'Content-Type: application/json' \
  -H 'x-user-id: xy728e9er' \
  -H 'x-user-subscription: pro' \
  -H 'Authorization: Bearer <api-key>' \
  -d '{"theme": "Shiba, sad lo-fi", "duration_seconds": 12}'
```

Response `201`:
```json
{
  "request_id": "2075310",
  "response_url": "https://batch.pipelet.net/queue/music-short-video/requests/2075310",
  "status_url": "https://batch.pipelet.net/queue/music-short-video/requests/2075310/status",
  "cancel_url": "https://batch.pipelet.net/queue/music-short-video/requests/2075310/cancel"
}
```

### Theme

The theme is a steer, not a prompt. Write a few words, not a scene description. It can name any mix of:

| You write | What it fixes |
| --- | --- |
| a subject: `Shiba`, `grumpy teapot`, `retired sea captain` | who sings |
| a costume or persona: `astronaut`, `opera diva` | what the singer wears |
| a place: `rainy jazz bar`, `ramen shop at midnight` | the setting |
| a look: `claymation`, `watercolor`, `cyberpunk` | the art style |
| a mood or music style: `sad lo-fi`, `fast punk`, `gospel choir energy` | the song's genre, mood and instruments, and the mood of the picture |

Everything the theme does not mention stays random, so the same theme gives a different video each time. `Shiba` always gives a Shiba Inu singer, in a new costume, place, art style and song on every request.

Rules:
- One line of plain text, 1 to 200 characters after trimming. Line breaks, control characters, `<`, `>`, `«` and `»` are rejected with `400`.
- The theme is never sung or drawn word for word. The lyrics are written for the picture, in English, and should fit the theme.
- Every video is family friendly. An explicit theme is rejected with `422` before a job is created. A theme that passes that check but still cannot be made family friendly fails the job with `This theme cannot be used for a family-friendly music video. Try a different one.`
- Names of real people, existing characters and brands are not reproduced. They are replaced with generic traits, and a portrait that resembles a real person or an existing character is rejected.
- Every human singer is an adult.

## 2) Poll for status

```bash
curl https://batch.pipelet.net/queue/music-short-video/requests/2075310/status \
  -H 'x-user-id: xy728e9er' -H 'Authorization: Bearer <api-key>'
```

The request stays `IN_QUEUE` while the workflow runs its three stages. Read `statusMessages.stage` for progress:

| `stage` | Work |
| --- | --- |
| `portrait` | Draw the singer and review the picture. One rejected picture is redrawn. |
| `song` | Write two lines for the picture and sing them. |
| `video` | Animate the singer to the song and restore the original audio. |

```json
{ "status": "IN_QUEUE", "statusMessages": { "stage": "song" } }
```

A typical run takes a few minutes. Each of the first two stages may wait up to 15 minutes for a worker and the video up to 60.

When it finishes:
```json
{
  "status": "COMPLETED",
  "statusMessages": {
    "stage": "video",
    "theme": "Shiba, sad lo-fi",
    "lyrics": "I told the rain to wait for me\nIt came inside and drank my tea",
    "style": "Watercolor Painting",
    "genres": ["trip hop"],
    "duration_seconds": 11.5
  }
}
```

- `duration_seconds` is the finished length and can be fractional.
- `theme` is present only when you sent one.

A failed run reports `"status": "FAILED"` with `statusMessages.error` (a sentence you can show the user) and `statusMessages.stage` (where it stopped).

## 3) Cancel a request

```bash
curl -XPUT https://batch.pipelet.net/queue/music-short-video/requests/2075310/cancel \
  -H 'x-user-id: xy728e9er' -H 'Authorization: Bearer <api-key>'
```

Cancelling stops further stages and cancels the stage in progress.

## 4) Fetch the result

```bash
curl https://batch.pipelet.net/queue/music-short-video/requests/2075310 \
  -H 'x-user-id: xy728e9er' -H 'Authorization: Bearer <api-key>'
```

```json
{ "video": { "data_url": "https://…/music-short-video/2075310/….mp4?X-Amz-…" } }
```

`video.data_url` is a pre-signed link to a 9:16 MP4 with the song as its audio track. The link expires, so fetch the result again for a fresh one.

## Errors

| Status | When |
| --- | --- |
| `400` | A field other than `theme` and `duration_seconds`, a `duration_seconds` that is not a whole number from 10 to 15, or a `theme` that is not one line of 1–200 plain characters. |
| `403` | The account is not on a paid plan. |
| `422` | The theme asks for explicit content. |
| `503` | The product is not available on this deployment. |
