# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Confirmed with the product owner on 2026-12-28.

The main user is one person at home choosing what to watch tonight. They usually open FlickPick on a phone or a laptop in the evening. They arrive with a loose mood and a hard filter (industry, minimum rating, movie or TV, adult content allowed or not), and they want one suggestion, not a list. They have little patience for browsing.

Explore and the Game are both core parts of the product. Explore serves browsing trending and top-rated titles for discovery. The Game is a fun, repeat-play comparison game. They are not side features.

Accounts for several users are a wanted future step. Today the product runs for a single user without sign-in.

## Product Purpose

FlickPick removes decision fatigue for movie nights. The user sets filters, presses one button, and gets a single random title with the detail needed to commit: poster, rating, runtime, genres, director, top cast, overview and where to watch.

Success means the user stops scrolling and starts watching. A suggestion the user saves to the watchlist or marks as watched is evidence of that success.

## Positioning

The mechanism is "one roll, not a feed". The product returns exactly one filtered title and makes re-rolling a deliberate action. Competitors show ranked lists and infinite browse; FlickPick commits to a single answer so the user does not need to choose again.

## Operating Context

- The user meets the product in the browser, usually with a specific industry and content type in mind.
- Reference data and posters come from the TMDB API.
- Watched history is stored server-side in SQLite (`backend/data/flickpick.db`).
- The watchlist stays in the browser (`localStorage`) by decision; it does not move to the backend.
- "18+ content" maps to the TMDB adult flag.
- India and the United States are the two supported streaming regions.

## Capabilities and Constraints

Confirmed capabilities (from code and README):

- **Random pick** (`POST /api/generate`): filters are minimum TMDB rating (6–10, 0.5 steps), industry (`hollywood` or `bollywood`), type (`movie` or `tv`), and an 18+ toggle. Titles already in the watched journal are skipped when other titles are available.
- **Result card**: title, rating, runtime, genres, director, five cast members, overview, adult badge, streaming providers, a share link that carries the pick in the URL hash, and an R key shortcut to regenerate.
- **Installable app**: web manifest, icons and a production service worker cache the app shell for install and offline loading.
- **Watchlist**: stored in `localStorage` (`flickpick-watchlist`), add/remove/clear, download to a JSON file and load it back.
- **Watched journal**: add with a 1–10 user rating, edit the rating, delete; `GET/POST/PUT/DELETE /api/watched`. `type` must be `movie` or `tv`; `userRating` must be a number from 1 to 10.
- **Backend reliability**: TMDB calls retry once on network errors and timeouts, and successful answers are cached in memory for five minutes.
- **Explore** (`GET /api/explore`): trending this week and top rated, for movies and TV, with a detail sidebar.
- **Where to watch** (`GET /api/providers/:type/:id`): flatrate, rent and buy providers for IN and US.
- **Higher/lower game** (`GET /api/game/pair`, `/api/game/next`): five categories (rating, budget, revenue, release year, runtime); high score kept in `localStorage`.

Constraints:

- `TMDB_API_KEY` must be set in `backend/.env` or every data route fails.
- No accounts or auth today; the product is single user. Multi-user accounts are wanted later.
- Video language filters: Hollywood = `en`, Bollywood = `hi` + region `IN`; vote count ≥ 50.
- Frontend dev server proxies `/api` to `http://localhost:5000`.

Decisions confirmed with the product owner (2026-12-28):

- Explore and the Game are both core, not side features.
- Multi-user accounts are wanted for a later release. They are not built yet.
- The watchlist stays in `localStorage`; do not move it to the backend.
- Accessibility target: WCAG 2.2 AA.

## Brand Commitments

- Name: **FlickPick**. Copy uses film language ("Pick your vibe", "Rolling the reel", "Generate").
- Voice: short, playful, cinema-flavoured. Headings are all caps in the display face.
- Two accent moods on Discover: gold for movies, green for TV, switched by the content type.
- The Game uses its own arcade mood: one of eight neon palettes picked at random each round (violet, cyan, rose/pink, amber, emerald, blue, fuchsia, red). See `DESIGN.md`.
- TMDB attribution must stay visible: "This product uses the TMDB API but is not endorsed or certified by TMDB."

## Evidence on Hand

- `README.md`: feature list, endpoint contract, architecture notes.
- Working frontend and backend with real API integration and a local SQLite database with data.
- No testimonials, press, benchmarks, analytics, pricing or user research exist. Do not invent them.
- No design system file existed before this init.

## Product Principles

1. **One answer at a time.** The random pick is the product; do not turn it into a browsable list.
2. **Filters before surprise.** The user always sets the constraints first; the reveal is the reward.
3. **The poster sells the pick.** Artwork, rating and runtime carry the decision more than prose does.
4. **Commit actions are cheap.** Watchlist and watched actions must stay one click and reversible.
5. **Cinema, not SaaS.** The interface should feel like a screening room, not a dashboard.

## Accessibility & Inclusion

Target: **WCAG 2.2 AA** (confirmed with the product owner on 2026-12-28).

Current coverage: shadcn/Radix focus behaviour plus a global `:focus-visible` ring, reduced-motion support in the global stylesheet, and body text contrast. Audits on 2026-12-28 covered Explore, the Watched drawer, Game, Discover and the result card: text contrast, 24px tap targets, keyboard access to cards and drawers, focus move and return, and Escape close were fixed there. Text over poster images was checked only against the dark gradient behind it, not every poster.
