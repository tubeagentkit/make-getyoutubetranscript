# GetYouTubeTranscript for Make

Custom app for [Make](https://www.make.com) that wraps the [GetYouTubeTranscript](https://getyoutubetranscript.com) API. In Make the app is named **GYT Transcripts**.

Modules:

- **Get a transcript** (action): transcript text for a YouTube URL or video ID, optionally with per-line timestamps.
- **Search videos** (search): YouTube videos matching a query, with a limit and automatic paging.
- **List channel videos** (search): a channel's uploads, newest first, with a limit and automatic paging.
- **Make an API call** (universal): any other endpoint from the [API docs](https://getyoutubetranscript.com/docs).

The connection takes an API key from [getyoutubetranscript.com/developers](https://getyoutubetranscript.com/developers) (see [pricing](https://getyoutubetranscript.com/pricing) for plans and credits) and is verified against the free `/credits` endpoint.

## Layout

- `src/base.json`: base URL, auth header, error messages, log sanitization
- `src/connection.*.json`: API key connection
- `src/modules/<module>.<section>.json`: module api, expect (mappable inputs), interface and samples
- `deploy.mjs`: creates or updates the app through the Make API (`MAKE_API_TOKEN=... node deploy.mjs`)

## License

MIT, see [LICENSE](./LICENSE).
