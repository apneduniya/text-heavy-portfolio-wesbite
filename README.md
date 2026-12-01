# **yOS**

A simple personal website stack 

## Built With

1. [NextJS](https://nextjs.org/): React framework for building fast, SEO-friendly websites 
2. [Tailwind](https://tailwindcss.com/): Utility-first CSS framework for rapid UI development
3. [Netlify](https://www.netlify.com/): Hosting (moved from Vercel in Dec 2026, see [Deployment](#deployment))
4. [Posthog](https://posthog.com/): Open-source product analytics with privacy focus

## Getting Started

Clone the repository to get started:

```bash
git clone https://github.com/yourusername/yOS.git
cd yOS
npm install
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to view the app.

## Environment Configuration

Create a `.env.local` file in the root directory with the following variables (names are also in `.env.example`):

```
# OpenWeather API (server-side only, read by src/app/api/weather/route.ts)
OPENWEATHER_API_KEY=your_openweather_api_key_here

# PostHog Analytics
NEXT_PUBLIC_POSTHOG_KEY=your_posthog_key_here
NEXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

You'll need to:
1. Register for an [OpenWeather API key](https://openweathermap.org/api)
2. Create a [PostHog](https://posthog.com/) account and project to get your API key

## How It Works

This website doesn't have a backend despite having complex items like Projects and Blog, which are usually handled by a CMS. Everything is managed through files in the codebase:

### Content Management

#### Blog Posts
Add your posts under `src/content/posts/` as MDX files. Each post should include frontmatter with metadata such as:

```mdx
---
title: "Your Post Title"
date: "2023-04-20"
description: "A short description of your post"
category: "Technology" 
---

Your content here using Markdown and React components...
```

##### Dynamic OpenGraph Images

The site features automatic OpenGraph image generation for blog posts. When a blog post is viewed, a custom image is dynamically generated for social media sharing with the following features:

- Post title, category, and date displayed on a branded template
- Your profile picture and social handle included
- Custom styling and layout for optimal social media visibility

This functionality is implemented in:
- `src/app/api/og/route.tsx`: The OpenGraph image generation API endpoint
- `src/app/writing/[slug]/page.tsx`: Where the OpenGraph metadata is defined for each post

To customize the OpenGraph images:
1. Update your profile picture at `public/logos/yb.jpg`
2. Modify the design in `src/app/api/og/route.tsx` to match your branding
3. Ensure your posts have proper frontmatter with title, category, and date

The OpenGraph URL is dynamically generated with the format:
```
/api/og?slug=your-post-slug&title=Your+Post+Title&category=Technology&date=2023-04-20
```

#### Projects
Update `src/data/projects.json` to manage project information displayed on your website. The file structure is:

```json
{
  "title": "PROJECTS",
  "projects": [
    {
      "logo": "/logos/project.png",
      "name": "Project Name",
      "url": "project-url.com",
      "description": "Short description of the project"
    },
  ]
}
```

Simply add your projects to the `projects` array with the required information.

### Homepage and Data Management

The `src/data/` directory contains JSON files that manage content displayed throughout the site:
- `blog.json`: Configuration for the blog section
- Other data files can be added to manage different parts of the site

### Weather Widget

The weather widget calls `/api/weather`, which fetches OpenWeather data on the server (cached for 10 minutes) and falls back to a fixed value if the key is missing. The coordinates (Kolkata by default) and the location label are set in `src/app/api/weather/route.ts`.

### Analytics with PostHog

The site uses [PostHog](https://posthog.com/) for privacy-focused analytics:

- Events are automatically captured (page views, etc.)
- PostHog client is configured in `src/components/PostHogProvider.tsx`
- Analytics will be enabled when you provide your PostHog API key in `.env.local`

## Deployment

The live site (https://thatsmeadarsh.com) runs on **Netlify**. It moved from Vercel in December 2026, after the Vercel Hobby account was paused for going over its fair-use limits.

| | |
|---|---|
| Netlify site | `thatsmeadarsh` (team `apneDuniya`), https://app.netlify.com/projects/thatsmeadarsh |
| Default URL | https://thatsmeadarsh.netlify.app |
| Custom domains | `thatsmeadarsh.com` (primary), `www.thatsmeadarsh.com` redirects to it |
| HTTPS | Let's Encrypt, managed and renewed by Netlify |
| Build | `netlify.toml`: `npm run build`, publish `.next` (Netlify's Next.js runtime handles the API routes) |
| Env vars | `OPENWEATHER_API_KEY`, `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST`, set in Netlify (Project configuration → Environment variables) |
| "Powered by Netlify" badge | Turned off (site setting `built_with_badge_enabled: false`) |

### DNS

DNS stays at **Spaceship** (nameservers `launch1/launch2.spaceship.net`). Only two records point at Netlify:

| Type | Host | Value |
|---|---|---|
| A | `@` | `75.2.60.5` (Netlify load balancer) |
| CNAME | `www` | `thatsmeadarsh.netlify.app` |

Do not touch the other records: MX/SPF (Spaceship email forwarding), Google site verification, the `cachet` Brevo records, and the subdomains that still point at Vercel (`tokens`, `avasara`, `supercircle`, `old`). Before this move, `@` was A `216.198.79.193` and `www` was CNAME `8f7dae7b82df5381.vercel-dns-017.com` (Vercel).

### Deploying

Netlify is **not connected to GitHub yet**, so pushing does not deploy. Deploy from a local checkout:

```bash
npm install
npx netlify-cli login
npx netlify-cli link --id 71347aad-5ecf-4add-ad92-41b02886f86b
npx netlify-cli deploy --prod --build
```

To deploy automatically on push, connect the repo under Netlify → Project configuration → Build & deploy → Link repository, and choose the production branch.
