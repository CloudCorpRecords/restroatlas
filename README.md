# restroatlas

Published India restaurant dataset: search restaurants and dishes, read menus, browse places. restroatlas is a local forwarding client for the hosted MCP service at indiarestros.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_restaurants`** — Find restaurants, cafes, dhabas, bakeries, bars and sweet shops by words and place.
- **`get_restaurant`** — Full record by id (IRR-XXXXXXXXXX or the 10-char code at the end of its url): address, geo, phones, website, timings (raw + parsed, open_now in IST), cuisines, diet, ratings, menu summary, sources and confidence. Required: `id`.
- **`search_dishes`** — Find specific dishes on restaurant menus across India: item name, price in INR, veg/non-veg, menu section, and the restaurant (name, area, url).
- **`get_menu`** — Menu sections and items with prices in INR and veg/non-veg marks, with the menu source and date. Required: `id`.
- **`list_places`** — Browse the place hierarchy with restaurant counts. Required: `type`.
- **`get_place`** — A city (city:<slug>) or area (loc:<city>:<area>) with counts by kind and cuisine and its areas. Required: `id`.
- **`about_dataset`** — Counts, sources, top cities, how ranking works and how to read confidence.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/restroatlas mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "restroatlas": {
      "command": "npx",
      "args": ["-y", "@reneturcios/restroatlas", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/restroatlas
docker run --rm ghcr.io/cloudcorprecords/restroatlas search_restaurants '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
restroatlas search_restaurants '{}'
restroatlas get_restaurant '{"id":"test id"}'
restroatlas --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://indiarestros.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so restroatlas sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `restroatlas error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
