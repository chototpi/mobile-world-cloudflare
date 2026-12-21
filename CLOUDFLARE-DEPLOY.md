# Mobile World – Cloudflare Workers deployment

This branch/package keeps the existing Next.js application logic and adds the OpenNext Cloudflare adapter.

## Cloudflare Workers Builds settings

- Repository: `chototpi/mobile-world-cloudflare`
- Branch: `main`
- Build command: `npx opennextjs-cloudflare build`
- Deploy command: `npx wrangler deploy`
- Root directory: `/`

Use npm for dependency installation (`npm install`). Do not use pnpm for this project.

## Build variables and secrets

Configure these in the Worker/Workers Builds settings before deployment:

- `NEXT_PUBLIC_MW_API`: the existing public API base URL used by Mobile World (same value as the current local `.env.local`). It must be available at build time because it is a `NEXT_PUBLIC_` variable.
- `PI_API_KEY`: the Pi Platform API key. Add it as a secret, never as a `NEXT_PUBLIC_` variable and never commit it to Git.

Do not add or change the production custom domain during initial testing. Use the generated `workers.dev` URL first.

## Local commands

```bash
npm install
npm run dev
npm run preview
```

`npm run preview` builds the Next.js app with OpenNext and runs it in the local Workers runtime.

## Notes

- `wrangler.jsonc` enables `nodejs_compat` and points to the OpenNext Worker entrypoint.
- Existing application routes and payment logic have not been intentionally rewritten.
- The two API routes that currently keep state in process memory retain their existing behavior for this first deployment pass; this is not durable storage and will need a separate follow-up if persistence across Worker instances/restarts is required.
