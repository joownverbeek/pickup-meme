# Pick-Up Line — Design Spec

- **Date:** 2026-05-22
- **Status:** Approved design, pending spec review → implementation plan
- **Author:** Brainstormed with Claude

---

## 1. Overview

**Pick-Up Line** is a mobile-first web app (PWA) where people swipe through a deck of
**anonymous pick-up lines**. A like means *"this line landed on me."* Every **10 swipes**
earns the user the right to post one line of their own into the pool. When two people have
each liked one of the other's lines, it's a **mutual match** and a **text-only chat** opens —
no photos, no profiles, just a handle. Words first; faces and dates come later, on the
users' own terms.

The name *is* the mechanic: the thing you swipe is a literal pick-up line, and a match is
proof that your line actually worked.

## 2. Goals & non-goals

**Goals**
- Prove the core loop: swipe lines → earn the right to post → mutual like → chat.
- Make matching feel earned and playful, driven by taste in words rather than photos.
- Build in a viral share loop from day one (the "How We Met" card).
- Keep the MVP lean enough for a solo developer to ship and operate.

**Non-goals (for the MVP)**
- Photos, profiles, or any visual identity before/at match.
- AI-generated meme content (deferred — see Backlog).
- Location/distance or age filtering beyond the 18+ gate.
- Native iOS/Android apps.

## 3. Concept decisions (locked)

| Decision | Choice | Why |
|---|---|---|
| What you connect over | Anonymous pick-up lines; identity emerges only at match | Taste-first, "fall for the words" |
| Reveal model | Text-only chat opens; no photos/profile | Truest to concept + leanest build |
| Unlock trigger | Mutual consent (both must like) | Safe; nobody revealed without opting in |
| Interest threshold | A single mutual like → match | Simplest thing that proves the concept |
| Feed filter | Orientation only (gender + interested-in) | Dateable matches without maps/age math |
| Platform | Mobile-first web app (PWA) | Fastest path to a shareable, swipeable product |
| Meme feature (MVP) | "How We Met" share card only | Cheap, AI-free, and it's the viral loop |

## 4. Architecture & stack

- **Front end:** Next.js (React), styled mobile-first, installable as a PWA. Swipe via
  touch/drag with on-screen buttons as a fallback.
- **Backend:** Supabase —
  - **Postgres** for data,
  - **Auth** via email magic link (passwordless),
  - **Realtime** subscriptions for the live "It's a match!" event and chat,
  - **Row-Level Security (RLS)** so the database itself guarantees a user can only read
    their own swipes, matches, and messages.
- **Hosting:** Vercel (front end) + Supabase (managed backend). Both have free tiers that
  cover an MVP.

## 5. Data model (Postgres)

| Table | Key fields | Notes |
|---|---|---|
| `profiles` | `id` (→ auth user), `handle`, `gender`, `interested_in`, `created_at` | One row per user; `id` links to Supabase auth user |
| `lines` | `id`, `author_id` (nullable), `text`, `status` (`active`/`flagged`/`removed`), `created_at` | `author_id` is null for seeded/system lines |
| `swipes` | `id`, `swiper_id`, `line_id`, `liked` (bool), `created_at` | One row per swipe; drives submission credits and match detection |
| `matches` | `id`, `user_a`, `user_b`, `created_at` | Created when a mutual like is detected |
| `messages` | `id`, `match_id`, `sender_id`, `body`, `created_at` | Realtime chat, scoped to a match |
| `reports` | `id`, `reporter_id`, target (line/message/user), `reason`, `created_at` | Moderation |
| `blocks` | `id`, `blocker_id`, `blocked_id`, `created_at` | Mutual hiding in feed + prevents matching |

**RLS policies (representative):**
- `swipes`: a user may read/write only rows where `swiper_id = auth.uid()`.
- `matches`: readable only if `auth.uid()` is `user_a` or `user_b`.
- `messages`: readable/insertable only if `auth.uid()` belongs to the parent match.
- `lines`: `active` lines are readable by eligible users; only the author may edit/delete their own.

## 6. Core user flows

1. **Onboarding:** enter email → magic link → set `handle`, `gender`, `interested_in`,
   confirm **18+** → land in the feed.
2. **Swipe loop:** one pick-up line per card; swipe right = like ("it landed"),
   left = pass (buttons as fallback). A counter ticks toward 10.
3. **Earn a line:** every 10 swipes grants 1 posting credit → user writes a line
   (validated) → it enters the pool.
4. **Match:** when a like completes a mutual pair, a realtime **"It's a match!"** fires →
   offers to open the chat *and* generate the share card.
5. **Chat:** realtime, text-only, scoped to that match. Report/block always one tap away.

## 7. Matching engine rules

- **Feed rule:** show user *U* lines where the author would date *U*'s gender **and** *U*
  would date the author's gender (so any like *could* become mutual) — excluding lines *U*
  already swiped, *U*'s own lines, removed/flagged lines, and lines authored by users *U*
  has blocked or who blocked *U*.
- **Match rule:** when *U* likes a line authored by *A*, check whether *A* has ever liked
  any line authored by *U*. If yes → create `matches(U, A)` if it doesn't already exist →
  realtime-notify both users.
- **Submission credits:** `credits = floor(total_swipes_by_user / 10) − lines_posted_by_user`.

## 8. Submission mechanic & validation

- A user may post a line only when they have ≥1 credit.
- **Validation on submission:** ≤120 characters; reject phone numbers, emails, and URLs
  (anti-PII / anti-spam); basic profanity wordlist; questionable lines flagged for review.

## 9. The "How We Met" share card

- Rendered server-side as an image (Next.js OG image / Satori) from the two matched lines
  plus app branding — e.g. *"'Are you a parking ticket?' 💘 'I lost my number…' —
  It's a match on Pick-Up Line."*
- One-tap share via the mobile **Web Share API**, with image download as a fallback.
- **Privacy default:** show the two *lines* only; **handles are off by default** and
  opt-in, since sharing exposes the other person too.

## 10. Safety, moderation & privacy

- **18+ gate** at signup (it's a dating app).
- **Submission filtering:** as in §8.
- **Report & block:** available on any line, message, or user. Blocked users disappear from
  each other's feed and cannot match.
- **RLS everywhere:** the database enforces that users only ever touch their own data.
- **Flagged-content review:** removed lines leave the feed immediately.

## 11. MVP scope (in)

Magic-link auth + onboarding (handle, gender, interested-in, 18+); orientation-filtered
swipe feed; like/pass; 10-swipe submission unlock + validated submission; mutual-match
detection + realtime notify; "How We Met" share card; realtime text chat; report/block +
moderation filter; **seed pick-up lines** so the very first users have a deck to swipe.

## 12. Testing strategy

Test-driven throughout.
- **Unit:** feed filter, swipe-credit math, match detection, submission validation/moderation filter.
- **Integration:** match → chat flow; RLS isolation (a user cannot read another's data).
- **E2E (Playwright):** the swipe → match → share-card → chat happy path.

## 13. Defaults chosen on the user's behalf

These were decided to keep the MVP moving and can be revisited:
- **18+ gate** required at signup.
- **Cold-start seeding:** ship a set of system-authored pick-up lines (`author_id = null`).
  Seeded lines count toward swipe credits but cannot form a match (no human author).
- **Share card:** handles **off by default** (lines only), opt-in to add handles.
- **Auth:** email magic link only for the MVP.
- **Notifications:** in-app + email for the MVP (no native push yet).

---

## 14. Backlog / future developments

Every alternative we considered but did not pick, plus deliberately deferred features.
Nothing here is in the MVP; this is the menu for what comes next.

### 14.1 Meme & shareable content (flagship fast-follow)
- **AI meme generator** — Claude writes a caption from the two lines (+ optional chat
  snippet); an image model produces the picture (meme template or custom illustration);
  user picks from variations and shares. *The headline post-MVP feature.*
- **Rizz Score / "Rate our chat"** — Claude reads the opening exchange and returns a
  playful scorecard card (text-only, cheap).
- **Co-op pick-up-line remix** — the matched pair co-writes a ridiculous line in chat;
  Claude escalates/roasts it into a shareable card.
- **"Our origin comic"** — a 3-panel AI comic of how the two lines collided (premium,
  multi-image, highest effort).
- *Note:* all of these add Claude API + image-generation cost, latency (needs a fun loading
  state), and an output content-safety pass.

### 14.2 Reveal & profiles
- **Progressive reveal inside chat** — chat opens with nothing; a photo unlocks after N
  messages or a mutual "reveal" tap (considered as reveal option C).
- **Full profiles** — name, photos, bio shown at match (considered as reveal option B);
  would require photo upload + image moderation.
- **Progressive "blur" unlock** — each like chips away at a blur, revealing more of a person
  gradually (considered as unlock option C).

### 14.3 Matching depth
- **Threshold matching** — require liking *N* of someone's lines (not just one), with the
  feed deliberately resurfacing more lines from an author once you like one (considered as
  interest option B). Data model already supports upgrading to this.
- **Weighted scoring** — likes add points, dislikes subtract, super-likes worth more; match
  fires when the mutual score crosses a bar (considered as interest option C).
- **Super-likes.**
- **Taste-twin matching** — match users with *other swipers* who liked/disliked the same
  lines, independent of authorship (considered as connection option C — a distinct product
  direction worth prototyping).
- **One-sided unlock** — let a user reveal/contact an author after enough likes without
  requiring mutual interest (considered as unlock option B; flagged as riskier for safety).

### 14.4 Feed & filtering
- **Age filter.**
- **Location / distance filter** (maps, distance math) so matches are meetable in person
  (part of the fuller filter, considered as feed option A).
- **Gender-blind / fully open mode** — everyone sees everyone's lines; identity (incl.
  gender) only emerges at match (considered as feed option B; romantic but risks
  post-match dealbreakers — possible experiment/toggle).

### 14.5 Platform
- **Native iOS/Android apps** (React Native/Expo) for best swipe feel and native push
  (considered as platform option B).
- **Native push notifications.**

### 14.6 Engagement & analytics
- **Line analytics** — "your line got 42 likes," leaderboards of best-performing lines.
- **Onboarding/notification email polish** beyond transactional basics.

---

## Appendix — Stack alternatives considered (not chosen)

- **B) Next.js full-stack + Postgres/Prisma + Pusher** — own the schema and API routes,
  bolt on realtime via Pusher; more control, more glue code, hand-rolled auth.
- **C) Vite React SPA + custom Node/Express + Socket.io + Postgres** — maximum control,
  classic stack, but you build and operate auth, realtime, and deployment yourself.

Chosen: **A) Next.js PWA + Supabase**, for the least custom code on the riskiest parts
(auth, realtime, access control).
