# Rush Rock Trivia 2027

> *"I see the works of gifted hands grace this strange and wondrous land...
> I see the hand of man arise with hungry mind and open eyes."*
> -- Rush, 2112 (The Oracle: The Dream)

## About

**Rush Rock Trivia 2027** is a landing page and future home of the ultimate Rush trivia experience for fans of the greatest progressive rock band in history. After 50 years of Solar Federation control, the Elder Race continues the tour.

Visit the live site: [rush2027.fyi](https://rush2027.fyi)

## Tech Stack

- **Frontend** -- React 19, TypeScript, Vite, Tailwind CSS v4
- **Backend / API** -- Cloudflare Pages Functions (`/functions/api/*`) + Cloudflare D1 (`rush_fan_parties`)
- **Hosting** -- Cloudflare Pages / Worker (`rush-rock-trivia` via `wrangler.toml`)
- **Domain** -- [rush2027.fyi](https://rush2027.fyi) (Cloudflare DNS)

## Deployment

This project keeps the existing **`rush-rock-trivia`** Cloudflare Worker/Pages setup (`wrangler.toml`):

```bash
npm install
npm run build
npm run pages:deploy
```

The site is served at [rush2027.fyi](https://rush2027.fyi) via the custom domain linked to the `rush-rock-trivia` Cloudflare project.

## Development

```bash
npm install
npm run dev
```

## Related Projects

- [rush-rock-trivia](https://github.com/m2web/rush-rock-trivia) -- The original Rush Rock Trivia app (2026)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

*Home where we belong -- 2027*
