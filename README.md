# Blaulicht Finance Meme Skill for Claude Code

Custom `/meme` slash command for Claude Code that automates creating Blaulicht Finance memes in Canva from Instagram video posts.

## What it does

- Scrapes videos from Instagram posts (via Apify)
- Downloads and uploads videos to Canva
- Creates meme pages with smartly cropped video backgrounds
- Adds custom text overlays
- Supports batch mode (multiple memes at once)

## Installation

Copy the skill file to your Claude Code commands directory:

```bash
cp .claude/commands/meme.md ~/.claude/commands/meme.md
```

## Usage

**Single meme:**
```
/meme https://instagram.com/p/ABC123 POV: wenn der Chef fragt wo du warst
```

**Multiple memes (batch mode):** Separate with `---`
```
/meme https://instagram.com/p/ABC123 Text 1
---
https://instagram.com/p/DEF456 Text 2
```

## Requirements

- Claude Code with MCP plugins:
  - Apify (for Instagram scraping)
  - Canva (for design editing)
