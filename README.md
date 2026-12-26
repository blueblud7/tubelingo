# TubeLingo

**Turn the YouTube channels you already watch into language lessons.** AI reads each new video's transcript and picks 10 sentences to study.

<img src="docs/images/landing.png" width="320" alt="TubeLingo landing page in Korean">

## Features

- **Automatic lessons**: checks your channels daily and builds lessons from new videos
- **Sentence breakdowns**: translation, vocabulary, idioms, and grammar for your level
- **Quizzes and word list**: fill-in-the-blank practice and review
- **Teacher view**: manage classes, students, and channels
- **Plans and offline use**: Stripe billing and an installable PWA

## Run it

You need Node.js 20.9 or later, a Supabase project, and an OpenAI API key.

1. In the Supabase SQL editor, run `supabase_schema.sql`, `supabase_migration_v2.sql`, and `supabase_migration_v3.sql` in that order.
2. Create `.env.local`:

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   OPENAI_API_KEY=
   NEXT_PUBLIC_SITE_URL=http://localhost:3000
   CRON_SECRET=
   # Only for billing
   STRIPE_SECRET_KEY=
   STRIPE_WEBHOOK_SECRET=
   STRIPE_PRO_PRICE_ID=
   STRIPE_TEAM_PRICE_ID=
   ```

3. Start the app. The `--webpack` flag is required because of `next-pwa`.

   ```bash
   npm install
   npm run dev -- --webpack
   ```

## Built with

Next.js 16 · React 19 · Supabase · OpenAI · Stripe · Vercel Cron
