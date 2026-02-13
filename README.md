# Teleprompter

A browser-based teleprompter built in a single HTML file. No dependencies, no build step — just open it and go.

Built for live demos, webinars, and video recordings.

## Features

- **Markdown support** — write scripts with headings, bold, italic, lists, blockquotes, code, and horizontal rules
- **Voice-activated scrolling** — auto-scrolls when you speak, pauses when you stop (uses Web Speech API)
- **Live WPM tracking** — measures your actual speaking pace in real-time and adjusts the time remaining estimate
- **Time remaining** — shows how long is left based on words remaining and your speaking speed
- **Multiple scripts** — save, name, switch between, and delete scripts
- **Local storage** — scripts and settings persist between sessions
- **Adjustable scroll speed** — 0.2x to 5.0x with keyboard or on-screen controls
- **Configurable silence delay** — tune how quickly it pauses after you stop talking (0.2s–3.0s)
- **Mirror mode** — flip the display for beam splitter / glass teleprompter setups
- **Adjustable font size** — scale text up or down to suit your screen distance

## Getting Started

1. Download `teleprompter.html`
2. Open it in Chrome
3. Paste your script in markdown
4. Click **Start Prompter**

### Optional: Run from localhost

Chrome asks for microphone permission every time you open a local `file://` page. To make it remember your choice, serve it locally:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/teleprompter.html`.

## Controls

| Key | Action |
|---|---|
| `Space` | Play / Pause |
| `Up` / `Down` | Speed up / slow down |
| `Left` / `Right` | Jump back / forward |
| `V` | Toggle voice mode |
| `Escape` | Back to editor |
| Mouse wheel | Manual scroll |

## Voice Mode

Click **Voice Disabled** in the HUD (or press `V`) to enable voice-activated scrolling.

- **Yellow dot** — listening, waiting for speech
- **Green dot** — speech detected, scrolling
- Pauses automatically when you stop talking
- Live WPM is calculated from a rolling 30-second window
- Time remaining updates based on your actual pace

Requires Chrome (uses `webkitSpeechRecognition`).

## Settings

Open via the **Settings** button in the prompter HUD:

- **Font Size** — scale the prompter text
- **Mirror** — flip horizontally for glass teleprompter setups
- **Est. WPM** — your estimated speaking pace (default: 140), used for time remaining when voice mode is off
- **Silence delay** — how long to wait after speech stops before pausing (default: 0.5s)

## Tech

One HTML file. Zero dependencies. Uses:

- Vanilla JS
- CSS custom properties
- Web Speech API (Chrome)
- localStorage
- A minimal inline markdown parser

## License

MIT
