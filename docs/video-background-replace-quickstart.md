[All APIs](../) · [Relight a video](./video-relight-quickstart)

# Replace a video background

Keep the foreground subject and replace the setting with a scene or a solid screen. **Use up to 15 seconds for scene replacement.** Longer clips can show shifts in scenery, perspective or brightness. For longer footage, see [solid screens](#solid-screens).

**POST** `https://batch.pipelet.net/queue/video-background-replace`

## Replace a room with a park

Save this JSON as `edit.json`. Replace the example URLs with downloadable HTTPS links. Choose a reference that matches the camera height, perspective and orientation of your video. An empty scene works well. People or vehicles in the reference may appear frozen.

```json
{
  "video_url": "https://media.example.com/presenter.mp4",
  "background_image_url": "https://media.example.com/empty-park.png",
  "prompt": "Keep the presenter and microphone. Replace the room with the park in the reference. Match the soft sunlight from camera left and add a natural contact shadow under the presenter.",
  "engine": "moback-turbo",
  "tier": "quality",
  "resolution": 768,
  "start_seconds": 2,
  "duration_seconds": 10,
  "seed": 82336
}
```

## Solid screens

For a clip **over 15 seconds and up to 60 seconds**, the recommended workaround is one solid green or blue screen for the entire clip. Use `moback-turbo` and one `background_image_url`. A long request with a detailed scene may be accepted, but scene consistency beyond 15 seconds is unsupported.

1. Choose a color that contrasts with the foreground. Use blue for a green shirt or green for blue clothing.
2. Use a sample PNG below or upload your own opaque, single-color PNG and copy its direct HTTPS URL. Avoid shadows, gradients, texture, borders and JPEG compression.
3. Name the same screen color in the prompt. The PNG is the **replacement** background. Your source can have an ordinary background.

| Sample PNG | Example prompt | Behavior |
| --- | --- | --- |
| [Green screen](../assets/screens/green.png) `#00FF00` | Keep the speaker and chair. Replace everything behind them with a flat green screen. | Dedicated solid-screen processing. |
| [Blue screen](../assets/screens/blue.png) `#0000FF` | Preserve the dancer and shoes against a uniform blue screen with no texture. | Dedicated solid-screen processing. |
| [Gray screen](../assets/screens/gray.png) `#808080` | Keep the presenter against a seamless neutral gray screen. | Regular scene processing. Use up to 15 seconds. Gray may vary across frames. |

This 30-second green-screen example uses a hosted PNG. Only the video URL needs replacing. The result is a video with a colored background. To create transparency, key out that color in your editor.

```json
{
  "video_url": "https://media.example.com/speaker.mp4",
  "background_image_url": "https://pipelet-ai.github.io/api-docs/assets/screens/green.png",
  "prompt": "Keep the speaker and chair. Replace the background with a uniform pure green screen, without shadows, patterns or gradients.",
  "engine": "moback-turbo",
  "duration_seconds": 30,
  "resolution": 480
}
```

## Request fields

| Field | Required | Meaning |
| --- | --- | --- |
| `video_url` | Yes | Downloadable HTTPS source video. Keep all signed media links valid until the worker fetches them. |
| `engine` | Yes | `moback-turbo` for scene or screen replacement. `h3` is an alternative for short shots with foreground labels. |
| `prompt` | Yes | 1–2,000 characters. Describe which foreground subjects to keep, the new setting and how to match the lighting. Required even with a PNG. |
| `background_image_url` | For long clips | HTTPS URL of the target still image. Optional for short scenes generated from a prompt. Supply it for solid screens. |
| `duration_seconds` | Yes | Positive length to edit, up to 15 seconds for scenes. See the solid-screen exception above. |
| `start_seconds` | No | Where to start in the source, from 0 to 3,600 seconds. Defaults to 0. |
| `resolution` | Yes | Number, either `480` for a preview or `768` for more detail. The source determines the orientation. |
| `tier` | No | MoBack only. `turbo` (default) favors speed. `quality` uses longer windows when memory permits. Omit for `h3`. |
| `seed` | No | Integer from 0 to 2,147,483,647. Keep it fixed when comparing references. |
| `shot_frames` | No | MoBack only. Up to seven increasing cut positions relative to the selected clip at 24 fps. Allow at least 12 frames per shot. |
| `shot_backgrounds` | No | With explicit MoBack cuts, give one HTTPS URL or `null` per shot. A null entry uses the shared background or the prompt-generated scene. Omit for long clips. |
| `source_frame_offset` | No | With `shot_frames: []`, skip this many extra 24 fps frames after the start. Offset plus selected frames must fit within 1,440 frames. |
| `sam_text` | No | H3 only. Foreground subjects to keep, default `person`. Use 1–4 comma-separated labels, up to 200 characters total, without colons. |
| `nsfw` | No | Boolean content flag. Set to `true` if applicable. Content checks still apply. |

## Match the background to each camera angle

For a 12-second interview that cuts from a wide shot to a close-up and back, reuse the wide image for shots one and three. The cuts at 4 and 8 seconds land on frames 96 and 192.

```json
{
  "video_url": "https://media.example.com/interview.mp4",
  "engine": "moback-turbo",
  "duration_seconds": 12,
  "resolution": 768,
  "prompt": "Keep the speaker and desk in a sunlit library. Match the perspective of each reference.",
  "shot_frames": [96, 192],
  "shot_backgrounds": [
    "https://media.example.com/library-wide.png",
    "https://media.example.com/library-close.png",
    "https://media.example.com/library-wide.png"
  ]
}
```

## Keep multiple subjects with H3

Use short labels for what should remain in the foreground. Describe the new setting separately in the prompt.

```json
{
  "video_url": "https://media.example.com/cyclist.mp4",
  "engine": "h3",
  "sam_text": "person, bicycle",
  "prompt": "Keep the cyclist and bicycle in front of a quiet brick courtyard.",
  "duration_seconds": 5,
  "resolution": 480
}
```

## Submit and download

This queue requires credits. Set `PIPELET_API_KEY` in your shell and save **one** example as `edit.json`. The commands use Bash, curl and jq. Send only the fields shown above. Unknown fields return HTTP 400.

```bash
queue='https://batch.pipelet.net/queue/video-background-replace'
auth="Authorization: Bearer ${PIPELET_API_KEY:?Set PIPELET_API_KEY}"
curl --fail-with-body -sS "$queue" -H "$auth" \
  -H 'Content-Type: application/json' --data-binary @edit.json -o job.json
jq . job.json
```

A successful submission returns HTTP 201 and a JSON object. Keep `request_id` for troubleshooting. Use the returned URLs with the same authorization header.

| Response field | Action |
| --- | --- |
| `status_url` | GET to check progress. Wait while the status is `IN_QUEUE` or `IN_PROGRESS`. |
| `response_url` | GET after `COMPLETED` to obtain the signed download URL in `video.data_url`. |
| `cancel_url` | PUT to request cancellation while queued. |

Run this in the same shell to wait for the result. Download promptly because the signed URL expires. Send your API key only to the queue API.

```bash
(
  set -e
  status_url=$(jq -er '.status_url' job.json)
  response_url=$(jq -er '.response_url' job.json)
  while true; do
    state=$(curl -fsS -H "$auth" "$status_url")
    case $(jq -er '.status' <<<"$state") in
      COMPLETED) break ;;
      IN_QUEUE|IN_PROGRESS) sleep 10 ;;
      *) echo "$state" >&2; exit 1 ;;
    esac
  done
  result=$(curl -fsS -H "$auth" "$response_url")
  url=$(jq -er '.video.data_url' <<<"$result")
  curl -fsSL "$url" -o output.mp4
)
```

If the job returns `FAILED` or `CANCELLED`, the script prints the status response and stops. Check that the media URLs are accessible without browser cookies and that the requested interval fits inside the source.
