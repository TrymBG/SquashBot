# Squash Ladder

An Elo rating ladder for a squash group: register results, see who's climbing, run tournaments. It started as a
Discord bot and grew into a full website, live since November 2026 and used by real players.

**Live:** https://5-222-47-171.sslip.io (invite-only sign-up)

![Front page: your rating, the player to beat next, your open tournament matches and the latest results](docs/screenshots/home.png)

## What it does
- **Ratings that mean something.** Elo with a per-player K-factor, a format multiplier (best of 1 counts less than
  best of 5) and a margin-of-victory bonus. The leaderboard shows who moved up or down this week.
- **Results need both players.** One player reports, the opponent confirms or rejects; only confirmed results count.
  Matches can also be *unranked* (recorded in your history, but never touching ratings).
- **Tournaments.** Round robin (circle-method schedule, standings with a head-to-head tiebreak) and knockout
  (seeded by rating, byes, optional 3rd-place match). Ranked tournaments are rated all at once when they finish.
- **Groups.** One overall leaderboard plus a leaderboard per group, joined by invite link. Everyone keeps one rating.
- **Profiles.** Rating chart, form, streaks, record against each opponent, paged and filterable match history.
- **Accounts done properly.** Invite-only sign-up, delete your account (matches stay, anonymised, so nobody else's
  rating changes), one-time password reset links, a privacy page.

| Leaderboard | Tournament | Profile | Phone |
|---|---|---|---|
| ![The ladder: name plates, your plate in yellow, movement since last week](docs/screenshots/leaderboard.png) | ![Round robin: standings and schedule](docs/screenshots/tournament.png) | ![Profile: stats, rating chart, match history](docs/screenshots/profile.png) | ![The front page on a phone](docs/screenshots/phone.png) |

## Tech stack
- **Backend:** TypeScript on Node.js 24, Fastify 5 (JSON schemas validate every request), SQLite via the built-in
  `node:sqlite`, `node:test` (288 tests).
- **Frontend:** React 19, Vite, React Router, TanStack Query, Tailwind 4 (all colours through design tokens), Recharts.
- **Discord bot:** discord.js 14, using the same services as the website.
- **Production:** one Hetzner VPS (Ubuntu), Caddy for HTTPS, systemd, nightly backups, GitHub Actions for CI/CD.

## Architecture
```
browser ──HTTPS──> Caddy ──> Fastify (routes: thin) ──> services (business rules) ──> db.ts (all SQL) ──> SQLite
                                                              │
                                              elo.ts, tournaments/  (pure functions, no I/O)
Discord bot (optional) ──> commands/ ──────────────────────────┘
```
Layered like Controller → Service → Repository: routes and bot commands only translate input and output,
`services/` hold the rules and return plain data (so the website and the bot share them), and `db.ts` is the only file
with SQL. The rating math (`elo.ts`) and the tournament logic (`tournaments/`) are pure functions, tested in isolation.

**CI/CD:** every pull request runs typecheck, tests, lint and both builds; `main` can't be merged red. A green run on
`main` deploys itself: GitHub Actions connects over SSH with a key that the server restricts to one command
(`deploy.sh`: pull, install, test, build, back up, restart, health check), and the server's host key is pinned.

## Design decisions
<!-- Draft notes: rewrite these in your own words before sharing the repo. -->
- **Ratings are a replay of the matches.** `players.rating` is only a cache. Undoing a match deletes it and recomputes
  every rating from scratch in rating order, so undo, rule changes and future seasons all use the same code path.
- **Recorded vs rated.** A match is rated exactly when `matches.rating_order` is set. Unranked matches never get one;
  ranked tournament matches get it when the tournament finishes. One column instead of special cases everywhere.
- **A knockout bracket is a function of seeds + results.** `buildKnockout` rebuilds every slot; the service only writes
  what changed. Undoing a match "un-plays" the bracket automatically.
- **SQLite instead of Postgres.** One file, no database server, transactions and WAL mode are enough at this scale.
  The trade-off is a single server; Postgres is the first step if it ever needs more.
- **Sessions instead of JWTs.** A random token in an httpOnly, SameSite cookie, with only its hash stored. Logging out
  or deleting an account really ends the session, which stateless JWTs can't do without extra machinery.
- **Delete = anonymise.** Deleting an account removes the email and password, but keeps the matches under
  "Deleted player", so opponents' ratings and played tournaments don't change.
- **Groups filter one ladder.** Everyone has one rating (like chess); a group's leaderboard is the overall ladder
  filtered to its members. Separate ratings per group were possible but would have meant rebuilding the core.
- **Least privilege in deployment.** The app runs as its own user and can only write to its data folder; the deploy
  key can only run the deploy script; no Discord token lives on the server, since production runs the website only.

## Running it locally
Requires Node.js 24.
```bash
npm install && npm --prefix web install
npm run seed       # seed.db: 6 fake players, 120 matches, accounts seed1@example.com … seed6@example.com (password: password)
npm run dev:web    # API on seed.db + the website on http://localhost:5173, with a dev-only "Log in as…" switcher
```
Other commands:
```bash
npm test                          # backend tests
npm run typecheck                 # tsc (tsx doesn't type-check)
npm --prefix web run lint         # oxlint
npm run build                     # backend to dist/ + website to web/dist
cp .env.example .env              # settings for running against a real database (see the comments in the file)
```
The Discord bot (`npm run dev`) needs a bot token and a test server in `.env`.

## Deployment
[`deploy/SERVER_SETUP.md`](deploy/SERVER_SETUP.md) is the full server setup, written from the real first run:
a 1 GB VPS with swap, SSH keys only, a firewall, Caddy, systemd, nightly backups, rollback by commit and the CD key.

## Status
Live with its first players. The checklist and what's next (a domain, then a public version with email and
moderation) are in [`TODO.md`](TODO.md).
