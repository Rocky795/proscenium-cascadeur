# Proscenium for Cascadeur

[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](LICENSE)

AI motion generation inside **Cascadeur**. Describe what you want, set keyframe anchors,
pin effectors — then hit **Generate Motion** and get new animation on your character.
Not happy? **Reject** and try again.

## What you can do

- **Full clips** — generate motion across a frame range from text prompts
- **Single poses** — generate a single pose at the current frame
- **Direct the performance** — text prompts, pose keyframes, effector pins
- **Your character** — work on any Cascadeur character rig
- **Preview before committing** — review the result, then **Accept** or **Reject**

Generation runs in the cloud via [Animatica Cloud](https://animatica.ai) — no local GPU required.
Alternatively, run a self-hosted MMCP server. See [Configuration](docs/configuration.md).

## Install

1. Download the latest **proscenium-cascadeur-….zip** from
   [GitHub Releases](https://github.com/Rocky795/proscenium-cascadeur/releases)
2. Extract into your Cascadeur scripts folder:
   - **Windows**: `%AppData%/Cascadeur/scripts`
   - **macOS**: `~/Library/Application Support/Cascadeur/scripts`
   - **Linux**: `~/.config/Cascadeur/scripts`
3. Restart Cascadeur or reload scripts
4. Open **Cascadeur → Proscenium** menu

You need **Cascadeur 2022+** and a free [Animatica](https://animatica.ai) account.

## Quick Start

1. **Proscenium → Connect** — sign in with your Animatica account and select a model
2. **Select your character** in the viewport
3. **Enter motion prompt** — describe the motion (e.g., "walk forward, then jump")
4. **Proscenium → Generate Motion** — wait for completion
5. **Preview** the generated animation
6. **Accept** to keep, or **Reject** to try again

## Features

### Text-to-Motion
Describe full character animations with natural language. Guide generation with:
- **Pose anchors** — pin specific bones at key frames
- **Effector constraints** — pin hands/feet to follow paths or stay at positions
- **Time-divided prompts** — different descriptions for different parts of the animation

### Single-Frame Pose Generation
Generate a single pose at the current frame without affecting the rest of your animation.
Useful for filling in gaps or fixing specific poses.

### Preview & Iterate
Every generation creates a preview you can scrub through before committing. Try multiple
generations cost-free until you like the result, then accept it.

## Documentation

| Guide | What it covers |
|-------|----------------|
| [Installation](docs/installation.md) | Download and setup |
| [Configuration](docs/configuration.md) | Server setup (cloud or self-hosted) |
| [Usage Guide](docs/usage.md) | Full workflow and tips |
| [Troubleshooting](docs/troubleshooting.md) | Common issues & solutions |

## Support

- **Discord**: [Animatica Community](https://discord.com/invite/A8CrURBewz)
- **Issues**: [GitHub Issues](https://github.com/Rocky795/proscenium-cascadeur/issues)
- **Account**: [animatica.ai](https://animatica.ai)

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE) for details.

## Credits

- Inspired by [Proscenium for Blender](https://github.com/animatica-ai/proscenium-blender)
- Built with [Animatica](https://animatica.ai) motion models
- MMCP protocol reference
