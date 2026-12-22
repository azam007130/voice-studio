Voice Studio — Upgraded Pronunciation Comparison Engine
========================================================

Files included:
- Voice Studio.html   (Complete standalone app with built-in Practice Studio)
- README.txt          (Quick usage guide)

How to use:
1. Open "Voice Studio.html" in Chrome, Edge, or Safari (microphone permission required).
2. Record or capture your reference audio in "Record Sample" (top).
   - Default captures system audio; toggle "Use Mic" to record directly from your mic.
3. Record your attempt in "Record Voice" (bottom), or press K.
4. Check the "Match XX · ▾" badge in the top-right corner of your voice waveform:
   - Colored waveform heatmap: Teal (close), Amber (drift), Rose (focus spot).
   - Click the badge to open the detailed breakdown:
     * Sounds (formants & transitions)
     * Timing / Rhythm (speed ratio)
     * Stress (syllable energy)
     * Pitch (relative intonation)
     * Auto-level info (dB gain applied to match Sample & Voice loudness)
5. Tap "Play A → B" inside the breakdown to hear Sample then Voice automatically
   volume-matched with soft limiting.
6. Tap any red focus chip (e.g., "0.22–0.45s (31%)" or "Check ending") to snap
   Start/End markers to that exact spot on the waveform. Hit Loop + Play/Pause
   to drill it. Double-tap a waveform to clear markers.
7. Toggle "Voice: Auto / On / Off" inside the breakdown if comparing across
   male/female or high/low pitch registers.

Shortcuts:
- Voice:  K Record · J Play/Pause · L Clear · ; Loop
- Sample: I Record · U Play/Pause · O Clear · P Loop · Ctrl+Shift+K Global Record
