# Changelog

Each round is tagged as a GitHub release (R1, R2, …). Options cut in a round are not deleted: add `?archive` to the URL (for example `index.html?archive#home`) to see them again in the notes panel, marked “Retired in R2”.

## R10.1 (Dec 11, 2026)

- Floating player look (desktop): after the Figma sprint board, two looks stay (Iko, Dec 11). C, slim row, is the recommendation and the default; E is the ultra-mini pill, with what's playing in a card above it on hover or keyboard focus (Esc hides it), and that card now shows the whole title. A, B, D and D2 are under ?archive. Both keep the R10 rules: Live is the way back to live when you're behind. Long station names and titles scroll once, and again when you point at the card, so people can tell what they're hearing. The phone card stays as it was.
- Clicking the floating player goes to the top of the Live page, where the player area shows the stream, instead of scrolling to the stream's row (Iko and Mary, Dec 11).
- Behind live looks the same for TV and radio (Mary, Dec 11): the dot turns gray and stays filled, as on the Live TV player, instead of becoming a ring. So it doesn’t rest on color alone, the LIVE badge dims with it.
- "Mini player is on" uses the design system's toast (My List Modal, Toast type): translucent Midnight with a blur, white text, and the white Close X from the modal type. It's one line of copy now.
- Autoplay doesn't open the floating player (Iko, Dec 11): the Live TV player on the Live page still starts on its own, but if you haven't played anything, leaving the page or scrolling past it no longer opens a floating video player. Only a channel or video you start yourself follows you. Added to the written rules.
- Behind live: the Gray dot only option (R9) is retired, so LIVE with a gray dot is the one way it works (under ?archive with the rest).
- Site Settings moved to third in the prototype's page switcher, after PBS.org Home and PBS.org Live.
- Phones, promo badge (Iko, Dec 11): the promo badge didn't show on phones at all. It's now a band at the top of the page under the header, the way dotorg-next's PromoBadge works below 768px (headline, then Shop Now, X at the top right). On desktop it stays the tab along the bottom.
- Phones, floating card while behind live: "Live" was cut to "LIV" and the station name ran over it. The chip keeps its full size now and the station name trims with "…". The chip is also easier to tap: it looks the same, but the area you can tap grew from 35×15 to about 47×43.
- Phones, "Mini player is on": it could end up on top of the mini player when the cookie banner appeared or the phone's toolbar changed height. It's now anchored to the card, so it stays 14px above it.
- Phones, floating card: a long stream name scrolls once, after the title, like the title does, instead of only being cut off.
- Notes panel: the Sound chip is gone. Each option's "Why" rationale and the two rules boxes ("How the floating player avoids other popups", "When the floating player shows up") start collapsed; what you open stays open.
- Turning off the floating player: Always on (R7 to R9) is retired (in ?archive), leaving the Site Settings switch and the Mini player button.
- Notes panel: the "Real data: …" footer is gone.
- Notes panel: the Recommended badge's text is Midnight on yellow again (13.5:1). A general rule for option text had turned it gray (1.95:1, failing contrast).
- Notes panel (Mary, Dec 11): each option's description is hidden behind a "Details" toggle, like "Why", so a note shows just the option names until you open it. What you open stays open.
- Notes panel (Iko, Dec 14): the gray status line under each note's title (e.g. "Dec 9 status · play radio on Live, then go to another page") moved inside "Why", so the header is just the title.
- Notes panel (Iko, Dec 14): Scenarios is a collapsible box like the rules boxes, closed at first; once opened it stays open.
- Safari on iPhone (Mary, Dec 14: "buggy on mobile"):
  - Mary's link now starts with a doctype. GitHub Pages served the page without one, so Safari drew it in quirks mode, slightly differently from the preview artifact (which adds one).
  - On iPhone and iPad, radio plays from a plain audio element instead of going through Web Audio. Through Web Audio, the phone's silent switch muted it, and the backup player that started after a failed first try was blocked as not coming from a tap; the player said "playing" with no sound. The radio art animates on its own there instead of following the sound.
  - The Logo lab station picker uses 16px text on phones, so iPhone no longer zooms the page in when you tap it.
  - The desktop Live menu's blur has Safari's prefix.
- Phone and floating player (Mary, Dec 15):
  - No progress line along the bottom of the floating radio player. It made the card jumpy.
  - The floating card's LIVE chip uses the dot on phones too, the same as the player area: coral when you're live, gray when you're behind. No headphones, so tapping it no longer flashes red and then turns into headphones.
  - On phones, the logo in the Live page player area is sized for its 64px tile, the same as the floating card, and drops the tiny frequency line ("Online stream", "91.5 FM"). That's already written next to it.
  - The headphones next to "WXXI Live Radio" are now as big as the red dot next to "WXXI Live TV Schedule" on phones and desktop. The icon was 16px, but the headphones themselves only filled about 13px of it. The icon is now 20px, so the drawing is 16px.
  - Phone floating card: the X sits in the row beside play/pause, as on desktop. Both have 44px tap areas (play was 32px), so a tap slightly off the play icon plays the radio instead of opening the Live page.
  - Site Settings: the new section is called "Mini Player", since the switch turns off the floating player, not live radio.
  - The radio heading on the Live TV page reads "WXXI Live Radio Schedule", to match "WXXI Live TV Schedule" above it.
  - Play and pause in the floating player only control playback. On the Live page they no longer scroll you back up to the player area, and on iPhone a tap on the icons can't open the Live page.
  - The live dot on the floating player chip is PBS Red, the same as every other live dot.
  - Compact rows only shorten the schedule rows (TV and radio). Live event cards keep their full size.
  - On phones, compact rows are 84px, the same as desktop (they were 72px), so the channel logo, name, frequency and Now Playing bars have room.
- Mini player icon: the small box sits in the lower right.
- Row height on Live TV: Compact rows is the recommendation and the default.
- No "(stream) paused while video plays" message (Iko, Dec 11): starting a video still pauses the radio, and the floating player swapping to the video says so.
- Icons from the PBS.org library: Close, Play, Pause, Menu, Search, Caret-down, the tile arrows, Shows, My Station, My List, Shop, Fullscreen and Picture in Picture now use the library's own glyphs instead of hand-drawn copies (there were three different X's). The headphones on the LIVE badge and "Back to the full player" stay custom; the library has no icon for either.

## R10 (Dec 10, 2026)

Built on R8.1 plus Mary's R9. From the Dec 9 status update:
- Behind live without relying on color: while you're behind, the LIVE badge in the floating player and the bottom player reads LIVE −2:14, with a hollow dot in place of the filled one. The time counts up while you're paused. Press it to go to live. Screen readers hear "2 minutes 14 seconds behind live. Go to live." Mary's gray dot stays as an option.
- Live bar: in the Live TV player area, a bar like the one on video players shows where you are against the live edge, with the LIVE control at its right end. It only shows position for now; dragging to go back depends on how much of each stream the servers keep. The prototype assumes 30 minutes.
- Turning off the floating player: a new Site Settings page, modeled on PBS.org's (pbs.org/settings/site-settings), adds a Live Radio switch, "Keep listening in a mini player", next to Autoplay. It starts on. When it's off, radio plays only on the Live page, and leaving the page stops it with a short message. A Mini player button, like the one on YouTube, is the other option; always on (R7 to R9) is the third.
- Radio never plays without a control on screen. If the floating player is off and you leave the Live page, the sound stops. With the floating player off, a radio tile on the home page goes to the Live page.
- Written rules in the notes: when the floating player shows up, and how video and radio share it.
- No schedules by default: the first version may ship without radio schedules, so the prototype starts with Schedule data set to None. Set it to Full under Scenarios to see schedules.
- The preview remembers choices under the main key again (Mary's R9 preview used its own).
- Behind live, Mary's version (Dec 10), now the recommended option: LIVE stays LIVE and its dot turns into a gray ring while you're behind, like YouTube live streams. Hover or focus it for "Skip ahead to live"; press it to go to live. No time is shown on screen; screen readers hear the bar's position ("2 min behind"). On the Live page there's one LIVE, at the end of the bar, instead of a second badge above the title. LIVE −2:14 and the R9 gray dot stay as options.
- Live page player area (Mary, Dec 10): the timer is gone (LIVE −2:14 is retired). The bar now works: drag or click it, or use the arrow keys (Home and End jump to the oldest point and to live), to go back up to 30 minutes. The lighter stretch between the playhead and LIVE shows how far live is ahead of you. The bar row is always in the player area, before you press play too, and the LIVE at its end keeps the same size live or behind, so nothing moves when you play or pause.
- Mini player confirmation (Mary, Dec 10): after you press Mini player, "Mini player is on · Radio keeps playing here as you browse PBS.org." appears just above the mini player with a caret pointing down at it, instead of a toast on top of it. It closes with its X and fades after 6 seconds. Screen readers hear it as a status message.
- The floating radio card opens the Live page (Mary and Iko, Dec 10): the Details drawer is gone. Click or tap anywhere on the card, except play/pause, LIVE and X, to go to the Live page, which scrolls to that stream's row and outlines it for a moment; the radio keeps playing. On hover the card lightens; there's no arrow. It's one link under the buttons, so screen readers hear "WXXI Classical: (program). Open on PBS.org Live", then Pause and Close. The Details button (R7.2) is retired and still in `?archive`.
- Floating player on the Live page (Mary, Dec 10): while you can see the Live page's player area, there's no floating player. It slides in once the player area scrolls out of view (or when you go to another page) and slides back out when you scroll up to it. With the Mini player button option, pressing Mini player still opens it right away. "Stays open" is retired and still in `?archive`.
- Closing the floating player on the Live page (Mary, Dec 10): X stops the radio, but the player area keeps that stream, stopped, with Play ready to pick up from live. Before, it switched back to Live TV. Closing it on any other page works as before, and the next visit to the Live page starts on Live TV.
- Options cleanup (Iko, Dec 10): settled Player on PBS.org (floating player), Floating player for radio (square logo tile), Getting to details (Details button), Floating player on phones (small card), Radio tile on the home page (opens Live and plays), Floating player on the Live page (stays open), Art behind radio cards (broadcast rings), Now Playing on home page cards (badge above the title), Now playing on Live TV (animated bars), Bottom player on phones (two lines), Cookie and promo banners (banners above the player; moot now that the floating player is the default), Stream name in the logo tile (short label) and Animation in the radio player area (ambient color drift). They moved to Design decisions; the other options are under `?archive`. Still open: Behind live and Turning off the floating player.

## R9 (Mary, in progress, Dec 9, 2026)

Mary's round, built on R8.1. It lives on the `r9-mary` branch and is previewed at https://ikopbs.github.io/audiolivestream/r9/ while the main link stays on R8.1.
- Setup: the preview remembers its own option and scenario choices, separate from the main link (both are on the same site, so they would otherwise share them).
- Back to live (Mary): no Back to live button in the Live TV player area, and the floating player and bottom player say LIVE (gray dot while behind) instead of BACK TO LIVE. Tapping it still jumps to live. The R8 version stays as an option.

## R8 (Dec 4, 2026)

From the Dec 4 design team review (Figma Read me › UI Fixes R6), the clear action items:
- Real phones: the prototype now switches to the phone layout by itself on screens under 768px. Before, it kept the desktop layout (the device toggle is hidden on small screens), so the 500px floating card was squeezed onto an iPhone. The Desktop/Mobile toggle still works on a computer.
- Phones: the floating card is the default (the docked bar stays as an option). It shows simplified info like the docked bar: art, LIVE badge, station, title, play and close. It sits 12px from the sides and the bottom. Tap the info to open details; the Details pill is not shown on phones.
- Header tooltip: restyled to match the Shop menu. It starts at the bottom edge of the nav, a 340px panel with a soft blur, and covers the category row cleanly instead of cutting through it.
- Live TV schedule: the Now Playing bars sit flush to the bottom of the channel cell, and the playing channel's cell turns Medium Blue, like the PBS apps. This applies to TV and radio channels.
- Floating card: uses the design system's Min badge (H7, 8px caps) at every breakpoint.
- Phone Live TV player area: fits in 16:9. The logo tile is 64px beside the text, the title is 16px (two lines max), the sub-line is 12px on one line, and Up next is hidden. The progress bar and controls sit at the bottom.
- Back to live: pausing a live stream and playing again picks up where you left off, behind live. A "Back to live" button appears next to the controls, the same as the Live TV player. In the floating card and bottom player, it takes the LIVE badge's place. Pressing it jumps to the live edge. This needs streams with a rewind window (HLS with DVR). Plain Icecast/MP3 streams can only rejoin live.

- Fixes after review: the Live tooltip moves right of center so it stays on screen (the arrow still points at Live). The Now Playing bars animate in a way iOS Safari handles reliably. With Reduce Motion on, they show as a still equalizer icon instead of a flat block.

## R8.1 (Dec 4, 2026)

From the Dec 4 comments (Laura, Amy, Iko):
- Floating card badge: the Min badge now matches the design system examples. White text and icon, 8px icon, 4px gap, 15px tall.
- X in the upper-right corner of every floating card (Amy): a 12px icon with a 32px tap area. The controls column now holds only play/pause (and Details).
- New option: the stream name opens details (Amy). The stream name is an underlined text link to the schedule, with no Details pill and no progress bar. The Details button stays the default.
- Getting to the Live page from the player (Laura): tap the logo tile in the floating card, or use "Go to Live TV & Radio" at the bottom of the details panel.
- Home page radio tiles open the Live page and play there, and the floating player opens with them. Option: play where you are (R7).
- The floating player stays open on the Live page while the stream also plays in the player area. Option: show it only once the player area scrolls away (R7).

## R7 (Dec 3, 2026)

From the Dec 2 design team review (Figma Read me › UI Fixes R5) and comments from Mary, Laura and Iko:
- PBS.org player: PBS.org is video first, so the bottom player becomes the alternative there. New default: a floating player in the lower right, built from the Floating Video Player, that holds both radio and the video that follows you around the site.
  - Press Watch Now on the home page, or watch Live TV, then scroll or navigate away: the video shrinks into the card and keeps playing. ↖ goes back to the full player.
  - Starting radio stops the video; starting a video pauses radio. The card swaps in place.
- Phones: two options for the team, a docked compact bar or a small floating card.
- Station sites keep the bottom player by default, with the floating player as an option.
- Popups: the player avoids everything in Laura's audit of PBS.org popups. It owns the lower right, rises above the cookie banner and promo badge, and stays under the Passport modal (radio keeps playing, video pauses). New scenario: Other popups (localization, Passport, emergency message), next to Bottom banners.
- Motion: enters by rising and fading in (280ms), a video travels from the page into the card (360ms) and back, closes by fading and dropping (200ms), and rises with banners (300ms). Only fades with reduced motion. The full spec is in Figma (🎬 Floating player).
- Header: one "Live" item with a tooltip like Shop's, "Watch live TV and listen to live radio" (Mary's suggestion, decided Dec 3). The phone menu has one "Live" line. The hover menu with Live TV and Live Radio is retired to `?archive`.
- Radio card art: a mesh of the stream's blues replaces the broadcast rings everywhere, so nothing is cut off at card edges. The rings stay as an option.
- Radio card art (R7.5): the broadcast rings are back as the default (recommended), fixed. Before, they were drawn on a fixed square that sat partly inside the card, so the outer rings stopped in mid-air and the cut moved with each card's shape (most visible on the Live TV player area). Now the rings cover the whole card out to its farthest corner and only the card's own edge stops them. Spacing is a share of the card's size, so every size shows the same picture (8px minimum on the smallest tiles). New option: Liquid mesh, three colors per stream blended into one smooth field, with a layout seeded from the stream's ID. Quiet brand field stays as an option. The R7.0 mesh is retired to `?archive`. On-air glow was tried and dropped.
- Badges: 4px corners on every badge (LIVE, Now Playing, Live Events).
- Floating player for radio (Mary, Dec 3): three options. A: 16:9 like the video player. B (recommended, default): a square logo tile next to the program, about a third of the height, in a 500px-wide card so the title gets two full lines (video keeps the 402px card; both share the same corner). C: no image, the smallest. Video keeps the 16:9 card.
- Floating player: the expand caret is now the labelled Details pill (Hide details when open), as on the bottom player since R5. People didn't know what the caret did.
- Floating player titles: on desktop the title wraps to two lines (as in the Floating Video Player), so long program names read in full without motion. Phones keep scroll-once, and hovering the text replays it.
- Now playing on Live TV: animated bars under the channel logo, as in the PBS TV apps, are the new default (recommended). The Now Playing badge in the cell stays as an option.
- New option: Now Playing in place of the LIVE badge on home page cards (Laura).

## R6 (Nov 30, 2026)

From the Nov 30 Figma comments (Mary, Laura) and the UI Fixes R4 notes (Figma Read me › UI Fixes R4):
- Live TV: the radio rows get a “WXXI Live Radio” heading with the same treatment as “Live TV Schedule” and “Live Events” (H2, red icon: headphones for radio).
- Live events: new scenario (Scenarios › Live events). A live and an upcoming event, styled after the PBS.org Live TV designs (LIVE Event Row), above the Live TV & Radio row on Home and above the schedule on Live TV. Sample events from those designs.
- New option: Row height on Live TV (standard or compact rows).
- Mobile header: the PBS.org lockup (PBS | station ▾, search, menu). The menu matches the PBS.org mobile menu, with a Live Radio line under Live TV.
- New option: Bottom player on phones (three lines, two lines, or one line without the logo tile). Two lines is recommended.
- New option: Cookie and promo banners with the bottom player (banners above the player, player above the banners, or no coordination), with a Bottom banners scenario. Based on how dotorg-next places the Ketch cookie banner and the PromoBadge.
- Stream name in the logo tile: “Logo only” is back as an option, with type as the fallback when there’s no logo (Mary).
- Expanded player schedule: timestamps are 14px in the panel’s secondary color (Moon on Blue-Gray, Slate on Fog) and earlier rows no longer fade with opacity. The scrollbar uses dotorg-next’s schedule pattern (Fog thumb on dark, Slate on light).
- Checked: the Now Playing badge shows on the playing card on phones.
- Figma: Logo lab lockup spacing fixed (logos sized by equal area), card pattern options for neighboring radio cards (not in the prototype yet), Schedule row “No schedule” variant for the cells layout, and the R5 changes.

## R5 (Nov 20, 2026)

From the R3 UI fixes notes (Figma Read me › UI Fixes R3):
- /livestream: a stream without a schedule gets one cell across the whole row, with no progress shading.
- Volume: mute state (speaker with an x) on every volume control; it also shows when the slider is dragged to zero.
- Bottom player: the expand control is a labeled pill, “Details” / “Hide details”, like the PBS video player.
- Expanded player: the whole day’s schedule in a scrolling list, opened at the current program; earlier programs are dimmed. WXXI News now uses its real full-day schedule from radio.lls.pbs.org (Nov 18, NPR Cadence; short inserts left out).
- Long titles: the bold title scrolls; the stream name stays put with an ellipsis.
- Playing tiles: at least 12px between the Live badge + logo row and the Now Playing badge (they were touching). On tiles up to 300px wide, the Now Playing badge replaces the “Next” line while playing, since all three lines don’t fit with proper spacing.

## R4 (Nov 20, 2026)

- Tile and player imagery: decided A, the branded field. Station scenery photo retired (still under `?archive`).

## R3 (Nov 20, 2026)

- Notes panel: open choices stay at the top with letters and badges. Decided items move to a collapsed “Design decisions” section as plain notes (what the design does, why, and when it was decided), with no letters, badges or buttons. Retired options stay behind `?archive`. (Mary and Iko, Nov 20.)

From the R2 UI fixes notes (Figma Read me › UI Fixes R2):
- Player area: removed the “Watch WXXI TV instead” button.
- Badges: red dot + LIVE for TV, headphones + LIVE for radio. The dot + LIVE + headphones version is retired.
- No “Stopped” status: a stopped stream shows its program and time range, as when idle (player area, bottom player, station bar, side panel).
- Phones: the page no longer gets wider than the screen (the prototype toolbar was pushing it out), so the bottom player’s close button and the header are no longer cut off.
- Phones: schedule cells follow pbs.org/livestream below 768px: title (up to 3 lines) and the live bug only, no duration or play button, channel column clamp(90px, 30vw + 1rem, 200px). Fixes the squished cells and cut-off play icons.

## R2 (Nov 20, 2026)

From the Nov 19 R1 review with Mary (notes and annotated UI fixes on the Figma Read me page).

**Decided (alternatives retired):** radio tiles in the home Live TV row; “Live” header menu; video pauses the radio; bottom player layout A; titles scroll once; Blue-Gray expanded player; short stream label; one shade per stream; equal-area logo sizing; trimmed logos; white → co-branded → call letters; coral accent; player area becomes the radio.

**Narrowed:**
- Tile and player imagery: branded field (recommended) and station scenery (for demonstration). Album art retired.
- Animation: all four kept; ambient color drift now recommended; its note removed.
- Where radio sits on /livestream: decided B, grid rows where each program gets its own cell (now + next three, with start times) so upcoming shows are always visible. A (programs on the timeline) and the separate radio section are retired.
- Station theme: PBS light (recommended) and PBS dark for launch. Station brand retired. In PBS light, the expanded player and the stream-list popups use Fog.
- Station site widget: all four options kept.

**New:**
- Radio badge without “RADIO”: A headphones + LIVE, B red dot + LIVE + headphones (recommended). R1’s LIVE RADIO is retired.
- Logo lab: WETA Classical (sample) with a custom stream logo uploaded by the station; filter “Custom stream logo”.
- Scenarios: a short how-to line for each one.

**Fixes:**
- Phones: the page now renders at the phone’s width (it was missing the viewport tag, so mobile Safari showed a zoomed-out desktop layout).
- Small (mobile) radio tiles: when playing, the Now Playing badge replaces the subtitle so nothing is cut off.
- Expanded player: more room around the collapse arrow (16px; 20px on phones).
- PBS light expanded player: the current program row was invisible (white on white).
- “More from … radio”: streams without a schedule show their frequency instead of repeating the name.

## R1 (Nov 19, 2026)

Version shared with Mary. Release R1, commit `87bf611`.
