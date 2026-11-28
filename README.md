# VoiceBuddy AI — Your Personal AI Study Partner

A beginner-friendly student project built with React, Vite, and Express. It includes:
- Voice input using the browser Web Speech API (Chrome support varies by device/browser).
- AI tutor endpoint powered by Gemini when a server-side API key is configured.
- Text-to-speech for reading answers aloud.
- Smart Notes and Study History stored in the browser's local storage.
- A sample topic quiz with score checking.

## Run locally

1. Install Node.js (LTS) from https://nodejs.org/
2. Download or clone this repository.
3. Open a terminal in the project folder and run:

   ```bash
   npm install
   cp .env.example .env
   npm run dev
   ```

4. Open http://localhost:5173

Without a Gemini key, the tutor runs in clearly labelled demo mode. To enable real AI:
1. Get an API key from Google AI Studio: https://aistudio.google.com/
2. Put it in `.env` as `GEMINI_API_KEY=your_key`.
3. Restart `npm run dev`.

**Never put your API key in frontend code or commit your `.env` file.**

## Production build

```bash
npm run build
npm start
```

The Express server serves the built app and the `/api/ask` endpoint.

## GitHub upload

Create a new **public** repository on GitHub, then upload the project files. Do not upload `node_modules`, `dist`, or `.env`. The `.gitignore` file excludes them.

## Important limitations

- Browser speech recognition requires microphone permission and is not supported in every browser.
- This starter app's quiz uses sample questions, not AI-generated questions.
- Notes and history are stored only in the current browser; they are not synced across devices.
- This is an educational prototype, not a replacement for teachers or professional advice.
