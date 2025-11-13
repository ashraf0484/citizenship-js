# citizenship-js

Lesson plans and tools for checking where pictures come from.

| | |
|---|---|
| Kind | Node.js API client |
| Widgets | AI and deepfake detector widget |
| Audience | school staff and students |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

1. Node 18 or newer; no dependencies to install.
2. Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Behaviour

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

## Limits

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Links

- Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.
- Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).
