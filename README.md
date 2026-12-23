# DoxLive

A shared document editor. People write in the same document at the same time, see who else is there, and comment on the text.

**[Open DoxLive](https://doxlive.vercel.app)**

<a href="https://doxlive.vercel.app"><img src="https://raw.githubusercontent.com/AnirbanSinha27/AnirbanSinha27/main/img/doxlive.webp" width="600" alt="Writing in a shared document, with a live cursor and a comment thread"></a>

## What it does

- Shows everyone in the document and where they are typing
- Comments on a piece of text, with replies and mentions
- Shares by email with people who can edit or only view
- Notifies you when someone mentions you or gives you access

## Run it

You need a [Liveblocks](https://liveblocks.io) project and a [Clerk](https://clerk.com) app. Put their keys in `.env.local`:

```
LIVEBLOCKS_SECRET_KEY=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
```

Then:

```bash
npm install
npm run dev
```

## Built with

Next.js, TypeScript, Liveblocks, Lexical, Clerk, Tailwind CSS and Sentry
