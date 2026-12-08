# Mots à deux

A little French game for Shimon and Isabelle. Mission M9 ("ship one thing to someone").

Live: https://shimonk4400-art.github.io/mots-a-deux/ (GitHub Pages from `main`, root)
Links: `…/#isabelle` opens her page, `…/#shimon` opens mine.

## What's in it
- Isabelle: Faux ami bluff and Draw it rounds, sees my answers, plays my voice notes, sends me notes.
- Shimon: plays her rounds, words list, her notes with Done/Keep, English → French with Listen, record a voice note for her.
- Style: flat Mediterranean poster. Kudu = Isabelle, cougar = Shimon.
- One file: `index.html`. No build step.

## Status (Dec 9, 2026)
Connected to Firebase (project `mots-a-deux`, Realtime Database in Belgium). Data syncs between devices after logging in with the shared game password. Login email in the code is the placeholder `mots@example.com`; the password is known only to us. Database rules allow only that user (path `mots`).

## Where I stopped / what's next
1. Open the live site on phone and computer, log in, check that a change on one shows on the other.
2. Send Isabelle `…/mots-a-deux/#isabelle` and the password.
3. Get one piece of feedback from her (M9 done line).

## Notes
- Translation on the live site uses Google Translate's free unofficial endpoint, with MyMemory as fallback. The easy pronunciation only fills in automatically inside Claude; on the site, use "Copy a prompt for Claude".
- Later idea: automatic pronunciation with Gemini through Firebase, if the free plan allows it.
- Microphone recording works on the live site, not inside the Claude preview.
