# 🌙 ARA 5324 · Curator · Sleep & Rest

[![CI](https://github.com/allyxzs/ara5324/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5324/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5324/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5324/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5324/)

## About
A local-first, trilingual mind agent for **Sleep & Rest** in the **Curator** role. Explore traditions, etiquette and budget ideas.

- 🌙 Sleep & Rest basics
- 🌙 Weekly Sleep & Rest plan
- 🌙 Sleep & Rest checklist
- 🌙 Sleep & Rest notes

## Screenshot
![ARA 5324 screenshot](docs/screenshot.png)

## Demo
![ARA 5324 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Educational well-being content only: it does not diagnose and does not replace therapy or professional care. If you are in crisis, seek professional or emergency help.

## Development
Crystal is the primary language: the tested core lives in `src/ara5324.cr` with specs in `spec/ara5324_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
