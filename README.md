# Mots à deux

A little French game for Shimon and Isabelle. Mission M9 ("ship one thing to someone").

Live: https://shimonk4400-art.github.io/mots-a-deux/ (GitHub Pages from `main`, root)
Links: `…/#isabelle` opens her page, `…/#shimon` opens mine.

## What's in it
- Isabelle: Faux ami bluff and Draw it rounds, sees my answers, plays my voice notes, sends me notes.
- Shimon: plays her rounds, words list, her notes with Done/Keep, English → French with Listen, record a voice note for her.
- Style: flat Mediterranean poster. Kudu = Isabelle, cougar = Shimon.
- One file: `index.html`. No build step.

## Status (Dec 8, 2026)
Live in preview mode: data saves only on each device until Firebase is connected.

## Where I stopped / what's next
1. Set up Firebase myself in my own browser: Realtime Database (Belgium, locked mode), Authentication with Email/Password, add one user (the shared game password is typed only by us), rules locking `mots` to that user's UID.
2. Give Claude 4 values: database URL, Web API key, login email, UID. Never the password.
3. Claude fills `DB`, `API_KEY`, `LOGIN_EMAIL` at the top of the script in `index.html` and pushes.
4. Test on phone and computer, then send Isabelle her link.

Rules to paste in Realtime Database → Rules:

```
{"rules":{"mots":{".read":"auth.uid === 'PASTE-UID'",".write":"auth.uid === 'PASTE-UID'"}}}
```

## Notes
- Translation on the live site uses Google Translate's free unofficial endpoint, with MyMemory as fallback. The easy pronunciation only fills in automatically inside Claude; on the site, use "Copy a prompt for Claude".
- Later idea: automatic pronunciation with Gemini through Firebase, if the free plan allows it.
- Microphone recording works on the live site, not inside the Claude preview.
