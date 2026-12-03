# TGH Strategies

A static website for TGH Strategies Inc., a New Jersey-based holding and advisory firm supporting technology ventures, cloud infrastructure, and independent media initiatives.

## Files

- `index.html` — Main website
- `404.html` — Custom not-found page
- `_headers` — Cloudflare Pages security and caching headers

## Preview locally

From the repository root, run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy with Cloudflare Pages

1. Open **Workers & Pages** in the Cloudflare dashboard.
2. Select **Create application → Pages → Connect to Git**.
3. Choose `TommyHSr28/tgh-strategies`.
4. Configure the project:

```text
Production branch: main
Framework preset: None
Build command: leave blank
Build output directory: /
```

5. Select **Save and Deploy**.

Every push to `main` creates a new production deployment. Cloudflare Pages also creates preview deployments for pull requests.

## Contact

- Email: `tommy@tghstrategies.com`
- Venture: [Smart Vision Tech Labs](https://svtl.app)
