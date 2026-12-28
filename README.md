# Mandate 2029

Narrative-heavy political strategy prototype about governing Britain through crisis, reform, and election season.

## Run locally

With Node.js 18 or later installed, run this one command from a fresh clone:

```bash
npm start
```

Then open `http://127.0.0.1:8011/`. No Python, npm install, downloaded assets or additional packages are needed. This uses the existing loopback-only review launcher on its existing port; it does not open a browser automatically. Stop it with Ctrl+C.

For a socket-free launcher check, run `npm test`.

## How to play

- Adjust department sliders to set policy direction.
- Respond to monthly crisis events with political judgement, not just budget maths.
- Expect crisis events to react to the calendar, the scenario, and the condition of the country.
- Track the national mood layer to see which issues are dominating the political weather.
- Use the media narrative panel to understand the current attack lines and where the campaign is getting softer.
- Use `New Scenario` to swap between different starting governments and difficulty levels.
- Press `Next Turn` to advance one month.
- Watch approval, government stability, implementation queue, and election outlook.
- Use the regional swingboard to spot strongholds, vulnerable territory, and rough seat paths.
- Spend one private cabinet briefing a month to pull a restless minister back into line.
- Save progress locally or reset for a fresh government at any time.

## How to finish

The term ends on election day. It can also end early if repeated low-approval warnings bring the government down in a vote of no confidence.

On election night the seat result is the verdict:

- 326 seats or more is a majority, and the government wins outright.
- 290 to 325 seats is a minority government. You are still in office.
- 221 to 289 seats is a hung parliament.
- 220 seats or fewer is a defeat.

Choose New Government on the result starts a new term. That button stays on screen even when the result is taller than the window.

## Controls

- Mouse or touch: change policies and trigger actions
- `?`: open the help and controls briefing
- `Esc`: close the help briefing

## Review Routes

- Opening review state: `http://localhost:8011/?autostart=1&review=1`
- Live event review state: `http://localhost:8011/?autostart=1&review=1&state=event`
- Late run-in checkpoint: `http://localhost:8011/?autostart=1&review=1&state=run-in`
- Election result review state: `http://localhost:8011/?autostart=1&review=1&state=result`

Review mode intentionally ignores local save load/write behavior so captures always land in the same curated slice.

Review routes only work on a local build (`localhost`, `127.0.0.1`, `::1`, `*.localhost` or `file://`). On the hosted site, `?review=1&state=...` is ignored, so players cannot skip governing. `?autostart=1` still works there, but it only skips the title screen: the game opens at its first month. To use a review route on the hosted site for testing, run `localStorage.setItem('mandate-2029-dev-review', '1')` in the browser console, then reload. Check the gate with `node scripts/test-review-gate.mjs` (it needs Playwright; set `PLAYWRIGHT_PREFIX` if Playwright is installed elsewhere).
