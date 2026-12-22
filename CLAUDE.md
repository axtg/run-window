# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Three things in one repo:

1. **Run-window API** (`besttimetorun.com`, design call): a small, stateless, anonymous Express service. Given a location and
   the hours someone can run, it returns the best weather window for each session length today, tomorrow and the day after.
   Spec: `docs/superpowers/specs/2026-11-02-run-window-api-design.md`.
2. **TRMNL "Running Board" plugin** (`integrations/trmnl-running-board/`): one full screen with this week's training
   (Tredict), a form graph (Tredict efforts) and today's run window (the API above).
   Spec: `docs/superpowers/specs/2026-11-02-trmnl-running-board-design.md`.
3. **Web interface** (`public/`, served at `/`): a page where someone opens a GPX/KML route (or uses their location)
   and sees the best window for that run on one card. It reads the file in the browser and calls the API with
   `slots=1`. Spec (current layout): `docs/superpowers/specs/2026-11-04-run-window-web-ui-redesign-design.md`; the
   first version is `docs/superpowers/specs/2026-11-04-run-window-web-ui-design.md`.

The API comes first: the plugin depends on it.

## Status

The site and API are live at `https://besttimetorun.com`, the site's name since 2026-11-06. `run.xadi.eu`, its first
address (2026-11-03), no longer serves or redirects to it. Internal names (repo, Docker service, "run window" for the
API's result) stay. The dated specs and plans under `docs/superpowers/` are records of their day and keep the old
name. The TRMNL plugin is built and tested; install steps are
in `integrations/trmnl-running-board/README.md`. The install check on the device (plan Task 12) is pending. Tredict
agreed to a public recipe (see the plugin spec, "Tredict's terms"); it was submitted on 2026-11-05 and waits on TRMNL's
review. The web interface is
live and was checked on an Android phone on 2026-11-05
(`docs/superpowers/specs/2026-11-04-run-window-web-ui-verify.md`): installed from Chrome, it is in the share sheet for
route files (`share_target`, which needs the nginx `/share-target` location on the host; see "Web interface").

## Sister project

`../eu-dayahead` (dap.xadi.eu) is the reference implementation for structure, conventions, deployment and the TRMNL
test approach. Read its `CLAUDE.md` first. Reuse rather than reinvent:

- Express app exported without `listen` for supertest; `index.js` mounts middleware and routes.
- `middleware/logging.js` (Better Stack, per-day salted client ID instead of IP), `middleware/rateLimit.js`,
  `middleware/securityHeaders.js`. Copy and adapt; **logging here must not log raw coordinates** (see API spec).
- `utils/httpClient.js` for upstream calls with timeouts.
- `docs/openapi.yaml` as the contract, validated with `@apidevtools/swagger-parser`.
- `tests/trmnl/harness.js`: renders the Liquid templates with liquidjs and runs the inline scripts in a `vm` with a
  fake DOM and a fake Highcharts. Copy it and extend it for multiple polling URLs (`IDX_0` … `IDX_3`).
- Docker: `node:22-alpine`, non-root user, healthcheck script. Deployed next to eu-dayahead behind nginx on the same
  host, so `trust proxy` is `loopback`.

## Conventions (same as eu-dayahead)

- Node >= 22, CommonJS, Express 4, Jest + supertest, ESLint + Prettier.
- Single quotes, semicolons, 2-space indent, no trailing commas, max 120 cols.
- Route handlers pass errors on with `next(error)`; set `statusCode` to choose the status. Only 4xx messages reach
  clients.
- All times in responses are UTC ISO strings; local-day logic uses `date-fns-tz` with the location's IANA timezone.
- Tests never hit live upstreams. Open-Meteo fixtures come from real responses for a public landmark (Amsterdam centre,
  52.37, 4.89), never a personal location. Tredict fixtures are synthetic: same structure as the real API, invented
  values. No tokens anywhere.
- This repo is public. Real personal data (Tredict responses, home coordinates) only goes in the gitignored
  `tests/fixtures/private/`, and `npm test` must pass without that folder.

## Commands

- `npm run dev` / `npm start`: run the API (`PORT` 3003, `HOST` 127.0.0.1 by default).
- `npm test`, `npm run test:coverage`: Jest. `tests/fixtures/private/` is optional and git-ignored.
- `npm run lint`, `npm run lint:fix`, `npm run format`, `npm run format:check`.
- `npm run validate-api`: validates `docs/openapi.yaml`.
- `npm run build:css`: rebuilds `public/tailwind.css`; CI fails if the committed file is out of date.
- `npm run build:trmnl`: regenerates `integrations/trmnl-running-board/transform.js` from `src/`. Never edit that file
  by hand; CI fails if it differs from the build output. `node tests/trmnl/preview.js <dir>` writes an HTML preview of
  the render cases.
- `npm run docker:build`: builds the image. `docker-compose.yml` uses host networking bound to 127.0.0.1:3003, so
  nginx reaches it over loopback (`trust proxy` is `loopback`). `docker/nginx-besttimetorun.com.conf` is the nginx
  site: it logs a fixed list of paths only, strips `Authorization` and `Cookie`, and allows `/health/cache` from the
  host only. www only redirects to `https://besttimetorun.com$request_uri`. Port 80 listens on IPv4 and IPv6; certbot
  adds only the IPv4 `listen 443 ssl`, so `listen [::]:443 ssl;` is added by hand after it (see the config's comments).

## Web interface

`public/` holds the page (`index.html`, `app.js`) and its modules (`analytics.js`, `route.js`, `plan.js`, `strip.js`,
`settings.js`), the worker `sw.js`, the manifest and icons.

- Each module is an IIFE that exports its API with `module.exports` in Node and as a global in the browser (the
  eu-dayahead pattern). Jest tests live in `tests/web/`.
- Same-origin scripts only, plus Plausible: external `<script src="/...">` files, no inline script, `<style>`, `style=`
  attribute or `setAttribute('style', ...)`. The CSP adds only Plausible (`script-src 'self'` + its one file,
  `PLAUSIBLE_SCRIPT` in `middleware/securityHeaders.js`; `connect-src 'self' https://plausible.io`; `style-src 'self'`;
  no hashes). Styling is Tailwind classes in `public/tailwind.css`.
- Plausible (since 2026-11-06): its snippet's init lives in `analytics.js` (deferred, before `app.js`), since the CSP
  allows no inline script. Events carry names only, from the fixed list in `analytics.js` (`EVENTS`), once per page
  view: `Setting` (which setting was changed), `Dialog` (Method, API, Privacy, the network menu), `Source` (file,
  share, location, place) and `Calendar` (`google`, `outlook` or `ics`). Never a value, a coordinate or anything from the route.
  Clicks on the network menu's links are counted by Plausible's outbound link tracking, switched on in its script settings.
  Blocked Plausible changes nothing. Each event needs a goal in the Plausible dashboard to show up there.
- Tailwind scans only `index.html`, `app.js` and `strip.js`: run `npm run build:css` after editing them, comments too.
- The route file never leaves the browser. The page makes requests to its own server only: `/api/window` with `lat`
  and `lon` at 2 decimals plus `avail`, `dark`, `prefer` and `slots=1`, `/api/capacity` with nothing (on
  load, and again after a 503), and `/api/places?q=` with a town someone searched for; the only other is Plausible's. Nothing
  from the file goes into storage, the URL or analytics.
- The page is one card with slim settings rows:
  - Run, on one line down to 360 px: the duration stepper (without a route) or the route's distance, then the average
    pace as one typed field, `at [6:25] /km` (no steppers, no range: a range was tried on 2026-11-10 and was too many
    fields). Without a route the pace gives the answer's last number, `Plan 7.0 km` (`Plan.planDistance`, also in the
    calendar description); with a route it gives `= 66 min` at the end of the line.
  - No time-zone note: times are the location's own, unlabelled (a "Europe/Amsterdam time" note next to Today /
    Tomorrow was removed on 2026-11-10).
  - Without a source, the prompt has a town search (`#place-form`, `#place-input`, Find). It asks
    `/api/places` (`routes/places.js`, `lib/geocoding.js`: Open-Meteo's geocoding, GeoNames data, up to 5 matches,
    `Bergen, Norway` narrows by country, code or region, cached in memory for a week, never logged or stored, not
    counted towards the day's cap). One match is used at once, more are listed in `#place-results` to pick from.
    A town goes by its name in the source line (`#source-map`, full label in `title`), else "Near you".
  - The route name sits next to the ✕ on one line (cut short with `…`, full name in `title`), without its distance.
  - With a location, "Near you" (`#source-map`) links to OpenStreetMap at the rounded coordinates (new tab,
    `noreferrer`; a link only, nothing loads from there unless tapped). When the browser's accuracy is worse than
    5 km (an IP guess), `#source-rough` adds `· rough, ±70 km`. The accuracy stays in memory, never in a request.
  - Hours: sliders with a night hatch. A round `+` (`#add-hours`, "Add hours") ends the last row; the other rows end
    in a spacer as wide, so the sliders line up.
  - Dark: the dark times and an OK switch (`#dark-ok`, `role="switch"`).
  - Mind most: Balanced · Wind · Rain · Temp (`#prefer-*`, `aria-pressed`, like Today / Tomorrow), with a line under
    it saying what the choice trades (`Plan.preferHint`). Sends `prefer`, which decides first (since 2026-11-11, when
    Rain picked the wettest, calmest hour: a 15 % chance tripled was still worth less than an afternoon breeze): of
    the day's windows only those within `SCORING.preferMargin` of the best on its measure stay (`PREFER_MEASURES` in
    `lib/windows.js`: mean chance of rain within 5 % points, mean wind within 2 km/h, mean distance from 11 °C
    feels-like within 1 °C). Among them the score picks, the chosen term counting 3× and, with Wind, wind counting from
    8 km/h instead of 12 (`SCORING.wind.preferComfortableSpeed`); on a tie the lower measure, then
    the earliest. Balanced keeps the earliest. On a phone the
    four options wrap under the label below about 360 px.
  - No rain limit (a Rain ≤ slider was removed on 2026-12-13): one limit asks for another (max wind, …), while the
    page's idea is to show the trade-off and let the runner decide. The page sends no `rain`, so the API's default
    of 40 % holds; Mind most: Rain is how to ask for drier times. The API, MCP (`maxRainChance`) and TRMNL plugin keep
    the parameter. Old stored settings and recheck links with `rain` are ignored.
- Under the settings is a big answer with key numbers: Sky, Feels and Wind (Feels and Wind with a context word such as
  `ideal` or `light`, in a light pill next to the label, so the numbers take one line), then Climb (with a route) or
  Plan (the distance at the pace; the minutes are already in "Best time · 45 min").
  - On a phone the numbers sit under the time in a plain row (flex, wrapping). From `sm:` up they are one outlined
    2 × 2 block of equal cells beside the time, 40 px from it: the left cells' right border and the top cells' bottom
    border draw the lines, the `dl`'s ring and rounded corners the outside. Its two `1fr` columns take the widest cell's width (never
    `minmax(0,1fr)`, which collapsed); the answer's columns are `minmax(0,1fr)_auto`, so the time's side gives way.
  - The wind line is in words (`Wind from the east · start east, into it`), with a compass whose arrow shows where the
    wind blows to, as on a weather map, so you start running against the arrow. In little wind (under 10 km/h) the
    line says `Little wind: any direction will do`, without the compass (a missing line read as a bug, 2026-11-11);
    the calendar description has the same words.
  - Under it, `#sun-line` (`Plan.sunLine`) says `UV 5: put on sunscreen` when the window's `uvMax` reaches 3 (the
    WHO's level for protecting skin), after a sun icon in a circle like the compass, so both lines' text aligns. The
    sun takes the WHO band's colour (`Plan.uvLevel`, `SUN_COLOURS` in app.js): yellow for moderate (3–5), orange for
    high (6–7), red for very high (8–10), violet for extreme. The line is also in the calendar description and as
    `sunscreen` in the MCP. Windows carry `uvMax` and slots `uv` from Open-Meteo's `uv_index`, in the same request,
    optional like `code` and `cloud`. UV never scores a slot: the page shows it, the runner decides.
  - The day switch is Today · Wed · Thu (`#day-today`, `#day-tomorrow`, `#day-after`; weekdays from the location's
    dates, `Plan.dayButton`). The API covers three days; further out a forecast shifts too much to plan an hour on.
    The page shows no note about that (removed 2026-11-11: obvious, and it made the days look different); the MCP's
    `forecastNote` (`Plan.outlookNote`) still tells an assistant to check again on the day.
  - The why line is left out for the least bad hour (it is about the dry stretch).
  - When nothing fits, the line says why (`Plan.noWindowCause`, shared with the MCP): hours gone by, too little time
    left or in daylight, and only then no dry window.
  - When today has no window and tomorrow has one, a `Try tomorrow →` button shows what tomorrow holds.
  - A calendar-plus button (`#add-calendar`) after the time adds the run to a calendar (`Plan.calendarEvent`): title
    like `Sunday afternoon 10.4 km run` (or `60 min`), the conditions and wind line as description. Never the location
    or the route's name. It opens `#calendar-menu` (a dropdown like the others): Google Calendar and Outlook.com links
    (`Plan.googleCalendarUrl`, `Plan.outlookCalendarUrl`, new tab, `noopener noreferrer`, refreshed on each render)
    and Calendar file (.ics), which downloads `run.ics` built in the page (`Plan.icsText`, folded at 75 octets).
    The description ends with a recheck link (`Check again on the day: https://besttimetorun.com/?run=…`,
    `Settings.linkQuery`): run minutes, pace, hours, dark, prefer and the run's date, never the location or the
    route. Opened, `receiveLink` saves those settings, clears the address bar, picks that date's day once the answer
    is in, and uses the location at once only when the browser already allows it; otherwise it says the run is set.
    An Android `intent:` URL was tried first (2026-11-07) and doesn't work: Chrome marks web intents browsable and
    the calendar's new-event screen doesn't accept them.
- The page's tint: `<body data-sky="…">`, set by `Plan.skyTheme` from the shown window (wet, then dark, windy, cold,
  warm, else mild) or, without one, the device's hour (morning before 12, else evening). CSS can't animate one
  gradient into another, so two layers behind the page (`#sky-a`, `#sky-b`, `-z-10` in a `relative` body) carry the
  `data-[sky=…]:bg-[linear-gradient(…)]` variants and cross-fade in 700 ms (`data-shown`; none with reduced motion);
  `tests/web/plan.test.js` checks every name has a variant. Over it, `#scene` (a fixed canvas) shows
  the weather as a scene (since 2026-11-11, a playful touch for a portfolio site): one of the seven canvas effects
  vendored unmodified in `public/vendor/weather-effects/` (github.com/oneamitj/weather-effects at `d19b774`, MIT;
  see its README there; no network, storage or styles in them), each loaded by app.js the first time it is needed.
  `Plan.weatherScene` picks it from the run's own slots (the day's without a best time): hail, thunder, snow, sleet,
  rain (WMO `code` first, else chance, amount and air `temp`), then fog, then a gale (30 km/h, or gusts of 55),
  else the sky at that hour (dawn/dusk within 45 min of sunrise/sunset, day, night) with clear/partly/cloudy by
  `cloud`. Slots carry `code` and `cloud` from Open-Meteo's `weather_code` and `cloud_cover`, in the same request;
  both are optional, so a forecast without them still works. An option change goes through the effect's setter only
  when it differs (setters restart particles); a change of effect starts the new one on the same canvas. Thunder
  flashes only on thunderstorm codes. Not with reduced motion: the tint shows then. `?fx=` shows a scene to try (rain,
  thunder, snow, sleet, hail, fog, wind, dawn, day, dusk, night, cloudy). The Method dialog credits the library. The
  cards are 95 % white (`bg-white/95`), a hint of the scene behind; the settings band is a 2.5 % grey tint over that
  (`bg-gray-900/[0.025]`), not an opaque grey, and the number block's lines are cell borders, so nothing inside a card
  hides the scene more than the card does. The header has no bar of its own (since 2026-12-03), so the scene
  runs to the top: the brand, the Method · API · Privacy group (or About ▾ on a phone) and the dot icon are separate
  frosted-glass tiles (`bg-white/80 backdrop-blur-md`, a hairline ring, `h-9`, `rounded-xl`: concentric with the logo, whose corners are the icon's 112/512; `rounded-lg` inside the group), readable from a bright day to a dark
  storm. Its wrapper is `relative z-20`, so its menus stay above the card.
- Along the top edge, above the header, `#quota-bar` (an SVG; `Plan.quotaBar`) shows today's new places left from `/api/capacity`: a
  rainbow fixed to the full width, so it shortens from the right; paler (opacity and an SVG saturate filter) as it
  shrinks, amber under 10 %, gone when full. Always shown; any failure leaves it out. app.js sets its `fill` and
  `filter`, as `tests/landing.test.js` allows no `url(` in index.html.
- Below the answer: one timeline joining strip and graph, then one row with the legend (`#chart-legend`: feels, wind,
  rain, dark; no units, the chart has no axis values) and the hint, then the why line. A selected slot's line names
  its own values and takes the row: the legend hides until nothing is selected.
- The source buttons are Route (upload icon) and Location (pin icon), inline SVGs in `currentColor`, so they sit on the
  Today / Tomorrow line down to a card about 320 px wide (a 376 px screen); padding there is tight on purpose.
- `#status` (Checking the weather…, Finding your location…, errors) is centred. When neither the prompt nor an answer
  shows, it takes the prompt's place and padding (`[#prompt[hidden]+#answer[hidden]+&]:py-6`).
- The hint (`Tap a slot.`) names the arrow keys only where the screen can hover (`(hover: none)` drops them).
- The why line is empty (and hidden) when nothing stands out and no rain or dark follows; no "similar all day".
  "Warmer" and "less windy" need a clear lead on the other dry slots' average; they say "than the rest of the day"
  only when no other dry slot is warmer (or calmer), else "than most of the day".
- The header's 3×3 dot icon (`#open-network`, "More by Xander") opens `#network-menu`, a dropdown with the maintainer's
  other sites and Buy me a coffee (new tab, `noopener noreferrer`). A press outside, Escape (focus back on the icon) or
  tabbing out closes it. It is the only place on the page that names the maintainer; `tests/landing.test.js` checks.
- Method, API and Privacy open in `<dialog>`s from the header. On a phone (below `sm:`) they fold into `About ▾`
  (`#open-about`, `#about-menu`), a dropdown that closes like the network menu, so the header stays on one line. From
  `sm:` up the same buttons show as header links; `#about-menu` then keeps its `hidden` attribute, overridden by
  `sm:[&[hidden]]:flex`. Opening About is not counted. `/privacy` serves the same `index.html`, which opens the
  Privacy dialog on load (not counted: the page view names the path) and sets the address bar back to `/` once it
  closes. Method explains the scoring in words;
  `tests/landing.test.js` checks its numbers against `SCORING` in `lib/windows.js`, so change both together. Copy API link confirms on the button itself (`Copied` or
  `Couldn't copy` for 2 s, announced by a hidden polite note), not in `#status`.
- Default hours are `10-16`; there is no one-off duration.
- Changing pace or duration re-renders from the data already fetched, without a new request; hours, Dark OK, Mind
  most change the request.
- SVG elements have no `hidden` property: show or hide them with `toggleAttribute('hidden', …)`. The smoke test's fake
  DOM follows the browser here.
- Settings (pace, duration, Allow dark, Mind most, Hours) live in `localStorage` only, always in try/catch; the
  page works without it. A stored `windMatters: true` (the first, one-day version) loads as `prefer: 'wind'`.
- The service worker has one job: catch `POST /share-target` (a route shared from Android's share sheet), put the file
  in the Cache API for the page to read once, and redirect to `/` without a network request. It never calls `fetch`
  and answers nothing else.
- nginx has a `/share-target` location for when the worker isn't there: `client_max_body_size 0` (nginx checks the size
  before `return`, so the default would answer 413), `return 303 /?share=failed`, never proxied, so the body never
  reaches Node. Express has no global body parser and must not get one: only `/mcp` parses JSON, itself, up to
  64 KB. It is the only location without `proxy_pass`.
- `/api/capacity` (`routes/capacity.js`, `weatherCache.capacity`): `perDay`, `remainingShare`, `full`, `asOf`,
  `resetsAt`. A live count would show whether a location was requested today (ask for it, watch the count; the reason
  `/health/cache` is host-only), so the share is taken once an hour and rounded down to 5 % steps (at least 0.05 until
  full). `full` is live, as the 503 already tells. The page's bar reads it, and so does the TRMNL plugin: its window
  retry asks `/api/capacity` alongside (never after, so no extra time), and a 503 with `full` shows "Full for today"
  instead of "Weather unavailable".
- Search and sharing: a canonical link (the one absolute `<link>`, as it loads nothing; `tests/landing.test.js`
  allows exactly it), Open Graph and `twitter:card` tags with `og.png` (1200 × 630, drawn by
  `scripts/build-og-image.js`, which needs Playwright and is run by hand), `favicon.ico` and `apple-touch-icon.png`
  (from `scripts/build-icons.js`), `robots.txt` (keeps `/api/` and `/health` out), `sitemap.xml` and `llms.txt`
  (what the service and API do, for LLMs). No JSON-LD: it would be an inline script.
- Security: `/.well-known/security.txt` (RFC 9116; contact security@xadi.eu, no bug bounty) has its own route in
  `app.js`, as `express.static` skips dot folders. Its `Expires` must stay under a year ahead:
  `tests/securityTxt.test.js` fails within 30 days of it, which is the reminder to renew. Headers
  (`middleware/securityHeaders.js`): CSP, HSTS for a year with subdomains (no `preload`: hard to undo, the
  maintainer's call), `nosniff`, a Permissions-Policy that allows geolocation for the page only, COOP `same-origin`.
  nginx sends every `http://` request to `https://besttimetorun.com` and has `server_tokens off` in every block.
- MCP (`routes/mcp.js`, since 2026-11-10): a stateless, sign-in-free MCP server at `/mcp`, on the v2
  `@modelcontextprotocol/server` and `/node` packages, the eu-dayahead pattern. It shares the API's rate limiter
  instance, refuses JSON-RPC batches and listen streams (both would get round that limit), and parses JSON for this
  route only. Two read-only tools: `find_best_run_time` (one window: local start and end, conditions, which way to
  start; with `darkOk` and a best time in the dark, also `bestInDaylight`; `{ available: false, reason, tryNext,
leastBadHour }` when nothing fits, the reason from `Plan.noWindowCause`: hours gone by, too little time still ahead
  or in daylight, and only then rain) and `get_run_conditions` (the day's 15-minute slots). `day` is `today`,
  `tomorrow` or a local date up to two days ahead; the day after tomorrow carries `forecastNote`. Both build their answer with `lib/windowResponse.js`, the same code as `/api/window`, so
  validation, the 2-decimal rounding and the day's cap are identical. Both take `latitude` and `longitude`, or
  `place` (looked up like the page's search; the answer names the place it found and `otherMatches`). Only this app's 4xx messages and its own 503s
  (capacity, weather unavailable) reach the client; anything else is "Internal server error" and goes to `logError`.
  `find_best_run_time` comes with a view (an MCP App, since 2026-11-10): its `_meta.ui.resourceUri` names
  `ui://besttimetorun/day.html`, which `lib/mcpView.js` serves as one HTML file (`text/html;profile=mcp-app`) built
  from `mcp-view/` with the page's own `plan.js` and `strip.js` inlined, so it shows the page's answer and timeline.
  The day's slots and window go to it in the result's `_meta` (`com.besttimetorun/day`), not in the model's text. It
  speaks the MCP Apps postMessage protocol itself (no SDK in the frame), loads and fetches nothing (`csp: {}`), and
  opens besttimetorun.com through `ui/open-link`. Hosts without MCP Apps get the same JSON as before.
  The API dialog's MCP section has the connector link, then the first prompt to copy (`Plan.firstPrompt`, from the
  settings, with `[your town]` in place of the location; after the link, as the assistant needs connecting first),
  then `llms.txt`. Under the main card (`mt-5`, same width) is one card in two halves, stacked on a phone: left
  "On your TRMNL" (`#open-trmnl`, a link to https://trmnl.com/plugins, new tab, until the plugin is approved there),
  right "Ask your AI assistant" with a New badge (`#open-mcp-info`, opens the API dialog at its MCP section, counted
  as `Dialog: api`). Both copy buttons confirm on themselves, each with its own polite note, like Copy API link.
- A new public path goes in both `LOGGABLE_PATHS` (`middleware/logging.js`) and the nginx `$run_window_path` map;
  `tests/deployConfig.test.js` checks they match.
- Release order: the manifest's `share_target` entry needs the nginx change live on the host, because without it a
  share would POST the file to Node. The maintainer applies nginx by hand and reloads it after `nginx -t`.
- The shared file sits in the Cache API until the page opens it, then is deleted. Over 5 MB the worker redirects to
  `/?share=too-large`; any other failure is `/?share=failed` (also what nginx answers).
- Known noise: Chrome logs CSP `style-src` errors when it parses a malformed XML file (its `parsererror` element
  carries inline styles). Harmless: the page shows a plain message.

## TRMNL transform script

`transform.js` runs in TRMNL's Node runtime after each poll. It fetches Tredict with the token from the password field
(sent to tredict.com only, never to `besttimetorun.com`) and returns screen-ready merge variables. Constraints:

- Built-ins only (`fetch`, `AbortSignal`, `Intl`, `URLSearchParams`). No `require` in the built file, no npm packages.
  In `src/`, modules use only `const { a } = require('./other');` and one `module.exports = { ... };`.
- `run` never throws and finishes within 5 s: Tredict is called one request at a time (Tredict's condition) within a 4 s
  shared deadline, each call with a timeout of at most 3 s, and the sequence stops and pauses on HTTP 429. A throw makes
  TRMNL keep the old screen.
- No `console.*`, and outputs carry fixed strings only, never an `error.message`: TRMNL logs what a script prints and
  the input holds the token.
- `Intl` has English locale data only: format with `en-US` and take day names and decimals from the plugin's own
  tables.
- Output never holds a raw Tredict response, a token or an activity `summary` (it holds start coordinates). Between
  runs it carries only screen-ready fields plus `intensityCache` (activity ids with their low, moderate and high
  heart-rate seconds) and the two retry times.
  Real Tredict responses go only in the gitignored `tests/fixtures/private/`.
