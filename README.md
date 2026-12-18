# INDAI.CLEAN — B2B lead intake demo

A website for an industrial cleaning business. It explains the services, then gives a prospective customer a way to describe a job, submit a request or send a scope of work.

**[Open the website demo](https://indai-clean-website.vercel.app/)** · **Status:** live front-end demo. Lead delivery and conversion metrics are not verified here. Please do not submit real contact details or documents to the demo.

## What to look at

1. Open the homepage and navigate to a service such as heat-exchanger cleaning.
2. Compare the ways a prospect can describe their request: a contact form, a quiz or a document upload.
3. In the source, inspect [lead intake](app/api/leads/route.ts), [quiz handling](app/api/quiz/route.ts) and [file upload](app/api/upload/route.ts). These handlers show the implementation, not proof that a specific CRM receives production leads.

## How it is built

Next.js App Router, TypeScript, Tailwind and Prisma. The [app](app/) directory contains the public pages and server routes; [components](components/) contains the reusable UI.

## Local review

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Use only throwaway credentials and synthetic data when testing integrations. See [.env.example](.env.example) for configuration names. Some routes need their backing services even when the website itself renders.

For the script definitions, including the production build, see [package.json](package.json).
