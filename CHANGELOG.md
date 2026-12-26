# VTR board changes, in plain English

Rule for future agents (Roman, Dec 16, 2026): commit subjects are simple,
searchable plain English, what Roman would type to look it up. Example:
"Make board faster on bad wifi and old computers". No jargon or file names
in the subject. Technical detail, tests and rollback go in the body.
Never rewrite old history for wording. Add it here instead.

How to roll back to any version below: the code is one page plus pictures.
Restore that commit's index.html (and assets if listed) to main in a new
commit, never force push. The named backup branch
backup-2026-12-16-pre-chaos-perf is the exact live board before the
Dec 16 evening speed work (commit d1aacf8). To use it, copy index.html
from that branch to main and commit "Go back to the board before the
speed changes".

## Dec 26, 2026
- Keep showing the last day with deals when today is empty (Roman, Dec 26, 2026). Rankings, Team Race, AP tiles and daily panels show the most recent actual sales day, clearly labeled Last active day with its date, skipping holidays and weekends. Old deals never celebrate as new, actual today/week/month totals do not change, explicit Month/Week/date picks stay, Dec 27 month default stays, and the first real deal today switches back to today. Team Hangout QR held: the published ballot is a separate data copy, so the coming-soon sign stays until a final URL is confirmed. Rollback is commit ce5391d.
- Fix the board on phones and TVs, make celebrations loop smoothly and faces sharper, and replace Secret Santa with a team hangout vote sign (Roman, Dec 26, 2026). Faster object opening, seamless looping scenes for all 20 themes, sharper photos, expired Christmas falls back to New Year's while a deliberately picked theme stays, Dec 28 daily board returns on its own, Team Hangout shows Vote coming soon with no link or QR yet. Numbers and producer unchanged. Rollback is the prior commit 2294a1a / Netlify deploy 6b2f53b8854228351b6d9782, older rollback de1f7e6 / 6b2ef9ea62d2241fb3f43a11.
- Make deal celebrations drop in with funny sales lines and show notes as written (Roman, Dec 25-26, 2026). All 20 themes including Karate Dojo, object drops then dangles, animation stays inside the name and AP panel, portrait on the right, rotating life insurance quips, long team notes shown as written in a bounded box, faster wake-up when a deal posts with normal polling as fallback. Numbers unchanged. Rollback Netlify deploy 6b2ef9ea62d2241fb3f43a11 and branch backup-2026-12-25-pre-celebration-cinema.

## Dec 25, 2026
- Add Gold & Black theme to the board (Roman, Dec 25, 2026). New permanent selectable theme, matte black with champagne gold foil, thin gold rules and matching celebration. Existing themes, data and holiday month logic unchanged. Rollback branch backup-2026-12-25-pre-gold-black.

## Dec 24, 2026
- Tap the big month number to play the celebration (Roman, Dec 24,
  2026). The gold month to date pill is now a glowing button that
  says Tap to celebrate and replays the month celebration with the
  exact posted AP in split-flap digits and the posted deal count,
  clearly labeled month to date on every screen, never a fake sale.
  Producer amounts tap into their own celebration as before, with
  clearer labels. The celebration got burgundy and plum bokeh, a
  gold light sweep and a refined burst. Numbers unchanged. Rollback
  branch backup-2026-12-24-pre-celebration-tap.
- Keep the Christmas month board from being switched away by an
  old shared screen setting (Dot cross-review, Dec 24, 2026). A
  theme or volume change on another screen no longer reapplies a
  stale screen value, a real tap on another screen still moves
  every screen, an explicit link choice wins, and a leftover
  holiday Month never overrides the Monday daily board. The full
  Month count now reads posted deals. Numbers unchanged.
- Show month to date numbers for everyone over the Christmas
  break (Roman, Dec 24, 2026). A fresh load opens on the December
  month to date ranking Dec 24-27 Eastern, Sunday included, with
  every ranked producer in the list. Mon Dec 28 Eastern the normal
  daily board returns on its own. Tapping Board, Team Race, Calls,
  Yesterday or Month always wins, and a Month button joins the
  switcher. Numbers and data definitions unchanged.
- Stop the bottom bar covering the ticker and music panel on
  shorter screens (Dot QA, Dec 24, 2026). The sound dock now sits
  in its own reserved band under the past-day row, the music panel
  opens above the switcher and ticker with its own scroll, and
  phone and portrait reserve room so the ticker scrolls clear.
  Calls from a prior day now say the date, like Calls Taken
  Dec 23, instead of Calls Taken Today. Counts unchanged.
- Say no deals yet today instead of connecting forever when the
  board is live and synced but today is still empty (Dot QA,
  Dec 24, 2026). The error message for a real connection failure
  is unchanged.
- Fix the board on phones, add Aurora and Emerald Onyx themes, and
  make every theme richer with less lag (Roman, Dec 24, 2026). Phone
  stats are now Office Today full width with the other four in 2x2
  tiles, QR tiles sit in one compact row, the podium stacks with full
  amounts and long names wrap, team lanes no longer squeeze off a
  320px screen, and every phone control is at least 48px. Aurora
  (navy, teal and violet ribbons) and Emerald Onyx (emerald and warm
  gilt) join the picker; Christmas, Thanksgiving and Olympus got
  painted canvas backgrounds like the other themes, muted text got
  stronger contrast, and the celebration AP tiles are now burgundy
  split-flap tiles with a gold frame. Lag: backdrop blur removed from
  the phone dock, music panel, toast and celebration, and small
  screen particle caps lowered (particles 320 to 220, stars 90 to
  64) on the existing single 30fps canvas. Rollback: restore
  index.html from backup branch backup-2026-12-24-pre-mobile-themes
  in a new commit.

## Dec 23, 2026
- Unassigned is not a team card anymore (Roman, Dec 23, 2026). Agents
  with no team no longer rank in the team race. They show as one
  small line at the bottom of the race with names, AP and deals, and
  their deals still count in every total and on the producer boards.
  Rollback: restore index.html from backup branch
  backup-2026-12-23-pre-unassigned-line in a new commit.

## Dec 22, 2026
- Fix Olympus theme header squeezed under the top cards and polish all
  themes (Roman, Dec 22, 2026). Olympus hid the lights and bell lane,
  both grid rows on the TV layout, so the header collapsed to 22px and
  the hero cards covered the title, clock and QR labels. Olympus now
  gets grid rows matching its visible pieces, plus the bell-lane space
  back so the music buttons stop covering the switcher hint, and a
  darker title gradient. Street phone motto no longer tilts into its
  own edges. All 16 themes screenshot-checked desktop and phone before
  and after; numbers unchanged. Rollback: restore index.html from
  commit 814b3bb in a new commit.

## Dec 21, 2026
- Add Olympus theme to the board (Roman, Dec 21, 2026). New theme in
  the picker, first in the list: white marble, gold foil, deep navy
  angular panels, halftone corners, temple and laurel touches, VTR
  branding only. Sale takeover is faster and smoother in Olympus:
  card in 380ms on a spring curve, copy stagger in 40ms steps, flip
  digits 420ms, transform and opacity only. Numbers, music, Secret
  Santa, photos and past days untouched. Rollback: restore
  index.html.bak-20261221-pre-olympus in a new commit, or pick any
  other theme in the picker.
- Give Saint Imperial a logo and redo the Money Team logo (Roman,
  Dec 21, 2026). Saint Imperial gets a badass orange and gold coin
  crest: imperial crown under a glowing halo, sunburst, laurel, and
  an SI shield. The Money Team's flat coin is replaced with a gold
  bull with glowing green eyes, a dollar sign on its forehead, coin
  stacks and cash, green and gold to match the team. Both match the
  other team crests and stay readable at small size. Rollback:
  restore the previous money-team picture and index.html in a new
  commit; the old Money Team logo is backed up in
  backups-20261221-1815-pre-saint-money-logos.
- Take VTR out of the team race (Roman, Dec 21, 2026). We are all
  VTR, so VTR is not a sub-team anymore. Anyone with no sub-team now
  counts under Roman Empire, and Patrick Page and Selena show under
  Saint Imperial, the team on their own sale posts. Board totals did
  not change, only which team each deal counts for.
- Take the Weekend tab back off (Roman, Dec 21, 2026). The combined
  Saturday plus Sunday tab added this morning is removed again at
  Roman's word. Saturday and Sunday stay separate days on the board,
  same as before the tab existed.
- Make the Past day link easier to see (Roman, Dec 21, 2026). The
  quiet corner link was too dim to find, so it is now full strength
  text with a small calendar mark, still a plain text link under
  the ticker, still not a button in the main row.
- Make the Past day picker quiet (Roman, Dec 21, 2026). The big
  "Past day" pill next to Board, Team Race, Calls and Yesterday is
  gone. In its place is a small "Past day" text link in the corner
  under the ticker, dimmer and smaller than the main buttons. Tap
  it and the date box opens right there; pick a day and the same
  past-day view opens as before, and "Back to live" closes the
  date box again. Nothing else changed: same day.json numbers,
  same history view, still a personal view that never moves the
  office TV.
- Look back at any past day on the board (Jeanne, Dec 21, 2026).
  A "Past day" date picker now sits with the Board, Team Race,
  Calls and Yesterday buttons. Pick a day and the board shows that
  day the way it ended: the date, total deals and AP, the ranked
  agents, and every deal one by one (agent, AP, carrier, time) so
  the deals posted in the group chat can be checked against the
  board one by one. "Back to live" returns to the live board.
  Picking a day is a personal view only: it never moves the office
  TV or anyone else's screen. The numbers come from a new service
  route, GET /public-board/day.json?date=YYYY-MM-DD, built from the
  same WhatsApp deal posts and the same totals and ranking code as
  board.json, so a past day can never disagree with the live board.
  Bad dates (garbage, future, before Sep 1, 2026) get one clean
  error; a real day with no posts shows zero deals. The shared
  merge, totals, ranking and sale-shaping code moved out of the
  board builder into shared helpers; board.json output is byte for
  byte the same as before (dataVersion 2f916985e52a84cd2a52 before
  and after the restart). Verified live Dec 21, 2026: day.json for
  2026-12-19 matches the board's yesterday block exactly (1 deal,
  $363.60, Roman), 2026-12-18 sums check (32 deals, $50,626.88,
  sales sum equals ranked sum equals totals), and the page renders
  the history view at desktop and 390px widths with no console
  errors. Rollback: restore the previous index.html in a new commit
  for the page; for the service, the mini keeps
  board_service.py.bak-20261221-125438-pre-day-history next to the
  live file.

## Dec 18, 2026
- Fix the board on phones: no more overlapping clock, giant
  floating music bars, or clipped numbers (Roman, Dec 18, 2026,
  10:25 PM, with ten iPhone screenshots). Phone only; desktop and
  TV are untouched. The clock now sits on its own row under the
  title at a size that fits, and the date shows once instead of
  twice. The bottom audio dock is one slim row and the collapsed
  music bar is a thin solid pill right above it (no glass blur on
  the bar; the glass shell was also what showed up as a big empty
  pill on his phone), and the page leaves room at the bottom so
  the last rows always scroll clear. Team celebration crests are
  centered and whole in portrait instead of pinned left with dead
  space beside them. The Calls table headers fit on one line per
  column. The month celebration headline fits one line. The Now
  Playing card now lands above the whole dock stack instead of on
  top of the music bar. Proof screenshots and measurements in
  site/test/mobile-20261218/ (before and after, Halloween, New
  Year, and Carbon themes, 430px and 390px wide, plus a 1920px
  desktop shot confirming no change there). Rollback: restore
  index.html from the previous commit (1184692) in a new commit.
- A Now Playing card slides in when a new song starts
  (Roman, Dec 18, 2026, 7:17 PM). Bottom left, above the
  audio dock: album art (the service cover when there is
  one, else the YouTube thumbnail, else the music note
  tile), the song title and the artist. It holds 7 seconds,
  then fades out on its own, and it never blocks a tap
  (pointer-events none). The trigger is the shared playback
  stamp every screen already syncs on, read on every
  control poll, so the card fires on every screen at the
  same moment, exactly once per song start: no repeats from
  polls, reconnects or refreshes, and a screen that loads
  mid-song only shows it when the song started within the
  last 30 seconds. If a sale or milestone celebration is on
  screen the card waits for it to clear, and gives up once
  the song is 20 seconds old. A manual play or skip counts
  as a start like any other. "Requested by" only prints
  when the queue data actually carries a name; today it
  does not, so the line stays off. One fix found in
  testing: a song adopted from the hub arrives titled
  "Shared song", and the card no longer lets that stub
  title hide the real title from the library. No playback,
  queue, list or hub changes; no music service change.
  Proof: site/test/now-playing-toast-20261218/ (two-client
  suite plus screenshots under New Year and Tron).
  Rollback: restore index.html from the commit before this
  one in a new commit.
- Album art now shows on every song row, not just Up Next
  (Roman, Dec 18, 2026, 6:31 PM). The saved library list and
  both playlist tabs in the board music panel render the same
  34px art tile the queue rows already had: the cover the
  service holds when there is one, else the YouTube thumbnail,
  with the music note tile underneath if an image is missing
  or fails. The art comes from data the page already has (the
  service cover when present, else the song's YouTube id), so
  the music service did not change. On the phone page
  (music.html), a Coming Up row with no cover and no YouTube id
  now gets the same note tile instead of a blank gap; its
  search rows and Coming Up rows already showed covers.
  Proof: site/test/list-art-20261218/ (seeded local services,
  live library and playlist data; every row audited for an art
  tile: library 32 of 32, Christmas 76 of 76, VTR 3 of 3,
  phone page 3 of 3). Rollback: restore index.html and
  music.html from the commit before this one.
- Rotation now includes the Calls screen, auto-rotate is always
  on, Kid's Table names fit, and the rail header can no longer
  push its tabs off the panel. The cycle runs the Board rail
  views (Team Race, Top Closers, Month) at 10 seconds each, then
  the Team Race screen for 10 seconds, then the Calls screen for
  10 seconds, then back to the Board. Auto-rotate re-asserts
  itself on every fresh load, so a saved off never survives a
  reload; the toggle still pauses it for the moment, and scroll
  holds still pause it the same as before. Kid's Table rows now
  stack the name over the amount and go single column at laptop
  widths, so full names fit at every size: before this fix the
  name box measured 37px wide on the TV (one name needed 103px)
  and 0px at laptop and narrow widths, which is why the board
  showed "Chi", "L...", "J...". Santa's Table names were checked
  at the same widths and were never truncated, so Santa's rows
  are untouched. In the rail header the title and the three tabs
  (Team Race, Closers, Month) now keep their space first; the
  gold leader pill takes what is left, the team name shortens
  inside the pill, and the dollar margin always stays whole. The
  same protection covers the Closers header and the Month header
  (the "Top Producers" title and the AP pill stay whole, the
  month name shortens). Tests: rotation two-client suite 15 of
  15 (order Board rail views, Team Race screen, Calls screen,
  back to Board, on both screens, and a client loading with auto
  saved off comes up on), shared-tap suite 12 of 12, and a
  rendered probe at 1920, 1500, 1100, 800 and portrait widths
  showing every Kid's Table name whole and all three rail tabs
  inside the panel. The long universal regression suite was
  started but did not finish inside this session's time budget;
  the checks it completed showed no failures. Proof screenshots
  and probe output: site/test/rotation-kids-header-20261218/.
- Rotation now leaves the Board: after the rail shows Team Race,
  Top Closers and Month (10 seconds each), the whole board rotates
  to the Team Race screen for one interval so the office sees the
  prizes, then comes back to the Board and starts the rail over,
  back and forth. The screen switch rides the shared screen state,
  so every screen moves together; the screen that starts the visit
  drives the return and re-syncs every screen's rail to the first
  view on the way back. A manual screen tap cancels a pending
  return, a celebration or a hand on the rail pauses the cycle as
  before, and the auto-rotate toggle still freezes everything.
  Multi-deal celebrations no longer crop faces: the batch photo
  boxes are wide or tall slivers and used a cover fit, which
  sliced the sides or tops off people's photos. Batch blocks now
  use the hero treatment, a blurred copy of the photo filling the
  box with the whole photo contain-fit in front, so every face in
  a multi-deal post is fully visible. Single celebrations are
  unchanged. Two-client rotation test 10/10, previous shared-tap
  suite 12/12, batch proof shots in
  site/test/rotate-multideal-20261218/.
- Roos's photo shows up, the no-photo shield fits whole, Santa's
  Table breathes on laptops, team logos are sharp, the Month to
  date total throws its own golden celebration, and every tap
  fires on every screen. From Roman's 4:12 PM screenshot and his
  notes after it. Roos: his WhatsApp sale posts say "Roosens
  Sainval" but the roster only had "Roos", so his approved photo
  never matched and the board showed the logo; the roster entry is
  now "Roosens Sainval" with "Roos" kept as an alias, and his photo
  joined the page's local photo set. The shield fallback: the "full
  size" pass used a cover fit, which cropped the shield into giant
  cut-off letters; fallbacks now use a tight-cropped shield asset
  shown whole, big in the hero over a blurred shield backdrop and
  whole inside the avatar circles, real photos untouched. Santa's
  Table at laptop widths (about 1500px): the table split now gives
  the Top 10 about two thirds of the panel and the dense rows run
  taller with 40-unit faces instead of 33 (faces measured 24px
  before, about 30px after, all 10 rows still visible); the 1920
  TV layout is byte-for-byte the same rules as before. Team logos:
  the crest files embedded 512px copies of the 1600px masters, soft
  at celebration size; they now embed 1024px copies of the same
  masters (the VTR logo's own master is 577x633, embedded at
  933x1024), measured two to three times sharper at the biggest
  size the board shows them. Month celebration: tapping the Month
  to date total fires the golden milestone treatment pushed
  harder, rotating light rays, a faster gloss sweep, gold confetti
  and 72 sparks, showing the live month AP and deal count, and it
  rides the hub so it fires on every screen at once. Every
  tappable fires everywhere (Roman, 4:20 PM: "everything tappable
  should fire on everyone screen at once when anyone taps"): the
  rail tabs, the auto-rotate toggle and the music panel list tabs
  joined the shared state, and closing a celebration on one
  screen now closes it on all of them. Two things stay per-screen
  on purpose: opening the theme menu (the pick itself is shared;
  the menu is just the picker) and the QR codes, which leave the
  board for the music, photo and Secret Santa pages.
- Everything on the board is shared now, and the small logo pics are
  full size. Roman: "why cant all of it be a shared state?
  everything." and "get rid of the small VTR profile pics. it
  should be full." The mini hub is now the single source of truth
  for every interactive thing on the board: theme, screen, player
  panel, sound, music mute and volume, the song itself (which song,
  playing or paused, and where it is, so every screen sits within a
  couple of seconds of the others), the agent card you open by
  tapping a face (it opens on every screen at the same moment, and
  closing it anywhere closes it everywhere), and the scroll
  position, shared as a fraction of the page so different size
  screens land at the same spot. Each screen only ever sends the
  one thing its own tap changed, so screens cannot overwrite each
  other with stale settings anymore. What stays per screen: its
  size and layout, the one tap a browser demands before it will
  make sound, and photo loading. Tapping an agent now travels as a
  hub event (agent-tap, team-tap, celebrate-close) plus the open
  card in the shared state. Also in this pass: the no-photo
  fallback is the shield picture filling its whole frame or circle
  edge to edge (heroes and list avatars alike; real photos
  untouched), and Santa's Table got real breathing room: taller
  rows, bigger faces, names that end with ... instead of pushing
  into the money, and a bigger share of the row than the Kid's
  Table when the Kid's Table is nearly empty. Two-client test
  suite: 42 checks green, photos on mobile 7 green. Board service
  gained the card, playback and scroll fields with strict
  cleaning; old saved hub state loads unchanged underneath them.
- Photo upload page: you can zoom all the way out now. Roman:
  "the zoom sucks in pic select. cant fully zoom out." The old
  cropper could only ever show a square cut from the photo's
  short side, so the ends of a wide or tall picture were
  unreachable. Now the bottom of the zoom range fits the WHOLE
  photo inside the frame with dark bars on the short side
  (letterbox), and the top of the range is the same tightest
  crop as before. The slider's top end now moves with the
  photo's shape (533 for a 16:9 picture, 300 for a square one).
  Pinch to zoom and the mouse wheel work too, zooming around
  your fingers or cursor, and dragging still pans, with the
  frame kept inside the photo whenever the photo covers it.
  The preview and the sent file are drawn by one shared
  painter now, so the picture Roman gets is exactly the one
  you framed, letterbox included. Tests:
  site/test/photo-zoom-20261218/ (26 checks: wide and tall
  marked photos at full zoom-out, mid zoom, drag, wheel,
  pinch, pan clamping, and a submit that pixel-matches the
  preview). Rollback: restore photo.html from the commit
  before this one, or copy site/photo.html.bak-20261218-pre-zoom-fit.
- Every theme is see-through like Halloween now. Roman: most
  themes were opaque tiles hiding their own backgrounds, and
  Halloween is the one that looks right. Measured Halloween's
  tile recipe (main panels about half tint, the big arena a
  touch clearer, Santa's Table and the Kid's Table clearer
  still, cards about four fifths tint so faces and numbers stay
  readable, the totals strip at .62/.68) and applied the same
  levels to the other fourteen themes, each keeping its own
  colors, borders and glows. Christmas got the same treatment in
  its original board rules, since it is the one theme that does
  not use the shared palette. Faint sheen highlights that were
  never tile bases (a whisper of white or gold at the top of a
  few gradients) were left exactly as they were, and AP TV's
  white tint overlays stay a tint system. Halloween itself is
  byte for byte untouched, the hero face treatment is untouched,
  and the phone layout keeps its more solid panels for small
  screen readability. Proof shots at TV size in
  site/test/transparency-20261218/ (New Year's, Tron, Empire,
  Christmas, plus Halloween for comparison). Theme-life suite:
  no new failures against the pre-change backup (the engine
  particle checks flake the same way on the old page in
  headless, and the two glass checks and the Lite check were
  already failing there). Universal suite still 27/27.
  Backup: site/index.html.bak-20261218-pre-transparency.
- Stop one screen from muting every other screen. Shared audio
  (sound on/off, music mute, music volume) now reaches the shared
  control hub only from a tap on the Sound button, the Music
  button, or the volume slider. A song pick still unmutes the
  board it was picked for, but no longer tells every other screen
  to unmute, and nothing about loading the page, switching theme
  or screen, or opening the player carries a screen's own audio
  settings into the hub. On load the hub wins: a screen that opens
  with an old saved Music off takes the hub's audio state instead
  of the other way around. On the service side, a write now only
  ever changes the fields it names (it always merged that way for
  the normal shape, and the flat shape works now too), and an
  empty write changes nothing and no longer pretends to be a real
  one. Universal suite 27/27 including the new stomp checks.
  Backups: site/index.html.bak-20261218-pre-stomp-fix,
  service/board_service.py.bak-20261218-pre-stomp-fix.
- One board, controlled from anywhere, music only. Casting is
  gone completely: no Cast button, no cast receiver mode, every
  screen just opens the board link in its own browser. The music
  player is audio only now, the video is never visible and takes
  up no space in the panel, which opens straight onto the QR card
  and the queue. The Skip Ad and TV volume buttons are gone
  (YouTube Premium kills the ads, and the TV buttons were never
  paired). There is no Lite version anymore, every screen gets
  the full effects; the TV lag fight is removing load, not
  effects, and Top 5 photos load from the board's own site files
  first so the TV browser no longer needs the mini link for
  faces. New defaults on a fresh screen: music on, sound on,
  queue minimized, and the saved songs play on shuffle instead
  of starting on the same song every time (new requests still
  play next, in order). Universal control: theme, screen, sound,
  music mute and volume, player open state, and celebration
  replays are shared through the mini board service, so a tap on
  any screen changes every screen. Board service on the mini
  gained the /control state and a CORS preflight fix (a hand-set
  If-None-Match header was silently killing the control poll
  after its first success). Backups:
  site/index.html.bak-20261218-pre-universal,
  site/music.html.bak-20261218-pre-universal,
  service/board_service.py.bak-20261218-pre-universal (also on
  the mini). Rollback: restore the previous commit's index.html
  and music.html in a new commit and put the service backup back
  on the mini.
- The top face on the board no longer blows up into a giant
  cropped close-up. When only one or two people are on the board
  the Top 5 card stretches wide, and the old cover crop turned a
  tight face photo (Anthony's) into a huge slice of one eye.
  The hero photo now shows whole in front, with the same photo
  blurred and darkened behind it filling the rest of the card,
  on every theme and on phones. No numbers or data changed.
  Commit "Stop the top face on the board from blowing up into a
  giant cropped close-up". Rollback: restore the previous
  commit's index.html in a new commit, or use
  site/index.html.bak-20261218-pre-hero-face-fix locally.
- The music player can skip a YouTube ad on the TV, and the
  player got simpler. A new Skip Ad button on the player (and on
  the phone music page) asks the office music service to press
  YouTube's own Skip button inside the board tab, because the TV
  shows the tab mirrored and cannot be tapped. The press is a
  synthetic click over the browser control channel: it never moves
  the real mouse, raises Chrome, switches tabs or wakes the
  screen, and it only works right after a song starts, while an ad
  could actually be up, so a stray press cannot pause a song. The
  YT Music button is gone, and so is the paste a YouTube link box
  on the player: songs get added by search, the QR page and the
  saved lists, same as before. Queue rows on the player and on
  the phone page now show each song's artwork, the cover the
  service holds or the YouTube thumbnail, with a plain tile when
  a picture is missing or fails to load.

## Dec 17, 2026
- The phone view got fixed, and the music player got a cast
  button. On phones the sound dock was wider than the screen, so
  the Sound button fell off the left edge and Music Queue off the
  right; it now wraps to two tidy rows that fit. Names and team
  names in the Top 5 and the standings wrap in full instead of
  cutting off with dots, the Top Producers header keeps its dates
  and total inside the panel, the music status line wraps instead
  of cutting mid sentence, and a Top 5 card with no photo no
  longer shows a tall empty black box. Desktop and TV look exactly
  as before. The music player also has a small cast icon button
  next to its collapse button: it starts the same board cast as
  the Cast pill, the tab still feeds the TV, and Chrome's own
  Cast menu still does plain tab casting, so the blank TV problem
  from Dec 16 cannot come back through it.
- A QR song pick now turns the sound up on the TV board too, and
  the music player carries real TV volume buttons. Before, a song
  picked on the QR music page unmuted only the phone that picked
  it; now the music service stamps every QR pick with a pick
  number and time, the board sees it in its normal 5 second poll,
  and a fresh pick (under 2 minutes old on the server clock)
  unmutes the board so the song plays out loud on the TV. Each
  pick number is saved as used, so a refresh never replays an old
  pick, a pick from hours ago does nothing, and a Music off tap
  after a pick sticks until the next new pick. Board picks and
  playlist plays stamp no pick and behave exactly as before.
  Also on the player: a "📺 TV volume" row with Down, Up and Mute
  buttons for the office TV itself (casting had taken the volume
  away from the TV remote). The music service sends the Samsung
  remote keys over the network; the first press ever will ask
  Allow on the TV screen once, then it remembers. Tonight the
  office TV was off and answered nowhere on the network, so the
  buttons were verified against a fake TV and a mocked service,
  and the live endpoints answer with a plain "TV did not answer"
  message until someone is at the office to tap Allow.
  Tests: service suite 46/46 (pick events stamp, grow, and ride
  the board payload; TV keys map right, errors surface, and the
  websocket client passed a fake Samsung TV handshake with token
  save and reuse). New board suites: qr-pick-wake-20261217 13/13
  and tv-volume-20261217 8/8; the pick suite still passes 11/11.
  Deploy gate PASS. Rollback: restore index.html from
  site/index.html.bak-20261217-pre-qr-pick-wake and the music
  service from music_service.py.bak-20261217-pre-qr-pick-wake in
  a new commit, and restart the mini music service.
- Picking a song turns the music on, and the music buttons say what
  they do. The board still opens with sound effects on and music
  muted, and queued songs still start playing by themselves,
  silently. Now, when a person picks a song, on the board or on
  the QR music page, the music unmutes on that person's own screen
  at that moment: the button flips to Music on and the player
  unmutes. A song picked on someone else's phone never unmutes
  this board. The Music on/off button carries a ⏯️ icon, and the
  button that opens the player is renamed "🎵 Music Queue".
  Tests: new fixture suite site/test/pick-unmute-20261217, 11/11
  pass (fresh defaults, labels, muted autoplay, pick unmutes with
  store flip and player unMute, QR arrival stays muted, music
  page pick unmutes). The Dec 17 controls suite passes 17/18; the
  one miss is the roll frame-step steadiness check, which fails
  identically on the pre-change backup file in this environment
  (headless frame pacing), so it is not a regression from this
  change. Rollback: restore index.html and music.html from
  site/index.html.bak-20261217-pre-pick-unmute and
  site/music.html.bak-20261217-pre-pick-unmute in a new commit.
- Every theme feels like its own world now, the music controls got
  simpler, and the producers scroll glides. All fifteen themes have
  an animated sky in the board's existing scene engine: Tron gets a
  glowing grid with rising light motes, Street gets spray paint
  glows and drifting speckles, Empire gets a damask lattice and
  rising gold dust, Sleek gets aurora light and drifting motes,
  Carbon gets a carbon weave and rising embers, and the quiet
  themes (VTR, Black Tie, Luxe, Minimal, Marble, AP TV) get the
  same system at a whisper, a few slow dim motes in their own
  colors, so they stay quiet and still breathe. Halloween and New
  Year's keep their painted scenes, Christmas and Thanksgiving
  keep their snow and leaves, and celebrations burst in the active
  theme's colors; the vivid themes also got their full color
  palette on the falling confetti. Same frame budget as before,
  Lite and reduced motion still draw one calm still frame.
- The music player is real glass under every theme. A few theme
  rules written for the older, heavier panel were still winning
  over the glass tints (New Year's was), and Black Tie's no-shadow
  rule stripped the glass highlight; the glass recipe is now
  re-asserted for all fifteen themes, with the Lite solid fallback
  still on top when Lite is on.
- The Music on/off button moved out of the screen nav into the
  sound dock, right beside the Sound on/off button, labels
  unchanged. The old Test button in that dock is gone entirely,
  button and wiring; the sale sound itself is untouched.
- Music now starts muted. A fresh visitor lands on Music off and
  has to turn the music on; the sale sounds still start on. Any
  Music on or off choice already saved on a device still wins, so
  a tab that saved Music on keeps starting with music on until
  someone taps Music off once, and that tap sticks.
- Queued songs start by themselves. The player now uses a real
  mute when the music is off, so a song or playlist starts playing
  on its own in whatever the music on/off state says, silent when
  off, instead of sitting paused. If a browser still blocks
  autoplay with sound before anyone has touched the page, the
  existing one-tap Play unblock stays. YouTube ads cannot be
  auto-skipped inside the embed, the player API has no ad skip;
  the only real fix is YouTube Premium on the office account.
- The music player's corner button is a plus and a minus now: plus
  expands the mini player to full size, minus collapses it back,
  and the sign follows the player size wherever it changes.
- Milestone celebrations point at the next one. The gold takeover
  now adds a line under the Milestone hit pill, like "Next
  milestone: $50,000 · $10,572 to go", figured from the day total
  on screen. At the $100,000 top step there is no next step, so it
  reads "Top milestone reached" instead. Milestones, never goals.
  Fits the phone width too.
- The producers scroll is smooth. It used to advance on a 50ms
  timer, about twenty visible steps a second; it now runs on
  requestAnimationFrame with a fractional position, same speed,
  same seamless wrap where the list repeats, and hands still win:
  scrolling or dragging pauses the rotation for 8 seconds and the
  rotation still waits until the whole list has been shown.
  Fixtures: site/test/theme-life-20261217 (65 checks across three
  suites, all passing). Rollback: restore index.html and
  CHANGELOG.md from the previous commit in a new commit.
- Tap the Today AP number and the milestone celebration plays again.
  The Office Today total up top, the Today card in the Top Closers
  rail, and the big Total AP Today number on the AP TV screen are
  all tappable now: each one replays the gold takeover for the
  highest milestone the day has already reached ($30,000 on a
  $39,428 day). Under $5,000 nothing plays. Replays never touch the
  once a day automatic firing, and if a sale celebration is on
  screen the replay waits its turn behind it. New Year's is also
  the board's default theme now, replacing Thanksgiving: anyone who
  already picked a theme keeps theirs, a fresh visitor lands on
  New Year's. Santa's Table still reads Santa's Table (The Top 10).
- Justice Protection Group has its new crest. Jake added the VTR
  banner to the ribbon, so the board now shows the updated wolf
  shield with VTR on it, same spot and same size as before. The old
  crest (JPG on the ribbon) is backed up in
  backups-20261217-jpg-vtr-logo if it is ever needed again. Numbers
  unchanged, nothing else moved.
- Tap a name and the card tells the whole story now. Danny's quote
  pulls on his tap card too (it only fired on his live sale
  celebrations before), and everyone else's tap card shows their
  latest celebration note, with the date of the deal post it came
  from. The board service now sends each agent's latest note from
  the full WhatsApp sales history (board.json agentNotes), because
  the recent list only carries the last 15 sales and most notes sit
  outside it. Same note filter as always, nothing unmasked. A fixed
  quote still wins over a note, and a card with neither shows no
  plaque. Live sale celebrations unchanged. Numbers unchanged.
- Santa's Table says what it is: the heading now reads
  "Santa’s Table (The Top 10)" in every theme and view.
- The month producers scroll starts at #1. It used to start at #4
  because the top 3 sit on the podium; the scroll now runs #1
  through #20, podium unchanged, and the rotation still waits until
  the whole scroll has been shown before it moves on. The week
  scroll still starts at #4.
- Kids Table faces are back. A TV layout rule hid the face photo on
  Kids Table rows whenever more than 8 kids were on the board (the
  dense two column mode). The face now shrinks to rank chip size
  instead of disappearing, same photo rule as everywhere else:
  photo, one retry, then the VTR logo, never initials.
- The Lite button is gone. Lite is the automatic weak-device
  detection only now; nothing in the UI toggles it, and an old saved
  Lite choice no longer overrides the detection. Every Lite
  fallback (glass, blur, motion) follows the detection.
- New Music on / Music off button in the board nav. It silences
  only the office music stream; sale sounds and the cha-ching keep
  playing over muted music. The choice is saved with the music
  volume, and a fresh visitor starts on Music on.
- The Secret Santa page now shows who is in. A "Who's in" wall sits
  right under the header with a live count ("5 elves are in") and one
  ornament per person: their board face photo when they have one,
  gold initials when they do not, rings cycling gold, red and green
  like the string lights. The board service gained one names-only
  feed for it (GET /secret-santa-participants.json: display name,
  count, and the public board photo link for roster agents who
  already have one). Gift lists, sizes and please-skips stay private
  on the mini with no route at all, same as before. No budget, no
  exchange date, no matching added. Order on the wall is signup
  order. Rollback: restore secret-santa.html from
  secret-santa.html.bak-20261217-pre-participants-wall and the mini
  service from board_service.py.bak-20261217-pre-santa-participants.
- Office Music search now finds songs that only live on YouTube.
  Search only looked in the iTunes catalog, so Iguzin's
  "Oh Galega da Porra" (the one Estevan asked for) could never show
  up or be added, it is a YouTube only release. Search now also
  looks on YouTube and puts exact matches on top, the catalog list
  still follows in its usual order, and pasting a YouTube link into
  the search box pulls up that exact video with an Add button, so
  any song can be added even when search misses it. The Galega song
  is in the office queue now.
- Your hands win over the board timers. The month #4-20 roll used to
  be a moving picture nobody could scroll. Now it is a real scroll
  list: mouse wheel, touch, the scrollbar and dragging with the mouse
  all move it, and while anyone is scrolling or dragging anywhere in
  the right half, the auto-rotate holds off until 8 seconds after
  they stop. The Month view also never rotates away early anymore:
  the right half stays until the roll has shown every row once, then
  swaps on the normal beat. Panels with nothing more to show keep
  rotating every 10 seconds like before. Display only, no numbers
  moved.
- Correction on who gets the Dub it quote. Roman set it straight:
  the quote belongs to him, his little brother Anthony Manuel, and
  Jackson Groves. There is no Anthony Jackson in the rule. That name
  came from a misread earlier today and is removed, it gets nothing.
  Anthony Manuel and his board name Anthony M now get
  "Dub it innnnnn" on live deal celebrations and on the tap card.
  Bare "Anthony" still matches nobody, so Anthony Lumpkin never
  gets it.
- Milestones now hit more often, with a glass shine. The gold day
  takeovers used to fire only at $10k, $25k, $50k, $75k and $100k of
  office AP. Now they fire every $5,000 up to $25,000, then every
  $10,000 up to $100,000, still once each per day and only when the
  number is crossed live. The takeover also wears a glass layer over
  the gold, like the music player window: see through tint, a soft
  blur, a bright top edge and a glossy highlight. Lite keeps a
  stronger tint with no blur. Display only, no numbers moved.
- Jackson Groves's new board photo. Roman had a fun surfer edit made
  of Jackson (sunglasses, Hawaiian shirt, shell necklace, headphones
  stayed on) and approved it as his board photo in chat. It replaces
  his old photo everywhere: the mini serves it and the fast phone
  copy in this repo is updated too. Numbers unchanged.
- The Dub it quote now shows when you tap a name too. Roman tapped his
  own name, Jackson Groves's and Anthony Jackson's on the board and saw
  no quote, because the quote only fired on a live deal celebration.
  Now the totals card that opens on a tap or click carries
  "Dub it innnnnn" for exactly Roman Manuel, Jackson Groves and
  Anthony Jackson, in a glassy plaque styled like the music player
  window (see through tint, blur behind it, glossy shine; on Lite it
  falls back to the solid note color with the shine on top). It still
  does not leak to Anthony Manuel or Anthony Lumpkin, Danny's quote
  still only fires on his live celebrations, and live deal
  celebrations are unchanged. Display only, no numbers moved.
- Nitza's new board photo. She uploaded a new picture through the
  board photo page and Roman approved it in chat. It replaces her old
  photo everywhere: the mini serves it and the fast phone copy in this
  repo is updated too. Numbers unchanged.
- Anthony Jackson now gets the Dub it quote too. Roman asked where the
  "Dub it innnnnn" quote was for Anthony Jackson and himself. His own
  quote and Jackson Groves's were already live, but his only deal today
  posted at 12:33 PM ET, about ten minutes before that quote rule
  shipped, and Jackson Groves has had no deal today, so neither
  celebration has fired with the quote yet. The quote also only ever
  shows on a live deal celebration, never on a totals card. Anthony
  Jackson was missing from the rule, so the exact name "Anthony
  Jackson" now gets the quote too. He is not on the roster yet, so the
  rule is armed for the first deal that posts under that exact name.
  Anthony Manuel (board name Anthony M) and Anthony Lumpkin are
  different people and do not get it. Fixture tests: 13 pass, 0 fail
  (test/anthony-jackson-quote-20261217). Numbers unchanged.
- Exodus is now Justice Protection Group, with Jake Garrow leading it.
  Roman's order: Exodus moved under Jake Garrow (JPG), so the team is
  renamed Justice Protection Group everywhere on the board, the team
  logo is his new silver shield with the wolf and cross, and Jake moved
  out of Breakwater onto Justice Protection Group. All Exodus members
  kept their team, deals and AP. Only team assignment changed: month
  Breakwater $318,728.40 to $308,445.96, Justice Protection Group
  $76,193.07 to $86,475.51 (Jake's $10,282.44 moved), office month total
  unchanged at $772,772.83. Roster change lives in the board service
  roster on the mini; the crest is assets/justice-protection-group.svg.
- Photos show on phones again, nothing clipped on mobile. Agent photos
  used to load only from the Mac mini, which took 0.7 to 2.3 seconds
  per photo and made phones drop most of them and show initials
  instead. The photos now also live in this repo as assets/photos
  base64 text files; the page decodes them locally and swaps them in,
  so photos are fast and same-origin after the first seconds. One
  retry against the mini, then the VTR logo. No initials fallback
  anywhere: no photo means the VTR logo in every view. Abraham Suid's
  library photo wired in. Month podium stacks on phones, Top Closers
  names wrap in full, list amounts and policy counts shrink to fit.
  Numbers unchanged.
- Full quotes, glass music player, faster right half. Celebration
  quotes, notes and deal details auto fit so nothing is cut off.
  Danny only says Hair slicked back to the MAX. Music player is real
  translucent glass and smaller. Right half rotates every 10 seconds
  and the month list rolls in 9. Numbers unchanged by this build.
- Danny quotes on his deals. Danny Kojevnikov sale celebrations always
  show I CAN, I WILL, I MUST and HAIR SLICKBACKED TO THE MAX. A filtered
  deal note still shows under them. Everyone else unchanged.
- Dub it innnnnn quote on Roman and Jackson deals. Roman and Jackson
  Groves sale celebrations always show that quote bubble. A filtered deal
  note still shows under it. Everyone else unchanged. Numbers unchanged.

## Dec 16, 2026 evening
- Stat strip with clock, top closers, Secret Santa QR, detail on every theme, diagonal celebrations, gold milestones, raffle prizes that hop. No goals anywhere. Celebration moving background is animated canvas, not video. Numbers unchanged.
- Roman's cha-ching sale sound, Halloween theme, New Year's ball drop fireworks. His uploaded cash register rings for every sale, twice for FNB, old synth only if the file fails. Halloween is a haunted animated scene with moon, bats, fog and pumpkins. New Year's is champagne and silver with fireworks, light beams and a real ball drop tower with a true local countdown. Numbers unchanged.
- FNB stamp for first new business, deal notes show, upload your pic QR, see through music box. Fatima's note shows, big red FNB stamp and longer celebration, people upload their own picture and Roman approves it first, music window is glass so the board shows through. Numbers unchanged.
- Make VTR logo bigger on TV board. Real shield in the header in every
  theme, bigger on AP TV and Yesterday too. Numbers unchanged.
- Make board faster on bad wifi and old computers. Smaller page and team
  logos, Lite mode, board never goes blank when internet drops, Monday
  yesterday shows Saturday, top 5 faces really big in every theme,
  sophisticated Black Tie theme. Backup: backup-2026-12-16-pre-chaos-perf.

## Earlier, newest first (times UTC as GitHub shows them)
- d1aacf8 Dec 16 21:21 Fix blank TV board when casting from Chrome.
- 339eaca Dec 16 19:39 Music volume back to 100 percent on every browser.
- a5e35ec Dec 16 19:13 Cast button on the board.
- 3380058 Dec 16 17:59 Music full volume, bigger player, YouTube Music button.
- ee8b27c Dec 16 17:48 Month panel matches theme, Santa's Table name always, last song restarts.
- 5eac5a0 Dec 16 17:26 Right half rotates Team Race and Month, no extra tab.
- b8d3219 Dec 16 17:10 Month producers panel.
- 4885fe9 Dec 16 17:05 Santa's Table is top 10, Kid's Table is 11 and up.
- 396e998 Dec 16 16:53 Music line says You sell, you DJ.
- e75feb7 Dec 16 15:06 Empty today opens Yesterday, AP TV theme, themes, mobile, split celebrations.
- e0eba1d Dec 16 00:32 Celebration card, Kid's Table, incentives.
- 3ac9952 Dec 15 23:52 Themes, calls, permanent office playlist.
- 82e4560 Dec 15 20:12 Fix board music autoplay.
- 6644904 Dec 15 16:02 Christmas music preset.
- 242b55a Dec 15 15:50 Supreme Financial glowing logo.
- fa8f47f Dec 15 15:49 Supreme Financial red logo.
- 66411c9 Dec 14 23:51 Music QR stays visible.
- 988a816 Dec 14 23:45 Fix YouTube empty player, keep QR songs.
- 1b4dfca Dec 14 23:35 QR song requests play on the board.
- 689d261 Dec 14 23:21 Sale sounds and YouTube music in the board tab for TV casting.
