# Mots à deux

A little French game for Shimon and Isabelle. Mission M9 ("ship one thing to someone").

Live: https://shimonk4400-art.github.io/mots-a-deux/ (GitHub Pages from `main`, root)
Links: `…/#isabelle` opens her page, `…/#shimon` opens mine.

## What's in it
- Both pages mirror each other (Dec 10, 2026): recordings → rounds to play → (her: letters) → words learned + score → gallery of the other's drawings → Game 1/2 to make → (him: letter corner) → other's answers → voice-note box → notes (her → him only). Translations are sent as `He said to her: "…"` / `She said to him: "…"` so gendered words come out right, then `unwrapQ` takes the quote back out; `fixReading` corrects the masculine "you" endings in her Hebrew reading.
- Isabelle's note (Dec 10, 2026): after a Draw it pick, every option shows its English meaning (`meanOf`: word bank first, then Google fr/iw→en, then MyMemory). Works both ways: her Hebrew rounds and his French rounds.
- Part C (Dec 10, 2026): score + ✓/✗ marks on Shimon's "Words you've played"; Isabelle's "Words you've learned" card (Hebrew rounds played + letter words heard, score line).
- Part B (Dec 10, 2026): Isabelle's "Say something sweet in Hebrew" box (English → Hebrew via Google `tl=iw`, reading from Google's romanization `dt=rm` run through `frRead`, Hebrew voice, record) → `voices/<id>` with `by:"her"`, shown on Shimon's page (`hvCard`). Letter corner: Shimon picks a letter (or random), adds words with reading, meaning and a recording → `letters/L<i>/words/<id>` (`p:1` once she plays it). Recorders share `makeRec(prefix)`.
- Hebrew side (M19 part A, Dec 10, 2026): Shimon sets Hebrew Faux ami bluff and Draw it rounds (`l:"he"`, `tr` = reading in French-style spelling, auto-filled from English-letter spelling by `frRead`, editable). Isabelle plays them at the top of her page (`herPlay`), with a Hebrew voice where her phone has one. Shimon sees her answers under "How Isabelle is doing". Banks: `HBANK` (draw words), `HIDEAS` (bluff ideas that sound like French words).
- Isabelle: Faux ami bluff (real meaning + up to 4 fakes, "Fill the empty ones" button, each idea comes with 3 fakes) and Draw it rounds (13 colours, 3 brush sizes, can write her own 3 wrong answers), sees my answers, plays my voice notes, sends me notes.
- Shimon: plays her rounds, words list, gallery of her drawings (view big, save to phone), her notes with Done/Keep/Delete, English → French with automatic pronunciation and Listen, record a voice note for her.
- Style: flat Mediterranean poster. Kudu = Isabelle, cougar = Shimon.
- One file: `index.html`. No build step.

## Status (Dec 9, 2026)
Isabelle's first feedback is in and done (M9 done line met): more colours, brush sizes, her own wrong answers for drawings, a drawing gallery, deleting notes, automatic pronunciation.

Connected to Firebase (project `mots-a-deux`, Realtime Database in Belgium). Data syncs between devices after logging in with the shared game password. Login email in the code is the placeholder `mots@example.com`; the password is known only to us. Database rules allow only that user (path `mots`).

## Where I stopped / what's next
- Dec 10, 2026: Hebrew side parts A, B, C pushed. Not yet tested live: Google EN→HE translation and its romanization (blocked in Claude's sandbox), Hebrew voice on Isabelle's phone, mic on both phones. M19 done line = one full swap on the live site.

Older:
1. Open the live site on phone and computer, log in, check that a change on one shows on the other.
2. Send Isabelle `…/mots-a-deux/#isabelle` and the password.
3. Get one piece of feedback from her (M9 done line).

## Notes
- Translation on the live site uses Google Translate's free unofficial endpoint, with MyMemory as fallback.
- Pronunciation is written in the page by French spelling rules (the `PH` function), no server. It's approximate; "Copy a prompt for Claude" gives a better one.
- Later idea: Gemini through Firebase AI Logic for better pronunciation. Needs AI Logic turned on in the Firebase console first.
- Drawing strokes store colour `c` (index into PENS; keep the first five in order) and size `z` (0–2; old strokes without it = medium).
- Microphone recording works on the live site, not inside the Claude preview.
- Voice notes are converted to WAV (12 kHz mono) before sending, because Android records WebM, which iPhones often can't play. Recordings are stored under `audio/<id>`, separate from `voices/<id>` (text + `h:1`). The site loads only rounds/plays/feedback/voices on open; a recording downloads only when Isabelle taps play (cached after). Opening Shimon's page moves/converts any old notes automatically.
- If a note fails to play, Isabelle sees "This note won't play on this phone" instead of nothing.
