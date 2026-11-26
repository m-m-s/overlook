# Overlook

A living library for saved images. Overlook is an Android app that uses Claude to tag and sort the screenshots piling up on your phone: recipes, outfits, to-dos. It turns them into a searchable library.

**Status: in progress.** `main` holds V1. I'm now rebuilding it as V2 (see [V1 → V2](#v1--v2) below).
**Case study:** [maggiemshen.com/projects/overlook](https://maggiemshen.com/projects/overlook)

<p>
  <img src="docs/screenshots/home-full.webp" width="32%" alt="Home screen: rows of screenshots sorted under Urgent, Food, Fashion, and Art">
  <img src="docs/screenshots/nail-detail.webp" width="32%" alt="A saved photo of colorblock nails, with its Fashion category, the title Claude wrote for it, and its tags">
  <img src="docs/screenshots/sidebar.webp" width="32%" alt="The sidebar: a search box and filters for category, urgency, resonance, status, and difficulty">
</p>
<p>
  <img src="docs/screenshots/tagging.webp" width="32%" alt="A recipe screenshot's details: Claude's tags for the dish, subject, technique, and ingredients">
  <img src="docs/screenshots/save-album.webp" width="32%" alt="Saving the Food filter as a smart album named Recipes to try">
  <img src="docs/screenshots/action-links.webp" width="32%" alt="A concert ticket screenshot marked This week, with links to StubHub, Google Maps, and tickets">
</p>

## What it does

- **Tagging.** Claude tags what a screenshot is and what's in it, or you tag it by hand, or both. Claude's tags look different from manual ones, so you can always tell what it guessed and correct it.
- **Search and filters.** Every tag is searchable, so one search can pull up every knitting pattern or every concert you meant to get tickets for. Filters for category, urgency, status and more narrow the library first.
- **Smart albums.** Save a set of tags as an album, and new screenshots with matching tags sort into it automatically.
- **Status and urgency.** Mark a screenshot "Ready to do" or "Need supplies", and set an urgency from "Today" to "Someday". Claude sets urgency itself when it spots a date or a deal.
- **Action links.** Claude pulls out the useful links: tickets for a concert, directions to a restaurant, a place to buy an outfit.

## How it works

```mermaid
flowchart LR
  P["Phone<br/>Expo · React Native<br/>images stay here"] -- "image, only when<br/>you ask for analysis" --> F["Vercel function<br/>api/analyze.ts"]
  F -- vision request --> C[(Claude API)]
  C -- tags, category, urgency, links --> F
  F -- JSON --> P
  P -- "text metadata only" --> D[("Supabase<br/>Postgres + auth")]
```

- **Privacy first.** Images never leave the phone except when you send one to Claude for analysis. Supabase stores only text about each screenshot (its tags, status, urgency and links) and never the image itself, behind row-level security so each user sees only their own rows.
- **The API key stays on the server.** The app never holds the Anthropic key. It calls a Vercel serverless function, which checks a shared secret and makes the Claude call.
- **Nothing sends on its own.** Analysis only runs when you ask for it, which keeps both privacy and API cost in your hands.
- **Search on the device.** Fuse.js runs fuzzy search over the tags, within whatever the filters have already narrowed to.

## V1 → V2

I built V1 in a week, my first time building with Claude Code. It worked on the happy path, but when I went back to read the code I found structural problems under the bugs. V2 fixes them:

- [ ] **Choose the album.** V1 guessed where screenshots lived. It looked for an album named "Screenshots" and fell back to the whole photo library, so personal camera photos could be sent to Claude. In V2 you pick the album Overlook watches, it only ever reads that album, and it stops and asks if the album goes missing.
- [ ] **A development build instead of Expo Go.** V1 worked around Expo Go's fixed toolset with a legacy file API that couldn't read Android's `content://` photo addresses, so it copied every screenshot to a temporary file first. V2 runs on its own development build and reads photos the standard way.
- [ ] **Cut bulk upload.** Choosing the album already gives you that control. New screenshots land in Untagged until you tag them or send them to Claude.
- [ ] **Plan for failure.** Add error handling for missing albums, failed saves and lost connection, plus automated tests.
- [ ] Then improve the analysis prompt and finish the UI.

## Run it locally (V1)

These are V1's steps; they'll change when V2 moves to a development build. You need Node, an Android phone with Expo Go, a [Supabase](https://supabase.com) project, and an Anthropic API key.

1. `npm install`
2. **Supabase:** run each file in `supabase/migrations/` in order (0001 to 0007) in the SQL editor. Then, under Authentication → URL Configuration, add `overlook://` as a redirect URL for the magic-link sign-in.
3. **Vercel:** import this repo as a project (framework preset "Other"), with two environment variables: `ANTHROPIC_API_KEY`, and `OVERLOOK_SHARED_SECRET` set to any random string.
4. **`.env`:** copy `.env.example` to `.env` and fill in your Supabase URL and anon key, your Vercel URL, and the same shared secret.
5. `npx expo start`, then scan the QR code with Expo Go.

Without the Supabase variables, the app runs in local-only mode: picked images stay in memory and don't sync.

```
app/                  Expo Router screens
components/           UI; detail/ holds the screenshot detail sheet's sections
lib/                  Supabase client, auth, analysis queue, filters, search
api/analyze.ts        Vercel function that proxies the Claude vision API
supabase/migrations/  database schema
```
