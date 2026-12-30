# Dugi v3.5 — Y2K Action OS

A single-file, mobile-first personal AI assistant built for **Acode**, **OpenCode**, and **GitHub Pages**—no laptop, no backend server, and no hardcoded API keys.

## Features
- **Dreamy Y2K UI + Live Background Switcher:** Iridescent glass styling with 4 built-in themes (`Dreamy Y2K`, `Cyber Aqua`, `Sunset Vaporwave`, `Liquid Chrome`) plus a custom wallpaper uploader saved in `localStorage`.
- **Vault (Memory + Tasks + Backup):** Persistent long-term memories, task checklist, and JSON export/import backups.
- **Tool Calling & Webhook Bridge:** Supports `save_memory`, `add_task`, `complete_task`, and `trigger_webhook` for external automations (MacroDroid, n8n, Make.com).
- **Multi-Media Composer:** Attach up to 8 images or videos per message (with size guards and model fallback on demand spikes).
- **Voice I/O & Controls:** Speech-to-text mic input, text-to-speech playback with voice selection, **Stop** generation, and **Copy** buttons on replies.

## Quick Setup
1. Upload `index.html` to a GitHub repository.
2. Enable **GitHub Pages** (`Settings → Pages → main branch → /root`).
3. Open the live URL on your phone, tap **⚙ Settings**, paste your Gemini API key from Google AI Studio, and save.

## Privacy & Notes
- API keys, chat history, Vault items, and custom wallpapers stay in your browser's `localStorage`—never commit keys to the repo.
- Browser sandboxing prevents direct OS/app tapping from `index.html`; use a webhook URL to trigger external automation flows.
