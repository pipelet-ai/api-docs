[All APIs](../) · [Replace a background](./video-background-replace-quickstart)

# Relight a video

Change the lighting of an existing video while keeping the scene, people and camera motion. Submit **up to 60 seconds** per request. Use [background replacement](./video-background-replace-quickstart) to change the location.

**POST** `https://batch.pipelet.net/queue/video-relight`

## Try a continuous shot

Save this JSON as `edit.json` and replace the example URL with a downloadable HTTPS link to your video. This selects 18 seconds beginning 3 seconds into the file, so the source must be at least 21 seconds long. The empty cut list tells the editor this is one shot.

```json
{
  "video_url": "https://media.example.com/interview.mp4",
  "prompt": "Use soft daylight from a large window on camera left throughout the shot. Keep the right cheek in gentle shadow. Preserve skin tone and avoid clipped highlights.",
  "duration_seconds": 18,
  "start_seconds": 3,
  "resolution": 768,
  "engine": "moback-turbo",
  "tier": "quality",
  "shot_frames": [],
  "seed": 82336
}
```

## Request fields

| Field | Required | Meaning |
| --- | --- | --- |
| `video_url` | Yes | HTTPS URL of the source video. A signed URL must stay valid until the worker downloads it. |
| `prompt` | Yes | 1–2,000 characters describing the lighting. Specify direction, softness, color and what to preserve. |
| `duration_seconds` | Yes | Length to edit in seconds, greater than 0 and at most 60. Count from the selected start time. |
| `resolution` | Yes | Number, either `480` for a preview or `768` for more detail. The output follows the source aspect ratio with rounding. |
| `start_seconds` | No | Offset in the source, from 0 to 3,600 seconds. Defaults to 0. |
| `engine` | No | `moback-turbo` (default) for generative relighting, or `h3` for the alternative H3 image-guided workflow. |
| `tier` | No | MoBack only. `turbo` (default) favors speed. `quality` uses longer windows for temporal consistency when memory permits. Omit for `h3`. |
| `seed` | No | Integer from 0 to 2,147,483,647. Keep it fixed to compare prompt changes. It does not guarantee identical renders. |
| `shot_frames` | No | Up to seven increasing cut positions on the selected clip’s 24 fps timeline. Each shot must last at least 12 frames. Omit for a continuous take or pass `[]`. |
| `source_frame_offset` | No | Advanced single-shot extraction. With `shot_frames: []`, skip this many additional 24 fps frames after the start. Offset plus selected frames must fit within 1,440 frames. |
| `nsfw` | No | Boolean content flag. Set to `true` if applicable. Content checks still apply. |

## Relight a sequence with cuts

This 30-second example changes camera angle at 8 and 20 seconds. At 24 fps the first frames of the new shots are 192 and 480. Use the **same 24 fps clock** for a phone recording at 30 or 60 fps. Leave out the first and final boundaries.

```json
{
  "video_url": "https://media.example.com/three-shots.mp4",
  "prompt": "Give all three shots the same warm late-afternoon sunlight through the windows. Preserve detail in white clothing and keep the room softly lit.",
  "duration_seconds": 30,
  "resolution": 480,
  "shot_frames": [192, 480],
  "tier": "turbo"
}
```

For a single long take, avoid adding artificial cuts every 15 seconds. MoBack processes overlapping windows automatically. A moving camera, reflections or changing shadows can still cause light direction or brightness to drift. For an overhead look, try “Diffuse overcast daylight from directly above, short soft shadows beneath the subjects, no side light.”

## Submit and download

This queue requires credits. Set `PIPELET_API_KEY` in your shell and save **one** example as `edit.json`. The commands use Bash, curl and jq. Send only the fields shown above. Unknown fields return HTTP 400.

```bash
queue='https://batch.pipelet.net/queue/video-relight'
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
