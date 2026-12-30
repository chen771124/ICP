# Agent instructions

## Confirmed pronunciation is frozen

Chen confirmed the current recordings. A fix in one place must never change or disable audio somewhere else.

- Do not regenerate, re-encode, re-trim, or change the loudness, speed, or voice of a confirmed clip.
- Do not replace a confirmed clip file. Joining two clips happens only at playback time. The stored files stay as they are.
- The source lock lives in the app source as `src/audio/confirmed-clips.json` (path, spoken text, and SHA-256 hash). A locked clip that is modified, removed, or whose text no longer matches must fail the tests.
- New clips may be added. Unlocking or replacing a locked clip requires an explicit listed exception approved by Chen.
- Do not touch confirmed audio or shared playback code as a side effect of another change.
- Any change to shared playback must run the full audio regression suite across all modules before release.

## Chained playback

Where a card speaks the foreign language and then Chinese, play that pair as one stream. Do not start the Chinese clip from the first clip's completion callback. On iPhone that second start is outside the tap and is dropped.

## Trademarks

The trademarks "Dobble" and "Spot It" must never appear in LA JOY CK.

- Do not put either name in UI strings, deck titles, error messages, aria labels, the guide, share text, page titles, meta tags, the manifest, URLs, data files, downloadable files, or public docs.
- The character game is `生字挑战 · Reto de caracteres` / `Character challenge`. The word game is `生词挑战 · Reto de palabras` / `Word challenge`. Elsewhere use neutral wording such as `找相同游戏` or `牌组`.
- Hidden internal identifiers, CSS classes, and the saved `lajoy-spot-it` key may stay, unless the name appears in a URL or a public file name.
- Tests fail if either trademark appears in a user-facing string, a data file, or a built public file.
