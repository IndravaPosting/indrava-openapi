# indrava-openapi

The OpenAPI 3 description of the [Indrava](https://indrava.net) API: every operation of
`https://api.indrava.net/api/v1`, with request and response schemas. It is the single source the
SDKs, the CLI, the Postman collection and the MCP tools are generated from.

- `openapi.json`: the spec (source of truth, published from the Indrava API)
- `openapi.yaml`: the same document as YAML (`npm run yaml`)
- Rendered reference: <https://indravaposting.github.io/indrava-openapi/> (Redoc, built by `.github/workflows/docs.yml`; enable GitHub Pages with source "GitHub Actions")

## Use it

```sh
curl -O https://raw.githubusercontent.com/IndravaPosting/indrava-openapi/main/openapi.json
```

Import it into Postman, Insomnia or Bruno, or generate a client with any OpenAPI generator.
Ready-made clients live in the [org](https://github.com/IndravaPosting): `indrava-node`,
`indrava-python`, `indrava-go` and more.

## Webhooks

The spec has an OpenAPI 3.1 `webhooks` section: every event Indrava sends, keyed by type
(`post.published`, ...). Each event is `<Name>Event` (`id`, `type`, `timestamp`, `organization_id`,
`data`) with its payload in `<Name>Data`; `WebhookEvent` is the oneOf of all of them, discriminated by
`type`. Deliveries are signed with the Standard Webhooks scheme (`webhook-id`, `webhook-timestamp`,
`webhook-signature` headers); the SDKs ship a verifier.

## Authentication

Bearer API keys, made under **Developers** in the app, with scopes such as `posts:read`,
`posts:write`, `posts:publish`, `channels:read`, `media:write`.

```sh
curl -H "Authorization: Bearer $INDRAVA_API_KEY" https://api.indrava.net/api/v1/me
```

`GET /me` answers for any valid key and lists what it may do. Without `posts:publish` a key can
only save drafts. Lists page with `cursor`; a 429 carries `Retry-After`.

## Develop

```sh
npm install
npm run lint   # @redocly/cli
npm run yaml   # regenerate openapi.yaml from openapi.json
npm run docs   # render docs/index.html
```

Do not edit the spec by hand: it is generated from the API's routes. Open an issue for
corrections. Docs: <https://indrava.forumulate.com>. MIT licensed.
