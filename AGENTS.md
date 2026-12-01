# Agent notes

Personal portfolio of Adarsh Gupta: Next.js 15 (App Router) + Tailwind, content in `src/data/*.json` and `src/components/Hero.tsx`. The README is the full guide. These are the facts an agent needs before changing or deploying anything.

## Hosting (read before deploying)

- Production is **Netlify**, site `thatsmeadarsh` (ID `71347aad-5ecf-4add-ad92-41b02886f86b`), serving https://thatsmeadarsh.com. **Not Vercel**: the Vercel project `text-heavy-portfolio-wesbite` is the old host, and its account was paused in Nov 2026.
- Netlify is not linked to GitHub. Pushing does nothing; deploy with `npx netlify-cli link --id <site id>` then `npx netlify-cli deploy --prod --build`.
- Env vars live in Netlify: `OPENWEATHER_API_KEY` (server-only), `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST`. Never commit `.env*` files (only `.env.example`, which has names only).
- The "Powered by Netlify" badge is turned off in site settings; keep it off.

## DNS

- DNS is at **Spaceship**, not Cloudflare or Netlify. `@` is A `75.2.60.5` and `www` is CNAME `thatsmeadarsh.netlify.app`.
- Change only those two records for this site. Email (MX/SPF), Google verification, the `cachet` Brevo records and the other subdomains (`tokens`, `avasara`, `supercircle`, `old`) belong to other things.
- Ask the owner before any DNS change, and dry-run it first.

## Gotchas

- `src/app/api/og/route.tsx` (OG images, Satori) can't decode `.webp`; use `.jpg`/`.png` assets there.
- Keep the API routes on the Node.js runtime; don't add `export const runtime = 'edge'`.
- Hero copy has a mobile and a desktop block in `Hero.tsx`; update both.
