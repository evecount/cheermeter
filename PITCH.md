# CheerMeter — Pitch scripts

## 60-second pitch (9:00pm, cheer vote)
"Every hackathon says the same thing: cheers pick the Top 5. Then what actually happens? The biggest table wins. The team nearest the judges wins. Nobody measured anything.
We built the measuring thing. This is CheerMeter — live, in your browser, right now.
[OPEN LIVE URL, enable mic]
When I pitch, you cheer, it counts — peak volume, sustained energy, one fair score, on a leaderboard everyone can see. Top 5, no arguments, no favouritism.
Built tonight, in the 60-minute build window, for tonight's 9pm vote. Don't take my word for it — prove it works. When I say go, cheer for CheerMeter as loud as you can… GO!"
[Room cheers, meter spikes live — that spike IS the demo and the vote]

## 3-minute pitch (if Top 5, 9:45pm)
1. Problem: cheer voting is universal and completely unmeasured — biased by table size, position, judge hearing.
2. Demo recap: show the leaderboard from the 9pm round, with the actual scores.
3. How it works: Web Audio API in the browser, RMS -> decibels, score = sustained average x10 + peak x2, 60s countdown matching the pitch format, Top 5 highlighted, stored locally, no server, no sign-up, works on any phone/laptop.
4. Why it matters beyond tonight: any live audience vote — demo days, classrooms, pitch nights, talent shows — fair, auditable, fun.
5. Close: "You already used it to pick us. That's the product working."

## Demo checklist
- Open live URL on the venue screen / your phone BEFORE pitching, enable mic, allow permission.
- Enter team name "CheerMeter" in the box.
- Have the meter visible when you call for the cheer.
- Backup: if venue mic permission fails, clap-test screenshot in README/repo.

**Pitch order: CheerMeter goes LAST.** Use it: measure every other team on our own leaderboard as they pitch, then close the night with our cheer on a board the room has watched fill up.

## Update, later that night (team decisions, live)
- Cheer runs are now **15 seconds**, and the leaderboard ranks by **highest reading only** — one massive peak beats a long average.
- Scale is 50–300 with a prize ladder: 100 👍, 140 😎, 180 🍺, 200 🚀, 220 🍋, 240 🏆, 260 🔥🥃, 280 👑, 300 🌈🪙 — every prize accumulates and keeps raining until the next team starts.
- The app's first screen is the whole experience; leaderboard, this deck and the pitch sit in compact columns below it.
