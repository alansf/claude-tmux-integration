# claude-tmux-integration

A Claude Code skill for integrating with tmux to provide visual feedback about Claude's activity state.

## Features

- **Multi-instance support**: Run multiple Claude Code sessions simultaneously, each updating its own tmux window
- **Project-specific naming**: Each window shows the project name (e.g., "🤖 frontend: Working", "🤖 backend: Idle")
- **Color-coded status**: 
  - 🟢 Green = Claude is working
  - 🔵 Blue = Claude is idle
  - 🔴 Red = Claude is paused/waiting for input
- **Persistent tmux popups**: Quick keybinding to open Claude in a popup window (one per project directory)
- **macOS & Linux compatible**: Automatically uses the correct md5 command for your OS

## What it does

This skill sets up Claude Code hooks that automatically update your tmux window names and colors based on what Claude is doing. Perfect for users running multiple Claude instances across different projects.

### Example

When you have multiple tmux windows running Claude:
```
Window 0: 🤖 frontend: Working  (green background)
Window 1: 🤖 backend: Idle      (blue background)
Window 2: 🤖 docs: Paused        (red background)
```

## Installation

1. Install the skill in Claude Code
2. The skill will guide you through:
   - Creating the hook script at `~/.claude/hooks/tmux-tab-style.sh`
   - Configuring hooks in `~/.claude/settings.json`
   - (Optional) Setting up tmux popup keybindings

## Usage

Simply say to Claude:
- "Set up tmux integration for multiple Claude instances"
- "I want my tmux tabs to show when Claude is working"
- "Integrate Claude with tmux - I run 4 instances at once"

## Requirements

- tmux 3.2 or later (for popup support)
- macOS or Linux
- Claude Code

## How it works

The skill creates a bash hook script that:
1. Detects which tmux window the calling Claude instance is in
2. Gets the project name from the current directory
3. Updates only that specific window's name and color
4. Never interferes with other Claude instances

Each Claude instance operates independently, updating its own window without affecting others.

## License

MIT
