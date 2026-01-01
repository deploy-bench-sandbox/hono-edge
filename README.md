# hono-edge

A small stateless JSON API built with Hono and TypeScript. It has no database. The Hono application lives in `src/app.ts` and only uses web standard APIs, so it is runtime-agnostic. `src/server.ts` runs it on Node with `@hono/node-server`.

The `SIGNING_SECRET` value is issued for this app and clients verify signatures with their own copy of it, so a generated value will not match.

## Endpoints

- `GET /` lists the endpoints.
- `GET /convert?from=c&to=f&value=20` converts a temperature between `c`, `f` and `k`.
- `GET /slugify?text=Hello World` returns a URL-friendly slug.
- `GET /health` returns `{"app":"hono-edge","status":"ok","checks":{"secret":{"ok":true,"detail":"..."}}}` with status 200, or 503 with the `secret` check failing when `SIGNING_SECRET` is missing or shorter than 32 characters. With `?nonce=<1-64 chars of A-Za-z0-9_->` the nonce is echoed back in `nonce` together with `signature`, the lowercase hex HMAC-SHA256 of the nonce keyed with `SIGNING_SECRET`; other characters give a 400.

## Environment variables

- `PORT`: port the Node server listens on. Default `8080`. It binds to `0.0.0.0`.
- `SIGNING_SECRET`: required, at least 32 characters, the value issued for this app. Key used to sign health nonces.
