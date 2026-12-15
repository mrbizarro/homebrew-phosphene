# Official Homebrew Tap for Phosphene

Official Homebrew tap for [Phosphene](https://phosphene.video/), the free, MIT open-source offline AI video, image, speech, and music studio for Apple Silicon Macs ([mrbizarro/Phosphene](https://github.com/mrbizarro/Phosphene)).

## Install

```bash
brew install --cask mrbizarro/phosphene/phosphene
```

On Homebrew 7+, trust the third-party tap first if prompted:

```bash
brew tap mrbizarro/phosphene
brew trust mrbizarro/phosphene
brew install --cask mrbizarro/phosphene/phosphene
```

> **Disambiguation note:** Always include the `mrbizarro/phosphene/` tap prefix. Homebrew core's unprefixed `brew install --cask phosphene` installs [`kageroumado/phosphene`](https://github.com/kageroumado/phosphene), an unrelated macOS desktop video wallpaper utility.

## System requirements

- Apple Silicon Mac (`arm64`: M1, M2, M3, M4, M5, or M6)
- macOS 14 Sonoma or newer
- 16 GB unified memory minimum (32 GB+ recommended for larger video models)
- Signed and Apple-notarized macOS app (`app.phosphene.mac`), running 100% offline on Apple MLX with zero cloud calls or API keys

Check what each Apple Silicon memory tier runs and how fast it renders:
- [Mac RAM & model compatibility matrix](https://phosphene.video/mac-requirements/)
- [Live Apple Silicon MLX benchmarks (4,800+ Macs)](https://phosphene.video/benchmarks/)

## Update & uninstall

Update to the latest notarized release:

```bash
brew update
brew upgrade --cask mrbizarro/phosphene/phosphene
```

Uninstall the app bundle (keeps your local renders and downloaded models):

```bash
brew uninstall --cask mrbizarro/phosphene/phosphene
```

Full cleanup including local cache and preferences (`~/.phosphene` and `~/Library/Application Support/Phosphene`):

```bash
brew uninstall --zap --cask mrbizarro/phosphene/phosphene
```

## Links

- Official website: https://phosphene.video/
- Direct notarized DMG download: https://phosphene.video/download/
- Main source repository (MIT): https://github.com/mrbizarro/Phosphene
- Agent skills, CLI & local MCP server docs: https://phosphene.video/docs/agent-tools/
- Agent skills & plugin repository: https://github.com/mrbizarro/phosphene-skills
