# Changelog

## 0.2.0

- The live API: 686 operations (was 270). Lists that page with `cursor` send `X-Next-Cursor`;
  `INSUFFICIENT_SCOPE` (403) names the missing scope in `data.required`.
- Breaking: `GET /channels/{id}/limits` answers `{ limits, credits }` instead of a bare array.
- Post statuses now include `partial` and `media_pending`; short links are opt-in.

## 0.1.0

- Initial release: OpenAPI 3 spec of the Indrava API.
