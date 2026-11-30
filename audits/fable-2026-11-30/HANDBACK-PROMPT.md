To: Silent Mind App — Executor

Goal: Make the app simpler and gentler: one tap from home into a meditation, no sudden bowl strikes, 5 meditations instead of 8, and 4 help pages that each have a picture.

Agree with Richard:
1. Sudden ding: yes. Every recorded strike goes from silence to full level in under 0.1 s.
2. "Pauses" name and icon: yes. A bullet-list icon and a noun read as a log.
3. Too many features: yes. 11 sessions and 8 help pages over 3 tabs, with one question asked twice.
4. Home screen: yes. Starting takes two screens and two taps today.
5. Relevance of pauses: partly. All are sound, but three are copies of others.
6. Learn pictures: yes. Four of eight sections have none, and one photo is used twice.

Changes, in build order:

1. **Change:** Make two soft rim sounds, `rim-short` and `rim-long`, with no tap at the start.
   **Where:** `tools/render_audio.py`, `audio/manifest.json` → `app/audio/clips/`.
   **Sound or picture:** Source: a steady stretch of the rim recording Richard picks (see choices), no tap, no rattle. `rim-short`: 5 s (1.5 s in, 1.5 s steady, 2 s out). `rim-long`: 9 s (2.5 s in, 3 s steady, 3.5 s out). Smooth fades. Peak −14 dBFS, 6 dB under today's strikes. Where the take has it, use the bowl's own ring-out as the fade out.
   **Why:** A sound that swells cannot startle. **Size:** M. **Risk:** A rattle or click in the chosen stretch.

2. **Change:** Replace every strike in the pauses with the rim sounds.
   **Where:** `app/content/sessions.json` → every `sounds` list: `tap-short` → `rim-short`, `tap-long` → `rim-long`. Re-render `audio/pauses/`.
   **Why:** Point 1. **Size:** S. **Risk:** Sounds overlapping the next step; check the 1-minute session.

3. **Change:** Rebuild the three singing passages so each fades in from silence, with no tap and no stray strikes.
   **Where:** `sessions.json` → "Five minutes of singing" and "The evening pause"; clips `tap-and-sing-long`, `sing-1`, `sing-2`.
   **Exact new words:** "Five minutes of singing", recorded text at 0:45: "Notice how the tone rises and settles."
   **Sound or picture:** 2.5 s fade in on each passage. Remove the strikes now heard at 1:03, 1:08 and 3:15.
   **Why:** Words and sound disagree today. **Size:** M. **Risk:** Timings drifting from the on-screen steps.

4. **Change:** The timer uses `rim-long` for open, close and in-between; remove the "Bowl sound" card.
   **Where:** `app/js/app.js` → Bowl timer screen and timer run.
   **Why:** Point 1, and one setting fewer. **Size:** S. **Risk:** An old saved sound choice; ignore it.

5. **Change:** Remove the opening and closing bowl from both listens, at all four lengths.
   **Where:** `tools/render_audio.py` → `app/audio/long/`; `sessions.json` → `listens` notes.
   **Exact new words:** Singing bowls: "Play it quietly in the background, or sit and listen. It fades in and out gently." Crystal: "The Signature 3D Sound Bath: crystal singing bowls, recorded for headphones. It's a separate listening experience, not the sound of your bowl. It fades in and out gently."
   **Sound or picture:** 8 s fade in, 20 s fade out, then nothing.
   **Why:** The closing strike is 22 dB louder than the faded music before it. **Size:** M. **Risk:** Large files; saved copies must refresh.

6. **Change:** Cut three sessions.
   **Where:** `sessions.json` → remove "Desk reset", "Open and close", "The short evening pause"; remove the code that features a pause by time of day.
   **Why:** Copies of sessions that stay. **Size:** S. **Risk:** Old links to removed sessions must open home; saved-sound counts must match.

7. **Change:** Replace Today and Pauses with one home screen.
   **Where:** `app/js/app.js` → Today and Pauses screens; `app/css/app.css`.
   **Exact new words:** Greeting as now. Switch: "With my bowl" | "Recorded bowl". Group headings: "Just listen", "Timer". Last line: "New to your bowl? Learn to make it sing".
   **Sound or picture:** Card photo `img/qm-first.jpg`, cropped short.
   **Layout:** One card (photo, name, length, large Begin) showing the last meditation played; "One quiet minute" on first visit. The switch sits directly under Begin, with no card or question. Below: the other meditations, the two listens, the timer, then the lesson line, which hides once the lesson has been finished.
   **Why:** Point 4. **Size:** L. **Risk:** Card and switch must fit 360×640 with nothing cut off.

8. **Change:** Remove the screen shown before each meditation; Begin or a row tap starts it at once.
   **Where:** `app/js/app.js` → play screen. Listens and the timer keep their options screen.
   **Why:** One tap, one question. **Size:** M. **Risk:** iPhone sound must still start inside the tap.

9. **Change:** Two tabs with new names and icons.
   **Where:** `index.html` navigation and icon set; finished screen.
   **Exact new words:** Tabs: "Meditate", "Learn". Finished screen second button: "Another meditation".
   **Sound or picture:** Meditate: the existing bowl-with-ripples icon. Learn: a simple open book. Settings: a true cog.
   **Why:** Point 2. **Size:** S. **Risk:** The installed app's start address must still open home.

10. **Change:** Merge Learn to four sections.
    **Where:** `app/js/app.js` → Learn articles and lesson screen.
    **Exact new words:** In "If it rattles or won't sing yet", the text of "Is it me, or the bowl?" becomes its last part under the heading "Is it me, or the bowl?", unchanged.
    **Why:** Point 3. **Size:** M. **Risk:** Links from the lesson and its reply text must point to the merged page.

11. **Change:** One picture per Learn section, in the list and on the page.
    **Where:** `app/js/app.js` → Learn; `app/img/`.
    **Sound or picture:** Make it sing: `qm-first.jpg`. If it rattles: `qm-day.jpg`. Sound comfort: `qm-open.jpg`. Caring: `mb-care.jpg`. First look in the Mad Lemon Media folders for the gold lettered bowl: striker on the rim with no hand on the bowl's side; bowl on fingertips; bowl with cloth or case. Check each against the photo rules. No new shoot.
    **Why:** Point 6. **Size:** S. **Risk:** In `qm-first.jpg` a hand touches the bowl's side, against the lesson.

12. **Change:** Merge About and the install help into one "Settings and about" page.
    **Where:** `app/js/app.js` → Settings; remove "This app" from Learn.
    **Why:** Privacy text is in three places. **Size:** S. **Risk:** The home install card must still link to the install steps.

13. **Change:** Shorten the welcome photo so all three choices show on a small phone.
    **Where:** `app/css/app.css` → welcome.
    **Why:** The lesson button is hidden at 360×640. **Size:** S. **Risk:** None.

14. **Change:** Lower "Tap, then sing" by 4 dB.
    **Where:** `audio/manifest.json` → `tap-and-sing`.
    **Why:** It is the loudest clip. **Size:** S. **Risk:** None.

Remove or merge:
- Desk reset, Open and close, The short evening pause: removed.
- Today and Pauses: into home.
- "Is it me, or the bowl?": into "If it rattles or won't sing yet".
- "Where your bowl sits": into the Make it sing page.
- About, install steps: into "Settings and about".
- "Did your bowl sing?": finished screen only.
- `tap-long`, the Long ring: retired. Do not clean its hiss.

Needs Richard's choice:
- Rim recording: 4 inch bowl 2 (my pick, lower and softer) or 3.5 inch bowl.
- Main tab name: Meditate (my pick), Play, or Quiet moments.
- "Singing bowls" listen has loud strikes inside the recording (first at 0:15): soften them (my pick), choose another stretch, or leave.
- Learn pictures: gold lettered bowl throughout if the photos exist (my pick), or two bowl designs.

Do not change:
- With my bowl / Recorded bowl, and all "with my bowl" wording.
- The lesson's two "Hear it first" strikes.
- The player, the finished screen and the sign-up card rules.
- Saving sounds for use without the internet, text size, the evening look.
- No account, no tracking, no narrator, house wording.
- The two faint knocks in the crystal recording: leave them.

Checks after the build:
- Sound on, medium volume: play every meditation in Recorded bowl. Nothing may make you jump.
- Play a 5-minute listen to the end. It must fade to silence with no final sound.
- Timer, 1 minute: soft open and close.
- First visit: welcome shows all three choices; home shows Begin without scrolling.
- One tap on Begin starts sound, also with the silent switch on and from the lock screen.
- Installed copy: old saved sounds are replaced, and Settings shows the right saved count.
- Flight mode: saved meditations still play.
