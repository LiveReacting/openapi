# LiveReacting API: OpenAPI description

This repository contains the [OpenAPI](https://www.openapis.org/) description of the
[LiveReacting API](https://developers.livereacting.com). The API builds live stream projects
from your video and audio files, starts, stops and schedules live streams to YouTube, Facebook,
Twitch, LinkedIn and custom RTMP destinations, and reads stream status and analytics.

The full reference, with examples and guides, is at
[developers.livereacting.com](https://developers.livereacting.com).

## Files

| File | Contents |
|---|---|
| [`openapi.yaml`](openapi.yaml) | The description, OpenAPI 3.0.3, in YAML |
| [`openapi.json`](openapi.json) | The same description in JSON |

Base URL: `https://api.livereacting.com/v1/external`

## Authentication

Every request sends a LiveReacting API key as a bearer token:

```
Authorization: Bearer lr_your_api_key
```

API access is included with every LiveReacting plan, the Free plan too. Create a key in the
[Developer section](https://studio.livereacting.com/developer) of the LiveReacting Studio.

## Rate limits

Each account can make 150 requests per minute, shared by all of its keys. Every response
carries `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset` headers, and a request
over the limit gets `429 Too Many Requests`.

## Using the description

- Import `openapi.yaml` into Postman, Insomnia or any other OpenAPI tool to try the endpoints.
- Generate a client in your language with a generator such as
  [OpenAPI Generator](https://openapi-generator.tech).
- Point a tool at the file directly:
  `https://raw.githubusercontent.com/LiveReacting/openapi/main/openapi.yaml`

## AI agents

To let an AI agent run your streams, connect the LiveReacting MCP server instead of the REST
API. Setup for Claude Code, Codex, Cursor and other clients is in
[LiveReacting/livereacting-mcp](https://github.com/LiveReacting/livereacting-mcp).

## Contributing

The description is maintained with the LiveReacting API and copied here with each release, so
we do not accept pull requests to these files. If the description and the API disagree,
[open an issue](https://github.com/LiveReacting/openapi/issues) or write to
[hello@livereacting.com](mailto:hello@livereacting.com).
