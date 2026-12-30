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
