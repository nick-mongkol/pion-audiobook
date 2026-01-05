# Pion Audiobook Dashboard (single-page)

This is a minimal one-page demo that streams audiobooks (server → client) using Pion WebRTC.

Features

- HTTP server that serves a single-page dashboard (`/`)
- `GET /audiobooks` lists audio files in `./media`
- `POST /offer` accepts a browser SDP offer and a `file` to stream; the server answers and streams Opus audio in real-time using ffmpeg + opus encoder

Requirements

- Go 1.20+
- ffmpeg (used to decode input files to PCM)

Quick start

1. Install ffmpeg (from your package manager or https://ffmpeg.org)

   - Windows (recommended): install via winget/choco/scoop or download a static build and add it to your PATH. Example:

     - winget: `winget install -e --id Gyan.FFmpeg`
     - choco: `choco install ffmpeg`
     - scoop: `scoop install ffmpeg`

   - Confirm ffmpeg is available: run `ffmpeg -version`.

2. Place some audio files (mp3, ogg, etc.) into the `media/` folder
3. Run:

   go mod tidy
   go run ./server

4. Open `http://localhost:8080` and click Play on a file. The browser will create an offer, the server will answer and start streaming audio in near real-time.

Notes & tips

- The current implementation uses ffmpeg to decode audio to PCM and encodes to Opus in Go using `github.com/hraban/opus`.
- This demo streams server → client only. If you want bidirectional audio or multiple inputs mixed, I can extend it.
- If you want a single-binary solution without ffmpeg, I can replace decoding with a pure-Go decoder/encoder pipeline (takes longer to implement).

Security

- This is a demo. Do not expose to untrusted networks; add authentication and input sanitization as needed.
