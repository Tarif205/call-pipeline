# Call pipeline walkthrough

An interactive diagram of a Bengali voice-bot call pipeline, written as a companion to a
QA review of five recorded calls.

Pick a clip, press play, and a single turn travels along the wiring — phone line, turn
detection, speech recognition, dialogue manager, product lookup, output check, text
normaliser, voice — stopping at the stage where that clip actually broke. Each run shows
the real timestamps, what the caller heard, the suggested fix, and what is still unresolved.

Single static HTML file, no build step. Open `index.html`, or serve the folder.

## Publishing

GitHub Pages: Settings → Pages → Source: `Deploy from a branch`, branch `main`, folder `/ (root)`.
