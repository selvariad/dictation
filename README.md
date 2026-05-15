# 英语单词听写 (English Word Dictation)

A browser-based English word dictation tool for Chinese-speaking learners. Open `index.html` and start practicing — zero dependencies, pure vanilla HTML/CSS/JS.

## Features

- **Speech dictation**: speaks words aloud via SpeechSynthesis API, you type what you hear
- **Online TTS fallback**: Youdao → Baidu TTS API cascade when native speech is unavailable
- **5 color themes**: Dark (default), Light, Ocean, Sunset, Midnight — persisted to localStorage
- **Spaced repetition**: 8-level forgetting curve wrong-word book (0 min → 31 days)
- **Word libraries**: save named word lists, track per-library progress, resume incomplete sessions
- **File import**: paste words, type them, or drag-and-drop `.txt` / `.md` files
- **Dictionary lookup**: click any word to see English definition, Chinese translation, and phonetics
- **Voice selection**: choose from all available SpeechSynthesis voices
- **Statistics**: session count, total words, accuracy rate, streak tracking, history
- **Sound effects**: Web Audio API tones for correct/wrong/complete feedback
- **Keyboard shortcuts**: Enter = check/next, Space = replay audio
- **Particle background**: animated light streaks for visual ambiance
- **Responsive**: works on desktop and mobile

## Quick Start

1. Open `index.html` in any modern browser
2. Import words by pasting, typing, or dragging a `.txt` file
3. Click "开始听写" to start dictation
4. Type what you hear and press Enter

## Word List Format

```
apple
banana
cherry
```

One word per line. Lines starting with `#` are treated as comments and ignored.

## Tech Stack

- Zero npm dependencies, zero CDN imports
- Native Browser APIs: SpeechSynthesis, Web Audio API, localStorage, FileReader, Fetch
- CSS custom properties for theming
- All logic in a single self-contained HTML file

## License

MIT
