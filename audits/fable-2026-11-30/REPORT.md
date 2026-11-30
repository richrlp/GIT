# Silent Mind: Quiet Moments — review for Richard (30 Nov 2026)

## Verdict

1. You are right on all six points. The app is well made, but it starts every recorded sound with a sudden strike, and it spreads 11 sessions and 8 help pages over too many screens.
2. The fix is mostly removing: 8 pauses become 5, 8 help pages become 4, three tabs become two, and the home screen becomes one Begin button.
3. The one real piece of new work is a soft rim sound, made from our own rim recordings, to replace every strike except the two in the lesson.

## What I could and could not check

I reviewed the **live app** at app.silentmindbowls.com at iPhone size (390×844) and small Android size (360×640), in both "With my bowl" and "Recorded bowl". I read its code and wording, and I measured its sound files.

I could **not** open the folders on your computer from where I ran. That means I did not see: the source rim recordings (`audio/src/`), `tools/render_audio.py`, the docs and `CHECKLIST.md`, the Obsidian notes (including the photo rules in `Silent Mind Content Do's and Don'ts.md`), the Mad Lemon Media photo folders, or the step17 screenshots and listening page. I also cannot listen; my sound findings are measurements, not a listening test. Where this limits an answer, I say so in that section.

My screenshots are in `screens/` next to this report. Full-page shots show the tab bar across the middle of the picture; that is how the capture works, not a fault in the app.

---

## 1. Sudden ding — I agree

**What I saw.** Every recorded bowl sound goes from silence to full level in under a tenth of a second.

| Where | What plays now | Measured |
|---|---|---|
| All 8 pauses, recorded bowl | 28 sounds in total. 23 are strikes ("Long ring" or "Short ring"). | Silence to full in 0.01–0.07 s. The first strike of each pause is the loudest sound in it. |
| "Five minutes of singing" | Opens with a soft tap, then singing. | Two extra strikes at 1:03 and 1:08, out of silence, while the screen says "Notice how the tone builds and steadies". The third round (3:15) also starts with a sudden strike. |
| Bowl timer | A strike to open, to close, and in between if chosen. | Same strikes, after 3 seconds of silence. |
| Both long listens | A strike to open and a strike to close. | The opening strike plays 0.4 s after you tap Begin. The closing strike comes after the music has faded almost to nothing, and is about 22 dB louder than the sound just before it. This is the worst one: it lands when the listener is most relaxed, or asleep. |
| "Singing bowls" listen | Strikes inside the recording itself. | About 12 in the 5-minute version. The one at 0:15 is the loudest moment in the whole app, a jump of about 10 dB. |
| "Make it sing" lesson | "A tap" and "Tap, then sing" buttons. | Sudden, but you pressed a button that says "A tap". |

Screens: `iphone-13-player-rec.jpg`, `iphone-09-timer.jpg`, `iphone-08-setup-listen.jpg`.

**Recommendation.** Make two soft rim sounds from our own rim recording, with no tap at the start:

| New sound | Replaces | Length | Fade in | Steady | Fade out | Level |
|---|---|---|---|---|---|---|
| Soft rim, short | Short ring | 5 s | 1.5 s | 1.5 s | 2 s | Peak about 6 dB lower than today's strike |
| Soft rim, long | Long ring | 9 s | 2.5 s | 3 s | 3.5 s | Same |

You asked for "a couple of seconds". I suggest 5 and 9 seconds in total, because a rim sound that rises and falls inside 2 seconds still feels like a bump. The steady part is only 1.5 to 3 seconds. Where the recording has it, the fade out should be the bowl's own ring after the striker lifts, which sounds more natural than a volume fade.

- **Pauses:** every strike becomes a soft rim sound, short for short and long for long. The timings already leave enough room.
- **Five minutes of singing:** rebuild the three singing passages so each one fades in from silence with no tap, and remove the two stray strikes at 1:03 and 1:08.
- **Timer:** open, close and in-between all use the long soft rim sound. The "Short ring / Long ring" choice goes, which also removes a setting.
- **Long listens:** remove the opening and closing bowl completely. The recordings already fade in and out by themselves. Nothing should play after the fade out.
- **"Singing bowls" listen:** the strikes inside the recording need softening or a different stretch of the recording. This needs your ear on the listening page; I can only say the jumps are there.
- **Lesson:** keep both strikes. The owner asks for them and needs to hear what a tap sounds like. Bring "Tap, then sing" down by about 4 dB so it matches the rest.
- **With my bowl:** no change. The owner makes the sound, so it cannot surprise them.

**Which rim recording.** I could not open or hear the two source files. My reasoned pick is the **4 inch bowl 2** recording: a 4 inch bowl is lower and less piercing than a 3.5 inch one, which suits a sound meant to be gentle. The stretch used should be steady singing with no tap and no rattle, at least 4 seconds long. If that file has no such stretch, use the 3.5 inch one. This is a choice for your ear, so it is in the hand-back as your decision.

## 2. The name and icon "Pauses" — I agree

**What I saw** (`iphone-03-pauses.jpg`). The icon is three bullet lines, which is the usual sign for a list, a menu or a history. The word "Pauses" also reads like "things that are paused". Together they look like a log.

Other icons:

| Icon | Finding |
|---|---|
| Today (sun) | Clear, but it nearly matches the Settings icon right above it. Odd at night too. |
| Settings (top right of Today) | Drawn as a circle with eight rays. It looks like a second sun, not a gear. See `android-02-today.jpg`. |
| Learn (bowl with striker) | The best icon in the app, but it says "bowl", not "help". |
| "Your turn" (bowl with ripples) | Clear. |

**Three name options for the main tab**

| Name | Icon idea | Note |
|---|---|---|
| **Meditate** (my pick) | The bowl with sound ripples above it (already drawn in the app) | It is your own word for it, and it is an action, so it cannot read as a log. |
| Play | A play triangle in a circle | Nice double meaning with playing the bowl, but vague. |
| Quiet moments | The bowl with ripples | Matches the app name, but long for a tab. |

With the home screen in point 4, the Today tab and the Pauses tab become one tab, so the app has two tabs: **Meditate** (bowl with ripples) and **Learn** (an open book, so two bowls do not sit side by side). Settings gets a proper cog.

## 3. Too many features in too many places — I agree

There are 11 things to play, 8 help pages and 3 option screens, reached from 3 tabs. The question "Is your bowl with you?" is asked on Today and again before every pause.

| Feature or screen | Reached from | Recommendation | Why |
|---|---|---|---|
| Welcome (first visit) | Opening the app | Keep, shorten the photo | On small Android the "Learn to make it sing first" button is below the screen edge (`android-01-welcome.jpg`). |
| Today | Tab | Merge into new home | Owners open the app to begin, not to read a dashboard. |
| Time-of-day featured pause | Today | Remove | The home changes without the owner knowing why. |
| "A quick pause" list | Today | Remove | Repeats the Pauses list. |
| Pauses list | Tab | Merge into new home | One list, one place. |
| Screen before each pause (bowl question + Begin) | Any pause | Remove for pauses | An extra tap and a repeated question (`android-07-setup-minute.jpg`). |
| "With my bowl / Recorded bowl" switch | Today and every pause | Keep once, on home | It is the app's best idea; it only needs asking once. |
| Player | Any session | Keep | Works well. |
| Finished screen | End of session | Keep | Calm, no scores. |
| Sign-up card | Finished screen, from the second session | Keep as is | Small, shown once, never a pop-up. It meets your 20 Oct rule. |
| Bowl timer | Pauses | Keep, one sound | Owners who sit on their own want it. Drop the sound choice. |
| Long listens (2) | Pauses | Keep, move to home list | What people use in bed or with headphones. |
| Make it sing lesson | Welcome, Today, Learn | Keep | The main reason a new owner opens the app. |
| If it rattles or won't sing yet | Learn, lesson | Keep | The next thing a new owner needs. |
| Is it me, or the bowl? | Learn, rattles page | Merge into the rattles page | Same worry, same moment. |
| Where your bowl sits | Learn | Merge into Make it sing | It is step one of the lesson and already half-repeated there. |
| Sound comfort | Learn | Keep | Short and sensible. |
| Caring for your bowl | Learn | Keep | Owners ask this. |
| Keep it on your home screen | Today card, Learn | Move to Settings | It is about the app, not the bowl. The small card on home stays. |
| About Silent Mind | Learn, Settings | Merge into Settings | The privacy text is now in three places. |
| Settings | Gear on Today | Keep, becomes "Settings and about" | One place for everything about the app. |
| "Did your bowl sing?" card | Lesson page and its finished screen | Keep on the finished screen only | Asking before they try makes no sense. |

Result: 2 tabs, 8 things to play, 4 help pages, 1 settings page.

## 4. The home screen — I agree

**What I saw** (`android-02-today.jpg`). The first thing on the home screen is a question, not a meditation. On the small Android the Begin button is the last thing visible, touching the tab bar. Tapping Begin opens another screen that asks the question again and has a second Begin button. So it takes two taps and two screens to start.

**New home screen, top to bottom**

1. A short greeting ("Good morning") and the settings cog.
2. One card: a photo, the name of one meditation, its length, and a large **Begin** button. One tap on Begin starts it straight away. The card shows the meditation you played last time. On the first visit it shows "One quiet minute".
3. Directly under the button, one slim switch: **With my bowl | Recorded bowl**. No question and no card around it.
4. Below, after scrolling: the other meditations as plain rows, then "Just listen" (the two listens) and "Timer". Tapping a meditation row starts it. Listens and the timer open their one options screen, because they need a length.
5. At the very bottom, one line of text: "New to your bowl? Learn to make it sing".

The card and switch must fit on the small Android screen with nothing cut off.

**How a first-time owner finds the lesson**
- The welcome screen already offers "Learn to make it sing first" as its second button. It only needs to be visible on small phones.
- The Learn tab is always one tap away, and the lesson is its first row.
- The one text line at the bottom of home stays until they have finished the lesson once, then disappears.

## 5. Are the pauses relevant? — Partly agree

They are relevant, and the writing is good. There are too many because three of them are copies of others with different words.

| Session | Verdict | Why |
|---|---|---|
| One quiet minute | Keep | The easiest way in. |
| Desk reset | Cut | The same minute with office words. |
| Open and close | Cut | The only two-part session, and the hardest to understand. The timer does this job. |
| Three notes | Keep | The core 3-minute session. |
| Five quiet minutes | Keep | The core 5-minute session. |
| Five minutes of singing | Keep | The only one that uses the rim, and the natural next step after the lesson. |
| The short evening pause | Cut | "Three notes" with evening words. |
| The evening pause | Keep | The only 10-minute session and the only one with a clear time of day. |
| Singing bowls (listen) | Keep | Background listening. Needs the fix in point 1. |
| Crystal bowls sound bath (listen) | Keep | Clearly labeled as a separate experience. |

**Final list: 5 meditations (1, 3, 5, 5 and 10 minutes), 2 listens and the timer.** That covers what owners use a bowl for: a short reset, a proper sit, playing the rim, winding down at night, and listening.

The list is the **Meditate** tab. The groups are: the five with no heading, then "Just listen", then "Timer".

## 6. Pictures in Learn — I agree

**What I saw** (`iphone-04-learn-full.jpg`). Your count is exact.

| Learn section | Picture now |
|---|---|
| Make it sing | `mb-cover.jpg`: black and gold set from above (case, cushion, bowl, striker) |
| If it rattles or won't sing yet | `qm-day.jpg`: gold bowl with lettering on its cushion, striker in front |
| Is it me, or the bowl? | None |
| Where your bowl sits | None |
| Sound comfort | `qm-open.jpg`: dark hammered bowl held in a palm |
| Caring for your bowl | `mb-care.jpg`: the same photo as Make it sing, cropped differently |
| Keep it on your home screen | None |
| About Silent Mind | None |

Three different bowl designs appear, and one photo is used twice.

**After the merges in point 3 there are four sections.** From the seven pictures inside the app:

| Section | Best match in the app | Does it pass the photo rules? |
|---|---|---|
| Make it sing | `qm-first.jpg`: a hand running the striker around the outside of the rim | Bowl on cushion: yes. Played from outside: yes. **Problem:** the other hand is holding the side of the bowl, and the lesson says nothing should touch the sides. |
| If it rattles or won't sing yet | `qm-day.jpg` | Yes on all three. Same bowl as `qm-first.jpg`. |
| Sound comfort | `qm-open.jpg` | Different bowl design. Held in a cupped palm, while the text says fingertips. |
| Caring for your bowl | `mb-care.jpg` | Different bowl design. The bowl sits on the table beside its cushion, not on it. Fits "a safe home in its case". |

**Where nothing we own in the app fits:**
- No picture in the app shows a bowl resting on fingertips, which is what the lesson tells owners of small bowls to do.
- Only two pictures in the app show the same bowl design, so one design across all four sections is not possible from the app's pictures alone.

I could not open the Mad Lemon Media folders, the website step photos or the photo rules document, so I cannot name files from them. The app chat should look there for three pictures of the **gold bowl with lettering**: the striker on the rim with no hand on the bowl's side, the bowl on a hand or fingertips, and the bowl with a cloth or its case. If they are not there, use the four above and accept two bowl designs. No new shoot.

## 7. Hiss on the "Long ring" — moot

Point 1 retires the Long ring from every pause and from the timer. The lesson uses the Short ring, which is clean. I measured the hiss at about 40 dB below the bowl's tone, so it is faint anyway. Do not spend time cleaning it.

## 8. Two knocks in the crystal recording — they do not spoil it

I found them at 1:28 and 4:04 in the 5-minute listen. Each is a click about a hundredth of a second long. They measure the same as the mallet touches that start notes at 0:15 and 0:27, which are louder. The one at 4:04 sits in a quiet passage, so it is the one a listener may notice.

Leave them unless the fix is quick. A quick fix is a brief dip in volume at those two points. I checked only the 5-minute version; the same points need finding in the 10, 15 and 20-minute versions. The closing strike in point 1 matters far more.

## 9. Amazon gallery picture

**Three screens to show after the redesign**
1. The new home screen with the Begin button.
2. The player in "With my bowl", showing "Your turn" and "Tap your bowl once, lightly" (`iphone-11-player-own.jpg` today). This is the screen that shows the app works with the bowl in the picture.
3. The "Make it sing" lesson.

**Headline.** "A Companion App for Your Bowl" is accurate but flat. It says what the thing is, not what the buyer gets. My pick is **"Learn to Make It Sing"** as the headline, with "Free companion app. No account, no app store." as the small line. The worry a new buyer has is whether they will be able to play it, and this answers that.

Two cautions. Check Amazon's image rules before using the word "free" in a picture, and do not put a web address or QR code on the slide. If "free" is not allowed, use "Companion app included".

## 10. Other things that would confuse or annoy a new owner

1. **The lesson button is hidden on small Android phones.** On the welcome screen, only "Start with one quiet minute" is visible. The owner who cannot play yet does not see "Learn to make it sing first" (`android-01-welcome.jpg`).
2. **Words and sound disagree in "Five minutes of singing".** In recorded mode the tone dies away and two strikes play while the screen says the tone "builds and steadies".
3. **The same question twice.** "Is your bowl with you?" appears on Today and again before every pause.
4. **Too many words for one thing.** The app says tap, strike, note and ring for the same act, and pause, sit, listen and session for the same thing. Use "tap" and "note", and "meditation" for the sessions.
5. **Two sun icons.** The Settings icon looks like the Today icon beside it, so Settings is hard to find.
