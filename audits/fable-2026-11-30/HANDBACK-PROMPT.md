To: Silent Mind App — Executor

Goal: Make the app simpler and gentler: one tap from home into a meditation, no sudden strikes, 5 meditations instead of 8, and 4 help pages, each with a picture.

Agree with Richard:
1. Sudden ding: yes. Every strike goes from silence to full level in under 0.1 s.
2. "Pauses": yes. A bullet-list icon and a noun read as a log.
3. Too many features: yes. 11 sessions, 8 help pages, 3 tabs.
4. Home screen: yes. Starting takes two screens and two taps.
5. Relevance: partly. All are sound, but three are copies of others.
6. Learn pictures: yes. Four of eight sections have none; one photo is used twice.

Changes, in build order:

1. **Change:** Make two soft rim sounds, `rim-short` and `rim-long`, with no tap at the start.
   **Where:** `tools/render_audio.py`, `audio/manifest.json` → `app/audio/clips/`.
   **Sound or picture:** Source: a steady stretch of the rim recording Richard picks, no tap, no rattle. `rim-short`: 5 s (1.5 s in, 1.5 s steady, 2 s out). `rim-long`: 9 s (2.5 s in, 3 s steady, 3.5 s out). Peak −14 dBFS, 6 dB under today's strikes. Use the bowl's own ring-out as the fade out where the take has it.
   **Why:** A swell cannot startle. **Size:** M. **Risk:** A rattle in the chosen stretch.

2. **Change:** Replace every strike in the pauses with the rim sounds.
   **Where:** `app/content/sessions.json` → every `sounds` list: `tap-short` → `rim-short`, `tap-long` → `rim-long`. Re-render.
   **Why:** Point 1. **Size:** S. **Risk:** Sounds overlapping the next step.

3. **Change:** Rebuild the three singing passages so each fades in from silence, with no tap.
   **Where:** `sessions.json` → "Five minutes of singing" and "The evening pause"; clips `tap-and-sing-long`, `sing-1`, `sing-2`.
   **Exact new words:** "Five minutes of singing", recorded text at 0:45: "Notice how the tone rises and settles."
   **Sound or picture:** 2.5 s fade in on each passage. Remove the strikes now heard at 1:03, 1:08 and 3:15. Also lower the lesson's `tap-and-sing` clip by 4 dB.
   **Why:** Words and sound disagree. **Size:** M. **Risk:** Timings drifting from the on-screen steps.

4. **Change:** The timer uses `rim-long` for open, close and in-between; remove the "Bowl sound" card.
   **Where:** `app/js/app.js` → Bowl timer screen and timer run.
   **Why:** One setting fewer. **Size:** S. **Risk:** Old saved sound choice.

5. **Change:** Remove the opening and closing bowl from both listens, at all four lengths.
   **Where:** `tools/render_audio.py` → `app/audio/long/`; `sessions.json` → `listens` notes.
   **Exact new words:** Singing bowls: "Play it quietly in the background, or sit and listen. It fades in and out gently." Crystal: "The Signature 3D Sound Bath: crystal singing bowls, recorded for headphones. It's a separate listening experience, not the sound of your bowl. It fades in and out gently."
   **Sound or picture:** 8 s fade in, 20 s fade out, then nothing.
   **Why:** The closing strike is 22 dB louder than the music before it. **Size:** M. **Risk:** Saved copies must refresh.

6. **Change:** Cut three sessions.
   **Where:** `sessions.json` → remove "Desk reset", "Open and close", "The short evening pause"; remove the time-of-day featured pause.
   **Why:** Copies of others. **Size:** S. **Risk:** Old links must open home; saved-sound counts must match.

7. **Change:** Replace Today and Pauses with one home screen.
   **Where:** `app/js/app.js` → Today and Pauses screens; `app/css/app.css`.
   **Exact new words:** Greeting as now. Switch: "With my bowl" | "Recorded bowl". Group headings: "Just listen", "Timer". Last line: "New to your bowl? Learn to make it sing".
   **Sound or picture:** Card photo `img/qm-first.jpg`, cropped short.
   **Layout:** One card (photo, name, length, large Begin) showing the last meditation played; "One quiet minute" on first visit. The switch sits under Begin, with no card or question. Below: the other meditations, the listens, the timer, then the lesson line, which hides once the lesson is finished. Also shorten the welcome photo so all three choices show at 360×640.
   **Why:** Point 4. **Size:** L. **Risk:** Card and switch must fit 360×640.

8. **Change:** Remove the screen before each meditation; Begin or a row tap starts it at once.
   **Where:** `app/js/app.js` → play screen. Listens and the timer keep theirs.
   **Why:** One tap. **Size:** M. **Risk:** iPhone sound must start inside the tap.

9. **Change:** Two tabs with new names and icons.
   **Where:** `index.html` navigation and icon set; finished screen.
   **Exact new words:** Tabs: "Meditate", "Learn". Finished screen second button: "Another meditation".
   **Sound or picture:** Meditate: the existing bowl-with-ripples icon. Learn: an open book. Settings: a true cog.
   **Why:** Point 2. **Size:** S. **Risk:** The installed app must still open on home.

10. **Change:** Merge Learn to four sections.
    **Where:** `app/js/app.js` → Learn articles and lesson screen.
    **Exact new words:** None. The text of "Is it me, or the bowl?" becomes the last part of "If it rattles or won't sing yet", under its own title.
    **Why:** Point 3. **Size:** M. **Risk:** Links from the lesson must point to the merged page.

11. **Change:** One picture per Learn section.
    **Where:** `app/js/app.js` → Learn; `app/img/`.
    **Sound or picture:** Make it sing: `qm-first.jpg`. If it rattles: `qm-day.jpg`. Sound comfort: `qm-open.jpg`. Caring: `mb-care.jpg`. First look in the Mad Lemon Media folders for the gold lettered bowl: striker on the rim with no hand on its side; on fingertips; with cloth or case. Check each against the photo rules. No new shoot.
    **Why:** Point 6. **Size:** S. **Risk:** In `qm-first.jpg` a hand touches the bowl's side.

12. **Change:** Merge About and the install help into one "Settings and about" page.
    **Where:** `app/js/app.js` → Settings; remove "This app" from Learn.
    **Why:** Privacy text is in three places. **Size:** S. **Risk:** The home install card must still reach the install steps.

Remove or merge:
- Desk reset, Open and close, The short evening pause: removed.
- Today, Pauses: into home.
- "Is it me, or the bowl?": into "If it rattles or won't sing yet".
- "Where your bowl sits": into the Make it sing page.
- About, install steps: into "Settings and about".
- "Did your bowl sing?": lesson's finished screen only.
- Long ring (`tap-long`): retired. Do not clean its hiss.

Needs Richard's choice:
- Rim recording: 4 inch bowl 2 (my pick: lower, softer) or 3.5 inch bowl. I heard neither.
- Main tab name: Meditate (my pick), Play, or Quiet moments.
- Loud strikes inside the "Singing bowls" recording (first at 0:15): soften (my pick), use another stretch, or leave.
- Learn pictures: gold lettered bowl throughout if the photos exist (my pick), or two bowl designs.

Do not change:
- All "With my bowl" wording.
- The lesson's two "Hear it first" strikes.
- The player, finished screen and sign-up card rules.
- Offline saving, text size, the evening look.
- No account, tracking or narrator; house wording.
- The two faint knocks in the crystal recording.

Checks after the build:
- Play every meditation in Recorded bowl. Nothing may make you jump.
- Play a 5-minute listen to the end: it fades to silence, with no final sound.
- Timer: soft open and close.
- First visit: welcome shows all three choices; home shows Begin.
- One tap on Begin starts sound, also with the silent switch on.
- Installed copy: old saved sounds are replaced.
- Flight mode: saved meditations play.
