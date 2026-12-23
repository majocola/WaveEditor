# WaveEditor

An audio editor that runs **completely in the browser** – cutting, effects, and exporting. Everything stays on your computer; nothing is ever uploaded. The entire app is contained in **a single `index.html` file** (HTML + CSS + JavaScript in one file, zero external dependencies).

https://github.com/majocola/WaveEditor/blob/main/screenshot.png

## Usage

- **Open**: Select an audio file (`wav`, `mp3`, `ogg`, `flac`, `m4a`…) or drag and drop it onto the page.
- **Selection**: Drag across the waveform with your mouse, then click actions like "Cut", "Trim", "Fade In/Out", etc. **All** operations – including effects (reverb, delay, distortion…) – apply only to the selected region (or the entire audio if nothing is selected). **Left-click sets the start, right-click sets the end** of the selection (the browser context menu is disabled on the waveform, and the selection remains active after releasing the button). With an active selection, the Play button plays the region, and the Loop button repeats it.
- **Cut / Copy / Paste**: Highlight a region and use "Cut", "Copy Selection", and "Paste" (inserts at the cursor position) via the transport bar icons or `Ctrl+X` / `Ctrl+C` / `Ctrl+V`. **"Paste as New Track"** (`Ctrl+Shift+V`) creates a new track from the selection **without copying first**, placing it on the timeline at the **exact same position** as in the original (e.g., if you highlight a small clip at 1:30 in a 3-minute track, the new track has the same length with the sample positioned at 1:30).
- **Insert Silence**: Prompts for the duration in seconds and inserts silence at the cursor position.
- **Playback & Navigation**: Press `Space` to play/pause. Play only the selection using the button with the vertical bars. Zoom with `+`/`−` or the mouse wheel, and pan with `✋`. Undo/Redo buttons are available in the transport bar. **Stop remembers the cursor position** so playback resumes seamlessly.
- **Level Meter**: A compact meter below the waveform displays audio levels during playback and recording, complete with peak-hold markers and a dB readout.
- **Recording**: Click the microphone button to record audio directly in your browser.
- **Export**: Choose between WAV (16/32-bit), MP3 (with bitrate selection), and OGG/WebM (Opus, depending on browser support). The MP3 encoder (LAME) is embedded directly in the file, keeping everything 100% offline.
- **Progress Indicator**: Longer operations (effects, pitch shifting, MP3/Opus export) display a progress bar at the top and a status pill at the bottom with percentage and elapsed/remaining seconds. Editing is temporarily locked ("Please wait…") during processing.
- **Save / Load Project**: "Save" (`Ctrl+S`) exports all tracks into a `.weproj` file, which can be fully restored via "Load". A warning prompt prevents accidentally closing the tab with unsaved changes.
- **Theme & Language**: Toggle between Dark/Light mode (🌙/☀️) and English/German (EN/DE) in the top-right header. Preferences are saved in the browser.
- **Multitrack**: Each loaded file becomes its own track stacked as **waveform lanes** (sharing zoom and timeline ruler; click a lane to make it active). **Play mixes all tracks simultaneously**, with the level meter reflecting the combined output. Each lane has a **Mute button (M)** on the left to exclude it from the mix. A **volume automation line** runs across every lane: click to add a point, drag points to shape fades/volume curves, and double-click a point to delete it. Automation is applied in real time and baked into exports/mixdowns. **Loading a file while a region is selected** places the new audio at the selection's start time (otherwise at 0:00). Use "+ Mix File" to add a track, "+ Append" to append to the active track, and "Mix All Tracks" to bounce everything down (respecting mute states and volume curves).

### Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `Del` | Delete selection |
| `Ctrl+Z` | Undo |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Redo |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Cut / Copy / Paste |
| `Ctrl+Shift+V` | Paste selection as new track |
| `Ctrl+A` | Select all |
| `Ctrl+S` | Save project (`.weproj`) |
| `Esc` | Clear selection |

## Running

No build step, server, or installation is required. Simply double-click `index.html` to open it directly in your browser.
