---
name: FlickPick
description: One random movie or TV pick from your filters, in a late-night cinema mood.
colors:
  gold: "#F9A91F"
  gold-deep: "#A37629"
  tv-green: "#22C35D"
  alert: "#DC2828"
  ink: "#111217"
  ink-card: "#1A1C23"
  ink-surface: "#1F2029"
  ink-raised: "#282A33"
  line: "#2E3038"
  text-primary: "#E7EBEF"
  text-muted: "#7E8A9A"
typography:
  display:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "3.75rem"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "0.1em"
  headline:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "1.875rem"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "0.05em"
  title:
    fontFamily: "Inter, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 600
    lineHeight: 1.35
  body:
    fontFamily: "Inter, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.05em"
rounded:
  sm: "8px"
  md: "10px"
  lg: "12px"
  xl: "16px"
  full: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"
components:
  button-primary:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "10px 16px"
    height: "40px"
    typography: "{typography.body}"
  button-primary-hover:
    backgroundColor: "rgba(249, 169, 31, 0.9)"
    textColor: "{colors.ink}"
  button-outline:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    padding: "10px 16px"
    height: "40px"
  nav-pill-active:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    typography: "{typography.label}"
  nav-pill-idle:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.text-muted}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
  card-glass:
    backgroundColor: "{colors.ink-card}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.lg}"
  badge-pill:
    backgroundColor: "{colors.ink-raised}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.full}"
    padding: "2px 10px"
    typography: "{typography.label}"
  input-surface:
    backgroundColor: "{colors.ink-surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    height: "40px"
  game-card:
    backgroundColor: "{colors.ink-card}"
    textColor: "#FFFFFF"
    rounded: "{rounded.xl}"
  game-category-pill:
    backgroundColor: "game accentBg (violet-500, cyan-500, rose-500, amber-500, emerald-500, blue-500, fuchsia-500 or red-500)"
    textColor: "#000000"
    rounded: "{rounded.full}"
    padding: "10px 20px"
    typography: "{typography.label}"
  game-answer-primary:
    backgroundColor: "game accentBg"
    textColor: "#000000"
    rounded: "{rounded.md}"
    height: "40px"
  game-answer-outline:
    backgroundColor: "transparent"
    textColor: "#FFFFFF"
    border: "1px solid rgba(255, 255, 255, 0.2)"
    rounded: "{rounded.md}"
    height: "40px"
  game-vs-disc:
    backgroundColor: "game accentBg"
    textColor: "#000000"
    rounded: "{rounded.full}"
    width: "56px"
    height: "56px"
---

# Design System: FlickPick

## Overview

**Creative North Star: "The Late-Night Screening Room"**

FlickPick should feel like the moment the lights go down: one warm gold light, a dark room, and a single poster on the screen. The gold accent is the projector beam. It marks the one thing the user should press, and it is used for nothing else. The TV theme swaps the same beam to green, so the room stays the same and only the light changes.

The Game screen leaves the screening room for an arcade. Each round picks one of eight neon themes at random (violet, cyan, rose, amber, emerald, blue, fuchsia, red). The theme sets a dark two-stop gradient page background, one bright accent for values and badges, and a solid accent fill for the category pill, the VS disc and the main answer button. The layout, type and shapes stay the same; only the palette changes. The pink screen seen most often is the rose palette.

The room is built from four dark neutrals that step up from page to card to control. Depth is tonal, not dramatic: surfaces separate by lightness and a soft, low-opacity border, never by heavy drop shadows. A fine film-grain overlay (3–6% opacity) sits over the page as the only texture, a quiet reminder of projection.

Type carries the rest of the mood. Condensed, all-caps display type is the marquee; it never sets a sentence. Inter does all the reading, with muted grey-blue secondary text and tabular numbers for ratings and runtimes. Glass blur and glow appear only where an element must sit over artwork or act as the primary call to action.

**Key Characteristics:**
- Dark cinema neutrals with one warm accent (gold) or one cool accent (green, for TV).
- Game: eight random neon palettes, each a dark gradient plus one bright accent.
- Condensed all-caps display headings against a calm sans-serif body.
- Tonal layering plus hairline borders; glow only on the primary action.
- Film grain at very low opacity; posters supply the colour.
- Everything is a rounded surface: 8–16px on boxes, full pills on tags and nav.

## Colors

A near-black room, a warm gold projector light, and one green alternate world for TV.

### Primary
- **Projector Gold** (#F9A91F): the primary action, active nav pill, focused slider value, rating numbers. At 10–20% alpha it tints warning strips and selected chips.
- **Projector Gold Deep** (#A37629): the dim end of the gold ramp. The `--gold-dim` token exists, but no component uses it yet.

### Secondary
- **TV Green** (#22C35D): replaces gold inside the `.theme-tv` scope when the user picks TV content on Discover. It changes `--primary`, `--accent`, `--ring` and the glow; the neutrals do not change. Explore and Game do not use it.

### Neutral
- **Ink** (#111217): the page background, from the `--cinema-gradient` of two near-black stops.
- **Card Ink** (#1A1C23): cards, panels and dialogs, usually at 60% alpha under blur.
- **Surface Ink** (#1F2029): inputs, select triggers, inset rows.
- **Raised Ink** (#282A33): secondary chips, hovered rows, secondary buttons.
- **Line** (#2E3038): 1px borders, separators, slider track.
- **Text Primary** (#E7EBEF): titles, body copy, values.
- **Text Muted** (#7E8A9A): labels, helper text, metadata. Tinted from the background hue, never pure grey.

### Status
- **Alarm Red** (#DC2828): destructive actions, the 18+ badge, error icons.
- **Star Yellow** (Tailwind `yellow-400/500`): user star ratings, TMDB rating stars, the Explore rating star and Game trophies/high-score badges.

### Game (random neon themes)

Game does not use the gold, green or neutral tokens for its mood. `THEME_PALETTES` in `src/pages/Game.tsx` holds eight palettes. `randomizeTheme()` picks one at the start of each round, on every correct answer and on Game Over. The theme sets the page background (`bg-gradient-to-br`), the accent text (`theme.accent`), the accent fill (`theme.accentBg`) and the glow (`theme.glow`).

| Name | Background gradient | Accent text | Accent fill | Glow |
|---|---|---|---|---|
| Violet | `from-violet-950 via-indigo-950 to-slate-950` | `text-violet-400` (#A78BFA) | `bg-violet-500` (#8B5CF6) | `shadow-violet-500/20` |
| Cyan | `from-cyan-950 via-teal-950 to-slate-950` | `text-cyan-400` (#22D3EE) | `bg-cyan-500` (#06B6D4) | `shadow-cyan-500/20` |
| Rose (pink) | `from-rose-950 via-pink-950 to-slate-950` | `text-rose-400` (#FB7185) | `bg-rose-500` (#F43F5E) | `shadow-rose-500/20` |
| Amber | `from-amber-950 via-orange-950 to-slate-950` | `text-amber-400` (#FBBF24) | `bg-amber-500` (#F59E0B) | `shadow-amber-500/20` |
| Emerald | `from-emerald-950 via-green-950 to-slate-950` | `text-emerald-400` (#34D399) | `bg-emerald-500` (#10B981) | `shadow-emerald-500/20` |
| Blue | `from-blue-950 via-sky-950 to-slate-950` | `text-blue-400` (#60A5FA) | `bg-blue-500` (#3B82F6) | `shadow-blue-500/20` |
| Fuchsia | `from-fuchsia-950 via-purple-950 to-slate-950` | `text-fuchsia-400` (#E879F9) | `bg-fuchsia-500` (#D946EF) | `shadow-fuchsia-500/20` |
| Red | `from-red-950 via-rose-950 to-slate-950` | `text-red-400` (#F87171) | `bg-red-500` (#EF4444) | `shadow-red-500/20` |

Game text is white at 60–70% alpha (`text-white/60`, `/70`) on the dark backgrounds. Solid accent fills (category pill, VS disc, answer and PLAY AGAIN buttons) use black text, which keeps at least 4.8:1 contrast on all eight accents. Correct and wrong feedback stay fixed: green-400 for correct, red-400 for wrong, with a full-screen green or red flash at 30% opacity for 400ms. The Best trophy stays `text-yellow-500`. Game cards use the shared `.glass` panel, so the dark card ink and hairline border stay the same in every theme.

### Named Rules
**The One Beam Rule.** Gold (or green in the TV theme) marks the primary action and the active state. It never decorates a heading, a border, or a background field. In Game the beam is the current palette accent, and the rule applies the same way.

**The Random Arcade Rule.** Game colors come only from `THEME_PALETTES` in `src/pages/Game.tsx`. Do not hard-code a single game color in CSS, and do not use `bg-primary`, `text-primary` or `--theme-accent` inside the Game screen. To change a game palette, edit `THEME_PALETTES` and update this table together.

**The No Second Accent Rule.** Amber for warnings, emerald/blue/orange for provider types and yellow for stars are status colours with semantic jobs. Do not add a new hue as decoration.

## Typography

**Display / Body / Label Fonts:** Bebas Neue for display, Inter for everything readable. Bebas Neue is loaded from Google Fonts with `Inter` weights 300–900.

### Hierarchy
- **Display** (Bebas Neue 400, 36–60px, line-height 1, tracking 0.1em, caps): the FLICKPICK wordmark and page titles such as WATCHED.
- **Headline** (Bebas Neue 400, 20–30px, tracking 0.05em, caps): panel titles ("PICK YOUR VIBE"), section titles, game scores.
- **Title** (Inter 600, 16–18px, line-height 1.35): movie titles inside cards, dialog titles that are not display type.
- **Body** (Inter 400, 14–16px, line-height 1.6, max ~65ch): overviews, descriptions, help text.
- **Label** (Inter 500, 10–12px, tracking 0.05em, uppercase): field labels, category labels, badges, attribution.

Numbers that matter (rating, runtime, score, best) use the display face so they read as scoreboard values.

### Named Rules
**The Marquee Only Rule.** Bebas Neue sets words of one to three words, in capitals. Never set a sentence, an overview, or an error message in it.

**The Quiet Label Rule.** Uppercase labels stay small (10–12px) and muted; they support a value, they never compete with it.

## Layout

- Containers: `max-w-4xl` for the decision flow (Discover), `max-w-6xl` for Explore and Game, all with 16px side padding. Watched and the watchlist are right-hand drawers, not pages.
- Vertical rhythm comes from `space-y-8` between page blocks and 16–24px inside panels. Panel padding is 24px on mobile and 32px from `md` up.
- Header: centered logo and tagline, then a wrapped pill nav that stays visible at every width. A hamburger button on the left opens a sheet with the same items (and a Subscriptions placeholder) on any screen size.
- Explore uses 3/4/5 column poster grids and horizontal trending rails; Game uses a two-column poster duel that stacks on mobile with the VS disc between.
- Breakpoints follow Tailwind defaults: `sm` 640px, `md` 768px, `lg` 1024px, `xl` 1280px.

## Elevation & Depth

Depth is primarily tonal: page → card → surface → raised chip. Shadows are soft and low-contrast, and gold glow is reserved for the primary action.

**Shadow Vocabulary**
- `animate-pulse-accent` (Generate button): `box-shadow: 0 0 20px hsl(var(--theme-accent) / 0.1)` to `0 0 40px hsl(var(--theme-accent) / 0.3)` over 3s ease-in-out, infinite. This is the resting and peak glow used in the product.
- `--glow-accent: 0 0 30px hsl(38 95% 55% / 0.15)` and `--glow-accent-strong: 0 0 60px hsl(38 95% 55% / 0.25)` exist with `.glow-accent` / `.glow-accent-strong` utilities, but no component uses them yet.
- `shadow-lg` on active nav pills, the detail poster and the game category pill.
- `shadow-2xl` on the right-hand Explore detail drawer only.
- Game surfaces use two palette shadows: `shadow-lg` with the palette glow on the category pill, and `shadow-xl` with the palette glow on the VS disc. Duel cards and the Game Over panel have no shadow beyond `.glass`.
- `.glass`: `background: hsl(var(--card) / 0.6)` with `backdrop-filter: blur(20px)` and a 50% border. It is the standard panel material, not an effect for its own sake.

### Named Rules
**The Glow Earns Its Place Rule.** A glow appears only on the primary action, or on the Game category pill and VS disc. If a second element glows, remove one.

## Shapes

- Radius: 12px on primary cards and panels (`--radius: 0.75rem`), 10px on buttons and inputs, 16px (`rounded-2xl`) on the game's duel cards and result panels, full pills on badges, nav items and the VS disc (56px).
- Posters keep a 2:3 aspect ratio in Explore and the detail sidebar; result and game posters fill their fixed-height frame with `object-cover`.
- Borders are 1px at `--border`, often at 50% alpha. Dividers fade with `opacity-30`.
- Discover and Explore share the only texture: the SVG film-grain overlay (`animate-film-grain`, 3–6% opacity, `pointer-events-none`). Game has no grain; it uses a full-page gradient instead.

## Components

**Buttons** — solid, calm, gold by default. `rounded-md` (10px), 40px default height, 44px for `lg`, horizontal padding 16–32px, Inter 500 at 14px. Primary is gold on ink; hover uses gold at 90% alpha (`bg-primary/90`). Outline is a 1px input border on the page background; hover fills with `--accent` and ink text. Ghost is transparent until hover, then the same `--accent` fill with ink text. Focus is a 2px ring in `--ring` with a 2px offset. Disabled is 50% opacity with no pointer events. Icons are Lucide, 16px, `gap-2`.

**Pills and chips** — badges are full-round, 12px Inter 600, 2px/10px padding (`px-2.5 py-0.5 text-xs font-semibold`). Secondary badges use raised ink. Active navigation is a gold pill with ink text and `shadow-lg`; idle items are muted text that gains a surface on hover.

**Cards** — `.glass` panels at 12px radius: Discover's filter panel (24–32px padding), the result card (poster column 288–320px wide on desktop), the Watched and watchlist rows (48×64px poster thumbnails, `rounded-lg bg-surface` rows), and the Game duel cards (16px radius, `rounded-2xl`). Hover on explore posters lifts the card to 1.02–1.03 scale and reveals a 70% black overlay with genre chips.

**Inputs** — the select trigger sits on `bg-surface` with a `border-border` border and 10px radius. The 18+ switch sits in a `bg-surface` row with a 12px radius. The rating slider is gold-on-line with a gold thumb and a value label in display type at 24px. Field labels are Inter 500, 14px, muted.

**Navigation** — centered header: popcorn icon plus FLICKPICK wordmark, one-line tagline, then Discover / Explore / Watched / Game as wrapped pills with 12px text on phones. A left sheet (280–300px) repeats the items with a gold active row and a 2px right accent border.

**Signature: Result Card** — poster on the left, details on the right (stacked below `md`). Title in display type, gold star plus rating, clock plus runtime, genre chips, Director and Cast rows with gold icons and uppercase labels, a clamped overview, the provider chips, and five actions: Back, Regenerate (also the R key), Watchlist, Mark as Watched, Share. Share copies a link that carries the pick in the URL hash; if the clipboard is blocked, a read-only link box appears under the actions.

**Signature: Streaming Provider Chip** — a surface chip with the provider logo, name, a tinted type badge (Streaming emerald, Rent blue, Buy orange) and an external-link icon, grouped under India / United States headings.

**Dialogs and drawers** — rating dialog on `.glass` with ten star buttons. Watched is a right drawer (`w-80 sm:w-96`) with a 50% black blurred backdrop. The Explore detail drawer (`max-w-md`) slides in from the right over a 60% black blurred backdrop. Watchlist and Watched actions use toast feedback; there is no confirmation dialog for delete or clear.

**Signature: Game Duel** — full-bleed page with the random palette gradient. Top bar: ghost "← Home" button on the left; score with `Zap` icon and display number plus "Best: n" with a yellow trophy on the right. Below it, a centered category pill in the palette accent fill with black display text (for example "WHICH MOVIE CAME OUT MORE RECENTLY?"). Two `rounded-2xl` `.glass` cards sit side by side on `md` and stack on mobile, with a 56px VS disc in the accent fill between them. Each card shows a 256px (`md`: 320px) poster with a bottom black gradient, the title in white display type, a muted uppercase label and a 30–36px display value in the accent text. The right card asks the user to guess with two buttons: a primary "Higher/Longer/Newer" button in the accent fill with black text, and an outline button with `border-white/50` and `hover:bg-white/10`. After a guess the value scales in with a spring, and a green or red badge shows "✓ Correct!" or "✗ Wrong!". Game Over is a centered `.glass` panel with the score, "New High Score!" badge when earned, a "PLAY AGAIN" accent button and a ghost link back to FlickPick.

**Game feedback colours** — correct `bg-green-500/20 text-green-400 border-green-500/30`; wrong `bg-red-500/20 text-red-400 border-red-500/30`; new high score `bg-yellow-500/20 text-yellow-400 border-yellow-500/30`. These do not change with the palette.

## Do's and Don'ts

### Do:
- **Do** use `hsl(var(--theme-accent))` (gold, or green under `.theme-tv`) for the one primary action on a screen.
- **Do** take Game colors from the `theme` object produced by `randomizeTheme()` (`theme.bg`, `theme.accent`, `theme.accentBg`, `theme.glow`).
- **Do** set headings in Bebas Neue, uppercase, with 0.05–0.1em tracking, at 20px or larger.
- **Do** build panels from `.glass` (card ink at 60% + 20px blur) with 1px borders.
- **Do** keep secondary text at `--muted-foreground` (#7E8A9A) and check contrast against card ink.
- **Do** draw icons from Lucide at 14–20px in a single stroke weight.
- **Do** keep the film grain at 3–6% opacity and `pointer-events-none`.

### Don't:
- **Don't** add a gradient to text; use weight or size for emphasis.
- **Don't** use emoji as interface icons; earlier versions used 🎬, ⚠️ and flags, and they were replaced with Lucide or text.
- **Don't** put a second gold element next to the primary button or glow more than one element per screen.
- **Don't** set body copy, overviews or error messages in the display face.
- **Don't** introduce light mode without a full token pass; the whole system assumes a dark room.
- **Don't** use `bg-primary` for semantic status; providers, warnings and stars keep their own status colours.
- **Don't** apply the gold or TV-green theme to Game, and do not fix Game to the rose palette. It cycles through all eight palettes by design.
