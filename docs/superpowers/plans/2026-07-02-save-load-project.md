# Save & Load Project Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add "Save Project" / "Load Project" buttons to `app.html` so a user can download the current session (bpm, per-track gain/mute, and audio) as one self-contained JSON file, and later restore it by uploading that file.

**Architecture:** Two new pure-ish functions (`buildProjectData()` / `applyProjectData(data)`) handle data assembly/restoration and are directly testable in isolation. Two thin wrapper functions (`saveProject()` / `loadProjectFile(file)`) handle the DOM/download/file-read side effects and are wired to two new buttons in `.master-bar`. Audio is embedded as base64 `data:audio/wav;base64,...` URIs using the existing `encodeWAV()` helper plus `FileReader.readAsDataURL`.

**Tech Stack:** Vanilla JS, no build step, no test framework. Verification uses the Playwright MCP browser tools (`browser_navigate`, `browser_evaluate`, `browser_click`, `browser_file_upload`) directly against `app.html` loaded via a `file://` URL, since this repo has no test runner.

## Global Constraints

- Single file: all changes go in `app.html` (no new files, no dependencies, no build tooling — matches the rest of the app).
- Do not modify the existing "Export Mix WAV", "Export Raw Stems", or per-track "LOAD"/"EXP" controls — this feature is additive only.
- Function declarations (`function name() {}`), not arrow-const, for all new top-level functions — matches existing style (`encodeWAV`, `exportMix`, etc.) and keeps them visible as bare identifiers to Playwright's `browser_evaluate` (top-level function declarations and `let`/`const` bindings in a classic `<script>` tag are visible to same-realm evaluations, e.g. DevTools console or CDP `Runtime.evaluate`, which is what `browser_evaluate` uses under the hood).
- Project JSON schema (fixed, from the approved spec at `docs/superpowers/specs/2026-07-02-save-load-project-design.md`):
  ```json
  {
    "bpm": 100,
    "tracks": [
      { "name": "Bass", "gain": 0.8, "muted": false, "audio": "data:audio/wav;base64,..." }
    ]
  }
  ```
- `tracks` is always length 3, ordered to match `TRACK_DEFS` (index 0 = Bass, 1 = Guitar, 2 = Sax/Trombone). `audio` is `null` when a track has no audio.
- Downloaded filename: `jazz_trio_project.json`.
- Each task ends with a `git commit`.

---

### Task 1: Save Project — data assembly + button

**Files:**
- Modify: `app.html` (JS: insert after the `encodeWAV` function, currently ending around line 1155, before the `// ── UI helpers ──` comment; HTML: insert into `.master-bar`, currently lines 549–556; refs/bindings: insert near the other `btn*` const declarations around line 626–628 and the other `addEventListener` calls around line 1221–1222)

**Interfaces:**
- Produces: `function trackAudioToDataURI(t)` → `Promise<string|null>` (base64 `data:audio/wav;base64,...` or `null` if `t.audioBuffer` is falsy)
- Produces: `async function buildProjectData()` → `Promise<{ bpm: number, tracks: Array<{ name: string, gain: number, muted: boolean, audio: string|null }> }>`
- Produces: `function downloadProjectFile(data)` → triggers a browser download of `data` as `jazz_trio_project.json`, no return value
- Produces: `async function saveProject()` → calls `buildProjectData()` then `downloadProjectFile()`, toasts `'Project saved'`
- Produces: `<button id="btnSaveProject">` wired to `saveProject`
- Consumes: existing `encodeWAV(samples, sampleRate)`, `tracks`, `getBPM()`, `SAMPLE_RATE`, `toast(msg)` (all already defined in `app.html`)

- [ ] **Step 1: Write the failing test for `buildProjectData()`**

Use the Playwright MCP tools. First navigate to the app:

Call `mcp__plugin_playwright_playwright__browser_navigate` with `url: "file:///c:/Users/pedi/Desktop/ecode/jazz-trio-app/app.html"`.

Then call `mcp__plugin_playwright_playwright__browser_evaluate` with:
```js
async () => {
    await ensureAudioCtx();
    const buf = audioCtx.createBuffer(1, 4410, SAMPLE_RATE);
    const data = buf.getChannelData(0);
    for (let i = 0; i < data.length; i++) data[i] = Math.sin(i * 0.1) * 0.5;
    tracks[0].audioBuffer = buf;
    tracks[0].gainVal = 0.42;
    tracks[0].muted = true;
    tracks[1].audioBuffer = null;
    bpmInput.value = 133;

    if (typeof buildProjectData !== 'function') {
        return { ok: false, reason: 'buildProjectData is not defined' };
    }
    const result = await buildProjectData();
    return {
        ok: true,
        bpmMatches: result.bpm === 133,
        trackCount: result.tracks.length,
        track0AudioIsDataUri: typeof result.tracks[0].audio === 'string' && result.tracks[0].audio.startsWith('data:audio/wav;base64,'),
        track0Gain: result.tracks[0].gain,
        track0Muted: result.tracks[0].muted,
        track1AudioIsNull: result.tracks[1].audio === null,
    };
}
```

- [ ] **Step 2: Run it to confirm it fails**

Expected result: `{ ok: false, reason: 'buildProjectData is not defined' }`, since `buildProjectData` doesn't exist yet.

- [ ] **Step 3: Implement `trackAudioToDataURI`, `buildProjectData`, `downloadProjectFile`, `saveProject`**

In `app.html`, insert this block immediately after the closing `}` of `encodeWAV` (around line 1155) and before the `// ── UI helpers ──` comment block:

```js
        // ─────────────────────────────────────────────────────────────────────────────
        //  Save / Load project
        // ─────────────────────────────────────────────────────────────────────────────
        function trackAudioToDataURI(t) {
            if (!t.audioBuffer) return Promise.resolve(null);
            const wav = encodeWAV(t.audioBuffer.getChannelData(0), SAMPLE_RATE);
            const blob = new Blob([wav], { type: 'audio/wav' });
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => resolve(reader.result);
                reader.onerror = () => reject(reader.error);
                reader.readAsDataURL(blob);
            });
        }

        async function buildProjectData() {
            const trackData = await Promise.all(tracks.map(async t => ({
                name: t.name,
                gain: t.gainVal,
                muted: t.muted,
                audio: await trackAudioToDataURI(t),
            })));
            return { bpm: getBPM(), tracks: trackData };
        }

        function downloadProjectFile(data) {
            const json = JSON.stringify(data);
            const blob = new Blob([json], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url; a.download = 'jazz_trio_project.json';
            a.click();
            URL.revokeObjectURL(url);
        }

        async function saveProject() {
            const data = await buildProjectData();
            downloadProjectFile(data);
            toast('Project saved');
        }
```

- [ ] **Step 4: Run the Step 1 test again to confirm it passes**

Re-run the same `browser_evaluate` call from Step 1 (reload the page first with `browser_navigate` to reset state, then redo the setup + call).

Expected result:
```json
{
  "ok": true,
  "bpmMatches": true,
  "trackCount": 3,
  "track0AudioIsDataUri": true,
  "track0Gain": 0.42,
  "track0Muted": true,
  "track1AudioIsNull": true
}
```

- [ ] **Step 5: Commit**

```bash
git add app.html
git commit -m "feat: add buildProjectData/saveProject data assembly"
```

- [ ] **Step 6: Write the failing test for the Save button wiring**

Call `mcp__plugin_playwright_playwright__browser_navigate` with `url: "file:///c:/Users/pedi/Desktop/ecode/jazz-trio-app/app.html"` to reset state.

Call `mcp__plugin_playwright_playwright__browser_evaluate`:
```js
async () => {
    const btn = document.getElementById('btnSaveProject');
    if (!btn) return { ok: false, reason: 'btnSaveProject not found' };

    await ensureAudioCtx();
    const buf = audioCtx.createBuffer(1, 2205, SAMPLE_RATE);
    tracks[0].audioBuffer = buf;
    bpmInput.value = 90;

    const captured = await new Promise((resolve) => {
        const origClick = HTMLAnchorElement.prototype.click;
        HTMLAnchorElement.prototype.click = function () {
            HTMLAnchorElement.prototype.click = origClick;
            resolve(this.href);
        };
        btn.click();
    });

    const text = await (await fetch(captured)).text();
    const parsed = JSON.parse(text);
    return {
        ok: true,
        bpmMatches: parsed.bpm === 90,
        trackCount: parsed.tracks.length,
        track0HasAudio: typeof parsed.tracks[0].audio === 'string',
    };
}
```

- [ ] **Step 7: Run it to confirm it fails**

Expected result: `{ ok: false, reason: 'btnSaveProject not found' }`, since the button doesn't exist in the HTML yet.

- [ ] **Step 8: Add the button and wire it up**

In `app.html`, in the `.master-bar` div (around line 549–556), insert a new button between `btnExportStems` and `btnClearAll`:

```html
    <!-- Master -->
    <div class="master-bar">
        <span class="master-label">Master</span>
        <button class="btn" id="btnExport">⬇ Export Mix WAV</button>
        <button class="btn" id="btnExportStems">⬇ Export Raw Stems</button>
        <button class="btn" id="btnSaveProject">💾 Save Project</button>
        <button class="btn" id="btnClearAll">✕ Clear All</button>
        <span style="margin-left:auto; font-family:'IBM Plex Mono',monospace; font-size:10px; color:var(--muted)"
            id="deviceInfo">Checking audio device…</span>
    </div>
```

Add the const reference next to the other button refs (around line 626–628, after `const btnExportStems = document.getElementById('btnExportStems');`):

```js
        const btnSaveProject = document.getElementById('btnSaveProject');
```

Add the event binding next to the other export bindings (around line 1221–1222, after `btnExportStems.addEventListener('click', exportStems);`):

```js
        btnSaveProject.addEventListener('click', saveProject);
```

- [ ] **Step 9: Run the Step 6 test again to confirm it passes**

Re-run the same `browser_evaluate` call from Step 6 (reload the page first).

Expected result:
```json
{ "ok": true, "bpmMatches": true, "trackCount": 3, "track0HasAudio": true }
```

- [ ] **Step 10: Commit**

```bash
git add app.html
git commit -m "feat: add Save Project button"
```

---

### Task 2: Load Project — data restoration + button

**Files:**
- Modify: `app.html` (JS: insert immediately after the Task 1 block, before `// ── UI helpers ──`; HTML: `.master-bar` button + a static hidden `<input type="file">` right after the `.master-bar` div, currently line 556/557; refs/bindings: near `btnSaveProject`'s ref/binding from Task 1)

**Interfaces:**
- Consumes: `buildProjectData()`, `tracks`, `SAMPLE_RATE`, `getBPM()`, `bpmInput`, `toast(msg)`, `ensureAudioCtx()`, `audioCtx`, `drawWaveform(i)`, `refreshTrackClass(i)`, `updateTransportUI()`, `updatePos()`, `updatePlayheads()`, `state`, `pausedAt`, `playheadSecs` (all pre-existing)
- Produces: `async function applyProjectData(data)` → `Promise<string[]>` (array of warning strings, one per track that failed to decode; empty array = full success). Mutates `tracks[i].audioBuffer`/`gainVal`/`muted`, updates their gain slider/label/mute-button DOM, updates `bpmInput.value`, redraws waveforms, resets `pausedAt`/`playheadSecs` to 0.
- Produces: `async function loadProjectFile(file)` → reads `file`, validates JSON shape, calls `applyProjectData`, toasts result. No return value.
- Produces: `<button id="btnLoadProject">` and `<input type="file" id="projectFileInput">`, wired so clicking the button (when `state === 'stopped'`) opens the file picker, and selecting a file calls `loadProjectFile`.

- [ ] **Step 1: Write the failing test for `applyProjectData`**

Call `mcp__plugin_playwright_playwright__browser_navigate` with `url: "file:///c:/Users/pedi/Desktop/ecode/jazz-trio-app/app.html"`.

Call `mcp__plugin_playwright_playwright__browser_evaluate`:
```js
async () => {
    await ensureAudioCtx();
    const buf = audioCtx.createBuffer(1, 4410, SAMPLE_RATE);
    const data = buf.getChannelData(0);
    for (let i = 0; i < data.length; i++) data[i] = Math.sin(i * 0.1) * 0.5;
    tracks[0].audioBuffer = buf;
    tracks[0].gainVal = 0.42;
    tracks[0].muted = true;
    const projectData = await buildProjectData();

    // Reset state to simulate a fresh load target
    tracks[0].audioBuffer = null;
    tracks[0].gainVal = 0.8;
    tracks[0].muted = false;
    tracks[1].audioBuffer = null;
    bpmInput.value = 120;

    if (typeof applyProjectData !== 'function') {
        return { ok: false, reason: 'applyProjectData is not defined' };
    }

    const warnings = await applyProjectData(projectData);
    return {
        ok: true,
        warningCount: warnings.length,
        bpmRestored: Number(bpmInput.value) === projectData.bpm,
        track0Restored: !!tracks[0].audioBuffer && tracks[0].audioBuffer.length === 4410,
        track0Gain: tracks[0].gainVal,
        track0Muted: tracks[0].muted,
        gainSliderMatches: document.getElementById('gain-0').value === '0.42',
        muteBtnActive: document.getElementById('mute-0').classList.contains('active'),
    };
}
```

- [ ] **Step 2: Run it to confirm it fails**

Expected result: `{ ok: false, reason: 'applyProjectData is not defined' }`.

- [ ] **Step 3: Implement `applyProjectData`**

In `app.html`, insert immediately after the `saveProject` function from Task 1:

```js
        async function applyProjectData(data) {
            const warnings = [];
            bpmInput.value = data.bpm;

            for (let i = 0; i < tracks.length; i++) {
                const t = tracks[i];
                const entry = data.tracks && data.tracks[i];

                if (!entry || !entry.audio) {
                    t.audioBuffer = null;
                } else {
                    try {
                        const res = await fetch(entry.audio);
                        const arrayBuf = await res.arrayBuffer();
                        t.audioBuffer = await audioCtx.decodeAudioData(arrayBuf);
                    } catch (e) {
                        warnings.push(`Track ${i + 1}: could not decode audio`);
                    }
                }

                if (entry && typeof entry.gain === 'number') t.gainVal = entry.gain;
                if (entry && typeof entry.muted === 'boolean') t.muted = entry.muted;

                const gainSlider = document.getElementById(`gain-${i}`);
                if (gainSlider) gainSlider.value = t.gainVal;
                const gainLabel = document.getElementById(`gainval-${i}`);
                if (gainLabel) gainLabel.textContent = Math.round(t.gainVal * 100) + '%';
                const muteBtn = document.getElementById(`mute-${i}`);
                if (muteBtn) muteBtn.classList.toggle('active', t.muted);
                if (t.gainNode) t.gainNode.gain.value = t.muted ? 0 : t.gainVal;

                drawWaveform(i);
                refreshTrackClass(i);
            }

            pausedAt = 0; playheadSecs = 0;
            updatePos(); updatePlayheads();
            updateTransportUI();

            return warnings;
        }
```

- [ ] **Step 4: Run the Step 1 test again to confirm it passes**

Re-run the same `browser_evaluate` call from Step 1 (reload the page first).

Expected result:
```json
{
  "ok": true,
  "warningCount": 0,
  "bpmRestored": true,
  "track0Restored": true,
  "track0Gain": 0.42,
  "track0Muted": true,
  "gainSliderMatches": true,
  "muteBtnActive": true
}
```

- [ ] **Step 5: Commit**

```bash
git add app.html
git commit -m "feat: add applyProjectData restoration logic"
```

- [ ] **Step 6: Write the failing test for `loadProjectFile` validation behavior**

Call `mcp__plugin_playwright_playwright__browser_navigate` with `url: "file:///c:/Users/pedi/Desktop/ecode/jazz-trio-app/app.html"`.

Call `mcp__plugin_playwright_playwright__browser_evaluate`:
```js
async () => {
    if (typeof loadProjectFile !== 'function') {
        return { ok: false, reason: 'loadProjectFile is not defined' };
    }

    const badFile = new File(['not valid json'], 'bad.json', { type: 'application/json' });
    await loadProjectFile(badFile);
    const toastEl = document.getElementById('toast');

    return { ok: true, toastText: toastEl.textContent };
}
```

- [ ] **Step 7: Run it to confirm it fails**

Expected result: `{ ok: false, reason: 'loadProjectFile is not defined' }`.

- [ ] **Step 8: Implement `loadProjectFile`**

In `app.html`, insert immediately after `applyProjectData`:

```js
        async function loadProjectFile(file) {
            let data;
            try {
                const text = await file.text();
                data = JSON.parse(text);
            } catch (e) {
                toast('Invalid project file');
                return;
            }

            if (typeof data.bpm !== 'number' || !Array.isArray(data.tracks)) {
                toast('Invalid project file');
                return;
            }

            await ensureAudioCtx();
            const warnings = await applyProjectData(data);
            if (warnings.length) {
                toast(warnings.join(' — '));
            } else {
                toast('Project loaded');
            }
        }
```

- [ ] **Step 9: Run the Step 6 test again to confirm it passes**

Re-run the same `browser_evaluate` call from Step 6 (reload the page first).

Expected result: `{ "ok": true, "toastText": "Invalid project file" }`.

- [ ] **Step 10: Commit**

```bash
git add app.html
git commit -m "feat: add loadProjectFile validation and restore flow"
```

- [ ] **Step 11: Write the failing end-to-end test for the Load button + file picker**

Call `mcp__plugin_playwright_playwright__browser_navigate` with `url: "file:///c:/Users/pedi/Desktop/ecode/jazz-trio-app/app.html"`.

Generate a fixture project file on disk by calling `mcp__plugin_playwright_playwright__browser_evaluate` with `filename: "C:\\Users\\pedi\\AppData\\Local\\Temp\\claude\\c--Users-pedi-Desktop-ecode-jazz-trio-app\\f635a982-7681-435a-8b4a-d7b39eaac299\\scratchpad\\sample_project.json"` and function:
```js
async () => {
    await ensureAudioCtx();
    const buf = audioCtx.createBuffer(1, 4410, SAMPLE_RATE);
    const data = buf.getChannelData(0);
    for (let i = 0; i < data.length; i++) data[i] = Math.sin(i * 0.1) * 0.5;
    tracks[0].audioBuffer = buf;
    tracks[0].gainVal = 0.3;
    tracks[0].muted = false;
    bpmInput.value = 145;
    const projectData = await buildProjectData();
    return JSON.stringify(projectData);
}
```

Reload with `browser_navigate` to reset in-page state (this does not delete the fixture file already written to disk).

Check `document.getElementById('btnLoadProject')` exists — call `browser_evaluate`:
```js
() => !!document.getElementById('btnLoadProject')
```
Expected at this point: `false` (button doesn't exist yet). Record this as the failing result for this step.

- [ ] **Step 12: Add the Load button, hidden file input, and wire them up**

In `app.html`, in the `.master-bar` div, add the Load button right after the Save button added in Task 1:

```html
    <!-- Master -->
    <div class="master-bar">
        <span class="master-label">Master</span>
        <button class="btn" id="btnExport">⬇ Export Mix WAV</button>
        <button class="btn" id="btnExportStems">⬇ Export Raw Stems</button>
        <button class="btn" id="btnSaveProject">💾 Save Project</button>
        <button class="btn" id="btnLoadProject">📂 Load Project</button>
        <button class="btn" id="btnClearAll">✕ Clear All</button>
        <span style="margin-left:auto; font-family:'IBM Plex Mono',monospace; font-size:10px; color:var(--muted)"
            id="deviceInfo">Checking audio device…</span>
    </div>
    <input type="file" id="projectFileInput" accept="application/json" style="display:none">
```

Add the const refs next to `btnSaveProject`'s ref from Task 1:

```js
        const btnLoadProject = document.getElementById('btnLoadProject');
        const projectFileInput = document.getElementById('projectFileInput');
```

Add the event bindings next to `btnSaveProject`'s binding from Task 1:

```js
        btnLoadProject.addEventListener('click', () => {
            if (state !== 'stopped') { toast('Stop first'); return; }
            projectFileInput.value = '';
            projectFileInput.click();
        });

        projectFileInput.addEventListener('change', () => {
            const file = projectFileInput.files[0];
            if (file) loadProjectFile(file);
        });
```

- [ ] **Step 13: Run the Step 11 checks again to confirm the flow passes**

Reload with `browser_navigate`.

First confirm the "stop first" guard: call `browser_evaluate`:
```js
() => {
    state = 'playing';
    document.getElementById('btnLoadProject').click();
    const result = document.getElementById('toast').textContent;
    state = 'stopped';
    return result;
}
```
Expected: `"Stop first"`.

Then take a snapshot with `mcp__plugin_playwright_playwright__browser_snapshot` to get a ref for `btnLoadProject`, and call `mcp__plugin_playwright_playwright__browser_click` on it (state is already reset to `'stopped'` from the previous check). This opens the native file chooser.

Call `mcp__plugin_playwright_playwright__browser_file_upload` with `paths: ["C:\\Users\\pedi\\AppData\\Local\\Temp\\claude\\c--Users-pedi-Desktop-ecode-jazz-trio-app\\f635a982-7681-435a-8b4a-d7b39eaac299\\scratchpad\\sample_project.json"]`.

Then call `browser_evaluate` to inspect the result:
```js
() => ({
    bpm: Number(bpmInput.value),
    track0Duration: tracks[0].audioBuffer ? tracks[0].audioBuffer.length : null,
    track0Gain: tracks[0].gainVal,
    gainSliderMatches: document.getElementById('gain-0').value === '0.3',
    toastText: document.getElementById('toast').textContent,
})
```

Expected result:
```json
{
  "bpm": 145,
  "track0Duration": 4410,
  "track0Gain": 0.3,
  "gainSliderMatches": true,
  "toastText": "Project loaded"
}
```

- [ ] **Step 14: Commit**

```bash
git add app.html
git commit -m "feat: add Load Project button"
```

---

## Manual smoke test (after both tasks)

Once both tasks are complete, do one manual pass as a human would use it — this catches anything the automated evaluate-based checks can't (actual OS download prompt, actual OS file picker, visual layout):

1. Open `app.html` directly in a real browser (double-click or drag into a tab).
2. Load or record real audio into at least one track, adjust its gain, mute a different track, set BPM to something non-default.
3. Click "Save Project" — confirm `jazz_trio_project.json` downloads and opens as valid JSON in a text editor.
4. Click "Clear All", reload the page (or just reset BPM/gain/mute manually) to confirm state actually changed.
5. Click "Load Project", select the file from step 3 — confirm BPM, gain, mute, and audio (waveform + audible playback) are all restored.
6. Confirm "Export Mix WAV", "Export Raw Stems", and per-track "LOAD"/"EXP" buttons still work unchanged.
