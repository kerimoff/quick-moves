# Quick Moves

A fast camera and microphone game for young kids. An emoji card shows what to do, the child does it quickly, and the next card comes.
MediaPipe Pose (lite) checks the moves. No text or voice, just emojis and stars.

- Prop the phone up with the front camera and stand 2–2.5 m back, so the whole body **including the feet** is in view.
- Moves: touch your nose, raise your hands, hands on head, jump, duck down, clap 1–5 times.
- 🧍 = come into view. 🦶 = step back, the feet are not visible.
- Each card starts with 6 seconds. Every success makes the next one a bit faster (down to 3 s), every miss a bit slower. A miss just moves on.
- A clap counts only when the microphone hears it and the camera sees the hands together. The game makes no sound while it listens. Without microphone permission (🎤✖️) the clap cards are left out.
- Video and sound are processed on the device and never uploaded.

Single `index.html`, served by GitHub Pages.
