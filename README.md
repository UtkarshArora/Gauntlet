# The Gauntlet

**Run your ad past a crowd that can't be bought, before you buy the media.**

Built in one day at Madison Avenue, the media and advertising hackathon hosted by localhost:nyc and Plug and Play (December 2026, The Creative Department track). Team project with [Aadit Anand Fadia](https://github.com/aaf091) and [Tanmay S.](https://github.com/7dracoder).

<!-- Add a screenshot of the Agent Room or a demo GIF here -->

## The problem

DTC brands can now make endless ads, but they find out an ad doesn't work only after paying to run it. Focus groups take weeks, and A/B tests spend the money first.

## How it works

1. **Upload an ad, or just a product link.** From a link, the app reads the product page and drafts a typical launch ad to test.
2. **A crowd of AI readers reacts.** Each reader is built from real reader comments and votes **BUY**, **SCROLL** or **ROAST**, with a one-line reason in its own voice.
3. **Objections group into themes** such as durability, price, fit, trust and claims, next to a live buy rate.
4. **A Creative Agent rewrites the ad** to answer the top complaints, and a separate jury scores the new version, so you see the before and after.

## Integrity, enforced in code

Anyone can generate AI personas. The hard part is making their verdicts trustworthy, so these rules are checked in code, not left to the prompt:

- **Every reaction must cite a real comment that reader was built from.** Unknown readers, made-up comment IDs, and duplicate votes are rejected and logged.
- **Every claim in the ad must be backed by a word-for-word quote from the product page.** Claims without one are flagged. A rewrite that adds unsupported claims gets one retry, then it is blocked.
- **The rewriter can't grade its own homework.** It learns only from complaints by one half of the crowd. Only the other half scores the rewrite.
- **The crowd can't be changed mid-run.** Edits to readers during a live run are blocked and logged.
- **No faked lift.** If the rewrite scores worse, you see that too.

## Architecture

- **Base44** hosts the app and its data (ads, readers, reactions, runs, rewrites, rejected events). The frontend is React 19 with TanStack Start.
- **Oasis** runs the crowd agents live in a shared agent room. If an agent doesn't answer within 75 seconds, that reader group falls back to a direct model call ("safe mode"), and the app shows which mode was used.
- **VEED** turns reactions into short talking-head reaction videos.

Key files: `src/lib/run-fns.js` (the run, the validation gate, and the crowd turn), `src/lib/ad-fns.js` (claim checking and the Creative Agent), `src/lib/crowd-fns.js` (building readers from comments), `src/lib/oasis.server.js`.

## Limits

- The demo crowd is 12 AI readers, which is a signal, not proof. AI reactions are not real conversions.
- The next step would be comparing predicted buy rates with real campaign results.
- The [live app](https://readerroom.base44.app/) requires an account.

## Run it

```bash
npm ci
base44 login
base44 link
base44 dev
```

Needs a Base44 account. Set the `OASIS_API_KEY`, `OASIS_ROOM_ID`, `OASIS_CROWD_AGENT_ID` and `VEED_API_KEY` secrets to use Oasis and VEED. Without the Oasis secrets, the app runs in safe mode.
