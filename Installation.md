# Installation

## What you need
| Tool | Why | How to get it |
|---|---|---|
| **Claude Code** | Runs the skills | [claude.com/claude-code](https://claude.com/claude-code): the terminal, the desktop app or an IDE extension |
| **Python 3.10 or newer** | The site builder and the scripts | [python.org](https://www.python.org/downloads/) (on Windows, tick "Add Python to PATH") |
| **Pillow and numpy** | Images and cut-outs | `python -m pip install --user pillow numpy` |
| **Git** | Version control | [git-scm.com](https://git-scm.com/downloads) |
| **GitHub account** | Hosting with GitHub Pages | [github.com](https://github.com) |
| **GitHub CLI** (recommended) | Lets Claude create the repository and turn on Pages | `winget install --id GitHub.cli` (Windows), `brew install gh` (macOS), then `gh auth login` |

Optional, used when present:
- Anthropic's **design** plugin (design-critique, design-system, ux-copy, accessibility-review)
- **frontend-design**, for a distinctive visual direction

## Install the plugin
In an interactive Claude Code session:
```
/plugin install game-site-kit --marketplace valendhar/GameSiteKit
```
On older Claude Code versions, add the marketplace first:
```
/plugin marketplace add valendhar/GameSiteKit
/plugin install game-site-kit@game-site-kit-marketplace
```

## Check it works
Type `/game-site-kit:` and the ten skills should be suggested. You can also just ask in your own words, for
example "set up a website for my game", and Claude picks the right skill.

## Update
```
/plugin marketplace update game-site-kit-marketplace
```

## Without GitHub CLI
Everything works except the steps that create something on GitHub. When the kit needs a new repository, it asks
you to create an empty one on [github.com/new](https://github.com/new) and send the URL; git then pushes as usual.
Claude never asks for or types a password or token.
