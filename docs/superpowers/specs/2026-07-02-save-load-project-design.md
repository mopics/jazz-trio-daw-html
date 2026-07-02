# Save & Load Project — Design

## Goal
Add "Save Project" / "Load Project" buttons to the single-file Jazz Trio DAW (`app.html`) so a user can download the current session (bpm, per-track gain/mute, and audio) as one JSON file, and later restore it by uploading that file.

## Non-goals
- No server/backend. Everything happens client-side, same as the rest of the app.
- The existing "Export Mix WAV", "Export Raw Stems", and per-track "LOAD" (raw audio file) controls stay exactly as they are today — this is purely additive.

## JSON schema
```json
{
  "bpm": 100,
  "tracks": [
    { "name": "Bass", "gain": 0.8, "muted": false, "audio": "data:audio/wav;base64,..." },
    { "name": "Guitar", "gain": 0.8, "muted": false, "audio": null },
    { "name": "Sax / Trombone", "gain": 0.8, "muted": false, "audio": "data:audio/wav;base64,..." }
  ]
}
```
- `tracks` is ordered to match `TRACK_DEFS` (index 0 = Bass, 1 = Guitar, 2 = Sax/Trombone).
- `audio` is `null` when the track has no recorded/loaded audio; otherwise a base64 `data:audio/wav;base64,...` URI produced by re-using the existing `encodeWAV()` output.

## Save flow
1. New "SAVE PROJECT" button in `.master-bar`, styled like the existing `.btn` elements.
2. `saveProject()`:
   - For each track with `audioBuffer`, `encodeWAV(channelData, SAMPLE_RATE)` → `Blob` → `FileReader.readAsDataURL` to get the base64 data URI (native browser API, avoids manual base64/stack-size issues for long recordings).
   - Tracks without `audioBuffer` get `audio: null`.
   - Assemble the object above using `getBPM()` and each track's `gainVal`/`muted`.
   - `JSON.stringify` → `Blob` → trigger download as `jazz_trio_project.json`, same pattern as `exportMix()`.
   - Toast "Project saved".

## Load flow
1. New "LOAD PROJECT" button opens a hidden `<input type="file" accept="application/json">` (same hidden-input pattern already used per-track).
2. Blocked unless `state === 'stopped'` (toast "Stop first", matching existing per-track LOAD behavior).
3. `loadProject(file)`:
   - Read file as text, `JSON.parse`. On parse failure: toast "Invalid project file" and abort.
   - Validate `data.bpm` is a number and `data.tracks` is an array; on failure toast "Invalid project file" and abort.
   - `ensureAudioCtx()`, then set `bpmInput.value = data.bpm`.
   - For each of the 3 tracks (by index):
     - If entry missing or `audio` is `null` → clear that track's `audioBuffer` (project explicitly has no audio there).
     - Else `fetch(entry.audio)` → `arrayBuffer()` → `audioCtx.decodeAudioData()` → assign to `t.audioBuffer`. On decode failure, toast a per-track warning (e.g. "Track N: could not decode audio") and leave that track's audio untouched, continuing with the rest.
     - Restore `t.gainVal = entry.gain` and `t.muted = entry.muted` when present (default to current values if missing), update the gain slider/label and mute button UI.
   - After processing all tracks: redraw waveforms, `refreshTrackClass` for each, `updateTransportUI()`.
   - Reset `pausedAt = 0; playheadSecs = 0;` `updatePos(); updatePlayheads();` (mirrors `btnClearAll` behavior so playback starts from the top).
   - Toast "Project loaded".

## UI placement
Both buttons go in `.master-bar`, alongside `btnExport` / `btnExportStems` / `btnClearAll`, using the existing `.btn` class. Suggested order: `SAVE PROJECT`, `LOAD PROJECT`, then the existing export/clear buttons (or appended after — no strong preference, keep it visually grouped).

## Error handling summary
| Case | Behavior |
|---|---|
| Malformed/non-JSON file on load | Toast "Invalid project file", no state change |
| Missing/invalid `bpm` or `tracks` | Toast "Invalid project file", no state change |
| One track's audio fails to decode | Toast a warning for that track, other tracks still load |
| Load attempted while playing/recording | Toast "Stop first", blocked (matches existing per-track LOAD) |

## Tradeoff (already agreed with user)
Embedding audio as base64 inside the JSON is the only way to keep the project fully self-contained in a serverless, single-file app — but it means the file can grow to several MB for longer takes, not literally "small."
