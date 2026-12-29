


**v1.4.9:** 🥽 **Kernal Pop VR v1.1.1 — thumbnail banner**: big drawn-canvas banner over the play zone (popcorn bucket thumbnail, “Kernal Pop” + PopMash) replacing the plain text sign.

**v1.4.1:** 💔 **Hard last heart takes 2 hits** (Gregory Dec 25, 2026) — on Hard, a hit at 1 heart left costs ½ heart (shown as 💔 in HUD/canvas/end screen, status says −½), and the next hit ends the run. Applies to cob/stalk and leaf hits, solo and race.

**v1.4.0:** 🤖 **Bot skill by difficulty** (Gregory Dec 25, 2026) — Easy bot unchanged. Medium bot is decent: faster reactions, partly predicts falling corn/leaves, aims nearer the middle of stalk gaps, fewer fluffed flaps. Hard bot is really good: fastest reactions, fully predicts corn fall + leaf paths, centres stalk gaps allowing for tip creep, lines up for the next obstacle, won't chase hearts/Butter Boosts into danger, ground/ceiling guards, almost never misses a flap.

**v1.3.9:** 🐌🚀 **Everything falls at its own speed** (Gregory Dec 25, 2026) — corn fall variance widened a lot per difficulty (Easy ×0.30–1.85, Medium ×0.35–2.0, Hard ×0.40–2.1, base eased so the average stays fair; fastest cobs start near the top). Stars now drift/rise/sink at individual speeds and bounce in bounds, stalk tips creep in/out at their own pace, race hearts sink/rise individually, leaves flutter down with per-leaf fall rates, and the Butter Boost drop speed ranges much wider (225–535 px/s).
**v1.3.8:** 📖 **Plain-words legend** (Gregory Dec 25, 2026) — the cryptic symbol-only race chips (🏁 ❤️ · 🏁 🍃 · 🏁 🧈) are gone. Home + in-game legends now group chips under “🍿 Solo game” and “🏁 Race only — 2 Player”, each chip a full short sentence (get past a cob/stalk +1, star +1 extra, hit = lose 1 heart, butter = WIN; race heart +1 health, leaf hit −1 heart, Butter Boost +1 and a push forward, first to butter wins / back of screen = lose). Chips wrap instead of overflowing on phones.

**v1.3.7:** ⌨️ **Remappable desktop keys** (Gregory Dec 25, 2026) — new collapsed ⌨️ Keys box on the home screen: tap a key chip (Pop Player 1 Space/W, Pop Player 2 ↑/L, Pause P), then press any key to set it; Esc cancels, Delete clears a spare slot, picking a key another action uses swaps them so nothing loses its key, Reset restores defaults. Saved in prefs on the device; in-game hint and How to Play show the current/default keys accurately. Holding a key no longer auto-repeats pops/pauses.

**v1.3.6:** 🌽🎲 **Randomized corn falls** (Gregory Dec 25, 2026) — every cob now falls its own way: random start height (fast cobs start higher, never unfairly low), random fall speed per cob (Easy ×0.55–1.35 · Medium ×0.6–1.5 · Hard ×0.65–1.6 of tier base, still +75% near butter / +120% endless), fall speed surges and eases mid-drop, sideways sway, random tilt/tumble and cob size. Obstacle spacing jittered (min gap 232–244px by difficulty, so reaction time stays fair) and never 3 of a kind in a row — no corn/stalk walls. Hearts/win targets unchanged.
**v1.3.5:** 🥇🥈🥉 **Leaderboard medals** (Gregory Dec 25, 2026) — 1st 🥇 + 👑 crown beside the name, 2nd 🥈, 3rd 🥉, everyone else 🏆.
**v1.3.4:** 🏆 **Leaderboard win prompt** (Gregory Dec 25, 2026) — after you reach the 🧈 butter solo it asks “Save your score to the leaderboard?” Yes → fill in your username (prefilled) and it saves/opt-ins and shows on the board; No → nothing is published for that win, even if you were already opted in. Asked every win, no duplicates; leaving before answering asks again next visit.
**v1.3.3:** 📧 Support & Suggest forms also send a backup copy to the PopMash backup folder.
**v1.3.2:** 🔒 **Screen-lock jolt fix** (Gregory Dec 25, 2026) — tapping Screen lock no longer jolts the page up: scroll position is captured on pointerdown before the browser focus-scrolls the button (and focus is prevented), then restored sync + rAF + timers; status line reserves two lines so lock/unlock text can't grow/shrink and shove the board; Lock/Pause buttons are fixed-width nowrap so label changes never wrap the row.

**v1.3.1:** 🌟🌿 **+1 star and stalk counters** (Gregory Dec 25, 2026) — pills above the board and a counter line on the board itself track 🌟 +1 stars collected and 🌿 stalks passed, solo/endless and per-racer (P1/P2) in races; end screen shows both counts. Stalks are counted when you pass one (floor or ceiling); old saved runs resume with the stalk count starting from where the save left it.
**v1.3.0:** 🏆 A trophy now sits **underneath each difficulty you've beaten** (Gregory Dec 25, 2026) — beat Easy, Medium or Hard solo (reach the 🧈 butter) and a 🏆 appears under that setting on the home screen, saved on the device with the existing wins record (same record that unlocks Endless, so trophies already earned show right away). How to Play notes it.

**v1.2.9:** ❤️👆 Race heart pickups are now a drawn heart shape (glossy red heart, white outline, pulsing) — no pink bubble behind an emoji, which read as red floating bubbles on Gregory's phone (Dec 25, 2026). The 3·2·1 counter now **waits**: Play / Play again / Resume / race start land on a pulsing **👆 Tap to start!** screen (world frozen, no timer) and the countdown only proceeds after a tap/click/Space/POP (friend room: either racer's tap starts it, host broadcasts). Embedded narration predates this line.

**v1.2.8:** 🧈 The rare fast-falling small butter power-up is named **Butter Boost** (Gregory Dec 24, 2026) — name used in race info, How to Play, welcome, legend title/aria label (legend stays symbol-only 🧈), catch status (“🧈 Butter Boost! +1 ⭐”) and manifest.

**v1.2.7:** 🏁 Legend race power-ups are **symbol only** (Gregory Dec 24, 2026) — home legend 🏁 ❤️ · 🏁 🍃 · 🏁 🧈 and game legend ❤️ · 🍃 · 🧈, no words (meanings stay in How to Play/welcome and in title/aria labels).

**v1.2.6:** ❤️🍃 **Race hearts + shooting stalk leaves (Gregory Dec 24, 2026)** — in 2 Player Race only, random ❤️ hearts float by about every 6.5–11.5 seconds; grabbing one gives +1 health (can bank up to 2 extra). 🍃 Leaves — not popcorn — shoot out from the corn stalks and must be dodged: a leaf hit costs 1 heart, slows and knocks you back. Leaves are progressively more frequent and faster by difficulty (Easy every 3.4–5.2s at 250 speed · Medium 2.4–3.8s at 320 · Hard 1.5–2.6s at 395, tightening slightly near the butter). A rare 🧈 Butter Boost (small butter) also falls fast from the top in races (first chance after 9–17s, then every 18–32s) — catching it clears slow-down, surges you forward, gives +1 ⭐ and a brief safe flash. Bot seeks hearts/small butter and dodges leaves; friend-room host state carries hearts/leaves. Embedded narration predates this line.

**v1.2.5:** 🌟 More stars to gather (Gregory Dec 24, 2026) — main star chance 38% → 75% per obstacle, plus a 45% second star in a row offset after the obstacle (~3× the stars; each still +1 extra). Copy updated in intro/How to/welcome.

**v1.2.4:** ⏱️ 3-second get-ready countdown (3·2·1, big on the board) after hitting Play / Play again / New / Resume / race start — kernal hovers, taps don't skip it, auto-pop at GO so nobody drops; resume mid-run counts down frozen then resumes saved velocity; pause/tab-switch freezes the countdown; friend-room host broadcasts it so both racers count together. Embedded narration predates the countdown line.

**v1.2.3:** Launch build (Gregory Dec 24, 2026) — SVG logo/icon/OG wrappers for hosting.

**v1.2.2:** ♾️ Endless removed from the item legends (home + game screen).
**v1.2.1:** Item legend brought up under the ⏸️ Pause button on the game
screen (Gregory Dec 24, 2026) — the 🌽🌿/🌟/💥/🏁/🧈/♾️ legend now sits
directly under the Screen lock / Pause row instead of at the bottom of the
game screen. Home-screen legend unchanged.

**v1.2.0:** Top ▶ Play button now starts the game (was only a menu tab, already selected, so taps did nothing visible — Gregory Dec 24). Switches to Play panel then starts like ▶ Play Kernal Pop; relay mode shows create/join room prompt instead.

**v1.1.9:** ♾️ **Endless mode, locked until Easy + Medium + Hard are beaten
(Gregory Dec 24, 2026)** — home-screen ♾️ ENDLESS box shows 🔒 locked with
per-difficulty progress (😌 Easy ⬜/✅ · 🪽 Medium · 🚀 Hard); reaching the
🧈 butter **solo** on a difficulty marks it beaten (saved on device), and the
third win announces **♾️🔓 ENDLESS UNLOCKED!** on the win screen. Endless is
solo with your chosen difficulty's hearts/speed: **no butter, no finish —
obstacles keep spawning and keep counting** (♾️ n obstacles pill + canvas),
corn falls progressively faster (up to +120%), speed climbs with score, and
the run ends on last heart/ground. ♾️ Endless high score saved per difficulty
(home best line + HUD + end screen "🎉 New high score!"); leaderboard records
the score (not a win). Selecting a race turns Endless off; endless runs
save/resume. Embedded narration predates Endless/race and needs regenerating
if the new rules should be spoken.

**v1.1.8:** 🏁 **2 Player Race section (Gregory Dec 24, 2026)** — home-screen 🏁 2 PLAYER RACE picker: 🍿 Solo / 🤖 Vs Bot (race the computer on the same course) / 👥 Human same screen (P1 left tap/Space/W, P2 right tap/↑/L, big POP buttons) / 🔗 Friend Room online via multi-relay MQTT (**human only — no bots fill the room**, host-authoritative snapshots, room code + share link `?room=CODE`, 💬 room chat with quick emojis). Hearts apply to every racer (Easy 3 · Medium 2 · Hard 1); hitting an obstacle costs a heart **and slows you down** (knockback + 🐌 drag), getting stuck behind an obstacle drags you toward the back, clean racers recover forward, and **hitting the back of the screen fails you** (red ⚠️ BACK = FAIL zone) — other racer wins; first to the 🧈 butter also wins. Embedded narration regenerated (British male) with the race rules.

**v1.1.7:** ❤️ **Hearts + faster falling corn (Gregory Dec 24, 2026)** — hitting a corn cob/stalk costs 1 heart instead of ending the run: 😌 Easy 3 hearts · 🪽 Medium 2 · 🚀 Hard 1 (last heart lost = run over; ground still ends the run). Each obstacle can only cost one heart, with a 1.25s safe-flash + little bounce; hearts shown in the HUD pill, on the canvas, and on the difficulty buttons (lost hearts turn 🖤). 🌽 Corn fall speed now tiers up (Easy 42 · Medium 60 · Hard 80 base) and rises progressively up to +75% as you near the butter. Old saves resume with full hearts for their difficulty. Embedded narration regenerated for the new rules.

**v1.1.6:** 📐 **Game-screen layout (Gregory Dec 24, 2026)** — size slider + 🔓 Lock size moved to the **top** of the game screen (under Back/Exit, above the board); 🔓 Screen lock + ⏸️ Pause sit tight directly under the game window; scoring legend added at the **bottom** of the game screen (home legend kept). Help/welcome copy updated to "slider at the top" — embedded narration still says "under the board" and needs regenerating if that phrase matters.

**v1.1.5:** ▶️ **Play button tap fix + 🔓 screen lock default OFF** — Gregory reported the top Play button not functioning: Play/Resume/Play-tab now respond on pointerdown as well as click (deduped, so a swallowed click in the phone preview can't eat the tap), buttons get `touch-action:manipulation`, and entering the game scrolls the board into view with a fallback. Screen lock no longer auto-locks on entering a run or resuming from pause, and unlocks on exit — default OFF, tap 🔓 Screen lock to lock manually (double-tap to unlock).

**v1.1.4:** 🔊 **Narrate works in the phone preview** — Gregory reported Narrate still unavailable in Kernal Pop: the in-app file preview/WebView has no `speechSynthesis`, so the button could only say unavailable. Narration is now **pre-recorded (British male) and embedded in the page** (welcome = How to Play + Rules + Good to Know, help = full How to list), tap again to stop; speechSynthesis stays as fallback. Regenerate the embedded audio if the rules text changes.

**v1.1.3:** 🩹 **Won't-open fix** — removed all four whole-page MutationObservers (music, support, master sound, narrator) that rescanned the DOM on every change; buttons are static and bound at boot, welcome calls `PMNarrate.scan()` on open. Removed a stray `</script>` after the leaderboard and the welcome auto-focus. Fresh-named proof copy `kernal-pop.html` (same build) so the phone app can't serve a cached frozen `index.html`.

**v1.1.2:** 📜 **No more scroll jump** — starting a run now jumps straight to the game board (instant, no smooth scroll up to the logo), and Pause / Keep going / screen-lock taps keep the page exactly where it is (scroll position preserved, buttons blur after tap, control widths fixed so labels don't rewrap, scroll-anchoring off).

**v1.1.1:** ⚡ **Faster opening** — logo 512→384px (50→31KB) preloaded, icons quantized (192: 64→25KB, 512: 354→109KB), all four whole-page MutationObservers coalesced to one scan/frame, GoatCounter + service-worker registration deferred to idle/after load, hidden customize-preview/board no longer drawn at boot, backdrop blur removed, narrator no longer enumerates voices at boot.

**v1.1.0:** 🌿 **Random-sized stalks from floor AND ceiling** (Gregory Dec 24, 2026) — stalk obstacles now grow up from the floor (bright green, soil mound, fly over) or hang from the ceiling (deep green/teal, gold tassel, fly under), each with random length (difficulty range) and random thickness; mix 40% falling cob / 30% ceiling stalk / 30% floor stalk; stars sit on the safe side; loss screen names floor vs ceiling stalk; old saves keep their stalks as ceiling stalks.

**v1.0.9:** 🔊 **Narrator learns How to Play + Rules** — tapping Narrate on the welcome now speaks How to Play, Rules and Good to Know in full (not just the slide on screen); flipping slides no longer stops it, a stuck/silent utterance is skipped after ~8s so narration keeps going, and poor network voices fall back to the device default voice.

**v1.0.8:** 🔊 **Sound: ON/OFF master toggle** on the home screen — controls music + sound effects together (overrides the separate 🎵 Music / 🔊 Effects toggles, which keep their own settings), saved on this device, default ON at a comfortable volume (music/effects turned down — was loud). 🗣️ **Narrate fixed for Android phones** — tapping 🔊 Narrate in How to play / Welcome now speaks reliably (no cancel-before-speak, on-device voice preferred, shorter chunks, tap again to stop); Narrate speaks on tap even when master Sound is OFF.

**v1.0.6:** Puppy removed (Gregory Dec 24, 2026: "just use corn cobs and stalks") — obstacles are only 🌽 falling raw corn cobs and 🌿 ceiling corn stalks; logo/icons/OG regenerated (corn cob + stalk + butter, no puppy); old saves convert eater obstacles to corn/stalk on resume.
Flappy-style PopMash game: tap / click / Space to pop the winged popcorn kernal up
and dodge 🌽 falling raw corn cobs and 🌿 random-sized corn stalks from the floor and ceiling (+1 per obstacle) — **no tubes (Gregory Dec 24, 2026)**, grab 🌟 stars (+1 extra).
**🧈 Butter goal (v1.0.2, Gregory Dec 24, 2026):** the popcorn is trying to get to
the butter at the end — after the last obstacle a glowing 🧈 BUTTER dish flies in;
fly into it to WIN (big 🧈🏆 announcement, leaderboard win). Finite runs:
😌 Easy 10 obstacles (small) / 🪽 Medium 15 / 🚀 Hard 20 (big + fast), progress pill + canvas 🧈 x/goal,
"Butter ahead" status after the final obstacle, loss screen says how many obstacles away
the butter was. Hitting a corn cob/stalk costs 1 heart (Easy 3 · Medium 2 · Hard 1); ground ends the run; ceiling just stops you.
🥉 10 · 🥈 25 · 🥇 50 medals; speed climbs a little with score. Old endless saves
normalize to a butter finish on resume.

**v1.0.1:** First build (Dec 24, 2026). Gregory: "Make a flappy bird game call it
something different" + popcorn, tap pops/jumps obstacles. Working name
Working name was Kernal Flap; **Gregory renamed it PopMash Kernal Pop
Dec 24, 2026** and the chosen logo now reads KERNAL POP
(`logo-options/kernal-pop.webp`, installed as `logo.webp`/icons/OG).

Full PopMash kit: PopMash Home top+bottom (static, in-flow), Exit to Main Menu,
🎨 Customize Popper tab (8 kernal colours × 6 hats × 6 wing colours, saved),
music master On/Off + ⏭️ Switch track (🎵 Popcorn Pop / 🪽 Sky Groove /
🌙 Midnight Flight), 🔊 SFX, Install/Share, 💬 Support & Feedback +
💡 Suggest a Game popups (auto-email popmashgames@gmail.com, thank-you),
🏆 Community Leaderboard (username only, 👑 #1 / 🏆 rest; reach butter = win, points = score),
👋 welcome slides with Skip, ❓ How to Play + 🔊 Narrate, ❤️ Donate small at very
bottom, 📐 size slider 55–150% + lock (double-tap unlock), 🔒 screen lock
(auto-locks on Play, double-tap to unlock), pause (P / ⏸️), exit saves run for
Resume, best per difficulty saved, home-first, GoatCounter `/kernalpop/` + `?src=`.

Planned launch: repo `popmash-kernal-pop`, https://kernalpop.pages.dev/
(add repo to Cloudflare GitHub App selected repos first; hub card Arcade Games;
counter/analytics add; FB/IG/X posts in `social-drafts.md`).
Launch assets will need text-SVG wrappers (logo/icon/og) for the text-only
GitHub push, like Snake/Crazy 8s — binary logo.webp/icon PNGs/og-card.png local only.

Tests: 8 inline scripts + sw.js `node --check` clean, manifest valid.
Core sim (seeded autopilot, v1.0.2): Easy 40/40 butter wins, Medium 40/40,
Hard 17/40; obstacles never spawn past goal, win only after all obstacles passed,
butter spawns past final obstacle, no-tap ground death verified. jsdom click-through: welcome, customize
(hat saves), difficulty, Play (screen locks), tap flap, pause/save, exit/resume,
support/suggest popups, donate, narrate button, music buttons, home links — pass
(one test-stub AudioContext error in music module, not a game bug).
Not real-phone tested — Gregory proofing = launch gate.
- v1.4.8 — 🥽 **Kernal Pop VR v1.1.0** (kernalpop.pages.dev/vr/): correct eye height (rig was lifting the player 1.6 m), pause/resume (menu/voice/headset-off/RESUME button), ray reticle + ray stops at hit, poke can't pop stalks/bombs, combo + level-up callouts, menu fits + clickable in preview, sound toggle honoured, geometry-leak fixes.
