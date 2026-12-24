# Prompt Token Estimator

A lightweight, zero-dependency browser utility for estimating LLM prompt tokens, character/word/line counts, and context-window usage across English and Korean text.

## Features

- **Language-aware heuristic**: Treats Hangul/CJK characters separately from ASCII/code characters for more realistic mixed-language estimates.
- **Context window bar**: Compare prompt size against `32K`, `128K`, `200K`, and `1M` windows.
- **100% client-side**: Runs locally in the browser with no backend, API calls, or tracking.
- **Quick samples & clipboard copy**: Test with English or Korean prompt templates in one click.

## Usage

Open `index.html` directly in any modern browser, or deploy it with GitHub Pages.

## Note

Estimates are heuristic approximations rather than exact model tokenizer outputs.

## License

MIT
