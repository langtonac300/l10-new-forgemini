# Momentum Huddle — changelog & current state

Version history for the Momentum Huddle app. Newest first. For current state, read
[`README.md`](./README.md) plus the newest version entry below. (The old
"Current state & open threads" block mid-file is a 2026-06-12 snapshot superseded
by the v2.0 rebase — historical only, don't plan from it.)

**Versions:** **v2.22.1 (2026-12-21)** · v2.22 (2026-12-03) · v2.21.2 (2026-10-15) · v2.21.1 (2026-10-06) · v2.21 (2026-10-06) · v2.20 (2026-10-05) · v2.19.1 (2026-10-05) · v2.19 (2026-09-25) · v2.18 (2026-09-21) · v2.17.2 (2026-09-21) · v2.17.1 (2026-09-21) · v2.17 (2026-09-17) · v2.16 (2026-09-15) · v2.15 (2026-09-15) · v2.14.3 (2026-09-15) · v2.14.2 (2026-09-15) · v2.14.1 (2026-09-15) · v2.14 (2026-09-15) · v2.13 (2026-09-01) · v2.12.1 (2026-09-01) · v2.12 (2026-09-01) · v2.11 (2026-08-28) · v2.10.1 (2026-08-13) · v2.10 (2026-08-13) · v2.9.1 (2026-07-28) · v2.9 (2026-07-28) · v2.8.1 (2026-07-28) · v2.8 (2026-07-28) · v2.7.3 (2026-07-27) · v2.7.2 (2026-07-27) · v2.7.1 (2026-07-27) · v2.7 (2026-07-27) · v2.6 (2026-07-20) · v2.5 (2026-07-20) · v2.4 (2026-07-20) · v2.3 (2026-07-15) · v2.2.1 (2026-07-10) · v2.2 (2026-07-10) · v2.1 (2026-07-10) · v2.0 (2026-07-10) · v1.22.1 (2026-07-09) · v1.22 (2026-07-09) · v1.21 (2026-07-08) · v1.20.2 (2026-07-02) · v1.20.1 (2026-07-02) · v1.20 (2026-07-02) · v1.19 (2026-07-01) · v1.18 (2026-06-30) · v1.17 (2026-06-30) · v1.16 (2026-06-30) · v1.15 (2026-06-30) · v1.14 (2026-06-30) · v1.13 (2026-06-25) · v1.12 (2026-06-25) · v1.11 (2026-06-24) · v1.10 (2026-06-16) · v1.9 (2026-06-16) · v1.8 (2026-06-15) · v1.7 (2026-06-15) · v1.6 (2026-06-12, evening) · v1.5 (2026-06-12, evening) · v1.4 (2026-06-12, evening) · v1.3 (2026-06-12, evening) · v1.2 (2026-06-12, later) · v1.1 (2026-06-12)

## v2.22.1 (2026-12-21) — Camille Degorgue joins the team

Roster + content only (`L10Mail.gs`, `L10Index.html`). Both copies.

- **Built-in email roster** (`L10_MAIL_TEAM_DEFAULT`): adds
  `Camille=camille_degorgue@bradycorp.com`, so the heads-up, recap and Jira assignee
  lookup find her when `TEAM_EMAILS` in L10_Config is blank. If `TEAM_EMAILS` is filled
  in on the live workbook, it overrides this line: add the same pair there.
- **Who owns what** (`page-team`): Camille's row in the team table (role to be confirmed;
  Seton UK, Seton Spain and Brady UK, more accounts to come), a new **Europe** group in the
  ownership table (Camille sets strategy and executes; to be confirmed with Alex), and the
  "everyone reports to Alex" line now names the four confirmed reports and leaves
  Camille's reporting line open.
- **Her own to-do section comes from the sheet, not the code.** The roster is the `TEAM`
  row in L10_Config (the Settings page does not edit it). Add `Camille` there; to-dos,
  priorities, the owner pickers, the 1:1 page, notification prefs and the Forge wheel all
  read that row. Her photo goes in through **Settings → Team → Camille → Add photo**
  (stored in `L10_Team`).
- **Not in this version:** no 1:1 day for Camille in `L10_MAIL_ONE_ON_ONES_DEFAULT`, no
  metrics owned by her, no monthly deep-dive row. All wait on details from Alex.

**Harness:** `server-checks.js` green in both copies. `run.js` has one failure in both
copies, "Late spine filter shows non-late rows", which also fails on the unchanged v2.22
code, so it predates this change. **Deploy:** re-paste `L10Mail.gs` and `L10Index.html`;
redeploy the web app as a new version. No repair tabs.

## v2.22 (2026-12-03) — Issues becomes Share/Solve: shares with photos next to the issues list

`L10Setup.gs`, `L10Code.gs`, `L10Js.html`, `L10Css.html`, `L10Index.html`, `L10Guide.html`.
Both copies (this one reads **Share/Solve**; the other reads **Share/IDS**).

- **Why:** the team had nowhere to put something longer than a headline — what was tested,
  what worked, with screenshots. Headlines are one line by design; issues are for things
  that need a decision. Alex asked for a second kind of entry on the Issues page that
  skips the three steps and takes photos, **without changing how an issue is solved**.
- **The page:** the nav tab and page title read **Share/Solve** (still `data-page="issues"` /
  `#page-issues`). One add card with a two-way picker — **Share** or **Issue** (filled/hollow
  dot + label + a one-line hint, so the choice never rests on colour). Issue is the default
  and shows the exact form that was there before. Share shows title, by, type, tag, a
  write-up box and photos. Below it: **To share**, **Issues to solve**, Parked, Recently
  solved, **Shared recently**.
- **A share:** opens in a viewer (title, type, who, write-up with links live, photo grid,
  tap a photo to enlarge, arrows / Esc). Edit, add or remove photos, **✓ Shared**, back to
  the list, remove — each with Undo where it applies. No vote, no Identify · Discuss · Decide steps, no to-do.
- **In the huddle:** the Solve segment is now **Share/Solve**. Waiting shares are listed first
  with **Open →** and **✓ Shared** (stamps the meeting id); the docket, the voting round and
  the issue list follow exactly as before. The add card sits at the bottom of the segment.
- **Issues are untouched:** same tab, same columns, same Solve card, same voting. The only
  issue-side edits are the page heading and the form moving inside the shared add card.
- **Storage — two new tabs, nothing in Drive:**
  - `L10_Shares` — one row per share (`ID` `SH-###`, Date, Type, Title, Details, By,
    Accounts, Photos, Status, Shared In, Updated At). Status blank = waiting, `SHARED`,
    `KILLED`. Rows are never deleted. A `SHARED` row keeps shipping to the app for 60 days
    (`L10_SHARE_KEEP_DAYS_`); the page shows the latest 8.
  - `L10_Share_Photos` — one row per photo (`SP-###`). The browser shrinks each photo to a
    JPEG of at most 260,000 characters; the server stores it across six `Part` cells of
    44,000 characters each (a Sheets cell holds 50,000) with a leading `~` so a chunk is
    never read as a formula or a number, and records the length in `Chars` so a damaged
    photo is reported, not shown. Up to **4 photos per share** (`L10_SHARE_PHOTO_LIMIT_`).
    Removing a photo clears its cells and keeps the row.
  - Photos are **not** in the boot payload — they are fetched per share when it is opened,
    and only the six bookkeeping columns of the photo tab are read for counts.
- **New config:** `SHARE_TYPES` (default `Experiment, Win, News, FYI`). The default
  `SEGMENTS` now names the segment `Share/Solve`; **Setup / repair tabs** renames an existing
  segment only when it is named exactly `Solve` and keeps its minutes
  (`l10RenameAgendaSegment_`). A renamed or custom segment is left alone — the segment
  renderer still matches on the word, so nothing breaks either way.
- **Write-up text is stored as text:** a title or write-up that starts with `=`, `+`, `-`
  or `@` (a bulleted write-up starts with `- `) is saved with a leading apostrophe so Sheets
  does not treat it as a formula, and the apostrophe is stripped on the way back out.
- **Not in this version:** shares do not appear in the recap or cascade emails, cannot be
  added by email reply or from the Sheets menu, and do not go to Jira. Headlines unchanged.

**Not yet proven on the live workbook** (the harness stubs Sheets): that a 44,000-character
cell round-trips through `appendRow`, that a 260,000-character argument passes through
`google.script.run`, and that Sheets hands the apostrophe-guarded text back unchanged. First
live test: add a share whose write-up starts with `- `, paste one screenshot, reopen it.
Workbook growth per photo has not been measured.

**Harness:** smoke green and server-checks green in both copies. New coverage: the picker,
a draft surviving a repaint, a 2400×1500 PNG shrunk under the cap, add / view / zoom / edit /
remove photo / mark shared, the segment order, the Solve card still at three steps; server
side: add, missing tabs, photo round-trip across parts, the 4-photo limit, remove, status,
the segment rename.

**Deploy:** re-paste `L10Setup.gs`, `L10Code.gs`, `L10Js.html`, `L10Css.html`,
`L10Index.html`, `L10Guide.html` → reload the workbook → **Momentum Huddle → Setup / repair tabs**
once (adds `L10_Shares` + `L10_Share_Photos`, seeds `SHARE_TYPES`, renames the agenda
segment) → redeploy the web app as a new version. Until Setup has run, the Share form shows
a "one-time setup needed" banner and issues work as usual.
**Also:** `L10Guide.html` changed — re-sync the standalone onboarding one-pager that mirrors it.

## v2.21.2 (2026-10-15) — menu open shows the window first

`L10Setup.gs` only (`l10OpenDashboard`). Both copies.

- **Why:** on 2026-10-15 the Sheets-menu open took **34–40 s** before the dialog appeared
  (7 s that morning; source: Alex's Executions log). The menu path computed the core boot
  slice (`l10BootJson_`, a full read of the core tabs) *before* `showModalDialog`, so on a busy
  workbook the user stared at nothing, clicked again, and two copies competed.
- **Change:** the menu path now embeds `bootJson = 'null'`, so the dialog opens as soon as the
  page is built and `boot()` fetches all four slices in parallel (the existing fallback path —
  the same one the harness always exercises). An immediate toast ("Opening Momentum Huddle…") stops
  the double-click.
- **Trade-off:** the menu path no longer paints list pages from the localStorage snapshot (that
  is keyed by the embedded `sid`); pages show their loading state until the live slices land.
  `doGet()` (the web-app tab) is unchanged and keeps the embed + snapshot.
- **Root cause of the day's slowdown was not this app:** a `From spreadsheet – On change`
  trigger on `buildSpendTrends` fired 15× in 7 min (161–395 s each) and starved the workbook;
  Alex deleted it 2026-10-15. This change only removes the blank wait on the menu path.

**Harness:** smoke green in both copies. **Deploy:** re-paste `L10Setup.gs` (or replace just the
`l10OpenDashboard` function). Menu-only change — no web-app redeploy needed.

## v2.21.1 (2026-10-06) — Who owns what: Alex's corrections

Content-only update to the `page-team` block in `L10Index.html`. Both copies.

- Brady Amazon Ads: CJ now sets strategy as well as executing (Courtney removed).
- Awareness media adds **Criteo** and **Demandbase** (Courtney). GravoTech removed.
- Allaina's title corrected to **Paid Search Associate**.
- New card, **Monthly search deep dive**: CJ for Brady US and Canada (Google, Bing),
  Courtney for awareness, Scott and Allaina for their own accounts.

**Harness:** smoke green in both copies. **Deploy:** re-paste `L10Index.html`; redeploy as a new version.

## v2.21 (2026-10-06) — "Who owns what" reference page

Alex asked for the team's official ownership to live in the app so everyone can look it up.
Front-end only (`L10Index.html`, `L10Css.html`) plus the harness page list. Both copies.

- **New page under More → Plan: Who owns what** (`page-team`). Static, like *How it runs*:
  the team (role, owns, does not), ownership by account and channel (who sets strategy, who
  executes and paces), who to go to, the initiative flow, decision rights and what every
  owner is accountable for. Content is Alex's official structure as of 2026-10-06.
- **No data and no server calls.** To change it, edit the `page-team` block in
  `L10Index.html` and re-paste. Wide tables scroll inside their card (`.table-scroll`).
- **Harness:** `team` added to the every-page render check. Smoke green.

**Deploy:** re-paste `L10Index.html` and `L10Css.html`; redeploy the web app as a new version.
No repair tabs.

## v2.20 (2026-10-05) — tab bar: three daily tabs, the rest under More

The tab bar from Alex's "Huddle Tabs" canvas (direction **1b**, segmented tabs with a grouped
More menu and settings split right), applied with the app's own tokens like v2.15–v2.19.
Front-end only (`L10Index.html`, `L10Css.html`, `L10Js.html`). Both copies.

- **Its own row under the title.** **Huddle · Priorities · To-dos** sit in a segmented pill; the
  active tab is a filled pill with bold text and `aria-current`, not colour alone.
- **To-dos carries the late count** as "*n* late" (word + number), computed with the
  page's own `todoIsLate_`, so it always matches the To-dos page's Late cell. Hidden at 0.
- **More** holds everything else, grouped: *Review* — Metrics, Headlines, Issues, History;
  *Plan* — Strategy, 1:1s, Team stats. Picking one puts its name on the More button (filled,
  so the bar always says where you are). Closes on a pick, an outside click or Escape
  (focus back on More); arrow keys / Home / End move through it.
- **Settings, How it runs and the ? guide** are icon buttons on the right (inline SVG — no
  icon font added; titles and aria-labels name them).
- **Forge has no tab.** Its page, code and the phone player links (`?forge=FS-###`) are
  unchanged, but the facilitator's room view no longer has a way in from the bar — re-add a
  menu item if another goals day needs it.
- Phone width: the pill keeps one line per tab; under 480 px the front-tab icons drop.

**Harness:** `clickNav` opens More for menu pages and routes Forge through `showPage`; new
tab-bar checks (no Forge tab, front-tab order, More label swap/reset, menu closes on pick /
Escape / outside click, badge = the Late cell with zero and forced-late data). Server checks
green. ⚠ One smoke check, *Late spine filter shows non-late rows*, fails on `main` too: the
fixtures have no late to-do as of today's date — unrelated, not fixed here.

**Deploy:** re-paste `L10Index.html`, `L10Css.html`, `L10Js.html`; redeploy the web app as a
new version. No repair tabs.

## v2.19.1 (2026-10-05) — done to-dos actually close their Jira issues

Reported: new to-dos reach BNADM, but completing one in the huddle does not close its
issue. Server-only (`L10Jira.gs` + one menu line in `L10Setup.gs`). Both copies; server
checks green in both, with 7 new close scenarios that the previous `L10Jira.gs` fails.

- **Root cause (in the code; which branch the live board hits is unconfirmed).** The close
  step treated "Jira offered no transition to Done" as success ("already closed?") and
  stamped `Jira Done`, so the row was never retried. Any issue in a status with no direct
  path to Done, or whose Done transition the token's user may not run (an assignee-only
  condition, say — issues are auto-assigned to their owners since v2.9.1), stayed open on
  the board while the sheet said it was closed. A close Jira refused outright (a required
  resolution, say) counted as an error, but the reason was thrown away and nothing was
  written to the row.
- **Fix.** The close first asks Jira for the issue's status. Already in the done category →
  stamp, no transition. Otherwise it picks the Done transition, sends a resolution when the
  transition screen requires one (one retry with "Done" when Jira asks without saying so),
  and on failure writes `ERR: <reason>` to `Jira Done`: "no transition to Done from In
  Review (offered: …)", "… exists from In Progress but Jira will not let <email> run it",
  or Jira's own error. Only a date in `Jira Done` counts as closed; blank, `ERR:` or any
  other text is retried every sync. **Sync now** lists each failed close with its reason.
- **Repair for rows already stamped wrongly — Jira → Re-check done to-dos**
  (`l10JiraRecheckDone`). Every DONE to-do with a key is checked against Jira (one search
  per 50 keys; a deleted key falls back to one issue at a time and is reported), and each
  still-open issue is closed now or gets its reason. Safe to re-run; stops before the
  6-minute limit and says how many are left.
- `l10JiraCloseIssue_` keeps its `{ok, note, error}` return shape, so other callers still
  work — and now get a truthful result.

**Deploy:** re-paste `L10Jira.gs` + `L10Setup.gs`, reload the workbook, run **Jira →
Re-check done to-dos** once and read the alert. No web-app redeploy, no repair tabs.

**Reading the result:** a `Jira Done` cell starting `ERR:` names the blocker. "no
transition to Done from X" → set `JIRA_DONE_TRANSITION` in `L10_Config` to the
transition your workflow uses from X, or ask a Jira admin to allow every status to move to
Done. "will not let … run it" → a workflow condition (often assignee-only), also an admin
fix. Not covered: DROPPED to-dos still leave their issue open (unchanged rule).

## v2.19 (2026-09-25) — Priorities page redesigned to the UX canvas (v4)

The third page from Alex's Claude Design canvas ("Priorities Page Redesign" — **v4**, the
latest of four iterations; v1–v3 were not used), applied the way v2.15 / v2.16 were: the
app's own tokens (Inter, accent blue, pill system), the canvas's semantic tones, glyph +
word wherever colour carries meaning. `rockLine()` is untouched — the huddle's Priority
review, the 1:1 page and the context modal still render with it. Both copies; harness
green in both, server checks green. The canvas file is kept in
[`design/ux-2026-09-25/`](./design/ux-2026-09-25/README.md).

- **Quarter card.** Day *n* of *N* · days left in the quarter, a bar, and "*x* of *y*
  milestones due so far are done" (every milestone dated between the quarter start and
  today, on any priority that wasn't dropped). **Status** chips — ▲ off track · ◆ need a
  check · ○ no plan yet · ● on track, each a filter with its count — and **Owner** chips with
  each person's open-priority load. **Group** by Status (default) or Owner, remembered per
  browser. The room view clears the filters, same rule as the To-dos page.
- **One table, one quarter axis.** Month ticks and a Today marker in a sticky header; every
  row's track runs on the same scale: span from start to due, solid fill through the last
  milestone ticked off, a hatched stretch for time gone with nothing done (≥ 15 points behind
  pace), a dashed red run past the due date, the due tick. Milestones dated before the
  quarter collapse into an "earlier ‹ n ✓ / !" gutter; milestones within ~2 days merge into
  one numbered dot. Hover names each milestone; clicking a single dot ticks it off through
  the same `l10_setMilestoneStatus` path (the last one still auto-marks the priority DONE).
- **Rows grouped by what needs attention:** Off track → Needs a check (the existing
  milestone-reality nudge, now with **Yes, still on track** / **No, mark off track**) → No plan
  yet → On track. Chips: owner (when grouped by status), *N*d past due, source (from SI / IS
  ↗), accounts, behind pace, a caveat marker on the title. Lines: Late · / Next · / the plan
  hint, **Why ·**, the nudge, ✓ Confirmed on track.
- **Status column:** the pill opens a menu (on track / off track… / change the why… / done);
  "2 wk · since Sep 8" for an off-track row; what moved this week — ↓ was on track / ↑ was
  off track (a real change in the last 7 days), +*N* done this week, ▲ *N* slipped this week.
- **Off track needs a why on this page** — one line, Enter saves; it rides the row until the
  status changes. The huddle's quick "off" flip still doesn't ask.
- **Milestone panel under the open row:** tick, **+7d**, click the date to re-date, ✎ rename /
  re-date / note, ✕ delete (two clicks, Undo), an add line (name + date, Enter adds);
  definition of done; caveat; the linked metric as **13 weekly bars** (dark = on goal, light =
  off, a dashed stub where a week wasn't captured — never a filled-in value) with the
  metric's own caveat and stale-source flag; the note; id · shift · started · runway left.
  **Edit** (outcome, owner, due, definition of done, caveat, shift, linked metric, accounts)
  · **Send to Issues** (the issue notes carry "from RK-### — why: …") · **Drop**.
- **Done this quarter** folds under the table (status set to DONE on or after the quarter
  start), ↩ Reopen. Priorities finished in earlier quarters no longer list on this page —
  they stay in the tab.
- **New priority sheet** (+ New priority): the outcome + how you'll know it's done, owner
  chips with load and a one-line hint, due (End of quarter or a date), accounts it moves,
  shift + linked metric (optional). The new row opens with its milestone line focused. The
  quarter-turn card's ⑂ split now prefills this sheet.
- **One status write path** (`setRockStatus_`) for the page, the huddle's pill cluster,
  reopen and drop. Its Undo restores the row's exact prior status fields
  (`l10_restoreRockStatus`), so an undone click leaves no "changed this week" trace.
- **Schema — four columns appended to `L10_Rocks`** (same append-at-the-end rule as every
  late column): `Off Track Reason`, `Previous Status`, `Confirmed On`, `Caveat`. On a tab that
  hasn't been repaired the page shows one banner, the plain status flip still works, the
  confirm button hides, and anything that needs a new column fails loudly — never a silent drop.
- **Server:** `l10_setRockStatus(id, status, opts)` takes `opts.reason`; setting the same
  status again writes only the why, so `Status Updated` / `Previous Status` now mean "the
  last real change, and from what". New `l10_restoreRockStatus`, `l10_confirmRock`.
  `l10_editRock` takes caveat / accounts / shift (written only when sent). The milestone
  auto-DONE goes through the same status writer. The plan slice carries `rockColsReady`.
- **Harness:** fixtures cover every state (8 active priorities plus done, dropped and
  earlier-quarter rows); the `l10_addRock` / `l10_addMilestone` stubs now return the server's
  `{ok, id, row}`. The smoke walks the quarter card counts, groups, filters, owner grouping,
  the panel (tick, +7d, add), confirm, the off-track why (empty refused, Undo restores),
  done this quarter, split → sheet, the New priority and edit payloads, Send to Issues, the
  room-view filter clear, a missing why and a pre-repair workbook. `server-checks.js` covers
  the status writer, restore, confirm, the pre-repair failures, edit and the cascade.
- **Re-paste:** `L10Setup.gs`, `L10Code.gs`, `L10Css`, `L10Js`. Then run **Momentum Huddle →
  Setup / repair tabs** once (it appends the four `L10_Rocks` columns; nothing existing
  changes). **Redeploy the web app as a new version.**
- Out of scope, parked: the huddle's Priority review segment keeps the old line (its quick
  "off" doesn't ask why); recap / digest emails don't carry the why yet.

## v2.18 (2026-09-21) — Forge, cut to the goals day: a seeded wall, one ideas round, claim, write, one review, commit

Alex's read after the first real open: eleven timed phases were too much, "jumbled", and
not what Thursday needs. The only real session (FS-001, 2026-09-17) died in Diverge round
1 and was discarded; nothing was ever in the Forge tabs. Meanwhile Stuart's FY27 goals are
written and the team's backlog is brainstormed, so the ideation half was solving a problem
the day no longer has. Both copies; harness green in both (the room walks the new day
Lobby → Locked; a laptop player claims a seed card and writes it up), server checks green.

- **The default day** (`FORGE_PHASES`): **New ideas** (one round, 10 min) → **Claim** (10)
  → **Write the goal** (40) → **Peer review** (one round, 10) → **Commit** (10) → Lock. The
  other phase keys (OPENER RELAY CLUSTER VOTE COMMITTEE HANDOFFS) still run when listed in
  `FORGE_PHASES`; they are simply not part of the day. The phase rail, the Start button
  ("▶ Start: New ideas") and the home page's "How it runs" all follow the configured list.
- **The wall starts seeded.** A new session writes one card per `FORGE_SEED_CARDS` entry —
  by default 39 cards: 16 from Stuart's F27 Digital Marketing goals draft ("Stuart") and 23
  from the team's F27 Digital Prios backlog ("Team"), each tagged with the FY27 goal area
  it serves. Seeded cards are never anonymous, never parked at Lock, and are claimable
  like any other. `[]` in the cell = no seeds. One `setValues`, not forty appends.
- **Claim without a vote.** With no VOTE or COMMITTEE phase configured every live card is
  claimable — the seeded wall *is* the shortlist. The claim wall is grouped: what the room
  wrote this session first, then the seeded cards under the FY27 goal they serve (in
  `FORGE_LINES` order, each with the goal's text under the heading). The player can still
  add a card during Claim. Releasing a seed card returns it to RAW, not the shortlist.
- **`FORGE_LINES` now holds the FY27 goals** a team goal can serve ("Which FY27 goal does
  this serve?"), as `[label, goal-as-text]` — twelve areas from Stuart's draft (Direct
  revenue, New customers, Key markets, Cross-sell, Paid search: build for the future, Paid
  search: cross-sell platform, Awareness: create demand, Email + A360, One Brady migration,
  NPS, Content engine, AI in operations). The SMART meter's **R** (Relevant) lights when
  the goal names one; rung and guardrail no longer gate it.
- **A goal made from a card starts as that card**: title = the card's text, FY27 goal =
  the card's area (both editable). "Make it a goal" is no longer a blank form.
- **The goal form fits one screen.** Title · which FY27 goal · metric · where it is read ·
  baseline · target · by · done when. Rung, lever, shift, guardrail, $ at stake and (when
  handoffs exist) dependency sit behind **More fields**, which opens by itself when any of
  them is filled. Placeholders speak the day's language (new-customer orders from paid
  search, PowerBI OneBrady FY dashboard).
- **One peer review**, unnumbered. The DOCTOR phase's own round count decides how many
  reviewers a goal gets (`FORGE_REVIEWS_PER_GOAL` only applies with no DOCTOR phase); the
  checklist is four lines and asks whether Stuart would agree the goal serves what it names.
- **Gate and Timed write off by default.** `FORGE_PASSWORD` defaults to blank; the curtain
  now rises only when the server answers "locked", never as a loading animation. The Timed
  write button shows only with `FORGE_TIMED_WRITE = YES`. The wheel stays.
- **Config upgrade that respects edits.** Setup / repair tabs (`l10UpgradeConfigDefaults_`)
  rewrites a `L10_Config` value only when it still equals the default an earlier version
  shipped — `FORGE_PHASES`, `FORGE_PROMPTS`, `FORGE_LINES` (the v2.17 strings are kept
  verbatim as `L10_FORGE_*_V217_`), `FORGE_PASSWORD` Welcome → blank, `FORGE_REVIEWS_PER_GOAL`
  2 → 1, `FORGE_IDEA_TARGET` 40 → 15 — and adds `FORGE_SEED_CARDS` and `FORGE_TIMED_WRITE`.
  Anything a person changed is left alone. The runtime also treats an unedited v2.17 value
  as the current default, so the flow is right even before repair tabs has run.
- **Lock's warning** is now "only N business goal(s) — the brief is 3–5 goals including one
  personal" (was "expected 4").
- **Wording:** computers, not phones ("your own screen"); "Write the goal" / "Peer review"
  instead of "Forge the goal" / "Goal doctor".
- **Harness:** fixtures carry the new default day, a seeded wall and no gate; the smoke walks
  Lobby → Locked on the room (rail, seeded tile, ideas wall without seeds, grouped claim
  wall with source tags, straight to Claim after one round, unnumbered review, straight to
  Commit, commit, wheel, lock) and, on a laptop player, adds a card, claims a seed card,
  makes it a goal and finds the title and FY27 goal prefilled, the ladder fields hidden
  until More and R lit. `server-checks.js` covers the config fallback (v2.17 value → new
  default; a custom list kept; `[]` = no seeds), the config upgrade (only exact old
  defaults rewritten, idempotent), seeding at create (row shape, unique ids), claim
  without a vote, goal prefill from a card and release-to-RAW.
- **Run sheet:** [`FORGE-RUN-SHEET.md`](./FORGE-RUN-SHEET.md) — the facilitator's one page
  for Thursday 2026-09-24.
- **Re-paste:** `L10Setup.gs`, `L10Forge.gs`, `L10ForgeJs.html`, `L10ForgeCss.html`. Then
  run **Momentum Huddle → Setup / repair tabs** once (this is what upgrades the `FORGE_*` values
  and adds the two new keys; the `L10_Todos` header row is canonical in the current
  workbook, so the repair is safe). **Redeploy the web app as a new version.** Then open
  Forge, discard any old open session, and create the session for the day fresh so the
  wall seeds. `L10Js.html`, `L10Index.html`, `L10Code.gs` and `L10Jira.gs` are unchanged.

## v2.17.2 (2026-09-21) — the five utilization rows: stale `#REF!` formulas, read through

Found from an export of the live workbook. The Source Ref cells of `SC-001`…`SC-005`
hold formulas — `='Financial Dashboard v2'!H7` … `!H11` (shared, I2:I6) — and every one
displays `#REF!`, while the cells they name hold good numbers (H7:H11 = utilization 90.6%,
88.5%, 103.9%, 100.7%, 81.7% at export time). Every other formula in the workbook that
references that tab works (47 of them), its name is plain ASCII, and the three **text**
refs to the same tab (`SC-011`/`SC-012`/`SC-015`, K7/K8/K10) resolve. The capture history
dates it: all five landed every week through 2026-09-14 (captured 09-15 10:09), and the
2026-09-21 capture wrote nine metrics without them. So the formulas' binding to the tab
went stale — the kind of thing a rebuilt tab or block does — in the same window as the
v2.17 re-paste, though nothing in the app writes to that tab or those cells.

- **`l10ResolveRef_`: read through a stale plain-reference formula.** When a Source Ref
  formula is nothing but a same-workbook cell reference (`='Tab'!H7`, anchors allowed;
  never an expression, a function or a `#REF!` cell) and its display is not a number, the
  named cell is read directly (`l10PullRange_`). A good number is captured with the data
  note *`Financial Dashboard v2!H7 (read directly; the Source Ref formula shows "#REF!" —
  retype the ref as text to clear it)`*; a blank or broken target still fails, and the
  reason now says both what the formula shows and what the target holds. Nothing is
  ever invented: the value comes from the exact cell the formula names.
- **Sheet fix (two minutes, recommended anyway):** in `L10_Scorecard`, retype I2:I6 as
  plain text — `Financial Dashboard v2!H7`, `!H8`, `!H9`, `!H10`, `!H11` (no leading `=`,
  the same form the seed and `SC-011`/`012`/`015` use). That clears the `#REF!` in the
  tab; the app resolves text refs itself at capture time.
- **Harness:** `server-checks.js` gains the case (quoted and unquoted sheet names, `$`
  anchors, an expression / function / deleted-cell reference are *not* read through,
  a blank target still fails, a working formula is untouched).
- **Re-paste:** `L10Code.gs` only, then **redeploy the web app as a new version**.

## v2.17.1 (2026-09-21) — capture notes that stay, and a Jira sync that cannot run away

Two regressions reported after the v2.17 re-paste. Neither is in the Forge code itself: no
file the Forge added redefines an existing function or global, and `L10Code.gs` /
`L10Jira.gs` were untouched by v2.17 — but the v2.17 steps (re-paste, **Setup / repair
tabs**, redeploy) exercised paths whose weak points had been there for a while. Both
copies; browser harness green in both, plus a new node-only server check.

- **Metrics capture: the "N value(s) could not be read — details below the capture
  button" toast pointed at nothing.** `doCapture` wrote the per-metric reasons into the
  capture card, then re-rendered the Metrics page and the segment — which rebuilt the card
  and threw the reasons away. The notes now live in state (`state.capNotes`) and
  `captureGrid` draws them under the button for the week shown, with a **dismiss**; the
  next capture replaces them. The reason each metric was skipped is finally visible.
- **Sharper reasons.** A RANGE metric that failed said *"did not resolve — re-point it at a
  cell like SheetName!A1"* even when the reference was right and the source cell was
  simply blank or showed a formula error. That is the likely story behind the five
  utilization rows (`SC-001`…`SC-005`, `Financial Dashboard v2!H7:H11`): the capture code
  did not change, so the cells it reads did — unverified from the code alone, which is
  exactly why the notes matter. `l10PullRange_` now names the actual failure: *there is no
  tab named X*, *not a cell address*, *the source cell X is blank*, *the source cell X
  shows "#N/A", which is not a number (a formula error in the source)*; a formula Source
  Ref showing `#REF!` gets the IMPORTRANGE allow-access hint. The metric builder's **test
  it** uses the same words. Nothing is ever filled in — a blank stays skipped, loudly.
- **Jira sync: the same to-do created 20+ times, one issue every ten minutes** — and, most
  likely, one Jira "assigned to you" email to its owner per issue (Jira notifies the
  assignee on create; check the sender of those emails to confirm). The sheet's `Jira Key`
  column was the sync's only memory: when a written key did not read back the way the next
  run read the tab, every run created the issue again. Two ways a written key goes
  invisible are fixed, and the sync is now safe even when the sheet lies:
  - `l10ReadTab_` mapped a **duplicated header** to its *last* column while writes went to
    the *first* (`l10WriteRowCells_`). A `Jira Key` header present twice — once appended by
    an early sync at the end of the tab, once written at K by a later header repair —
    meant a key written to K was read back from P. Reads now use the first column, like
    writes, and the sync warns when a header is duplicated (and which column to delete).
  - **Duplicate to-do ids** (a row copied by hand, a double submit): only the first row
    can hold the key, so the second was created anew every run. The first is synced, the
    rest are reported in the sync summary.
  - **Ask Jira before creating.** For a keyless open to-do the sync searches the project
    for an unresolved issue carrying the to-do's ref — the new label `huddle-td-###`, or
    the *Huddle ref: TD-###* line every issue's description has had since day one — and
    **links** it (writes its key, "linked to existing" in the summary) instead of creating
    another. New issues carry the label (a project whose create screen lacks Labels gets
    one retry without it). A failed duplicate check writes `ERR: duplicate check failed — …`
    and retries next run rather than risk a duplicate.
  - **Verify the write-back, then stop if it fails.** After writing a key the sync reads
    the tab back the way the next run will. A key that does not read back halts the run,
    **turns auto-sync off**, toasts, and posts one line to the team chat — instead of
    creating the same issue again ten minutes later. **Sync now** then says "Sync stopped:
    …" with the reason.
  - **Jira → Find duplicate issues** (new menu item, read-only): lists every to-do whose
    ref sits on more than one unresolved issue, says which key to keep (the sheet's, else
    the oldest — the one the next sync links) and which are extras to delete by hand.
- **Harness:** the `l10_captureWeek` fixture has the real `{written, notes}` shape and the
  smoke asserts the notes show, persist through the re-render, get replaced, dismiss and
  clear. New `harness/server-checks.js` (node only, no browser) runs the sync against
  stubbed Sheets + Jira: duplicate header, fresh create with label, label rejected,
  blocked write-back (one create, halt, trigger off, and **no second create on the next
  run**), duplicate ids, search failure, the duplicate report, and the range resolver's
  reasons.
- **Re-paste:** `L10Code.gs`, `L10Jira.gs`, `L10Setup.gs` (menu item only — do **not** run
  Setup / repair tabs for this), `L10Js.html`. **Redeploy the web app as a new version**
  (the standalone tab serves the deployed client). The in-sheet menu and the 10-minute
  trigger run the saved code as soon as it is saved.
- **Clean-up order for the current state:** Jira → **Turn off auto-sync** first; re-paste;
  Jira → **Find duplicate issues**, then delete the extras in Jira by hand; Jira → **Sync
  now** (it links, it does not create); Jira → **Turn on auto-sync**. In `L10_Todos` check
  the header row reads `Jira Key` / `Jira Done` exactly once (delete an extra copy, keeping
  the column the sync summary says it uses) and that no to-do id appears twice. For the
  metrics: press **Capture** once and read the notes under the button — they name the
  blank or broken cell.

## v2.17 (2026-09-17) — Forge: the timed idea-generation / goal-setting session, the wheel, Timed write, the passphrase gate

The module for the team's FY27 goals day (Thu 2026-09-24), built from
[`IDEA-FORGE.md`](./IDEA-FORGE.md) v2. Both copies; harness green in both (the suite
now walks a session Lobby → Locked on the room screen and adds a card from the phone view).

- **Forge page** (nav, after Strategy): sessions list, "New session" (you become the
  facilitator), open-session resume/discard. Everything a session does lives outside
  the weekly meeting; opening the page never starts a huddle.
- **Two views of one server-authoritative state.** The **room** (projector; phase rail,
  big clock, facilitator controls) and the **player** (phone-first; served on
  `?forge=FS-###` with one boot call, no four-slice fetch). Both poll `l10_forgeState`
  every `FORGE_POLL_SEC` seconds against a Version counter; the clock is computed from the
  server's timestamps so every device shows the same seconds. A repaint never lands on a
  box someone is typing in; after your own write it repaints and hands focus back.
- **Phases** (`FORGE_PHASES`, keys fixed, labels/seconds/rounds editable): Opener ("goal,
  project or chore?", private labels, revealed together) → Diverge ×3 (anonymous cards,
  team count vs `FORGE_IDEA_TARGET`) → Relay ×2 (cards dealt to someone else; the author's
  words stay, additions sit under them) → Cluster (theme editor on the room screen) →
  Vote (blind; `TOKENS` on themes or `DOTS` on cards + one revenue super-vote; the
  facilitator's ballot joins only when they add it) → Investment committee (tallies,
  chosen themes, a stop/defer line each, "decided against the vote because…") → Claim
  (one owner per card, from the phone) → Handoff contracts ("I need ___ from ___ by ___;
  I will provide ___", accepted / negotiated / withdrawn; off-roster recipients stay
  unconfirmed) → Forge the goal (the revenue-ladder form with a five-tile **SMART meter**,
  autosave, private personal cards) → Goal doctor ×2 (rotating reviewers, checklist,
  one improvement, a verdict) → Commit (leading indicator + Q1 milestone capped at
  `FORGE_Q1_MILESTONE_BY` + Q2 milestone) → **Lock**.
- **Timed write** ("for the next N minutes, everyone write…"): a facilitator sheet with
  the thought-experiment deck or a typed prompt; takes over every player screen with the
  same clock, pauses the phase clock underneath, and the cards it produces are ordinary
  cards afterwards.
- **The wheel** (`🎡 Pick someone`): a spinning wheel of the roster with the team photos,
  in Forge and on the huddle's timer bar. Winner named in text; "take them out for the
  rest" greys a seat with a word; reduced motion skips the spin. `WHEEL_ENABLED` hides it.
- **Passphrase gate** (`FORGE_PASSWORD`, default `Welcome`, blank = no gate): a full-screen
  loading curtain in front of the Forge page and the player link so the room cannot be
  opened before the day. The word is checked on the server (`l10_forgeUnlock`) and a
  random token is cached for six hours; the read endpoints and create require it. It is
  a curtain, not a vault. The curtain has a "back to the huddle" door.
- **Lock** previews everything first, then: writes each person's goals into their own
  `<Name> — FY27 Goals` tab (`FORGE_GOAL_SHEET_SUFFIX`; the Goal N blocks are found by
  scanning column B, never assumed), creates a priority from every dated Q1 milestone
  (`Source = G-###`, the leading indicator as its metric) with the Q2 milestone under it,
  parks unclaimed shortlist cards as IDEA-stage initiatives on the Strategy page, posts a
  one-line recap to the team chat, and marks the session LOCKED. **It never creates a
  to-do** (that would ping the chat and Jira).
- **Data:** five new tabs — `L10_Forge_Sessions`, `L10_Forge_Ideas`, `L10_Forge_Votes`,
  `L10_Forge_Handoffs`, `L10_Goals` — plus the `FORGE_*` / `WHEEL_ENABLED` config keys,
  all seeded by Setup / repair tabs. Votes are rows (a taken-back vote is voided in
  place); ideas keep `By` always and hide it until Claim.
- Not built (deliberately, per the spec's cut order): Gemini theme suggestions; a session
  replay page (the home list shows past sessions' counts and rating).
- **Re-paste:** create three new files in the Apps Script editor — `L10Forge.gs`,
  `L10ForgeCss.html`, `L10ForgeJs.html` — then re-paste `L10Setup.gs`, `L10Index.html`,
  `L10Js.html`. Run **Momentum Huddle → Setup / repair tabs** once (adds the five tabs and
  the config keys). **Redeploy the web app as a new version** so the `?forge=` route and
  the player link work. Check `FORGE_PASSWORD` in `L10_Config`.

## v2.16 (2026-09-15) — To-dos page redesigned to the UX canvas

The second page in Alex's Claude Design canvas ("To-dos Page Redesign"), applied
the same way as v2.15: same data, same endpoints, the page rebuilt around when
work is owed. `todoLine()` is untouched — the huddle segment, the 1:1 page and
the initiative drawer still render with it. Both copies; harness green in both.

- **Week card** leads: the completion % (the same numerator / denominator as the
  huddle's To-do segment, `todoStats_` — never a second definition), a bar with
  the target tick, "n done · m still owed · target 90% by the huddle in N days"
  (`HUDDLE_DAY`), attention chips **late / blocked / carried** that filter, and a
  **day spine** — Late · Mon…Sun · Later · No date — each a filter with a count.
- **One compact row** per to-do: state glyph (○ ◐ ⏸, click to change), text +
  "from SI-### · waiting on … · 2 notes", the carried nudge with its two doors,
  steps badge, flags, owner, a **due chip in words** (3d late · today · tomorrow
  · Thu 17 · Sep 29 · no date), a ⋯ menu (push 7 days, edit, schedule, make it a
  priority, take it to Solve, drop) and ✓ Done.
- **Grouped by when it's owed** (Late → Due today → Rest of this week → Next week
  and later → No due date; empty groups hidden) or by **Owner** (toggle, remembered).
  Toolbar: search, **Who** chips (lens holder tagged "(you)", "everyone" resets),
  ⏸ Blocked, ×N+ carried, Clear, the shown / open count, Select.
- **Adding never leaves the page.** A quick-add line at the top of the list: Enter
  adds for the lens holder, due next Monday; with no lens (or "Full form") it opens
  the **New to-do sheet** — the shared composer (same duplicate warning, same
  one-owner-each fan-out) with date shortcuts (Today · Tomorrow · Friday · Next
  Monday), an owner hint, ↻ weekly; Enter adds and keeps the sheet open. **+ New
  to-do** in the header and the `n` hotkey open the same sheet.
- **Drawer** (right-hand sheet) per to-do: owner, state pill, due in words, the
  source reference, waiting-on banner, steps (tick / add / delete), the trail with
  a Post box, Edit (text, owner, due, note, ↻) and a footer: ✓ Done · Push · Make
  it a priority · Take it to Solve · Drop. Done / drop closes it.
- **Done this week** folds away under the list; reopen is the only action.
  **Bulk bar docks** to the bottom of the window while anything is ticked.
- Rows on this page are not `todoLine()` rows, so `spliceTodoRow_` now also
  repaints this page and its drawer (`todoPageRefresh_`) whenever a row is
  spliced elsewhere; step / note adds refocus inside the drawer.
- Harness: the `l10_addTodoStep` / `l10_addTodoLog` stubs returned `step` / `entry`
  where the server returns `row` (the old smoke never added one); fixed, and the
  client now ignores a reply without a row instead of pushing `undefined`.
- No schema change, no repair-tabs step. **Re-paste**: `L10Css`, `L10Js`.

## v2.15 (2026-09-15) — Strategy page redesigned to the UX canvas

Alex's Claude Design canvas ("Forgemini UX redesign — Strategy Page") applied to
the live page. Same data model, endpoints and flag rules as v2.14.x; the page is
rebuilt around what needs attention. Both copies; harness green in both.

- **Triage first.** A "Needs you" / "All moving" card leads the page: live ·
  moving · need-a-nudge counts, then one row per drifting initiative with the
  reasons spelled out and the fix one click away (Add a to-do → the drawer's
  To-dos tab; Set a check-in → the editor).
- **Board and matrix merged.** One row per initiative — title, thesis, lead,
  shift, effort, stage pill, expected impact — with a **Next action** column and
  the account cells inline (glyph only, abbreviated headers, click for the
  picker). Lanes by stage (Rolling out → Idea, each with a hint) or by shift.
  A dense **Matrix** view stays behind the toggle, with an "Adopted here" footer.
- **Archive compressed.** "Decided": filter chips, a 12-cell fiscal-month strip
  (click a month to filter), entries grouped by month with the verdict, the
  per-account outcome and the origin.
- **Composer in a sheet.** "+ New initiative" opens a right-hand panel in four
  steps (the idea · why it's worth doing · who and when · accounts in scope);
  the always-on add card is gone.
- **Drawer restyled** as a right-hand sheet: summary band (thesis, impact,
  proven at, verdict), tabs Accounts / To-dos / Trail; the editor lives behind
  Edit. Escape closes whichever sheet is on top.
- Kept: the app's own tokens (Inter, accent blue, pill system). Adopted from
  the canvas: the semantic tones for cell states (testing amber, adopted green,
  rejected red) and stages. Glyph + word everywhere colour carries meaning.
- No schema change, no repair-tabs step. **Re-paste**: `L10Css`, `L10Js`.
- Out of scope, parked: the canvas's To-dos page redesign.

## v2.14.3 (2026-09-15) — Strategy: the archive, by fiscal month

Alex: *"Underneath it all on the Strategy tab, a 'Completed & Rolled Out'
graveyard — a historical archive of what we have tested — split into buckets like
the board, by month for the new fiscal."* Both copies; harness green in both.

- **Archive section** at the bottom of the page (`initArchiveHtml_`): every ADOPTED
  or KILLED initiative, bucketed by the fiscal month of `Decided At` on the same
  Aug–Jul calendar the header uses (`FISCAL_START_MONTH`). The current fiscal year
  shows all twelve buckets with future months dimmed; earlier years show only the
  months with entries; undated decisions get their own bucket. Filter chips All /
  Adopted / Killed. Entries: title, stage pill (reopen from here), lead, shift,
  decided date, per-account outcome counts, and the verdict — or a nudge to write
  one. The inline "Decided" card on the board is gone; the archive replaces it in
  every view.
- **Back-dating history:** the drawer editor shows **Decided on** and the verdict
  once an initiative is decided, so a test from last spring can be added, killed
  with its learning, and dated to the month it really happened. Server:
  `l10_editInitiative` accepts `decidedAt` / `decision` only for a decided row.
- No schema change, no repair-tabs step. **Re-paste**: `L10Code.gs`, `L10Css`, `L10Js`.

## v2.14.2 (2026-09-15) — Strategy: her own clock, a pitch line, room for the verdict

Three fixes from an adversarial read of the tab from Courtney's chair (Alex asked
for it, then said "change those first few"). Both copies; harness green in both.

- **The stale flag stops being a productivity tracker.** Three columns appended to
  `L10_Initiatives` (end of row, same rule as every late column): `Next Check-in`,
  `Expected Impact`, `Effort`. When the lead sets a **Next Check-in** date, that date
  is the only staleness clock ("check-in overdue 2026-10-01"). With no date set,
  the `INITIATIVE_STALE_DAYS` timer applies **only while PILOTING or ROLLING OUT** —
  an idea parked for a month during goal-setting is never flagged, on the page, in
  the 1:1 pack or in a digest. Client `initFlags_` and server `l10InitiativeFlags_`
  both changed (they are twins). Harness now asserts an untouched 40-day-old Idea
  is *not* counted.
- **The Idea column can be pitched.** `Expected Impact` (one line in the business's
  own terms) and `Effort` (S / M / L) on the add form, the drawer editor, the card and
  the email cards. The board gains **Group by: Stage | Shift / theme** — one lane per
  distinct shift value — so the FY28 brainstorm reads as themes, not pipeline stages.
- **The verdict gets a text box.** Adopt / Kill now opens a multi-line popover
  (`promptText_`, Ctrl/⌘+Enter saves) instead of a one-line input; `Decision` was
  already 500 characters.
- `l10_addInitiative` now writes by the sheet's own headers (a pre-repair 13-column
  tab still gets a row as wide as it is); `l10_editInitiative` refuses the new fields
  loudly until **Setup / repair tabs** has added the columns.
- **Re-paste**: `L10Setup.gs`, `L10Code.gs`, `L10Mail.gs`, `L10Css`, `L10Js`; then
  **Setup / repair tabs** once (adds the three columns + the Effort dropdown).

## v2.14.1 (2026-09-15) — Strategy: shift / theme is free text

Alex, after the first live initiative went in: *"Let her add in the shift
herself — we're idea-generating the goals for the new fiscal soon."* The
Strategy add form and the drawer editor now take **free text** for Shift
(`initShiftListHtml_` offers the current four shifts plus anything already
typed as a datalist, nothing forced). Rocks keep their fixed Shift 1–4
dropdown — that vocabulary is this year's, and the tags still line up when
the same strings are used. Server unchanged: it always stored any string.

## v2.14 (2026-09-15) — Strategy tab: cross-account initiatives, outside the meeting

Courtney's promotion to team strategist created work the app had no home for:
bets that span several accounts and more than one quarter ("we should test into
X", "this worked on Brady US, port it to Seton"). Priorities are one owner + one
quarter; the Experiment Hub is one test + one account. The **Strategy** page
adds the object above both — the initiative — and keeps it deliberately
**off the huddle agenda**. Full spec: [`STRATEGY.md`](./STRATEGY.md).

- **Three new tabs**, created by **Setup / repair tabs**: `L10_Initiatives`
  (`SI-###`: title, thesis, lead, Shift, Stage, origin, target quarter, notes,
  `Last Touched`, `Decided At` + `Decision`), `L10_Initiative_Accounts` (the
  initiative × account matrix, one upserted row per pair: State, Hub Ref, Rock
  ID, Note) and `L10_Initiative_Log` (append-only trail, same shape as
  `L10_Todo_Log`). Two config rows: `INITIATIVE_LEAD` (Courtney) and
  `INITIATIVE_STALE_DAYS` (14). A pre-upgrade workbook boots with the page
  showing the repair notice; nothing else changes.
- **Page**: summary strip (live / moving / no next action / stale), a **Board**
  by stage (Idea → Scoping → Piloting → Rolling out, plus a Decided list) and a
  **Matrix** (initiatives × `ACCOUNT_TAGS`) whose cells carry a glyph and a word
  — `— not started · ◐ testing · ✓ adopted · ✕ rejected · n/a` — never colour
  alone. Clicking a cell opens the state picker. Add form starts at Idea and
  seeds a cell per tapped account.
- **Drawer** per initiative: editable thesis / origin / quarter / notes, the
  stage pill (Adopted / Killed ask for the one-line verdict, which lands in
  `Decision` and the trail), per-account rows with **note**, **🧪 make it a
  test** (the hub's Ideas tab, via the same writer Solve uses — now
  `l10HubIdeaAppend_`) and **↑ priority** (`l10_addRock` with `Source = SI-###`),
  the initiative's **to-dos + the shared composer** (`data-source` = the SI id),
  and the trail with a note box.
- **To-dos pair with initiatives.** A to-do added from the drawer is an
  ordinary `L10_Todos` row with `Source = SI-###`: To-dos page, huddle review,
  Jira sync, chat line and carry-over all just work. `sourceRefHtml_` renders
  **from SI-### ↗** (opens the drawer); team stats gain a "From a strategy
  initiative" bucket. `l10_addTodo` and `l10_setTodoStatus` touch the initiative
  (trail line + `Last Touched`) when a sourced to-do is added, completed or
  dropped. An initiative is never auto-closed by its to-dos.
- **Anti-decay** (client `initFlags_` / server `l10InitiativeFlags_`, change
  both): **no next action** = piloting or rolling out with zero open to-dos;
  **stale Nd** = nothing touched it in `INITIATIVE_STALE_DAYS`. The client's
  clock also reads the initiative's to-do and trail stamps so an optimistic add
  clears the badge at once. Surfaces: the page, the lead's **1:1 page** card
  ("Initiatives they lead", flagged first) and **1:1 prep email**, and a new
  `INITIATIVES` content token (**Strategy**) for custom digests. No nag to-dos,
  no huddle brief strip (Alex's call, off for v1).
- **Boot**: the three tabs ride the plan slice (`initiatives`,
  `initiativeAccounts`, `initiativeLog`, `initiativeTabsReady`). Harness: fixtures
  + a Strategy flow (board flags, matrix cells and a persisted flip, the drawer,
  a to-do added through the shared composer with the SI source, a trail note,
  the 1:1 card, the SI reference on a to-do).
- **Re-paste**: `L10Setup.gs`, `L10Code.gs`, `L10Mail.gs`, `L10Index`, `L10Css`,
  `L10Js`; then **Setup / repair tabs** once (adds the three tabs + two config
  rows); redeploy the web app.

## v2.13 (2026-09-01) — Team photos in the avatar bubbles

Anyone on the roster can put a picture where their initial shows — on every
owner chip, to-do group, metrics owner, "Who's here" pill, 1:1 page and Team
stats row — from **Settings → Team**.

- **New `L10_Team` tab** (`Name`, `Photo`, `Updated At`), one row per roster
  name, created by **Setup / repair tabs**. `Photo` is a data URI: the browser
  centre-crops the chosen picture to a square and shrinks it to 128px JPEG (a
  few KB, second pass at 96px if needed), so nothing is uploaded anywhere but
  the sheet and every row stays well under the 50,000-character cell limit.
  The server re-checks the format and size before writing.
- **Boot carries the map** (`photos` on the core slice, embedded in the page
  like the rest of core); `avatar()` prefers the picture and falls back to the
  initial. A pre-upgrade workbook (no tab) reads as no photos, so nothing
  changes until someone adds one.
- **Settings → Team** now lists each person with Add photo / Change photo /
  Remove. Removing blanks the cell (the row stays as the audit trail).
- **Out of scope, on purpose:** the recap and digest emails keep initials —
  Gmail strips embedded images — and the sheet-menu quick-add dialog keeps the
  initial chips.

**Harness:** the Settings pass now asserts four photo rows, that the fixture
photo replaces exactly one initial on the start screen, that an uploaded PNG
goes through the canvas resize and reaches `l10_setTeamPhoto` as a JPEG data
URI under budget and appears on the row, and that Remove restores the initial.

**Paste sequence:** re-paste `L10Setup.gs`, `L10Code.gs`, `L10Css.html`,
`L10Js.html`; run **Momentum Huddle → Setup / repair tabs** once (adds `L10_Team`);
redeploy.

## v2.12.1 (2026-09-01) — Team stats hardening (adversarial review findings)

A line-by-line adversarial read of the v2.12 diff found one data-contract gap
and two honesty gaps in the numbers. All three fixed; the smoke suite covers
the first.

- **Dropped to-dos now carry a `Done At` stamp.** `l10_setTodoStatus` (and the
  bulk path through it) wrote `Done At` only for DONE, so every DROPPED row had
  no terminal date and the stats page could only key a drop on `Created` — a
  to-do added in week 1 and dropped in week 8 showed as dropped in week 1, and
  one added before the window and dropped inside it was invisible. `Done At` is
  now the terminal stamp for DONE and DROPPED alike; reopening still clears it.
  The client's local splices mirror the rule. Nothing else read `Done At` on a
  dropped row (the boot age-out already treated it as "stamp or Created"), and
  rows dropped before this version are unchanged — the page's definitions card
  says so, and the stats keep the `Created` fallback for them. **Data-contract
  note:** `Done At` on a DROPPED row is new; anything downstream that assumed
  "`Done At` set ⇒ DONE" must test `Status` instead (nothing in this repo did).
- **Per-week rates say what they divide by.** The divisor was silently the full
  window with the partial current week counted whole; the tiles now print
  `n ÷ N weeks`, and the definitions card states that a Monday read runs low.
  (A dead "weeks elapsed" filter that always equalled the window is gone.)
- **Open work by age sums to the open tile.** An open to-do with no `Created`
  date was counted as open but fell out of every age bucket; it now lands in a
  "no Created date" row (shown only when non-empty).

**Harness:** the To-dos flow now clicks ✕ drop and asserts the row flips to
DROPPED *with* a `Done At`; the stats fixture carries one pre-v2.12 drop with no
stamp so the `Created` fallback stays exercised. Numbers asserted in v2.12 are
unchanged.

**Paste sequence:** re-paste `L10Code.gs` and `L10Js.html`; redeploy. No tab or
config changes.

## v2.12 (2026-09-01) — Team stats page (to-do completion analytics)

A new **Team stats** nav tab (between History and Settings) that answers the
question the History page only hints at: *how does the team's to-do work
actually move?* One new server file, one endpoint, no schema change.

- **Own data feed, not the boot payload.** [`apps-script/L10Stats.gs`](./apps-script/L10Stats.gs)
  adds `l10_teamStats`: reads the WHOLE `L10_Todos` tab (the boot slice ages
  finished to-dos out after `TODO_KEEP_DAYS`, which is right for the To-dos
  page and wrong for a trend), plus sub-step/note counts and every concluded
  huddle's `Todo Done %`. Ships compact rows (short keys, no free text) so a
  year of history is a small payload. Fetched the first time the page is
  opened (same lazy pattern as Settings), memoized, **⟳ Refresh** re-reads.
  Read-only — nothing writes.
- **All arithmetic client-side** (`teamStatsCompute_`, pure): window and toggle
  changes are instant. Window = Monday-keyed weeks ending this week, 4 / 13 / 26 /
  52, remembered per browser. **Include ↻ weekly repeats** toggle removes
  respawning to-dos from every number on the page.
- **Completion tiles:** completion rate (done ÷ done + dropped, closed in the
  window — open work is never in the denominator), done by the next huddle (zero
  carry-overs), on/before due date (+ average days over for the late ones),
  median and 90th-percentile days to done. ✓/✕ marks against `TODO_DONE_TARGET`
  ride with the number, not just the color.
- **Flow tiles:** finished and added per week, backlog change (added − closed),
  open right now with overdue / blocked / stale (≥ `TODO_STALE_CARRIES`) / median
  age.
- **Week by week:** grouped bars (Added outlined, Done solid, Dropped hatched —
  three shapes, so it reads without color) with the exact-number table under it.
- **As scored in the huddle:** the `Todo Done %` the room saw at Wrap-up, last /
  average / count at target, with the target line on the sparkline — and a note
  that it is a different cut from the completion rate above (7-day done ÷ that +
  due-by-huddle), so nobody reads them as one number.
- **By person:** added / done / dropped / open / overdue / blocked / stale, median
  days to done, average carry-overs, a weekly done mini-bar. **Counts and
  durations only — no per-person completion %.** The team-level rule (README,
  "Team-level to-do completion %", PIP sensitivity) stands; the new
  `STATS_PER_PERSON = NO` config row hides the table entirely.
- **Where to-dos come from** (issue / priority / email / direct / ↻ weekly — from the
  `Source` column), **carry-overs before done** distribution, **open work by age**
  buckets, and a **How these are computed** card that states every definition
  and the two caveats that matter: the carry counter only advances on the first
  open of the app each week, and a dropped row with no `Done At` keys on
  `Created`.
- **Never invents a number:** every tile prints its numerator and denominator;
  a missing stamp shows `—`, never a filled-in value.

**Harness:** the smoke suite now opens the page, asserts the tiles against
hand-computed values from a 17-row `l10_teamStats` fixture (91% / 70% / 67% /
5.5 days / 4 open at 13 weeks; 85% at 52 — the two pre-window rows must not
leak), flips the window and the repeats toggle, checks the per-person table has
no % column, and that Refresh re-reads exactly once.

**Paste sequence:** add `L10Stats.gs` (new file), re-paste `L10Index.html`,
`L10Css.html`, `L10Js.html`, `L10Setup.gs`; run **Momentum Huddle → Setup / repair
tabs** once (adds the `STATS_PER_PERSON` config row — optional, defaults to
YES); redeploy. No tab or column changes.

## v2.11 (2026-08-28) — Gemini service layer (plumbing only, no feature yet)

Adds [`apps-script/L10Gemini.gs`](./apps-script/L10Gemini.gs): the shared
wrapper every future Gemini-powered feature calls. **Deliberately feature-free
— nothing in the app generates text yet.** It exists so the first surface can
be chosen on its merits instead of inheriting whatever the first implementation
happened to do, and so every later one gets the same failure behaviour.
Modeled on `L10Jira.gs`: API key in the `L10_GEMINI_API_KEY` script property
(never in the sheet), non-secret settings in `L10_Config`, dormant until
configured, **Momentum Huddle → Gemini →** submenu with Set API key / Test connection /
Status.

- **Never throws.** Every entry point returns `{ok:false, error}`; `off:true`
  separates *not configured* from *failed*, so a calling feature degrades to
  "no suggestion" rather than breaking the huddle.
- **Retry + budget.** 429/5xx/network retried three times with backoff; a
  shared `GEMINI_DAILY_CAP` (default 200) ceilings calls across all features so
  one runaway loop can't spend the quota. Identical prompts cache for 15 min —
  a re-opened page or a double-tap costs nothing and returns the same wording.
- **Refuses clearly.** A safety block, an empty candidate or a `MAX_TOKENS`
  truncation each come back as a stated error, never as empty text the room
  might read as "nothing to say".
- **`l10GeminiJson_`** takes a `responseSchema` and returns parsed data, so
  features that produce rows never hand-parse prose.
- **The never-invent-a-number rule is enforced in code, not just prompted.**
  `l10GeminiGuardNumbers_` fails a draft that contains any figure absent from
  its source (normalized for `$`, `%`, commas, trailing zeros — so rounding
  `38.4` to `38` fails, it's a new number) **or** that answers a `___` blank.
  Omitting a blank line is allowed (a summary may leave things out); putting a
  value next to a blank label is not, including a value borrowed from elsewhere
  in the source, which the number check alone would miss. Returns the offending
  numbers and labels so a caller can say *what* was wrong. It's a backstop, not
  a fact-checker: it can't tell whether a supported number was attached to the
  right metric, so a draft still goes in front of a person.
- **One kill switch.** `GEMINI_ENABLED=NO` turns every Gemini feature off in a
  single cell without clearing the key.

Two edits to `L10Setup.gs` (three `L10_Config` rows, the **Gemini** submenu);
nothing else changed, no front-end files touched, no redeploy needed to paste
this in. Docs: [`GEMINI.md`](./GEMINI.md).

**Scope for the first actual feature is still open** — see the *Scope status*
section in `GEMINI.md` for the candidates considered.

## v2.10.1 (2026-08-13) — v2.10 hardening (adversarial review findings)

A 25-agent adversarial review of the v2.10 diff (4 lenses, every claim
re-verified against the code) confirmed a set of edge-window defects in the new
fast paths — all in the seconds-wide windows the embed opened by painting the
UI before every slice lands. Fixed:

- **Docket promote / headline add during the boot window** no longer throw:
  the embed paints those buttons before the work slice exists; a splice into
  un-hydrated state hit a TypeError on a write that had already SUCCEEDED
  server-side (false-failure toast, invisible new issue). Both now fall back
  to a refresh when the work slice isn't in — which also covers the promote
  `already` race where someone ELSE promoted the item.
- **A huddle can no longer start on snapshot (last-session) data**: the
  start-meeting splice now also requires the live slice barrier
  (`state.loadedAt`), restoring the pre-v2.10 invariant — otherwise the
  arriving slices repainted the live segment out from under the room's typing
  and the first minutes read stale numbers.
- **The post-wrap-up background refresh can't kick the room out of a
  just-started next huddle**: `applyFull_` carries a locally-open meeting
  forward when the (older) fetch says there is none, and never repaints the
  huddle surface mid-meeting — the same contract `fetchHealth_` and
  `ageTick_` already honor.
- **A write racing the boot slices now forces one reconcile** instead of the
  slice payloads (read before the write) visually reverting it.
- **Partial-paste safety**: `L10Index.html` guards the new template variable
  (`typeof bootJson`) so pasting it before `L10Setup.gs` degrades to the
  slice-fetch path instead of crashing every entry point.
- **Hub failures**: permission-flavored errors are no longer cached in the
  script-wide cache (one analyst without hub access must not paint "hub
  unreachable" for the whole team for 2 minutes).
- **Settings web-app-URL card**: the extras memo clears on each deliberate
  Settings open, so "deploy, then reopen Settings" shows the fresh URL again
  (background renders still hit the memo — the 4-fetches-per-boot fix holds).
- **Harness**: the snapshot smoke was vacuous (`browser.newPage()` gets an
  isolated context, so the "repeat load" never saw the saved snapshot) — it
  now reloads in the SAME context and asserts, via an instrumented
  `localStorage.getItem`, that the snapshot was actually read. New smoke
  coverage drives the promote splice (card flips, no reload), the start
  splice (segment rail with no reboot), and full wrap-up and discard flows
  back to the start screen. `l10_promoteBriefItem`'s fixture now mirrors the
  real `{ok, id, row}` / `{ok, id, already}` server contract.

- **Re-paste:** `L10Code.gs`, `L10Setup.gs`, `L10Index.html`, `L10Js.html`
  (paste `L10Setup.gs` before or with `L10Index.html`). Web-app redeploy
  required if v2.10 was already deployed; otherwise deploy both together.

## v2.10 (2026-08-13) — every load path gets faster

A systematic loading-performance pass: initial load, loads after actions, and
the metrics capture were audited path by path (7-dimension review, every
finding adversarially verified before landing) and the confirmed costs cut.
Nothing changes in what the app does — only in how long you wait for it.

**Initial load — the boot round trips are gone or overlapped:**
- `doGet()` and the Sheets-modal open now **embed the core boot slice as JSON
  in the served page** (`window.__L10_BOOT`, `<` escaped so user text can't
  break out of the script block). The header and start screen paint when the
  page parses — the old flow paid a full `google.script.run` execution
  (startup + serialize + network) before anything could render. Consumed
  exactly once; `null` (or a pre-upgrade paste) falls back to the four-slice
  fetch unchanged.
- **Repeat loads paint the list pages instantly** from a per-workbook
  `localStorage` snapshot of the work/plan/metrics slices
  (stale-while-revalidate: the live slices still fetch and re-render seconds
  later — the same staleness window the 3-minute idle refetch already
  accepts). The open meeting and the user are never snapshotted.
- **Experiment Hub counts no longer ride the first paint.** `l10BootCore_` is
  cache-only ({pending} on a cold cache — the normal case for a weekly app);
  the client fetches live counts after paint via new `l10_hubCounts`, the same
  pattern as the health strip. Hub failures now cache briefly, so a
  misconfigured URL stops taxing every boot with a full openByUrl failure.
- The Settings-only notify/digests tables (two tab reads) moved off the boot
  payload to new `l10_settingsData`, fetched the first time Settings is
  actually opened. `renderSettings`' `l10_getSettings` probe is memoized — it
  used to fire a redundant execution on every hydration pass (4 per boot).
- Fonts: `fonts.gstatic.com` preconnect added and the Google Fonts stylesheet
  is non-render-blocking (`media="print"` + onload flip, noscript fallback).
- Server-side per-execution memos for `Utilities.formatDate` (every Date cell
  of every tab crossed the V8→Java bridge unmemoized — same-day cells share a
  timestamp, so a year-old workbook was paying hundreds of ms per boot),
  `Session.getActiveUser`, and `l10NextId_`; the internal `_row` key no longer
  serializes into every shipped row.

**Refreshes and loads after actions:**
- `refresh()` fetches the four slices **in parallel** (wall-clock = slowest
  slice, not the 16-read sequential `l10_bootstrap`), applied in one atomic
  pass; slice failure falls back to the composed call, whose failure shows the
  error banner.
- **Start/wrap up/discard a meeting no longer reboot the app.** Each was a
  full four-execution reload between the click and seeing the app again; the
  client now splices the server's response (start returns the meeting row) and
  paints immediately. Wrap-up still refreshes in the background — the meeting
  is over, so it's safe.
- Docket promote splices the returned issue row locally; the scheduler caches
  the calendar context per session (opens after the first skip an execution).
- Every row write (`l10SetCells_`) now writes **only the updated columns**
  (coalesced runs) with no read-before-write — ~50ms less per write app-wide,
  and a concurrent edit to another column of the same row can no longer be
  clobbered by the old full-row rewrite.
- Bulk to-do flips resolve every row from one tab read (was: one full re-read
  per item) and mint trail ids from one scan. The weekly carry sweep batches
  its 2-per-row writes into contiguous-run `setValues` — the week's first boot
  stops paying ~100-300ms per carried to-do.

**Metrics capture:**
- The hub force-pull runs **only when an active HUB_\* metric will consume
  it** (and only for the current week) — it used to pay the multi-second
  foreign-workbook openByUrl on every capture, hub metrics or not.
- GA4 metrics resolve as **one parallel `UrlFetchApp.fetchAll`** instead of a
  serial HTTP wait per metric.
- Re-capture row updates coalesce into ranged `setValues`; new rows keep
  per-row `appendRow` (the deliberate concurrent-capture guard).
- Data-health: the BigQuery poll starts immediately (the old unconditional
  800ms pre-sleep only added latency) and failures cache for 5 minutes.

**Harness:** `build.js` resolves the new `bootJson` scriptlet and emits a
second `preview-embed.html` with a fixture-built inline payload; `run.js`
gains embed-path and snapshot-path smoke sections (asserting the core slice is
NOT re-fetched, the three list slices still reconcile, and the snapshot writes
and reads back), clears `localStorage` between variants, and the meeting
fixtures mirror the server's row-returning start/wrap-up shapes.

- **Re-paste:** `L10Code.gs`, `L10Setup.gs`, `L10Ga4.gs`, `L10Health.gs`,
  `L10Index.html`, `L10Js.html` — the full set together (the embed spans
  server + template + client). **Web-app redeploy required** (new deployment
  version) so `doGet` serves the embed; the Sheets-modal path picks it up on
  the next open.

## v2.9.1 (2026-07-28) — Jira assignee regression fixed + retro-assign pass

Alex spotted the whole BNADM board reading **Unassigned** (BNADM-479–492+, the
Jul 28 ~7:52 AM burst). Root cause: the **v2.0 rebase regenerated `L10Jira.gs`
without the 2026-06-30 roster fallback** — `l10JiraTeamEmails_` read only
`L10_Config!TEAM_EMAILS` (blank by design), so owner→accountId resolution
returned nothing and every issue created since the v2.0 re-paste synced
unassigned. The v2.7 open-predicate change (OPEN/WORKING/BLOCKED all sync)
then pushed the whole started/blocked backlog to the board in one burst, which
made the quiet regression loud. `JIRA-SYNC.md` described the fallback the whole
time — doc drifted from code, not the reverse.

- **`L10Jira.gs`:** `l10JiraTeamEmails_` falls back to `L10_MAIL_TEAM_DEFAULT`
  again (guarded `typeof` check, warning comment so the next rebase keeps it).
- **New one-shot retro pass** (the old "optional upgrade (b)"): **Jira → Assign
  owners on existing issues** (`l10JiraBackfillAssignees` +
  `l10MenuJiraBackfillAssignees`) — assigns every open to-do's keyed issue from
  its Owner column; **never overwrites** an existing assignee, skips
  DONE/DROPPED rows, reports unresolvable owners, script-lock guarded,
  re-runnable.
- **`L10Setup.gs`:** the menu item + corrected `JIRA_USER_MAP` config
  description (it claimed blank = unassigned unless `TEAM_EMAILS` set).
- Verified by a 19-assertion stub harness (fallback precedence, create-payload
  assignee, backfill skip/overwrite/unresolved paths, end-to-end sync create).
- **Re-paste:** `L10Jira.gs` + `L10Setup.gs`, reload, run the new menu item
  once. No web-app redeploy.

## v2.9 (2026-07-28) — the metrics check their sources (data health)

The knowledge base's number landmines become an automated gate. A BigQuery view
in the sanctioned dataset scores every upstream source the metrics depend on;
the app reads it and warns the room BEFORE a number gets read aloud. This is the
layer that makes the false −58% leads scare (a silently stale
`al_leads_lifecycle_v1`) structurally unrepeatable.

**Warehouse side — [`sql/l10-data-health.sql`](./sql/l10-data-health.sql), paste once in BQ console:**
- `v_l10_data_health` (in `mktg_alex_langton_paid_media`, the only write-allowed
  dataset): one row per source with FRESH/LAG/STALE/BROKEN computed in SQL —
  the spend mart (≤2-day lag), leads lifecycle **gated against the spend clock**
  (≤8 days behind, the deep dive's rule), the two A/S revenue tables
  (`Combined_order_items`, `aa_global_orders` — a lag there makes A/S read HIGH),
  both `mktg_amazon` tables, a hard-coded BROKEN row for `SF_AllOpportunites_view`
  (frozen 2024-05-24), and a reminder row for the `mktg_temporary` leads-source
  expiry (2026-08-13). Thresholds live in the view, so tuning is a SQL edit.
- Section 3 of the pack: the preserve-gap check to run until the expiry date
  (deliberately NOT in the view — a view referencing `mktg_temporary` would
  break when the table dies).

**App side — new optional [`apps-script/L10Health.gs`](./apps-script/L10Health.gs) (GA4-connector contract):**
- `l10_dataHealth()` reads the view via the BigQuery advanced service (already
  enabled — Revenue Pull uses it), cached ~30 min, plus the one check a static
  view can't do: **is the spend mart's Amazon block SP+SB or still SP-only?**
  (mart spend on `Brady-Amazon|US|*` vs `mktg_amazon` cost over 14 complete
  days, cost columns discovered via INFORMATION_SCHEMA — drift degrades to
  UNKNOWN, never a wrong verdict). Every failure path returns a value; health
  can never block a boot, a capture, or the huddle.
- **Metrics strip**: all-fresh collapses to one quiet "✓ Data sources fresh"
  chip; anything STALE/BROKEN shows red chips naming the source and its
  data-through date. Fetched after boot, outside the boot barrier; never
  repaints a live meeting segment.
- **Per-metric flags** via `HEALTH_MAP` in `L10_Config` (seeded:
  SC-007→leads, SC-011/12→spend+revenue tables, SC-015→Amazon set): a mapped
  metric whose source is sick carries a ⛔ "source stale" pill and an
  always-visible "do not read this number as current" line — in the grid AND
  in the capture row, per the read-the-number-with-its-caveat house rule.
- Menu: **Momentum Huddle → Data health check** (force-refresh + full detail).

**Deploy:** (1) run section 1 of `sql/l10-data-health.sql` in the BigQuery
console, verify with section 2; (2) add file `L10Health.gs` and re-paste
`L10Setup.gs`, `L10Code.gs`-untouched, `L10Js.html`, `L10Css.html`;
(3) **Setup / repair tabs** once (seeds `DATA_HEALTH` + `HEALTH_MAP`);
(4) redeploy the web app (New version). Blank/OFF config or a missing
BigQuery service = the feature is silently absent, nothing else changes.

**✅ Deployed + verified live 2026-07-27 22:34** (Alex ran Momentum Huddle → Data
health check): safe-rank ordering correct (BROKEN → LAG → 8× FRESH), rebuilt
leads table reads FRESH through 2026-07-27, and the Amazon-block probe returned
its first real verdict — **mart carries 100% of SP+SB cost over the last 14
complete days**, i.e. the ops-side SB fix is applied (recorded in
`reference/mtd-spend-pull-amazon-fix.md`). Known follow-up for v2.9.1: the
seeded `HEALTH_MAP` maps `leads_lifecycle` to SC-007 on the strength of a
stale v1-era note — current SC-007 is the negatives-$-saved metric, so the
leads flag needs a real leads row (or no row) to point at.

## v2.8.1 (2026-07-28) — defects found by the adversarial review of v2.8

v2.8 merged before its review pass finished; the pass (6 lenses → refute-by-default
Opus verifiers, capped at the top 5 findings per lens) came back with 21 findings,
2 refuted, and **8 unique real defects** after cross-lens dedup — all in v2.8's own
code, all fixed here before the workbook paste. The two highs are both **cascade
lessons**: replacing an inline style with a single class trades a specificity of
infinity for (0,1,0), and every fight the old inline style used to win silently
becomes a loss.

- **🟠 Every form flattened to equal-width columns.** The new `.f-2/.f-3/.f-fix/.f-160/
  .f-170` width utilities lose to the pre-existing `.row > .field { flex: 1 }` at
  (0,2,0) — so the composer's text input, the Solve fields, the capture-week
  select and every other converted form ignored their widths. Compound
  `.row > .field.f-*` rules now carry them.
- **🟠 The skip link navigated the whole page away.** It inherited the page's
  `<base target="_top">`, so the control added *for* keyboard users would navigate
  the top window (in the Sheets modal: the whole spreadsheet tab) and destroy the
  running meeting's client state. `target="_self"` + `tabindex="-1"` on `#l10-main`.
  Invisible in the harness — it runs the page standalone, where `_top` is harmless.
- **🟡 A failed ✓ done write stranded the reverted row in the wrong card.** The
  surgical revert spliced in place wherever the row's node was — after a DONE flip
  that's inside "Done this week", so an OPEN row sat under the done card with the
  completion tile stale. The revert now does the full list pass whenever it crosses
  the open/done boundary, same rule as `setTodoStatus_` itself.
- **🟡 The Tab trap locked keyboard users out of the guide it wraps.** The focusable
  set omitted `iframe`, so in the guide dialog Close was first === last and Tab
  never reached the content. `iframe` joins the set.
- Also: the guide overlay was missing from `overlayOpen_` (the 3-minute staleness
  refetch could repaint the app under the open dialog and break focus restore);
  `.guide-card`'s 1040px lost to the later `.ids-card` 780px (now compound); the
  Open-issues empty state carried the parked-list copy (paste-slip); and the
  utility layer (`.m-0`, `.is-static`, spacing) moved to the END of the stylesheet
  where a utility layer belongs, fixing the scheduler tz label's margin and the
  Settings roster chips' pointer cursor.

The harness now asserts the failure modes directly: computed `flex-grow` on the
composer field, the skip link's `target`, Tab-from-Close landing on the iframe,
`.guide-card`'s computed max-width, and the roster chips' cursor.

**Files:** `L10Js.html`, `L10Css.html`, `L10Index.html`, `harness/run.js`.
**Deploy:** included in the v2.8 re-paste below (paste v2.8.1's files, not v2.8's).

## v2.8 (2026-07-28) — the design roadmap closes at 10/10

The 2026-06-30 corporation-grade review left three items open; this release ships all
three plus the honorable mentions that mattered, so **the roadmap is complete** (see
`DESIGN-ROADMAP.md` — every item now carries a shipped mark). Verified throughout in
headless Chromium against a fixture harness (now committed at [`harness/`](./harness/) —
see below), then adversarially reviewed before merge.

**#5 — the deferred component/render refactor, finally.** The half judged "too risky to
do blind on a live tool" in v1.15, done with the harness watching:
- **Inline styles 176 → 17.** Every static `style="…"` became a component class or a
  4px-grid spacing utility defined once in `L10Css` (`.field--tight`/`.f-*`,
  `.row--mid/--end/--follow`, `.mt-*/.mb-*`, `.ck-lbl`, `.h3-sub`, `.sum-lbl`,
  `.cap-in`, `.suggest-box` — retiring the issue form's hard-coded colors — `.set-block`,
  and an element-agnostic `.btn` so link-buttons stop hand-rolling their own). The 17
  survivors are legitimately dynamic (timeline/calendar positional math, per-person
  avatar colors, sparkline status color) or JS display-state contracts. Off-grid
  margins (6/10/14px) snapped to the 4px scale.
- **One `.pill` base.** The ~16 hand-rolled chip species (`.chip .tag .pill-status
  .sc-chip .sc-sortbtn .who-chip .fchip .vote-chip .td-group-n .ms-count .srcref .snip
  .person-chip .hdr-schedule .today-btn`) now alias a single base rule defined first in
  the sheet; each family keeps only its genuine delta. New code uses `.pill` +
  tone/size/`--btn` modifiers directly. To-dos and Metrics verified pixel-identical.
- **Render helpers.** `attrs_` (escaped, always double-quoted — `esc()` deliberately
  skips single quotes), `btnH_`, `pillH_`, `fieldH_`, `cardH_`; adopted across the
  row-action family (the markup that renders dozens of times per paint). One-shot
  builders keep template form deliberately.

**#7 — the guide comes indoors + a real first run.** A **?** in the nav opens the
new-member guide in-app (new `l10_getGuideHtml` serves the standalone document into an
iframe so its styles never fight the app's; missing-file safe). Until the first huddle
wraps up, the start screen leads with a **"Set up your huddle" checklist** — metrics,
priorities, guide — whose ticks derive from the data, so it retires itself. Bare empty
states ("Empty list.") replaced with action-oriented copy.

**#10 — the feedback layer grows up.**
- All 20 "Successfully …" toasts reworded to the outcome itself; votes and state-picker
  flips are silent — the ▲ count and the row's state tag are the confirmation.
  Undo-toasts stay: they're an affordance, not celebration.
- The sync chip distinguishes **Loading…** (reads in flight) from **Saving…** (a write
  in flight) instead of hard-coding "saving…" during boot.
- The segment timer gains **↺ reset** beside pause/resume; one **`armedConfirm()`**
  helper now runs every two-click confirm (Wrap-up with its pre-flight summary, both
  discards, milestone delete) identically.
- **Surgical error reverts:** `serverSync` accepts a one-row rollback, supplied for
  to-do status flips (snapshot taken BEFORE the optimistic mutation — argument
  evaluation order matters), priority status, due moves, cascade, headline kill/revive and
  votes — a background failure no longer `refresh()`-repaints the app out from under an
  open editor or Solve card. Paths without a safe row rollback keep the atomic fallback.

**Post-roadmap a11y/correctness:** every overlay card carries `role=dialog` +
`aria-modal` + `aria-labelledby` with one shared Tab trap and focus-restore-to-opener;
the priority timeline gets a **ResizeObserver** (the Sheets embed resizes without a window
resize — the review's "one real correctness bug"); loading **skeletons** replace the
lone spinner; a **skip link**, `nav aria-label`, and `aria-current="page"` land.

**The harness is now part of the repo** ([`harness/`](./harness/README.md)): v2.7.2
built one and threw it away; this one assembles the real three files, stubs
`google.script.run` with four-slice fixtures, and fails on any console/page error —
it caught a real crash during this build (the nav page-delegate hitting the new ?
button). Run it before pasting any front-end change.

**Files:** `L10Js.html`, `L10Css.html`, `L10Index.html` (skip link, nav ?, sync chip),
`L10Code.gs` (`l10_getGuideHtml` only). **No tab or schema change; no server API
changed.** **Deploy:** re-paste those four files → redeploy web app (New version).
Setup / repair tabs not needed.

## v2.7.3 (2026-07-27) — defects found by an adversarial review of v2.7

A 13-agent review of the v2.7 diff across five lenses (KPI integrity, client runtime,
Apps Script server, integration regressions, docs accuracy), each finding then handed to a
refute-by-default verifier. 15 raw findings → 6 confirmed, 2 refuted. Everything below is
a defect **in already-merged code**, fixed before the workbook paste.

> **Method note, recorded because it nearly cost us the worst bug:** the review script
> ranked findings with `rank[severity] || 9` — and `critical` maps to `0`, which is falsy,
> so **all three critical findings sorted last and fell outside the verify cap.** They were
> confirmed by hand instead. A severity ladder whose top rung is `0` must never be read
> through `||`.

**🔴 Critical — bulk actions wrote rows the user never selected.** The bulk bar counted
`shown` (filter-passing rows) but `runTodoBulk_` acted on `Object.keys(state.todoSel)` —
the whole selection, including rows the active filter was hiding. Tick five, filter to
Overdue, read *"2 selected"*, click Done → **five** to-dos completed, three of them
invisibly, each posting to the team chat and moving the completion metric. Count and action
now come from one function (`todoSelectedVisible_`), and narrowing the filter prunes the
selection (`pruneHiddenSelection_`) so nothing stays armed off-screen. Regression-tested in
headless Chromium: 5 selected → filter → bar 1, writes 1, state 1.

**🟠 High — `＋ Steps` and the stale-nudge links were dead in the huddle and on 1:1s.**
`[data-tddrawer]` and `[data-tdpromote]` were bound in `wireTodoControls`, which only
`renderTodos()` and `spliceTodoRow_()` ever call. A to-do row renders on **four** surfaces.
So in the room, clicking `＋ Steps` did nothing, and *"carried 3 weeks — make it a priority"*
did nothing at the exact moment the huddle was looking at it. Moved into `wireShared`,
which every surface calls exactly once per scope.

**🟠 High — deleting an already-done sub-step silently completed the parent.**
`l10_deleteTodoStep` rolled up whenever the *remainder* was all-DONE, so tidying away a
finished step closed the whole to-do — chat ping, weekly respawn, two-sided swing in the
completion metric, and worst case it re-closed a to-do somebody had deliberately reopened.
Now gated on the deleted step having been OPEN.

**🟡 The carry sweep claimed weeks it never swept.** `l10SweepCarriesIfDue_` stamped
`L10_CARRY_SWEPT_WEEK` even when `l10SweepCarries_` had bailed for missing columns — so on
an un-repaired workbook the first boot burned the week, and **running Setup / repair tabs
afterwards would have had no visible effect until the next Monday.** That is the upgrade
path every workbook takes. The sweep now returns `null` for "couldn't run" (distinct from
`0` for "nothing to do") and only a real run claims the week.

**🟡 Undo destroyed a blocked to-do's reason.** `Blocked On` was overwritten with `''`
whenever BLOCKED was set without a reason — and Undo and the bulk endpoint both call
through with no options. Re-entering BLOCKED with nothing supplied now keeps the existing
text.

**🟡 The activity trail couldn't order same-day entries.** `l10Now_` writes
`yyyy-MM-dd HH:mm`, but Sheets hands those cells back as `Date`s and `l10Sanitize_`
formats every `Date` as date-only — so the newest-first sort saw every entry from one day
as equal. The log tab keeps its time in the boot payload now.

**Also:** bulk date-push writes a trail entry like the single-row move did; the CHANGELOG's
trail claim is corrected (the generic inline edit row writes `Due` without one); a search
keystroke no longer wipes a half-typed to-do out of the composer (`todoCompose` now carries
`text`/`notes` through re-renders).

**Refuted, correctly:** that *"skipping the repair step is safe"* was still false (v2.7.1's
banner already fixed it), and that room mode leaks the new view state (it clears the
filters and selection it owns).

**Files:** `L10Js.html`, `L10Code.gs`, `CHANGELOG.md`. No schema or tab change.
**Deploy:** re-paste those two script files.

## v2.7.2 (2026-07-27) — strip the To-dos page back to the list

Alex, on the stat tiles: *"this is kind of useless and takes up space. I never look at
it."* Correct — a passive number row above a working list is chrome that never earns its
height. Removed, plus a pass over everything it was crowding.

**A rendering harness, finally.** There's no Apps Script runtime here, so this pass was
done by assembling `L10Index/Css/Js` into a standalone page with a stubbed
`google.script.run`, rendering it in headless Chromium, and *looking at it*. Four defects
below were invisible in source review and obvious on sight. Worth rebuilding for any
future front-end change (`scripts/build-preview.py` pattern: fixtures shaped like the four
boot slices, then screenshot `#page-todos`).

**Removed**
- **The four stat tiles** (still owed · % done · blocked · carried over). The ≥90% number
  still lives where it's actually read: the huddle's To-do segment and the Metrics. The
  page keeps its one-line subtitle. `todoTilesHtml_`/`refreshTodoTiles_` deleted.
- **The per-row owner name.** The page groups *by owner* and every row underneath repeated
  the same name and avatar — pure noise under a header that already said it. `todoLine`
  takes an options object now (`{selectable, hideOwner}`) instead of a growing tail of
  positional booleans.
- **The permanent checkbox column.** A checkbox at the left of a to-do means "complete
  this" to everyone alive; here it meant "select for bulk" and sat next to a separate
  ✓ done button. Bulk select is now a **mode** (`☑ Select` in the filter bar) — off by
  default, so rows carry no checkbox and the ambiguity is gone.

**Quieter**
- **Composer collapses to one line** until focused (it was four stacked rows plus two
  lines of help prose, permanently expanded). Sticky once opened — collapsing on blur
  would eat the first owner-chip click.
- **Secondary row actions** (state · snooze · edit · schedule · drop) sit in `.td-acts`,
  transparent at rest, revealed on hover or `:focus-within`. They keep their layout space,
  so nothing jumps, and they stay in the tab order throughout. Only `＋ Steps` and
  `✓ done` are permanently lit.
- **`✓ done` is ghost, not solid.** A filled accent button is right when there's one on
  screen; repeated down every row it stops reading as emphasis and just becomes weight. It
  fills in on hover. `＋ Steps` went neutral so only one control on the row carries blue.
- **Denser rows and a quieter group header** — the owner label is a small muted divider
  with the count as a pill beside the name, not a headline with a number flung to the far
  edge.
- **The stale nudge is one line** — it was a full sentence plus two buttons, wrapping onto
  three lines, which made the stalest row the loudest thing on the page.

**Two bugs the render caught**
- **The whole page scrolled sideways on a phone.** `header .chips` is a flex row with no
  `flex-wrap` and individually `nowrap` chips, so they ran past the viewport
  (scrollWidth 647px at a 390px viewport). **Pre-existing — not from v2.7** — but it
  defeated the phone breakpoint, so it's fixed here.
- **A dead band on every mobile row.** `.td-acts` at `opacity: 0` still reserves its
  layout row, and the hover that reveals it doesn't exist on touch. Forced visible at
  ≤640px. (Trade-off kept deliberately: that means seven buttons over two lines per row on
  a phone. Better than a control hidden behind a gesture the device can't make.)

**Files:** `L10Js.html`, `L10Css.html`. No server, schema or tab change. **Deploy:**
re-paste those two.

## v2.7.1 (2026-07-27) — the sub-steps nobody could find

Same-day fix after Alex opened v2.7 on the live workbook and asked *"where's the sub
tasks?"* — two separate failures, both ours.

**1. The control was a glyph.** Sub-steps hid behind a bare `☰` sitting third in a
seven-button row cluster. That is not a control anyone discovers. It now reads
**`＋ Steps`** when a to-do has none — the only state in which someone is hunting for the
feature and hasn't found it — and gives way to **`☑ 2/5`** once steps exist, with `💬 n`
for notes. Extracted to `drawerBtnHtml_` with a real `aria-label`. (Bonus non-cause worth
knowing: in Alex's screenshot the row was in **edit mode**, which swaps the whole action
cluster for the edit form — so the button genuinely wasn't on screen.)

**2. An un-repaired workbook failed silently.** v2.7 degraded "gracefully" when
**Setup / repair tabs** hadn't been run: the two new tabs read as zero rows, so steps and
notes looked *empty* rather than *not set up*, a blocked to-do dropped its "waiting on"
text, and the carry sweep no-opped. Graceful to the code, indistinguishable from broken to
the user. `l10BootWork_` now returns **`todoTabsReady`** (both tabs present **and** both
new `L10_Todos` columns present), and the To-dos page shows a plain banner naming the one
menu item that fixes it. The drawer shows the same thing instead of an inviting-but-doomed
input.

Diagnostic that gave it away: the *"carried over ≥1 week"* tile still read **1** when four
open to-dos were past due — the sweep can't advance without its column, so the tile is a
reliable tell that the repair step is outstanding.

**Files:** `L10Js.html` (`drawerBtnHtml_`, drawer + page banners) · `L10Code.gs`
(`todoTabsReady` in the boot payload). **Deploy:** re-paste those two files. No tab or
schema change in this version — and if the v2.7 repair step is still outstanding, the app
now tells you so instead of looking broken.

## v2.7 (2026-07-27) — the To-dos surface becomes a daily work app

Alex, 2026-07-27: *"my team is spending 90% of their time in the to-do's section."* That
surface was built as a **5-minute meeting segment** — `segTodos()` reads "done or not
done" off a shared screen once a week — with the standalone page as a thin reuse of the
same row renderer. Every decision on it optimized for the room (fixed owner grouping, no
filtering by principle, read-aloud density, the write form parked below the list) and
none of it for one analyst at their desk on a Wednesday. This version closes that gap
without changing what the room sees.

**The governing constraint:** the app deliberately never filters lists — `lensOwnerOrder_`
only *reorders*, so the projected view is identical for everyone. That rule is kept, not
broken: the new controls are **transient** (in memory only — never the sheet, never
localStorage), the **huddle segment never consults them**, and `applyPresent_` **wipes them
on the way into room mode**, with a CSS rule hiding them there as belt and braces. The
shared screen is unfiltered by construction, not by discipline.

**Defects found and fixed (these were costing time every day):**
- **Every to-do action rebuilt six pages.** `setTodoStatus_` called `rerenderLists()`,
  which re-renders segment + priorities + headlines + todos + issues + 1:1s via `innerHTML` —
  destroying keyboard focus, reflowing the list under the pointer, and discarding any
  half-typed inline edit elsewhere. New `spliceTodoRow_` repaints **one row**; the full
  pass now runs only when a row actually leaves its list.
- **`Carried Over` only incremented inside `l10_concludeMeeting`.** A week where nobody
  pressed Wrap-up never advanced it, so the staleness signal the page leans on silently
  under-reported — it was a wrap-up-count, not a week-count. Replaced by an idempotent
  weekly sweep (`l10SweepCarries_`, stamped in the new `Last Carried Week` column, guarded
  to once per week per workbook by `l10SweepCarriesIfDue_`).
- **The boot payload shipped every to-do ever written** (headlines had a 21-day cutoff,
  to-dos had none). Still-owed to-dos always load whatever their age; finished ones load
  for `TODO_KEEP_DAYS` (default 60).
- **The composer had no keyboard path at all** — a click handler only — and re-rendered
  itself away after every add, clearing the owner chips you had just tapped.

**New — work states.** `TODO_STATUSES` gains **WORKING** and **BLOCKED** (+ a `Blocked On`
column). A to-do someone started Monday no longer looks identical to one nobody has
opened, and BLOCKED posts to the team chat — the one non-terminal state worth interrupting
for, since it means someone else has to move first. WORKING stays silent (a ping per
started task is noise).

> ⚠ **The ≥90% metric definition does NOT change.** WORKING and BLOCKED count exactly as
> OPEN did (done ÷ (done + still-owed-and-due)); only the status vocabulary widens. This is
> enforced by a single predicate on each side — `l10TodoOpen_` (server) / `todoOpen_`
> (client) — replacing every bare `Status === 'OPEN'` test. **Dropping those rows from the
> denominator would have silently inflated the team's score**, so the two twins
> (`weekTodos_` and `l10_concludeMeeting`) must always change together.

> ⚠ **Jira-safe.** `L10Jira.gs` created a ticket only when `status === 'OPEN'`, which would
> have left every started or blocked to-do off the board entirely. Its create test now uses
> the open set. The DONE transition and the `Jira Key` idempotency are untouched.

**New — everything else on the page:**
| | |
|---|---|
| **Search + filters** | One bar under the tiles: free text (matches to-do, notes, owner, ID, blocker; multiple words narrow) plus **Mine · Overdue · Next 7 days**. Shows "showing N of M" whenever a filter is live, so a filtered list can never be mistaken for an empty one. `/` focuses it. |
| **Composer moved to the top** | It sat below every owner card — i.e. below an unbounded list. Enter submits; owner, due date and ↻ persist across adds (`state.todoCompose`), so a burst of to-dos for one person is text + Enter, text + Enter. `n` focuses it. |
| **Snooze** | `+1d / +7d / next Monday / pick a date` from the row. Rescheduling is the most common between-huddle action and used to require opening the full edit row. Writes through a new date-only `l10_setTodoDue` — deliberately *not* `l10_editTodo`, which rewrites text and owner from its payload. |
| **Bulk actions** | Tick rows → done · working · +7 days · drop. One request, one toast, one Undo — and Undo restores each row's **own** prior status, so a mixed selection doesn't come back uniformly OPEN. |
| **Sub-steps** | New `L10_Todo_Steps` tab, mirroring `L10_Rock_Milestones` exactly — same parent/child shape, same roll-up: the last step to close carries the to-do DONE (routed through `l10_setTodoStatus`, so the chat ping and the weekly respawn fire as they would on a manual completion). |
| **Activity trail** | New append-only `L10_Todo_Log` tab. Status changes and date moves made from the to-do's own controls log themselves; anyone can add a progress note. (The inline **edit** row writes `Due` without a trail entry — it's the generic multi-field editor, not a to-do-specific action.) The story of a multi-day to-do stops living in Google Chat. |
| **Stale to-dos get re-filed, not nagged** | At `TODO_STALE_CARRIES` (default 3) the row is flagged with one line — *"carried N weeks — that usually means this isn't a to-do"* — and two doors: **make it a priority** or **take it to Solve**. Correct and blame-free: a 7-day commitment that survives three weeks is misclassified work. |
| **Duplicate warning on add** | Opt-in per call site (`checkDupe`): the composer and quick-add ask, the machine-driven paths (Solve, weekly respawn, "bring the data") never do — a prompt there would stall a save mid-huddle. Warns with "Add anyway", never blocks; scoped to the same owner, since two people running the same play on different accounts is normal here. |
| **Phone** | `.itemline` was a rigid flex row (fixed 110px owner column + up to seven buttons) with no breakpoint below 900px. It stacks at 640px now, with real tap targets. |

**Still team-level, still no per-person score.** The PIP-sensitivity decision stands — the
completion % is collective, and nothing added here reports on an individual.

**Files:** `L10Setup.gs` (statuses, `Blocked On` + `Last Carried Week`, two new tabs,
validations, colors, two config rows) · `L10Code.gs` (the open-set predicate, sweep, steps,
trail, bulk, date-only write, dupe check, boot cutoff) · `L10Js.html` (splice, filters,
composer, snooze, bulk, drawer, popovers, hotkeys) · `L10Css.html` (the new components +
the phone breakpoint; also fixes `.itemline .m`'s hardcoded `12px` → `var(--text-3)`,
a straggler from design-roadmap item #1) · `L10Jira.gs` (open-set create test) ·
`L10Mail.gs` (four to-do filters that would have dropped WORKING/BLOCKED from the heads-up,
recap and 1:1 packs; WORKING/BLOCKED now show as text badges in the recap).

**Deploy (one-time, in this order):**
1. **Re-paste all six files** into the workbook's shared script project.
2. Run **Momentum Huddle → Setup / repair tabs** once. It appends `Blocked On` and
   `Last Carried Week` to the end of `L10_Todos` (append-only — existing rows untouched),
   creates `L10_Todo_Steps` and `L10_Todo_Log`, re-applies the status dropdown with the two
   new values, and seeds `TODO_KEEP_DAYS` / `TODO_STALE_CARRIES`.
3. **Redeploy the web app → New version** (the boot payload changed shape).
4. **Smoke test on one scratch to-do:** mark it **working** — the row must update *in
   place* with the list not jumping, and the completion tile must not move. Confirm the
   Jira ticket still gets created. Then complete it — the tile moves, and Undo restores it.

**Skipping step 2 is safe but the new features are simply absent:** every new tab reads as
zero rows and the sweep no-ops rather than half-counting.

### Data safety — verified against the live workbook (2026-07-27)

Alex asked whether the existing to-dos, metrics history etc. survive. Checked against an
export of the live *Paid Media Team | Hub* workbook, not against the code's assumptions:

- **`L10_Todos` (80 rows) — safe.** Its live headers are *exactly* the 13 the code expects,
  in order, and columns **N and O are empty across all 80 rows** — which is where
  `Blocked On` and `Last Carried Week` land. `l10Setup` only rewrites the header row, so the
  append writes two labels into two blank columns. Status values (53 DONE / 10 DROPPED /
  17 OPEN) all stay valid: the new dropdown is a superset, and it allows invalid entries
  anyway. The 17 rows carrying a `Jira Key` keep it — the sync's idempotency column isn't
  touched, and the create test only *widens*.
- **Nothing else is written by this change.** `L10_Scorecard` (15 metrics),
  `L10_Scorecard_Data` (**74 captured weekly values — the whole 13-week trend history**),
  `L10_Rocks` (6), `L10_Rock_Milestones` (18), `L10_Issues` (38), `L10_Headlines` (12),
  `L10_Meetings` (**20 wrapped-up huddles — the completion-% history**), `L10_Events` (7),
  `L10_Playbook` (5), `L10_Notify` (4): no code path here writes to any of them.
- **`L10_Config` (36 keys) — additive only.** `l10SeedConfig_` appends a default *only when
  the key is absent*, so every customized value (TEAM, SEGMENTS, webhook, Jira, calendar,
  fiscal) is left alone. Exactly two rows are added: `TODO_KEEP_DAYS`, `TODO_STALE_CARRIES`.
- **The two new tabs don't collide** — no `L10_Todo_Steps` or `L10_Todo_Log` exists among
  the workbook's 68 tabs.
- **Two intentional changes to existing rows, both small and both expected:**
  1. The first boot's carry sweep adds **+1 to `Carried Over` on the 4 open, past-due
     to-dos**. That *is* the fix — three of those four currently read `carried = 0` despite
     being days overdue, which is the wrap-up-only bug showing up in live data.
  2. `TODO_KEEP_DAYS = 60` limits what the **app loads**, never what the **sheet stores** —
     no row is ever deleted. As of this export **0 finished to-dos fall outside the
     window**, so nothing disappears from any view today.
- **Cosmetic, pre-existing:** `l10StatusColors_` *pushes* conditional-format rules, so
  re-running Setup adds a duplicate set. Same colours, no data effect.

## v2.6 (2026-07-20) — Metrics regrouped by family (Sort order)

The 13-week metrics grid now groups its rows by metric family instead of the chronological
order they were added in, so like sits next to like when the room reads the grid:
**budget utilization → A/S % → NB negatives → experiments**. Requested by Alex
(2026-07-20): *"grouped in an order that makes more sense from a continuity standpoint —
negatives all next to each other, A/S all next to each other."*

- **Why it drifted:** each row took the next free `Sort` number the week it was added, so
  the families interleaved — Brady negatives at Sort 6–7 but Seton/Emedco's at 13–14, and
  A/S split across 11–12 (Brady/Seton) and 15 (Amazon).
- **New order** (the `Sort` column is what every render sorts by — the tab's physical row
  order is irrelevant): **1–5** utilization (Brady · Seton/Emedco · PDC · Amazon ·
  Awareness) · **6–8** A/S (Brady · Seton/Emedco · Amazon) · **9–12** negatives (Brady
  added/$ saved · Seton/Emedco added/$ saved) · **13–15** experiments (hub · Brady ·
  Seton/Emedco).
- **One source of truth:** a new `L10_SCORECARD_ORDER` map holds the canonical Sort; both
  seed arrays (`l10SeedScorecard_` and `L10_SCORECARD_MANAGED`) read their Sort from it, so
  a fresh install and a repaired install can't drift apart.
- **Existing metrics renumber in place:** a new idempotent `l10ReorderScorecardRows_`
  (called from `l10Setup`) rewrites the `Sort` column of the 15 known rows to the canonical
  values — only when they differ, and it never touches team-added custom metrics or their
  Sort. No metrics, goals, owners, source refs, or captured history change; only display order.

**Deploy:** re-paste `L10Setup.gs` → **Momentum Huddle → Setup / repair tabs** once (renumbers
the `Sort` column). No web-app redeploy needed — no HTML or server-boot changes, and the
client already renders in `Sort` order.

## v2.5 (2026-07-20) — Amazon A/S (SC-015) now auto-pulled from BigQuery

Follow-up to v2.4 the same day (Alex: *"why is this manual — we pull the non-halo revenue in the
deep dive"*). **SC-015's source cell `K10` is unchanged**, but the number feeding it is now
**auto-pulled**, not hand-entered:

- The Financial Dashboard's Amazon A/S (`K10`) now divides MTD Amazon spend by the
  **advertised-only** Amazon sales that `RevenuePull.gs` pulls from BigQuery (`mktg_amazon`,
  SP `is_advertised` same-SKU + SB — same logic as the paid monthly deep dive). No more Manual
  Inputs tab (Financial Dashboard **v3.11**).
- **SC-015 itself did not change** (still `RANGE` → `Financial Dashboard v2!K10`, goal <15%).
  Only its caveat text now says "auto-pulled" instead of "hand-entered."
- ⚠️ 14-day attribution → early-month Amazon A/S reads high then settles; a weekly capture early
  in the month is directional.

**Deploy:** re-paste `RevenuePull.gs` + `V2.gs` (Financial Dashboard project), run
`pullPpcRevenue` → `buildFinancialDashboardV2`; re-paste `L10Setup.gs` and run **Setup / repair
tabs** to refresh the SC-015 caveat. Nothing else changes.

## v2.4 (2026-07-20) — Amazon A/S metrics row (SC-015)

The metrics now track **Amazon advertising A/S % (ACOS)**, alongside the Brady/Seton
paid-search A/S rows (SC-011/SC-012). Requested by Alex (2026-07-20).

- **One managed row** appended to `L10_SCORECARD_MANAGED` (so `l10EnsureScorecardRows_` adds
  it idempotently to the existing populated metrics grid, no duplicates):
  - **`SC-015` Amazon — advertising A/S % (ACOS)** (pct, `<=`, goal **15**, owner CJ)
- **Source** = `RANGE`, text ref `Financial Dashboard v2!K10` — the Amazon exec row's new A/S
  cell (Financial Dashboard v3.10). Text (not formula) ref on purpose: a blank K10 (no Amazon
  sales entered yet) reads empty and capture skips it loudly, never a fake 0%.
- **Goal <15%** (≈ ROAS >6.7), per Alex 2026-07-20. Amazon is the most efficient channel;
  advertised-only A/S reads ~14–15% (the console halo-inclusive ACOS was ~10.9%, Jul 1–17).
- ✅ K10 uses **advertised-product-only** Amazon sales (SP same-SKU + SB, halo **excluded**),
  matching the monthly deep dive's trusted number — NOT the halo-inclusive console headline
  (see the Financial Dashboard v3.10 note).

**Deploy:** first rebuild the Financial Dashboard (`V2.gs` v3.10 → `buildFinancialDashboardV2`)
and enter the advertised-only Amazon sales in `Manual Inputs!B2`, so K10 has a value. Then re-paste `L10Setup.gs`
→ **Momentum Huddle → Setup / repair tabs** once (appends SC-015). Next weekly capture picks it up
automatically. No web-app redeploy needed (no HTML/server changes).

## v2.3 (2026-07-15) — Seton/Emedco NB-negatives metrics rows (SC-013/SC-014)

The metrics now auto-pull the **Seton/Emedco** weekly negatives volume + value the
same way it does Brady's (SC-006/SC-007). Requested by Alex (2026-07-15): the Seton/
Emedco Keep/Kill loop went live Jul 2026 and its impact belongs on the huddle metrics.

- **Two managed rows** appended to `L10_SCORECARD_MANAGED` (so `l10EnsureScorecardRows_`
  adds them idempotently to the existing populated metrics grid, no duplicates):
  - **`SC-013` Seton/Emedco NB negatives added / week** (num, owner Scott)
  - **`SC-014` Seton/Emedco — negatives est. annualized $ saved / week** (usd, owner Scott)
- **Source** = live `IMPORTRANGE` of the "MVP Search Terms SQR - Seton/Emed" sheet
  (`L10_NB_REVIEW_SETON_SHEET_ID`), tab `Weekly Negatives Impact`, cells `B3` (negatives
  added) / `B4` ($ saved) — the fixed **last-complete-week** cells, so every weekly
  capture snapshots the just-finished week, exactly like the Brady pair. One sheet covers
  all three accounts (Seton US + Seton CA + Emedco, one shared MCC list).
- **Goals are track-only placeholders** (≥10 / ≥$500) — the loop is brand new (first kill
  wk of Jun 29); set real targets once a few weeks of baseline land.
- Formula (not text) refs on purpose: `IMPORTRANGE` must live in the cell; until the
  one-time **Allow access** click it shows `#REF!` and capture skips it loudly.

**Deploy:** re-paste `L10Setup.gs` → **Momentum Huddle → Setup / repair tabs** once (appends
the two rows) → open `L10_Scorecard`, click **Allow access** on the `SC-013`/`SC-014`
Source Ref cells (col I) to authorize the IMPORTRANGE. Next weekly capture picks them up
automatically. No web-app redeploy needed (no HTML/server changes).

## v2.2.1 (2026-07-10) — custom-digests fixes: open-time perf + dedup + label

Three fixes on top of v2.2, from a post-merge review + Alex reporting a slow app open
after adding the tabs. **Re-paste `L10Setup.gs`/`L10Code.gs`/`L10Mail.gs`/`L10Js.html`
and re-run Setup / repair tabs** to apply.

- **Open-time performance.** Setup was putting a 24-item **Hour** dropdown across ~1,000
  rows of `L10_Digests` — by far the heaviest data-validation in the workbook, which
  slowed opening the (large) book. Setup now keeps this app-managed, opt-in tab's
  validation footprint tiny: it clears any prior wide validation, applies the compact
  Frequency/Weekday/Enabled dropdowns to a modest range (200 rows), and gives Hour a
  plain-number format instead of a list (the app writes 0-23 and `l10_saveDigests`
  validates it). Fixes the slow-open regression.
- **Dedup double-send.** The runner compared the `Last Sent` stamp with raw `String()`
  equality, but Sheets coerces a date-like cell back into a `Date` on read (as the app
  documents in `l10DateStr_`), so the stamp could never match and a rule could re-send
  within the hour. Last Sent is now forced to plain text at setup **and** normalized on
  read (`l10DigestStampOf_`), so the string-equality dedup is reliable.
- **Label wipe.** The Settings card's `digestCollect_` hardcoded an empty label, so a
  Save blanked any sheet-authored `Label` (the subject override). It now round-trips the
  existing label via a hidden `data-dlabel` attribute.

## v2.2 (2026-07-10) — fully-customizable per-analyst "Custom digests"

Builds on v2.1's per-analyst notifications: keeps the meeting-anchored heads-up/recap
exactly as-is (the "normal" emails, toggled per person) and **adds a second, free-schedule
layer** so notifications are now customizable per analyst on **content × frequency × time
of day** — and mixable ("only to-do's daily, the rest normal"). Requested by Alex
(2026-07-10): _"Fully customizable [per analyst] — time of day, frequency, WHAT."_

**How it works:**
- New **`L10_Digests`** tab — **one row per rule**, many per person. **Opt-in: nothing is
  seeded**, so no one's email changes until they add a rule. Each rule =
  `{Content, Frequency, Weekday?, Hour, Enabled}` where Content is any of
  `TODOS / ROCKS / SCORECARD / HEADLINES`.
- New hourly trigger **`l10RunDigests`**: each run sends the rules whose `(Frequency,
  Weekday, Hour)` match "now" **in the spreadsheet timezone** (`l10DigestNow_` /
  `l10DigestRuleMatches_` — never `Date.getHours()`), deduped by a visible **`Last Sent`**
  stamp. Content reuses the recap/heads-up mail kit (the to-do list + priority cards were
  extracted to `l10MailTodoListHtml_` / `l10MailRockListHtml_` and are now shared with the
  heads-up — one source of truth); an **empty digest is not sent**.
- Settings gains a **Custom digests** card beside Notifications (the Notifications card is
  untouched): per person, add/remove rules (content checkboxes, frequency, weekday when
  weekly, hour, on/off). `boot.digests` (`l10_getDigests`) feeds it; `l10_saveDigests`
  (replace-all, preserves `Last Sent` by ID, rejects a bad hour) persists it.
- **No new OAuth scope** (send-only `MailApp` + `ScriptApp` triggers already in use).

**Chat is still unchanged** (same reason as v2.1 — webhooks post to a space, not a person).

**Deploy:** re-paste `L10Setup.gs`, `L10Code.gs`, `L10Mail.gs`, `L10Js.html`; run **Momentum Huddle →
Setup / repair tabs** once (creates `L10_Digests`); **Settings → Install / refresh email
triggers** once (adds the hourly `l10RunDigests`); redeploy the web app. No new scopes.
Verified: `node --check` clean on all four files, no dangling `gs()`/menu handlers, a headless
table-test of the hour-match predicate (DAILY/WEEKDAYS/WEEKLY/enabled/dedup/blank-hour), and
the Settings **Custom digests** card renders + adds/removes/saves in the SPA harness (per team
member, off-roster surfaced, Weekly reveals the weekday select) with zero console errors.

## v2.1 (2026-07-10) — per-analyst email notification preferences

Each analyst now chooses how much and how often they're emailed, from **Settings →
Notifications** — no more one-size-fits-all sends. Two levers per person:
- **Heads-up** (the day-before personal email of their own to-dos + priorities due): on / off.
- **Recap** (the after-huddle team summary): **Every huddle / Every other / First huddle
  each month / Off** — a per-person cadence.

**How it works:**
- New **`L10_Notify`** tab, one row per person (`Person`, `Heads-up`, `Recap`, `Updated At`).
  `l10Setup` seeds a row per current `TEAM` member at the prior defaults (heads-up on,
  recap every), so **existing behavior is preserved until someone opts down**; a missing
  person or a pre-v2.1 workbook with no tab also falls back to those defaults.
- `l10SendMondayHeadsup` skips anyone with Heads-up = NO. `l10SendTuesdayRecap` builds its
  recipient list from whoever's recap cadence fires that huddle — cadence is a pure function
  of the huddle date + meeting history (`l10RecapDueFor_`: EVERY always, BIWEEKLY on even
  week-of-epoch huddles, MONTHLY on the first wrapped-up huddle of the month), so there's no
  per-person "already sent" bookkeeping. **`RECAP_TO` addresses still always send**, regardless
  of cadence — that list is for people like the manager.
- The Settings **Notifications** card (a small table with a toggle + a cadence dropdown per
  person) reads `boot.notify` and saves via `l10_saveNotifyPrefs`; the prefs ride in the
  core boot slice (`l10_getNotifyPrefs`).

**Chat is unchanged (deliberate).** Google Chat incoming webhooks post to a *space*, not a
person, so true per-analyst chat volume would need each analyst to paste their own webhook —
deferred by choice (Alex, 2026-07-10). To-do pings stay a team-space broadcast.

**Deploy:** re-paste `L10Setup.gs`, `L10Code.gs`, `L10Mail.gs`, `L10Js.html`; run **Momentum Huddle →
Setup / repair tabs** once (creates + seeds `L10_Notify`); redeploy the web app. No new scopes.
Verified: `node --check` clean, wiring audited, the Settings Notifications card renders + saves
in the SPA harness with zero console errors.

## v2.0 (2026-07-10) — rebased onto the Momentum Huddle codebase

Alex rebuilt the app as an improved standalone product in a
separate repo, adding a large batch of improvements. This version **ports that improved
codebase back into the team's Momentum Huddle app** — the one the paid-media team runs weekly — while
keeping the vocabulary the team knows, the `L10_*` tabs (so all existing data carries
over untouched), and **every** Brady-specific feature.

**Gained from the Momentum codebase (all preserved here):**
- **GA4 metrics connector** (`L10Ga4.gs`, new file) — a metric can pull
  sessions/users/revenue/… straight from Google Analytics with each viewer's own sign-in
  (no tokens). New `GA4` source alongside `MANUAL`/`RANGE`/`HUB_RUNNING`/`HUB_DECISIONS`.
- **In-app metric builder** — create/edit metrics from the app (plain-language
  kind/goal/source, a live "test it" ref check, template packs, retire/revive).
- **Calm Issue-Solving (Solve) pass** — one-step accordion (only the lit step is a
  workspace), hover/hold peek, an evidence rail, and three decide doors: to-dos, a promoted
  priority, or a "bring the data" assignment that resurfaces the issue when the homework to-do
  lands (`Waiting On`). The **🧪 Make it a test** door (→ Experiment Hub Ideas) is restored
  on top.
- **Priorities upgrades** — definition-of-done, metric-linked cards showing the linked number's
  13-week trend, a two-way Priority↔Issue `Source` link, milestone-reality nudges,
  milestone-delete undo, and a priority-context modal. (`L10_Rocks` gains `Metric ID` + `Source`.)
- **To-dos P1–P3** — date-driven sorting (overdue floats, undated sinks), a quiet "Done this
  week" card, to-do notes, the Jira key/`ERR:` marker on the line, one `weekTodos_` split
  feeding every surface, and the visible/​endable weekly-repeat chain (`L10_Todos` gains
  `Repeat`).
- **Settings page** — meeting/agenda editor + integrations (email triggers, chat, Jira incl.
  token, GA4) + team access link, so nobody edits the config tab for day-to-day changes.
- **Parallel four-slice boot** + local-splice re-renders (faster first paint).

**Brady layer, re-injected and intact:** the team vocabulary (Check-in / Priorities / Priority review / Solve /
Cascade); the `L10_*` tabs; the roster (Alex, Courtney, Scott, CJ + Stuart) and 1:1 schedule;
Brady account tags, issue categories, Aug-1 fiscal (`FISCAL_START_MONTH=8`); **all** seeds
(metrics SC-001…012 with Financial Dashboard v2 auto-pull, NB-negatives IMPORTRANGE,
experiment-count + A/S wiring; priorities RK-001…011; issues IS-001…006; events; playbook
PB-001…005); the **Meta Monday cascade** generator (revenue-first, Stuart's lens, hub
automation line); Financial Dashboard metrics **auto-pull** + the HUB capture branch;
**Experiment Hub** read (header chip + auto counts) and write ("Make it a test"); the
**pre-huddle brief intake** (`doPost` + `L10_Brief` + docket card + promote); **Gmail
reply-ingest**; the full **email suite** (heads-up, team/manager recaps, Stuart's Monday ask,
1:1 prep packs, Monday cascade draft). **Dropped** only the commercial trial/license gate and
the customer onboarding wizard — an internal install needs neither.

**Files:** all `.gs`/`.html` change; **`L10Ga4.gs` is new**. `L10Mail.gs`, `L10Calendar.gs`,
and `L10Guide.html` are effectively the Brady originals (unchanged); `L10Jira.gs` gains only
the Settings-page token setter.

**Deploy steps (one-time):**
1. **Re-paste all files** into the workbook's shared script project, and **add the new
   `L10Ga4.gs`** (File → New → Script → paste).
2. Run **Momentum Huddle → Setup / repair tabs** once — it appends the new columns (`L10_Rocks`
   `Metric ID`+`Source`, `L10_Todos` `Repeat`, `L10_Issues` `Waiting On`) at the **end** of
   each tab (append-only; existing rows/data untouched, since tab names stay `L10_*`) and
   seeds the new config rows (`GA4_PROPERTY_ID`, `FISCAL_START_MONTH=8`, `TIMER_CHIME`).
3. **Redeploy the web app → New version** (needed for the restored `doPost` and Present).
4. **Scopes / services** (reconcile into the shared project's manifest in the editor — a
   scope change re-authorizes the whole shared project on next open):
   - Calendar advanced service — already required (📅 Schedule).
   - GA4 metrics: enable the **Analytics Data API** in the project + the `analytics.readonly`
     scope. Blank `GA4_PROPERTY_ID` = the feature is simply off.
   - Unchanged from before: the Gmail **read** scope (reply-ingest), the web-app deployment
     (doPost), and the broader `spreadsheets` scope (Experiment Hub read of Alex's hub sheet).
5. No team retraining — vocabulary and config are unchanged; the roster/emails/Jira/hub URL/
   fiscal all read from the same `L10_Config` keys (manager recap still keys on `STUART_EMAIL`).

## ⚡ Current state & open threads (2026-06-12 — read this first, future sessions)

> **Superseded by v2.0 (above): the app was rebased onto the improved Momentum Huddle
> codebase on 2026-07-10.** See the v2.0 entry for what changed and the re-paste/deploy
> steps. The threads below predate the rebase.

> **In weekly use (confirmed 2026-06-23).** Alex introduced Momentum Huddle to the team in a meeting
> **Fri Jun 12**; first full run **Tue Jun 16**, and it is now a regular weekly huddle.
> The huddle app + the full email-automation suite (heads-up, reply-ingest, team +
> manager recaps, Stuart Monday ask, 1:1 prep packs) are built and verified — this is a
> live, adopted system, not a prototype.

**Installed and live.** Alex pasted the app into the workbook's shared script
project, ran `l10Setup` (tabs seeded), and deployed the web app
(`script.google.com/a/macros/bradycorp.com/...`). It was then hardened through a
full day of live testing — PRs #75–81, see the changelog below. **The repo files
here are the source of truth for code; the live `L10_*` tabs are the source of
truth for content** (Alex's edits + test data live there, including
apostrophe-stripped Source Refs that the parser now tolerates — don't "fix" them).

Open threads, in order:

1. **Alex must re-paste the current file versions** after the final session's
   PRs (#80 notifications + capture fix, #81 Solve focus mode, the v1.3 capture
   fix, v1.4 priority milestones, v1.5 Solve reorder, v1.6 inline editing, and **v1.9
   no-auto-start (`L10Js.html` + `L10Css.html`)** —
   v1.4–v1.6 touch **all five files** and need one run of **Momentum Huddle →
   Setup / repair tabs** to create the `L10_Rock_Milestones` tab and the two
   new `L10_Issues` columns; **v1.9 is client-only — no Setup/repair, just
   re-paste those two files + redeploy the web app**; **v1.10 multi-assign to-dos
   adds `L10Code.gs` to that re-paste set (`L10Code.gs` + `L10Js.html` +
   `L10Css.html`), still no Setup/repair**; **v1.11 to-do→chat notifications add
   `L10Code.gs` + `L10Setup.gs` — run Setup/repair once to seed the (blank)
   `CHAT_WEBHOOK_URL` config row (optional; the new Chat menu also creates it),
   then redeploy — now deployed & confirmed working (Alex, 2026-06-24)**)
   — if a reported bug matches something fixed below, check his paste is
   current FIRST. Web-app deployments also need Deploy → Manage deployments
   → ✏️ → New version. **Separately (2026-06-24): the A/S metrics rows
   SC-011/SC-012 need `L10Setup.gs` re-pasted + Setup / repair tabs run once;
   they read the new Financial Dashboard v2 A/S column (K7/K8), so that dashboard
   rebuild + the `Revenue Pull` BigQuery pull must be live too — see
   [`../financial-dashboard/README.md`](../financial-dashboard/README.md).**
   **Also (2026-06-25): the experiment-count rows SC-009/SC-010 need `L10Setup.gs`
   re-pasted + Setup / repair tabs run once — that wires them to `RANGE` on the
   `L10 - Experiments Scorecard Google Ads pull` tab (B4/B5). They stay blank
   (capture skips them) until the two Google Ads pull scripts — one per MCC — first
   run; see [`../google-ads/README.md`](../google-ads/README.md).**
   **Also (2026-07-02): v1.20 needs all five files re-pasted + Setup/repair once +
   the intake token set + a NEW web-app deployment version (doPost) + mail triggers
   reinstalled — full steps in the v1.20 changelog entry.**
   **Also (2026-07-08): v1.21 (menu quick-add · to-do→Solve context · kill headlines ·
   turn-order voting) adds a NEW HTML file `L10QuickAdd` + re-paste `L10Setup.gs`,
   `L10Code.gs`, `L10Mail.gs`, `L10Js.html`, `L10Css.html`, run Setup/repair once
   (new `L10_Headlines` Status column), then redeploy — steps in the v1.21 entry.**
2. **Experiment Hub hygiene** (explains the "metrics shows 7 live · 6 need
   decision" surprise, verified against the live hub 2026-06-12): the counts
   are CORRECT — the hub really holds 7 live (6 RUNNING + 1 QUEUED, including
   junk rows `test - delete`, `ignore`, and the QUEUED `EXP-001 … Script Test
   Upload (DELETE)`) and 6 ENDED experiments with no Decision logged (mostly
   2025 "imported from Google Ads, already finished" rows). To make the tiles
   read true: delete/archive the junk rows and log a Decision on (or ARCHIVE)
   the old ENDED imports. Alternatively, since v1.3 a filled Source Ref on a
   HUB_* metric overrides the auto-count.
3. **Huddle moved to Tuesday 10:00** (the Weekly Task Review slot is Tue as of
   the Jun 15 2026 week, per Alex's calendar). The email automation assumes this
   via `HUDDLE_DAY` in `L10_Config` (heads-up Monday, recap Tuesday). **Meta
   Monday timing tension — addressed in v1.20:** the digital-team "Meta Monday"
   meeting is still Mon 1pm, so the huddle-generated cascade landed *after* the
   meeting it feeds; the new **Monday ~10am cascade-draft email** (fresh live
   pulls + still-flagged headlines, to Alex only) now covers that slot. The
   in-app cascade remains the Tuesday artifact of record. Any test meetings
   should be discarded first (⏭ Wrap-up → discard).
4. **Three config decisions Alex hasn't made yet** (recommended in-session,
   2026-06-12): (a) 60-min segment profile
   (`[["Check-in",5],["Metrics",5],["Priority review",3],["Headlines",3],["To-do list",5],["Solve",35],["Wrap-up",4]]`
   in `L10_Config`); (b) swap the seeded FY27-goal priorities for **Q4-sized
   transition priorities** now, FY27 slices at the Aug 1 priority reset; (c) reorder
   metrics Stuart-lens + feed manual metrics from the Monday weekly trend
   report; SC-007 (leads) stays Active NO until the BQ source refreshes daily.
5. **Install quirk to remember:** the script project is shared (FY27 Goals +
   Alex's older files); `l10BuildMenu();` must sit inside the existing
   `onOpen()`; never define a second `onOpen`/`doGet`; all L10 globals are
   `l10`-prefixed for this reason.
6. After-the-first-huddle candidates (roadmap below): auto-capture on a Monday
   trigger, ~~1:1 view of parked issues~~ (built, v1.20), quarterly priority-rollover
   ceremony.
7. **v1.20 first-run threads (2026-07-02):** ~~(b) mint + set the intake token~~
   ~~(c) confirm doPost answers ok:true~~ — **both done, verified live 2026-07-02**:
   token set, web-app access = Anyone (incognito-verified), endpoint **pinned via
   Brief → Set web app URL…** (v1.20.2 — the first two failures were a login page
   from a stale auto-detected URL, then a 404 from a mis-copied paste; the
   address-bar copy fixed it), self-test green ("2 sample rows landed").
   Remaining: **(a)** the Tuesday pre-brief routine's first run is a **dry run**
   to `_drafts/` — Alex eyeballs it, then flips the automation live (the
   `routines/tuesday-pre-brief/` spec — since removed with the 2026-07-09 routine
   retirement; the automation prompt needed the SAME pinned /exec URL + token,
   which lives in the Momentum Huddle script properties).


## v1.22.1 (2026-07-09) — 📅 Schedule on the to-do surface too
Follow-up to v1.22: the **📅 Schedule** entry points were on issues and headlines but
not to-dos. Added a compact **📅** to every to-do line (title prefilled from the to-do
text) and a **📅 Schedule** button on the **New to-do** form (uses whatever text is
typed so far — the to-do doesn't need to be saved first). The `[data-schedule]` handler
already resolved `todo:<id>`; this just surfaces it. `L10Js.html` only.

## v1.22 (2026-07-09) — schedule to Google Calendar (Advanced Calendar service) · retire the repo export
Two changes this pass:

1. **Book a meeting straight from the huddle.** New **`L10Calendar.gs`** + a scheduler
   module in `L10Js.html` (styles in `L10Css.html`, a **📅 Schedule** button in
   `L10Index.html`). Alex's ask: schedule meetings during the Momentum Huddle without leaving the
   app, with the **issue's text prefilled as the event title**, and a
   **calendar.google.com-style day view** so you "clearly see when you ARE and AREN'T
   busy" when you pick the time.
   - **Entry points at every point of the Momentum Huddle** — a compact **📅** on every issue and
     headline line, a **📅 Schedule** button in the header (blank title), and one inside
     the Solve overlay (schedule a follow-up for the issue being solved).
   - **The picker** — a left form (title · date · length · calendar · invite chips ·
     mini month) next to a scrollable day column: hour lines, **titled busy blocks** for
     the target calendar (`Calendar.Events.list`), **hatched anonymous "Busy" blocks**
     for invitees (`Calendar.Freebusy.query` — only the target calendar's titles are
     ever exposed, for privacy), a red now-line, and an accent **proposed-event** block.
     Click an open area to place it, drag to move, drag the handle to resize; overlaps
     raise a non-blocking warning. Create writes the event with `Calendar.Events.insert`
     (`sendUpdates:'all'` when invitees) and offers **Open in Google Calendar ↗**.
   - **Advanced Calendar service**, not `CalendarApp` (free/busy + multi-attendee inserts
     need it). One-time enable: **Services (＋) → Calendar API → Add**; until then the
     button shows a friendly "turn it on" note and the rest of the app is unaffected.
   - **Config** (`l10Setup`-seeded): `CALENDAR_ENABLED`, `CALENDAR_ID`,
     `CALENDAR_DAY_START/END`, `CALENDAR_SLOT_MIN`, `CALENDAR_DEFAULT_DURATION`; invitee
     free/busy reuses the existing `TEAM_EMAILS` map. Full write-up: **`CALENDAR.md`**.
2. **Retired the Momentum Huddle → repo export** (`L10Export.gs` + `L10-EXPORT.md` + the generated
   `l10-status.md` / `data/l10-status.json`). Alex is moving to a different strategy for
   todos/updates; todos & team updates now live solely in the Momentum Huddle sheet + Jira **BNADM**
   (no repo snapshot). Routing in the root `CLAUDE.md` + README updated accordingly.

## v1.21 (2026-07-08) — quick-add menu dialogs · to-do→Solve context · kill headlines · turn-order voting
Four asks from Alex in one pass, all quality-of-life on the live huddle:

1. **Quick add straight from the sheet menu — no app, no meeting.** The **Momentum Huddle**
   menu grows five items: **Add headlines… / Add issues… / Add to-dos… / Add priorities… /
   Update metrics…** Each opens a small modal dialog (new **`L10QuickAdd.html`**,
   one file templated per mode) with open rows and the full features of the app's
   forms: type · text · by · cascade for headlines; text · by · account · category for
   issues; text · due · **multi-owner chips** for to-dos (one to-do per tapped person —
   the same fan-out as the app, one grouped chat ping per row); title · owner · due ·
   shift · account for priorities. **Update metrics…** is the capture grid: auto metrics
   show "auto on capture", manual metrics take typed values (`95%` / `$1,234` fine),
   blank inputs are skipped — never written as zero. "＋ another row" adds slots; Save
   reports **per-row results** — rows that landed disappear from the dialog (the log
   names the new ids), failed rows stay editable with their error named. Everything
   funnels through the app's own single-add functions (`l10_addHeadline` /
   `l10_addIssue` / `l10_addTodoMulti` / `l10_addRock` / `l10_captureWeek`, via the new
   `l10_quickAdd` batcher), so id minting, the next-Monday due default, and the v1.11
   chat pings stay defined in exactly one place.
2. **To-dos link back to the Solve that spawned them.** A to-do whose `Source` is a real
   issue id now renders **`from IS-014 ↗`** as a tappable chip (to-do segment, To-dos
   page, 1:1 pages). It opens a read-only **issue-context modal**: the issue text +
   status, its ① Identify / ② Discuss / ③ Decide notes, every sibling to-do the issue
   created (done/open), and an **"Open in Solve →"** button while the issue is still
   OPEN. Fixes "assigned it in 30 seconds during Solve, zero context a week later." The
   data was already there (`Source` column, v1.5) — non-issue sources (e.g. `EMAIL`)
   render as plain text like before.
3. **Kill stale headlines mid-huddle.** Every headline line (in-meeting Headlines
   segment + the Headlines page) gets **✕ kill** — one click, with an Undo toast (same
   pattern as issue kill). New **`Status` column at the END of `L10_Headlines`**
   (blank = live, `KILLED` = gone): killed rows leave the app lists, the Check-in kudos,
   the start-screen queue count, **both recap emails, the 1:1 prep context, the
   cascade builder and the Monday cascade draft** — but stay in the tab as the audit
   trail. Killing by hand in the tab works too (the column carries a KILLED validation
   + grey conditional format). A pre-repair tab fails loudly ("run Setup / repair
   tabs"), never a silent no-op.
4. **Solve voting is now a turn-order round.** **"Start voting round"** atop the Solve
   segment: clears lingering votes (server + local), picks a **random first voter**,
   then proceeds around the room in attendee order (wrapping), **3 votes each** —
   stack them on one issue or spread them. The banner names whose turn it is and votes
   left, with done ✓ / current / up-next chips, plus **skip** (stepped out) and **end
   round early** controls. The issue list **freezes in pre-round order during the
   round** (vote buttons can't jump under a voter's finger) and **auto-sorts
   descending by vote total the moment the last person finishes** — TOP PICK lands on
   the leader. Ad-hoc ▲ voting outside a round is unchanged; "reset votes" hides while
   a round runs. Round state is per-browser by design (the huddle drives off one
   shared screen); every vote still writes to the sheet as it's cast, so the totals
   survive a reload.

- **Files:** `L10Setup.gs` (menu items · `L10_Headlines` Status column + validation/
  color) · `L10Code.gs` (quick-add dialog openers + `l10QuickBoot_` + `l10_quickAdd`,
  `l10_killHeadline`/`l10_reviveHeadline` + `l10HeadlineLive_`, bootstrap filter) ·
  **new `L10QuickAdd.html`** · `L10Js.html` + `L10Css.html` (source-ref chip, context
  modal, voting round, kill buttons) · `L10Mail.gs` (killed headlines excluded from
  recaps / 1:1 prep / cascade draft). `L10Index.html`, `L10Guide.html`, `L10Jira.gs`
  untouched.
- **Upgrade:** in the Apps Script editor add a file named **`L10QuickAdd`** (File →
  New → HTML) and paste it; re-paste `L10Setup.gs`, `L10Code.gs`, `L10Mail.gs`,
  `L10Js.html`, `L10Css.html`; run **Momentum Huddle → Setup / repair tabs** once (adds the
  `L10_Headlines` Status column); reload the workbook (menu rebuilds with the quick-add
  items) → Deploy → Manage deployments → ✏️ → **New version** (for the web-app client).
- **Verified:** `node --check` on all six JS surfaces + a 58-assertion stubbed harness —
  client (source-ref chips incl. EMAIL/unknown-id fallbacks, context modal, kill
  filtering across recent list/kudos/cascade, full voting round: random first, wrapped
  turn order, 3-vote turns, mid-round freeze, skip, early end, post-round sort, vote
  reset on start, round cleared on the start screen) and server (quick-add per-row
  results + multi-owner fan-out + next-Monday due default, kill/revive incl. the
  pre-repair guard and bootstrap exclusion, metrics boot payload).

## v1.20.2 (2026-07-02) — pin the intake URL (fixes the self-test hitting a stale door)
Live debugging with Alex: the self-test kept failing with "web page instead of JSON"
through THREE redeploys — while the real deployment was verified fine (the /exec URL
loads the app **in an incognito window**, so code + "Anyone" access were both correct).
Root cause: **`ScriptApp.getService().getUrl()` misreports the project's own URL in
menu/editor context when several deployments exist** (it can return a stale or /dev
URL, which serves a Google login page → exactly the failure seen). Fix, `L10Code.gs` +
`L10Setup.gs`:
- **Brief → Set web app URL…** — paste the real `/exec` link once (validated: must be
  `script.google.com/…/exec`); stored in the `L10_BRIEF_URL` script property. The
  self-test and Intake status now prefer it (`l10BriefEndpointUrl_`), falling back to
  auto-detect when unset.
- **Self-test failure messages now name the actual fix** by sniffing the page that
  came back: "Script function not found" → that deployment runs old code, new version
  it; a login page → access isn't plain "Anyone" OR the URL is stale/dev → paste the
  incognito-verified URL. Every failure now also echoes WHICH URL was tested.
- **Debug recipe that settled it (keep for next time):** copy the deployment's /exec
  URL → open in incognito. Sign-in page = access problem; app loads = the tooling was
  testing the wrong URL.
- **Upgrade:** re-paste `L10Code.gs` + `L10Setup.gs`, reload the sheet, then Brief →
  Set web app URL… (paste the incognito-verified link) → Send test brief.

## v1.20.1 (2026-07-02) — one-click intake self-test (no terminal)
Alex, testing v1.20: "I don't know how to do that terminal shit." The curl contract
test now has a menu twin: **Brief → Send test brief (sample rows)** —
`l10BriefSelfTest()` in `L10Code.gs` POSTs two TEST rows to the project's own `/exec`
URL via `UrlFetchApp` (same 302-follow behavior as `curl -L`), reads the JSON reply,
and alerts pass/fail with the exact next step (no token → set it; HTML instead of
JSON → the deployment needs a new version). **`L10Code.gs` + `L10Setup.gs` only** —
re-paste both, reload the sheet (menu rebuilds); no Setup/repair, and redeploying is
NOT needed for the button itself (it runs in the editor context), only for the
endpoint it tests.

## v1.20 (2026-07-02) — the meeting preps itself: pre-huddle brief, decision memory, 1:1 pages, Monday cascade draft
Alex: "quality-of-life changes … built FOR US, not for the masses" — pushed past
feature-level suggestions to the self-prepping-meeting reframe. Two big swings (A:
self-prepping meeting, B: evidence + decision memory) plus the folded-in earlier picks
(My-lens/1:1 pages, Monday pre-cascade fix). UI copy stays **neutral** (Alex's explicit
voice call). **`L10Setup.gs` + `L10Code.gs` + `L10Index.html` + `L10Js.html` +
`L10Mail.gs`** (`L10Css.html` untouched).
- **Pre-huddle brief** — new `L10_Brief` tab + token-guarded `doPost` intake (contract
  above). The start screen and the Solve segment render the week's ranked **docket**
  ("what deserves Solve time", dollars-at-stake + caveat ⓘ per item) and context strips;
  **promote-to-issues** creates the `IS-###` with the evidence, caveat, and the
  playbook's how-to-run pre-filled into the Identify notes (idempotent — a promoted
  docket row shows `→ IS-###` and re-taps return the existing issue). Honesty rails:
  the docket footer names the snapshot date and says the metrics capture stays the
  number of record; `BRIEF_ENABLED` config kills the whole surface; the app's empty
  state (no brief) changes nothing about the meeting.
- **Analysis playbook + "seen before"** — new `L10_Playbook` tab (seeded PB-001…005:
  NB pullback report, S-curve read, serving-URL audit, Keep/Kill loop, hub test; all
  sanitized business language) matched **live while typing an issue** (new-issue forms
  + the Solve modal's evidence rail): "🧭 <report> answers this — how to run it" and
  "🗂 Seen before: IS-014 (Mar) — decided: <resolution>" via keyword/token overlap,
  all client-side.
- **Decision ledger + outcome loop** — `L10_Issues` gains `Outcome`/`Outcome At`/
  `Review On` (appended at the END, same rule as the Solve-notes and Jira columns).
  Deciding stamps `Review On` = today + `OUTCOME_REVIEW_WEEKS` (config, default 4);
  when it comes due the **Wrap-up segment asks "did the fix hold?"** (held / didn't /
  too early → pushes 2 weeks). Verdicts badge the new **Decision ledger** on the
  History page — searchable past SOLVED/KILLED issues (keyword + account) so the
  room never re-litigates March's call.
- **1:1 pages** (roadmap item, now built) — new **1:1s** nav page, one view per
  person: parked-for-their-1:1 issues (with "back to the team list"), their open
  to-dos, their priorities, issues they raised. Deliberately no completion percentages
  (the team-level-only rule extends here).
- **"My lens" chip** — header chip cycles the roster (per-browser, `localStorage`);
  puts that person's groups first on To-dos/Priorities and pre-selects their 1:1 page.
  Display-only by design: same data for everyone, no auth pretense.
- **Monday cascade draft** (`L10Mail.gs`) — resolves open thread #3's timing tension:
  the huddle is Tuesday but the digital-team meeting the cascade feeds is Monday 1pm,
  so the in-app cascade always landed a week stale. New Monday ~10am trigger emails
  Alex a fresh draft: **live dashboard pulls** for the pacing lines (read-only — NOT
  written to `L10_Scorecard_Data`; in-meeting capture stays the number of record, and
  the roadmap's "no auto-capture" decision stands), this week's captured manual
  values or `___`, hub counts, still-flagged headlines — in the same
  revenue-first order as the in-app builder. `CASCADE_DRAFT` config = NO turns it
  off; menu **Email → Send Monday cascade draft now (to me)** to test.
- **Upgrade (all five files):** re-paste `L10Setup.gs`, `L10Code.gs`, `L10Index.html`,
  `L10Js.html`, `L10Mail.gs` → run **Momentum Huddle → Setup / repair tabs** once (creates
  `L10_Brief` + `L10_Playbook`, appends the three `L10_Issues` columns, seeds the
  `BRIEF_ENABLED` / `OUTCOME_REVIEW_WEEKS` / `CASCADE_DRAFT` config rows + the PB
  seeds) → **Brief → Set intake token…** → Deploy → Manage deployments → ✏️ → **New
  version** (REQUIRED — `doPost` doesn't exist in older deployments) → **Email →
  Install / refresh triggers** (adds the Monday cascade-draft trigger).
- **QA checklist (after pasting):** start screen shows no brief card (empty week) and
  the meeting runs unchanged → POST the curl sample → reload: docket renders, ⓘ shows
  the caveat → promote #1 → `IS-###` appears with evidence in Identify → type
  "pullback" in a new-issue form → 🧭 playbook suggestion appears → solve a test issue
  → its row gets `Review On` → set `Review On` to today in the tab → Wrap-up shows
  the outcome card → verdict lands in `Outcome` → History → Decision ledger finds it →
  1:1s page lists parked/to-dos/priorities per person → lens chip reorders To-dos → Email
  menu → cascade draft arrives with live pacing numbers and `___` where blank.

## v1.19 (2026-07-01) — analysts can add headlines before the meeting starts
Alex: "update the Momentum Huddle code so my analysts can add in headlines prior to starting the meeting."
Before this, the only way to log a headline was inside a running huddle (the **Headlines
segment**, or Kudos in the Check-in) — so nothing could be queued ahead of time from the
"Ready to huddle?" start screen. Now headlines follow the same "edit any time, on their own
tab" model that to-dos / priorities / issues already use. **`L10Index.html` + `L10Js.html` only**
(client) — re-paste both + redeploy the web app; **no schema change, no Setup/repair, no
server (`L10Code.gs`) change.** The server `l10_addHeadline` already accepted a blank
`Meeting ID`, so a pre-meeting headline simply lands unattached and shows up in the huddle's
Headlines segment.
- **New standalone Headlines nav page** (`renderHeadlines`, page `page-headlines`, nav button
  between **Priorities** and **To-dos**) — mirrors the To-dos / Issues / Priorities pages: an "Add a
  headline" card (type · text · by · cascade ↗) plus the recent-headlines list with the same
  in-place cascade toggle. Reachable any time without starting the clock.
- **Add-headline card on the start screen** — the "Ready to huddle?" screen now carries the
  same add form ("Headlines — add yours before you start _(N queued)_"), so analysts drop
  headlines in right in the pre-meeting flow. The full list/edit stays on the Headlines tab.
- **One shared code path.** Extracted `headlineAddCardHtml()` / `recentHeadlinesCardHtml()` /
  `wireHeadlineAdd(scope)`; the in-meeting Headlines segment (`segHeadlines`) and `wireSegment`
  now compose from them, so the meeting UI is **byte-for-byte unchanged** — the new page and
  start-screen card reuse the exact same form and server call (`l10_addHeadline`, `meetingId_()`
  = `''` when no huddle is open). The cascade toggle re-renders both the segment and the new page.
- **Upgrade:** re-paste `L10Index.html` + `L10Js.html` → Deploy → Manage deployments → ✏️ →
  New version. No Setup/repair, no trigger or schema change.

## v1.18 (2026-06-30) — Solve focus modal redesign ("Quiet Rail")
Alex (design critique with a screenshot): the Solve modal "looks crammed, crowded, overwhelming."
Diagnosed as a **hierarchy bug** — Identify, Discuss and Decide were painted at identical weight all
at once (~9 controls, no "you are here"), which fights the one-issue-at-a-time sequencing.
Redesigned via a multi-agent design judge-panel (4 directions → 3 lenses → synthesis); winner
"Quiet Rail" (9/9/9). **`L10Js.html` + `L10Css.html` only** — re-paste both + redeploy; no schema
change, no Setup/repair.
- **Progress rail** under the header (Identify · Discuss · Decide) cloned from the segment rail —
  current step filled, **done steps show a ✓ + a one-line summary of what was captured**, future
  plain. Doubles as click-to-jump nav.
- **Only the lit step is loud.** Identify + Discuss sit in a recessed context zone; the active one
  expands (accent left bar, full field, filled badge), the others **shrink to a one-line peek but
  never hide** (so the root cause + options stay visible while you solve). The lit step travels
  with focus via a `.is-on` class swap — **every textarea stays mounted**, so the notes→sheet save
  path is byte-for-byte unchanged (the design's key safety property). Decide becomes a **white
  raised "output" panel** (the to-do builder nested one tier down in a recessed inset), and
  Park/Test/Kill collapse to one muted "Didn't decide it?" row.
- **Easier heavy typing** (lean, no rich-text engine — values stay plain-text strings): **Enter
  continues a `- ` bullet** (empty bullet ends the list), **Tab indents / Shift-Tab outdents**
  (Shift-Tab with nothing to outdent falls through, so no keyboard trap), **⌘/Ctrl-B wraps the
  selection in `**…**`** (a convention, not WYSIWYG), and **⌘/Ctrl-Enter advances**
  Identify→Discuss→Decide (or fires Decide on Decide). Per-step snippet chips scaffold Identify/Discuss
  too. A shortcut hint shows under the active field only.
- **Zero added clicks** on the happy path; escape hatches still one click; present-mode bumped so
  the rail + lit step read on a projector.
- **Upgrade:** re-paste `L10Js.html` + `L10Css.html` → Deploy → Manage deployments → ✏️ → New
  version. No Setup/repair, no schema change.

## v1.17 (2026-06-30) — design pass #9: metrics health roll-up + accessibility
Roadmap [`DESIGN-ROADMAP.md`](./DESIGN-ROADMAP.md) **#9** — honest data display + the
accessibility floor. **`L10Js.html` + `L10Css.html` only** (client) — re-paste both + redeploy
the web app; no schema change, no Setup/repair. Built on #4's inline-caveat pattern and #1's
status tokens.
- **Health roll-up strip** atop the Metrics: **"On track X · Off track Y · Not captured Z"**
  (+ "No goal N" when present) count chips — a reduce over `ruleCheck(d, currentWeekValue)`. The
  team reads the week's health at a glance instead of counting red cells. ("Captured" is tested
  on the raw value, so a metric with a value but no goal counts as *No goal*, not *Not captured*.)
- **"Off track first" sort** toggle (client-only, `aria-pressed`) reorders the 13-week grid
  off → on → no-goal → not-captured (Sort-order tiebreak); default stays Sort order. It
  re-renders **only the grid block**, so the capture card's inputs below it aren't wiped. The
  current-week column is now **bold**.
- **Focus-reachable caveats:** the hover-only `title=` ⓘ becomes a real **`<button aria-expanded>`**
  that toggles an always-in-DOM caveat line — keyboard- and screen-reader-reachable, honoring the
  "read the number with its caveat" house rule (and still lean: collapsed until used; forced open
  in present mode). Wired by DOM traversal (no per-cell id → SPA-safe).
- **Status not by color alone (WCAG 1.4.1):** judged cells get a small `aria-hidden` **✓/✕**
  glyph alongside the color; the current-week cell also carries an **sr-only "(on track)/(off
  track)"** for screen readers (not repeated across all 13 columns).
- **Captured-0 vs not-captured:** a real captured `0` renders `0`; a not-captured week is a
  **hatched cell** + sr-only "not captured" — so they stop reading alike.
- **Screen-reader plumbing (WCAG 4.1.3):** `#notify-stack` becomes a `role=status`
  `aria-live=polite` region (set at load, before the first toast); the segment timer gets a
  visually-hidden live region that announces over-time **once** (not every tick), reset per
  segment.
- **Upgrade:** re-paste `L10Js.html` + `L10Css.html` → Deploy → Manage deployments → ✏️ → New
  version. No Setup/repair, no schema change.
- **v1.17.1 follow-up (focus fix):** the "Off track first" toggle now **reorders the existing
  `<tr>` nodes in place** instead of re-rendering the grid — so the button keeps keyboard/SR
  focus (a re-render dropped focus to `<body>`) and any open caveat lines stay open. Each row
  carries a canonical `data-ord` so toggling back restores Sort order. (Adversarial-review
  finding; verified the in-place sort matches the render sort both directions.)

## v1.16 (2026-06-30) — design pass #8: corporation-grade recap emails
Roadmap [`DESIGN-ROADMAP.md`](./DESIGN-ROADMAP.md) **#8** — the weekly recap is Stuart's
most-seen surface, so this rebuilds both recaps (team + manager) to read like real product
mail. **`L10Mail.gs` only** (server) — re-paste it; no schema change, no trigger reinstall.
Grounded by a code spec **and** an email-client deliverability audit (Outlook Word engine,
Gmail clipping, `@media` support).
- **Shared document shell** `l10MailDoc_` — a real HTML document: charset-first `<head>` +
  viewport + `color-scheme` metas + one well-formed `<style>` block, a **hidden preheader**
  (the inbox-preview line, hidden both inline *and* via class so Gmail iOS — which drops
  `<style>` — keeps it hidden), a **fixed 600px** `role=presentation` table (Outlook ignores
  `max-width`), and a deep-link **"Open the huddle" footer button** reusing v1.15's
  `l10WebAppUrl_()` (omitted entirely when the project isn't deployed). A `>95KB` byte-warn
  guards the Gmail ~102KB clip. Both `l10MailRecapHtml_` and `l10MailStuartHtml_` route
  through it — they never fork.
- **Outlook brand band** — `l10MailRecapHeader_` is now a `<table>` with a solid `bgcolor`
  fallback, so Outlook desktop (which drops the CSS gradient) shows a solid deep-blue band
  instead of white; modern clients layer the gradient on top. (Robust `bgcolor` fallbacks
  used throughout instead of fragile, untestable VML.)
- **Lead with movement** — each metrics row carries a **"vs last week" ▲/▼ delta** (read
  from the prior captured week in the DATA tab), colored by the metric's *own* good/bad rule
  (`>=` up-good, `<=` down-good, `between` neutral), with the sign carrying the meaning and
  the arrow `aria-hidden`. No prior week → no delta (never a guessed move). Each priority card
  gets a **table-cell milestone progress bar** (bgcolor fill survives Outlook + dark-mode).
- **Responsive** — one `@media(max-width:480px)` stacks the metrics' Goal/Status; the
  default no-media layout is already single-column-safe for clients that ignore `@media`.
- **Upgrade:** re-paste `L10Mail.gs`. **Preview safely first** via **Email → Test team recap
  (to me)** and **Test manager recap (to me)** (send-to-self) — ideally forward one to an
  Outlook account to confirm the brand band — *before* any real team/Stuart send. Triggers
  and schema unchanged.

## v1.15 (2026-06-30) — design pass #4–6 (present mode · token scales · honest sparklines)
Second wave of [`DESIGN-ROADMAP.md`](./DESIGN-ROADMAP.md) (#4 Present/Room mode, #5 token
*scales* only, #6 honest sparklines). Files: `L10Css.html`, `L10Js.html`, `L10Index.html`,
`L10Setup.gs` — **no schema change, no Setup/repair**; the only server change is `doGet`/
`l10OpenDashboard`, so a **web-app redeploy** is needed for Present to work.
- **#4 Present / Room mode.** A **⛶ Present** button on the in-meeting timerbar. From the
  embedded Sheets modal it pops the app out into its own standalone web-app tab (full-screen
  is blocked inside the cross-origin Sheets iframe); in that tab it calls `requestFullscreen()`
  and toggles a `body.present` class (driven by a `fullscreenchange` listener, so Esc/F11 exit
  cleanly). Under `body.present`: header/nav hide, the timer becomes a 96–120px hero with a
  **non-color over-time pulse** (scale + ring, not red alone), the segment rail / metrics
  cells / Solve title scale up, and metrics **caveats render inline** instead of behind the
  hover ⓘ. `L10Setup.gs` `doGet` now templates the deployed web-app URL into the page
  (`ScriptApp.getService().getUrl()`, try/caught → '' in the modal); `l10OpenDashboard` sets it
  blank. **Jira-safe:** presentation-only — no to-do/Status write path, columns, or the Jira
  submenu touched.
- **#5 token scales (additive half only).** Added `--space-1..8` (4px base), a `--text-1..8`
  ramp that **snapped every `9.5/10.5/11.5/12.5/13.5/14.5` half-pixel font size to an integer**
  (killing the jitter), a `--radius-sm/md/lg/pill` scale (clean 8/10/12 swapped to tokens), and
  `--z-header/overlay/notify` + `--dur-fast/base/slow` + `--ease` constants. CSS-only plus four
  cosmetic inline sizes in `L10Js`. **Deferred:** the `innerHTML`→render-helper refactor + chip
  consolidation (the risky #5 half — left for a careful incremental pass).
- **#6 honest sparklines.** Rewrote `sparkline()` so the y-axis spans the data **union the
  goal value(s)** (a 2% wobble and a 200% blowout no longer fill the same box), draws a dashed
  **goal line** (a band for `between`), tints the line/area/dot by the metric's `ruleCheck`
  status via `--good`/`--bad` tokens (the hardcoded `#0a58c4` is gone), puts a filled dot on
  the latest point, and renders null weeks as **gaps** on a fixed per-week x-scale. History now
  draws the `RATING_BAR(8)` and `TODO_DONE_TARGET(90%)` reference lines that were in config but
  never plotted. Verified by `node --check` + sparkline logic asserts (gaps, goal-in-domain,
  band, status color, no hardcoded blue).
- **Upgrade:** re-paste `L10Css.html`, `L10Js.html`, `L10Index.html`, `L10Setup.gs` → reload →
  Deploy → Manage deployments → ✏️ → New version (the web-app redeploy is what makes Present's
  pop-out URL + the templated `doGet` live). No Setup/repair, no trigger/schema change.

## v1.14 (2026-06-30) — design pass #1–3 from the corporation-grade roadmap
First wave of [`DESIGN-ROADMAP.md`](./DESIGN-ROADMAP.md) (#1 one token source, #2 focus
ring + keyboard, #3 undo + Wrap-up confirm). `L10Css.html` + `L10Js.html` +
`L10Guide.html` + `L10Mail.gs` (and the byte-identical
[`../../processes/l10-new-member-guide.html`](../../processes/l10-new-member-guide.html)) —
**client + email + guide only; no `L10Code.gs`/`L10Setup.gs` change, no schema change, no
Setup/repair.**
- **#1 One palette across app, guide & email.** Brady blue is now `#0a58c4` everywhere
  (it was absent from the email, which used `#043f8d`); the guide's and email's drifted
  ink/line/green/red/amber were reconciled to the app's token values to the digit. `--good`
  aligned to `#15803d` so on-track green is one value. The app's `:root` is the single
  source; the guide `:root` and the email's `L10_MAIL` constants mirror its values.
- **#2 Keyboard + focus.** One global `:focus-visible` ring (`--ring` token) on every
  control; `button:active` press state. The click-only milestone timeline is now
  keyboard-operable — the dot is a `role=button` toggle, the ✎/✕ glyphs are focusable
  buttons (hidden via opacity, not visibility, so they stay tabbable), and a global
  Enter/Space delegate activates any custom `role=button`. `aria-pressed` on the
  attendee/owner chips.
- **#3 Undo + confirm.** `notify()` takes an optional `{fn,label}` and renders an **Undo**
  button (toast lingers 8s); wired to to-do done, priority on/off-track, milestone toggle,
  issue kill/park, and reset-votes (each reverses via the existing server fns). The
  irreversible **Wrap-up** now two-click-arms with a pre-flight summary (new to-dos · avg
  rating · recap-empty warning) — same armed pattern as Discard. **Jira-safe:** undo still
  persists `Status` (the sync's trigger); the to-do render keeps the appended `Jira Key`/
  `Jira Done` columns; the menu is untouched.
- **Upgrade:** re-paste `L10Css.html`, `L10Js.html`, `L10Guide.html`, `L10Mail.gs` →
  Deploy → Manage deployments → ✏️ → New version (for the web-app client). No Setup/repair,
  no trigger or schema change.

## v1.13 (2026-06-25) — team recap email upgraded to match the manager recap
Alex: "why is [the team recap] so ass compared to what Stuart gets?" The weekly
**team recap** was plain (free-text dump + a 3-item auto-summary) while the
**manager recap** (Stuart's) was a rich styled email. `L10Mail.gs` + `L10Setup.gs`
(server-side — re-paste both, run **Email: install / refresh triggers** not needed;
no schema change):
- **Extracted the manager recap's rich sections into shared builders**
  (`l10MailScorecardHtml_`, `l10MailRocksHtml_`, `l10MailSolvedHtml_`,
  `l10MailOpenTodosHtml_`, `l10MailHeadlinesHtml_`, plus `l10MailRecapHeader_` and the
  badge/onoff/sect helpers). `l10MailStuartHtml_` now composes from them — **output
  unchanged** (same styled metrics table w/ ON/OFF-TRACK pills, priority cards, etc.).
- **The team recap now uses the same builders** — gradient header + BDay/FY chips,
  an optional **Summary** block (the room's free-text recap, if any) on top, then the
  full Metrics / Priorities / What we decided / To-dos / Headlines sections. Removed the
  old `l10MailRecapAuto_`.
- **New safe preview:** `l10TestRecap` / menu **Email → Test team recap (to me)** sends
  the team recap to Alex only (mirrors the existing manager-recap test) so the layout
  can be checked without emailing the whole team.
- **Upgrade:** re-paste `L10Mail.gs` + `L10Setup.gs`, reload (the menu picks up the new
  item). Triggers/schema unchanged.

## v1.12 (2026-06-25) — leaner metrics: caveats → hover ⓘ, prominent owner
Alex: the metrics rows had a wall of caveat text under every metric — "lean it
out … and make the person responsible more prominent." `L10Js.html` + `L10Css.html`
(client-only — **no schema change, no Setup/repair**; re-paste both files + redeploy
the web app):
- **Caveat off the row, onto a hover ⓘ.** Both metrics renders (the 13-week grid
  `renderScorecard` *and* the in-huddle `captureGrid`) drop the inline `.caveat`
  block; a small `ⓘ` (`caveatTip`, `title=` tooltip, only when a caveat exists)
  carries it on hover so the data-quality warnings aren't lost. Page-sub updated to
  "Hover the ⓘ for a metric's caveat."
- **Owner promoted to a pill** (`whoChip`: bigger 26px avatar + bold name on a light
  `--bg` pill). In the grid it sits on its own line under the metric name (was a tiny
  muted "· CJ"); in the capture grid it fills the Owner column. `who()` is unchanged,
  so priorities/to-dos keep their lighter style.
- **Metric names are sheet content, not changed in code** — to shorten them (e.g.
  "Budget — Brady (US+CA)") edit the `Metric` column in `L10_Scorecard` directly; the
  render just prints whatever's there.
- **Upgrade:** re-paste `L10Js.html` + `L10Css.html` → Deploy → Manage deployments →
  ✏️ → New version. (In-sheet menu already runs latest.)

## v1.11 (2026-06-24) — to-do adds/completions post to the team chat
> **✅ Live — webhook set, deployed, and confirmed working by Alex 2026-06-24.**

Alex: "whenever someone checks off a To-Do or adds a To-Do I'd like a chat message
in *Paid Team & Stuart* — 'Momentum Huddle To-Do - Complete - Name - Task'." Done with a Google
Chat **incoming webhook** posted server-side from the existing to-do functions — no
new tab, no new service, no credentials in code. `L10Code.gs` + `L10Setup.gs`:
- **How it posts:** a new `l10NotifyChat_(text)` does a fire-and-forget
  `UrlFetchApp` POST of `{text}` to the webhook URL. It **never throws** (a chat
  hiccup must not block the sheet write) and the message text names nothing about
  how it's generated. The URL is read from **`CHAT_WEBHOOK_URL` in `L10_Config`**,
  or the **`L10_CHAT_WEBHOOK_URL` script property** (which wins). **Blank = off** —
  the feature is opt-in and dormant until Alex pastes a webhook URL.
- **Three hook points** (all already the only paths to create/complete a to-do):
  `l10_addTodo` fires `📝 *Momentum Huddle To-Do - Added* - {Owner} - {Task}  _(due …)_`;
  `l10_setTodoStatus` fires `✅ *Momentum Huddle To-Do - Complete* - {Owner} - {Task}` **only on
  the OPEN→DONE transition** (re-confirming an already-DONE row, or un-checking back
  to OPEN, stays silent — it reads the row first to know the prior status and to get
  the Owner/Task for the line). `{Owner}` is the to-do's owner (the deployed web app
  runs as Alex, so *who clicked* isn't knowable — the accountable owner is the right
  name); blank owner → "Unassigned".
- **Multi-assign sends ONE grouped line, not N pings:** `l10_addTodoMulti` (the
  module's New-to-do card, even for one owner) suppresses the per-row pings
  (`_silent`) and posts a single `… - Scott, CJ, Courtney - {Task}` line. Solve-spawned
  to-dos and email-ingested to-dos go through `l10_addTodo` and each
  announce individually (each is a discrete new commitment).
- **Set it / test it:** new **Momentum Huddle → Chat** submenu — **Set to-do webhook
  URL…** (prompts, writes `CHAT_WEBHOOK_URL`) and **Send test message** (posts a
  sample line so Alex can confirm it lands in the right space). Menu wrappers live in
  `L10Setup.gs` so they don't depend on the optional `L10Mail.gs`.
- **One-time setup (Alex):** in the *Paid Team & Stuart* space → **Apps &
  integrations → Webhooks → Add** (name it e.g. "Momentum Huddle To-Do Bot"), copy the URL, then
  **Momentum Huddle → Chat → Set to-do webhook URL…** and paste it. (Incoming webhooks are
  a Google **Workspace** feature — this works on the `@bradycorp.com` space, not a
  consumer Gmail.) Webhooks post under their own configured name/avatar, not as the
  person who acted.
- **Upgrade:** re-paste `L10Code.gs` + `L10Setup.gs`; run **Setup / repair tabs**
  once to seed the (blank) `CHAT_WEBHOOK_URL` config row *(optional — the Chat menu
  setter also creates it)*; then Deploy → Manage deployments → ✏️ → New version so the
  deployed web app's server calls pick up the hooks (the in-sheet menu already runs
  latest). **No schema change.** Does **not** cover marking a to-do DONE by hand-
  editing the `L10_Todos` Status cell in the tab (no `onEdit` watcher) — only the app
  actions and email-ingested adds; an optional edit-watcher can be added if wanted.

## v1.10 (2026-06-16) — assign a to-do to several people at once
Alex: "update the To-Do's section so there's an option to easily select/check team
members for assignment — if 4 people have a to-do I don't want to rebuild it 4 times."
The **New to-do** card's single owner dropdown is now a multi-select chip row (same
tap-to-toggle pattern as the "who's here?" attendee picker — solid blue + ✓ when on).
Tap any number of people, hit **Add**, and one to-do is created **per person** in a
single action. `L10Code.gs` + `L10Js.html` + `L10Css.html` — **no schema change, no
Setup/repair run** (client + one new server function; web-app redeploy needed):
- **Why N rows, not one row with N owners:** To-dos have a single accountable
  owner, the To-dos page groups by `Owner`, and the Monday heads-up email filters
  per person — so fanning out keeps the per-person lists, the team done-%, and the
  emails all correct. A single row holding `"A, B, C"` in Owner would break all three.
- New server fn **`l10_addTodoMulti`** loops the existing `l10_addTodo` once per
  selected owner (so id minting + the next-Monday due default stay in one place) and
  returns the created items. The single-owner `l10_addTodo` is **unchanged**, so the
  Solve Decide panel and the email reply-ingest path keep working as-is.
- Applies on **both** the standalone **To-dos** page and the in-meeting **To-do list**
  segment — both render the same card and `wireSegment` delegates to `wireShared`, so
  the one handler covers both.
- The Solve **Decide** panel still takes one owner per to-do row (it already supports
  multiple rows for distinct actions) — left unchanged on purpose.
- **Upgrade:** re-paste `L10Code.gs`, `L10Js.html`, `L10Css.html`, then Deploy →
  Manage deployments → ✏️ → New version. No Setup/repair tabs run needed.

## v1.9 (2026-06-16) — opening the app no longer auto-starts the huddle
Alex: "the Momentum Huddle session starts automatically even when I just want to pop in and
make some updates to to-dos … can we have a start button for actual meetings? I
swear a previous version had that and then it disappeared." Root cause (in the
code since v1, surfaced once a huddle got left OPEN): `renderHuddle()` dropped
straight into the timed in-progress view whenever **any** meeting row was
`Status=OPEN`, and the start screen only showed when there was *no* open meeting.
A previous-day OPEN meeting is auto-closed only *inside* `l10_startMeeting` — which
you reach by pressing Start — so a single not-yet-wrapped-up huddle hid the Start button
permanently and made the meeting "launch by itself" on every open. `L10Js.html` +
`L10Css.html` only — **no schema change, no Setup/repair run** (web-app redeploy
needed since it's client-side):
- **Opening the app always lands on the "Ready to huddle?" start screen.** The
  timed meeting view is entered only after an explicit **Start** or **Resume**
  this session (new `state.inMeeting` flag); a reload returns to the start screen
  even while a meeting row is OPEN. Updating to-dos / priorities / issues from the tabs
  never starts the clock.
- **Resume / discard card** when today's huddle is still open: ▶ Resume picks the
  timed agenda back up (check-in notes already rehydrated on boot); **discard it**
  (two-click arm, calls `l10_cancelMeeting`) clears a stray/test huddle straight
  from the start screen — no more "enter it → ⏭ Wrap-up → discard" dance. A
  **previous-day** open huddle shows a one-line note that it'll be archived when
  you start the next one (unchanged auto-close on Start).
- The start screen clears any stray timer (`clearInterval`) so nothing ticks in
  the background; wrap up/discard null out `openMeeting`, so `renderHuddle` resets
  `inMeeting` and self-heals back to the start screen.

## v1.8 (2026-06-15) — the metrics grid auto-seeds the NB negatives metrics
- `L10Setup.gs`: new `l10EnsureScorecardRows_` (called from `l10Setup`) appends two
  managed metrics rows **only if their ID is missing** — `SC-012` *NB negatives added /
  week* (num) and `SC-013` *Negatives — est. annualized $ saved / week* (usd). Both are
  `RANGE` metrics whose `Source Ref` is a live `IMPORTRANGE` of the SQR review sheet's
  `Weekly Negatives Impact!B3`/`!B4`. Idempotent like `l10SeedConfig_`, so it lands on an
  already-populated metrics grid without duplicating or disturbing edits (unlike
  `l10SeedScorecard_`, which only seeds an empty metrics grid).
- **Upgrade:** re-paste `L10Setup.gs`, run **Momentum Huddle → Setup / repair tabs** once
  (adds the two rows), then open `L10_Scorecard`, find the `SC-012`/`SC-013` Source Ref
  cells (col I), and click **Allow access** once each to authorize the IMPORTRANGE. Until
  authorized they show `#REF!` and capture skips them with a loud note (never a wrong
  number). If you had manually added these two rows earlier, delete those first so the
  seeded `SC-012`/`SC-013` aren't duplicated.

## v1.7 (2026-06-15) — reply sweep won't silently drop a reply
- `l10ProcessMailReplies` marked every Gmail message processed *before* the skip
  checks ("mark seen no matter what"), so a message skipped for being
  unattributable (or an owner message without `Re:`) was burned permanently —
  never retried, never confirmed. Reordered so only the heads-up itself and
  *handled* replies get marked; an unattributable message is left for the next
  sweep. Surfaced when Alex self-replied and nothing landed (root cause there:
  the hourly trigger wasn't running — but this bug would mask any real miss).

## v1.6 (2026-06-12, evening) — inline editing on every line item

Alex: "I accidentally put in the wrong date. I know I can go to the separate
tabs and do that but I want to be able to do it in the module." Changes
(`L10Code.gs`, `L10Js.html`, `L10Css.html` — no schema; the v1.4/v1.5
Setup/repair run still covers everything):

- **✎ on every editable line** — to-dos (text/owner/due), priorities
  (title/owner/due), issues (text/raiser/account/category). Clicking flips
  the line into an inline edit row (highlighted blue) with Save / Cancel;
  Enter saves, Esc cancels. One line edits at a time.
- **Milestones edit through the same form they're added with**: ✎ on a
  timeline label prefills the priority's add form and flips its button to Save.
- **Selects never eat data**: an issue's multi-account CSV (e.g. "Brady US,
  Marking") or an ex-roster owner that isn't among the dropdown options is
  prepended as the selected option, so saving an untouched field round-trips
  the stored value instead of silently blanking it.
- Priority edits trigger a refresh afterwards (the fiscal-quarter chip is
  computed server-side from the new due date). Server validates text
  non-empty + date format; blank due is allowed on to-dos/priorities (clears it),
  required on milestones (the timeline places them by date).

## v1.5 (2026-06-12, evening) — Solve in order: Identify → Discuss → Decide

Alex's critique of the v1.2 focus mode: opening an issue led with the four
outcome buttons ("you immediately see buttons that let you say 'eh, let's not
talk about this'"); Identify/Discuss had nowhere to take notes; to-dos were
hostage to hitting Decided. Changes (`L10Setup.gs`, `L10Code.gs`, `L10Js.html`,
`L10Css.html`):

- **The module now runs in order**: ① Identify (the issue owner names the
  real problem — its own notes field) → ② Discuss (notes) → ③ Decide (the
  one-line decision + to-dos). The outcome picker is gone; the coach banner
  and the Ctrl+Enter/dictate hint line are gone (Ctrl+Enter still works in
  the decide field, just unadvertised).
- **Identify/Discuss notes persist**: two new `L10_Issues` columns,
  `Identified` and `Discussed` — appended at the END of the header row so
  existing rows keep their column mapping (Setup/repair adds them; the same
  run v1.4 already requires). Notes save on blur and ride along on every
  outcome (decide/park/kill/hub), so the thinking survives even when the
  issue gets no outcome this huddle.
- **To-dos no longer need a decide**: every to-do row has "＋ Add now" which
  creates it immediately (`Source` = the issue id); already-created to-dos
  list under the rows. Anything still filled in is swept up by "Decided —
  save it" exactly as before. Answer to "does the to-do save if you don't
  hit Decided?" — before: no, it silently died; now: yes, if you hit its
  own Add now.
- **Park / Make-it-a-test / Kill demoted** to a "Didn't decide it?" row below
  the Decide panel — present, but no longer the first thing the room sees.
  Each expands its own controls inline (second click collapses).

## v1.4 (2026-06-12, evening) — priority milestones on a to-scale timeline

Alex's ask: "priorities should have mini milestones … under each priority title …
spread out for the quarter … the dates the milestones fall on are actually
represented in that distance to scale … once the last milestone is done the
priority is done." All five files changed; **one run of Setup / repair tabs is
required** (new `L10_Rock_Milestones` tab: ID, Rock ID, Milestone, Due,
Status, Done At, Created, Notes — `MS-*` ids, OPEN/DONE validation).

- **To-scale timeline under every priority** (huddle Priority review + Priorities page):
  the track spans the priority's life — `Created` → `Due`, or a 90-day window
  when no due date is set (stretched if milestones run past it). A milestone
  7 days into a 90-day priority sits at 7/90 of the width. Start/due date caps,
  elapsed-time fill, and a "today" line ride along.
- **No overlaps, guaranteed**: labels (name + date) lane-pack greedily using
  real rendered pixel widths — close-together milestones stack into extra
  label rows with stems connecting each to its dot; same-day dots get a
  minimum horizontal gap; row height grows to fit the lanes. Re-laid-out on
  window resize and on page switches (hidden pages have no measurable widths).
- **Tick-off in place**: click a dot or label to toggle done (✓ green; open
  blue; past-due red). Completing the **last** open milestone auto-marks the
  priority DONE — server-side, so the sheet agrees — with a "🪨 Last milestone
  done" notification. Reopening a milestone deliberately does NOT reopen the
  priority (that stays a human call on the priority's buttons).
- **Inline add** ("＋ milestone" on the priority's meta line — `window.prompt` is
  blocked in the Sheets iframe, so it's an inline name + date form; Enter
  submits). Delete is a two-click arm (✕ → "delete?") on label hover; the
  `n/m milestones` chip on the meta line goes green at n = m.
- Milestones live in their own sheet rows (not JSON) so Alex can bulk-edit
  them in the tab like everything else. No seeds — priorities start clean and the
  team adds milestones as they plan. A pre-setup workbook (tab missing) reads
  as zero milestones and the add API says to run Setup / repair tabs.

## v1.3 (2026-06-12, evening) — capture follows re-pointed Source Refs

Alex's bug report: all five RANGE metrics failed capture with
`could not read 1.089606214614685 — re-point Source Ref`, and the hub tiles
showed 7·6 while his Source Ref cells said 6·1. `L10Code.gs` only:

- **Formula Source Refs work** (the capture failure's root cause): Alex had
  re-entered the refs as live formulas (`='Financial Dashboard v2'!H7`), so
  `getValues()` handed the server the computed *number* (1.0896…) instead of a
  reference string. Capture now reads the Source Ref column's formulas and
  display text separately: a formula cell's own displayed value IS the metric
  value; plain text still resolves as a reference. A typed constant, a formula
  error, or an empty cell fails loudly with a note saying exactly which shape
  the cell is in.
- **HUB metrics honor a filled Source Ref** as an override (formula or
  reference) — blank keeps the auto-count from the hub. An unresolvable
  override falls back to the hub count and says so in the capture notes.
- **The 7·6 vs 6·1 mismatch itself was not a bug** — verified against the live
  hub: 7 live (incl. 3 junk test rows) and 6 ENDED with no Decision logged.
  See "Experiment Hub hygiene" in the open threads above.

## v1.2 (2026-06-12, later) — live-testing iteration with Alex (PRs #77–81)

- **Web-app deploy fix** (#77): `l10BuildMenu` try/catch-wrapped — a stray
  top-level call had crashed `doGet` (`getUi()` is illegal in web-app context).
- **Auto-capture root cause** (#77 partial, #80 final): Sheets **strips a
  leading apostrophe** from stored cell text, so the seeded
  `'Financial Dashboard v2'!H7` refs were stored broken. `l10PullRange_` now
  strips apostrophes and resolves the sheet name itself; seeds use the unquoted
  form. Existing cells work unedited.
- **Top-right notification stack** (#80): green "✓ Successfully …" on every
  confirmed server write (optimistic actions confirm on ack), amber validation,
  red errors. Replaces the bottom toast.
- **Scribe QoL** (#78): multi to-do rows per decide, snippet chips, autofocus +
  autosize + Ctrl+Enter, OS-dictation hint.
- **Wrap-up affordances** (#79): ⏭ Wrap-up jump button on every segment,
  two-click "discard this huddle" (status `CANCELLED` — hidden from History and
  the open-meeting check), rail hover.
- **Solve focus mode** (#81): "Solve →" opens a full-screen single-issue module —
  coach line (talk first), then an explicit outcome picker (Decide / Park to a
  1:1 / Make it a test / Kill), each path showing only its own controls; the
  Decide panel labels where to-dos save. Replaced the everything-at-once inline
  panel after Alex's six-point critique.
- Metrics: send-to-issue button on **every** metric row (accented when
  off-track), not just off-track rows.

## v1.1 (2026-06-12) — fix pass after Alex's first live session + full code review

User-reported: priority buttons/"send to issue" looked dead · Kill dead-or-slow ·
hard-to-read text. Review found 10 issues; all fixed:

- **Every server call now surfaces errors** (19 previously-silent failure paths
  → error toasts; Start/Wrap-up buttons re-enable on failure instead of
  bricking) and a **spinning "saving…" chip** shows whenever a call is in flight.
- **Status changes are instant** (optimistic UI for priority/to-do status, kill,
  park, decide, reopen, votes, cascade) and **hub counts are cached 5 min** —
  the cross-spreadsheet fetch no longer rides on every click. Wrap-up went
  from ~20 sheet operations to 3.
- **"Send to Experiment Hub ideas" actually works now** — `window.prompt()` is
  blocked inside the Sheets iframe, so the hypothesis is an inline field.
- **To-do done-% math fixed** (Date cells were being compared as strings —
  the % was pinned ~100% and carry-over counts never incremented); wrap-up
  now validates the meeting row before any side effects.
- **Stale meetings can't hijack Monday**: an OPEN meeting from a previous day
  is auto-closed (`[auto-closed — never wrapped up]`) and a same-day resume
  updates the attendee list; check-in notes rehydrate after a reload instead of
  being wiped and overwritten.
- **Timezone correctness**: client uses local dates (was UTC — evening huddles
  misfiled to-dos and dropped them from the recap); server formats everything
  in the *spreadsheet's* timezone (was script TZ — could split week keys).
- **Capture is forgiving**: manual entries accept `95%` / `$1,234` / `1,234`,
  and anything unparseable warns instead of vanishing; a stray date-typed cell
  in the data tab no longer bricks the whole app load.
- **Contrast pass** (the screenshot-3 fix): small gray text darkened to ≥4.5:1,
  caveats bumped to the safety tier, selected attendee chips are now solid blue
  with a ✓, gray mini-buttons no longer styled like disabled buttons, events
  strip text enlarged.
- Misc: "Finish" no-op button removed (rail + Wrap-up are the exits), typed
  Decide resolutions survive re-renders (drafts), copy-to-clipboard never claims
  success on failure, ID minting survives >999 rows, concurrent captures can't
  overwrite each other, setup repairs narrow sheets.

**Upgrading an existing install:** replace the contents of all five files in
the Apps Script editor with these versions and save. **v1.4 adds a tab and
v1.5 adds two `L10_Issues` columns**, so run **Momentum Huddle → Setup / repair
tabs** once after pasting (it creates `L10_Rock_Milestones`, appends
`Identified`/`Discussed` to the issues header row, and leaves every existing
tab's data untouched — setup is repair-safe). If you deployed a web app, also
Deploy → Manage deployments → ✏️ → New version, or the bookmarked URL keeps
serving the old code (the in-sheet menu always runs the latest saved code).
