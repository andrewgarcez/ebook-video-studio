# VELLORA E-book Video Studio

A local panel that takes an **e-book PDF** and turns it into **short videos**: scripts, scenes, offline narration, on-screen text and a posting schedule, all reviewed by a person before publishing.

🇧🇷 *Painel local que transforma o PDF de um e-book em vídeos curtos: roteiros, cenas, narração offline, texto na tela e agenda de postagem.*

> Showcase repository: documentation only, the source code is kept private. Personal project in active development.

## Features

- Upload an e-book PDF and generate video scripts through an **assisted flow** (no paid API).
- Generic scenes, editing, preview, MP4 render, captions and hashtags.
- **Offline narration** with Kokoro (ONNX, Apache 2.0 model) and text timed to the voice.
- "Stage" format: continuous scenery, icons and animated elements.
- Channels (profile, logo, e-books per channel), idea bank and posting schedule.
- Short-form and long-form video from the same e-book.

## Architecture

```
app.py (Streamlit)
core/        scripts, scenes, stage engine, voice, channels, schedule, publishing...
ferramentas/ helper tools (kit, database, splitting)
voz/         narration entry point
tests/       18 test modules
```

The narration runs in a separate virtual environment (Python 3.12) because the voice library does not support the newest Python version.

## Tech stack

Python · Streamlit · Pillow · NumPy · pypdf / pypdfium2 · Kokoro ONNX · pytest

## Responsible use

Reference videos from other creators are used only to study techniques (never copied) and are kept out of Git; no earnings promises in the generated content.

## Roadmap

Product catalog, call to action, pinned comment, licensed soundtracks, 16:9 format and a 3D engine (only after the 2D engine is solid).
