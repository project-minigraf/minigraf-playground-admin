# MiniGraf Playground Admin

This dashboard shows daily counts and totals for each MiniGraf Playground event.

## Run locally

Install dependencies with `npm ci`. Configure `KV_REST_API_URL` and
`KV_REST_API_TOKEN` in `.env.local` for a development KV store. The dashboard
reads counters stored as `events:{event_name}:{YYYY-MM-DD}`.
Set `ADMIN_PASSWORD` in the same file. When the browser asks for credentials,
enter any username and that password.

Run `npm run dev`, then open [http://localhost:3000](http://localhost:3000).

## License

MIT. See [LICENSE](LICENSE).
