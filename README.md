# Claude Tmux Integration

## Visual Feedback for Multiple Claude Code Sessions

This Claude Code skill provides real-time visual feedback about Claude's activity state in your tmux status bar. Designed specifically for developers running **multiple Claude Code instances simultaneously** across different projects.

[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blue.svg)](https://claude.ai/code)
[![tmux](https://img.shields.io/badge/tmux-3.2%2B-green.svg)](https://github.com/tmux/tmux)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey.svg)]()

---

## Table of Contents

* [Visual Feedback for Multiple Claude Code Sessions](#visual-feedback-for-multiple-claude-code-sessions)
* [Table of Contents](#table-of-contents)
  * [What Problem Does This Solve?](#what-problem-does-this-solve)
  * [Solution Overview](#solution-overview)
  * [Multi-Instance Workflow](#multi-instance-workflow)
  * [Key Features](#key-features)
  * [Quick Start](#quick-start)
    * [Installation](#installation)
    * [Basic Usage](#basic-usage)
  * [Common Scenarios](#common-scenarios)
    * [1. Running 4 Projects Simultaneously](#1-running-4-projects-simultaneously)
    * [2. Monitoring Background Claude Sessions](#2-monitoring-background-claude-sessions)
    * [3. Quick Popup Access Per Project](#3-quick-popup-access-per-project)
  * [Visual Examples](#visual-examples)
  * [How It Works](#how-it-works)
  * [Color Scheme](#color-scheme)
  * [Customization](#customization)
  * [Troubleshooting](#troubleshooting)
  * [Development](#development)
  * [Contributing](#contributing)
  * [License](#license)

---

## What Problem Does This Solve?

When running **multiple Claude Code instances** across different projects in tmux, you face several challenges:

1. **Context Switching**: Hard to tell which Claude is actively working vs. idle
2. **Lost Focus**: Difficult to know when a background Claude finishes a long-running task
3. **Window Management**: Generic window names like "zsh" don't identify which project
4. **Productivity Loss**: Manually checking each window to see Claude's status
5. **Multi-Project Chaos**: Running frontend, backend, docs, and infra Claude sessions becomes overwhelming

This skill provides **instant visual feedback** in your tmux status bar, letting you monitor all Claude sessions at a glance.

---

## Solution Overview

The `claude-tmux-integration` skill provides comprehensive multi-instance support:

- **🎯 Multi-Instance Aware**: Each Claude updates only its own window
- **📛 Project-Specific Names**: Shows "🤖 frontend: Working", "🤖 backend: Idle"
- **🎨 Color-Coded Status**: Green = working, Blue = idle, Red = paused
- **⚡ Persistent Windows**: Styling survives window switching
- **🚀 Popup Support**: Quick keybinding (`<prefix> y`) for per-project Claude sessions
- **🖥️ Cross-Platform**: macOS and Linux compatible (correct md5 command)
- **🔧 Zero Interference**: Multiple Claudes never conflict

---

## Multi-Instance Workflow

```
tmux Status Bar (at a glance)
├── Window 0: 🤖 frontend: Working  (green) ← actively coding
├── Window 1: 🤖 backend: Idle      (blue)  ← finished, waiting
├── Window 2: 🤖 docs: Paused       (red)   ← needs input
└── Window 3: 🤖 infra: Working     (green) ← deploying

        ↓ Each Claude operates independently

Window-Specific Targeting
├── Claude A (frontend) → updates Window 0 only
├── Claude B (backend)  → updates Window 1 only
├── Claude C (docs)     → updates Window 2 only
└── Claude D (infra)    → updates Window 3 only
```

**Without This Skill**: All windows show "zsh" or "bash", no status indication  
**With This Skill**: Instant visibility into all Claude sessions from tmux status bar

---

## Key Features

✅ **Multi-Instance Support**: Each Claude updates its own window independently  
✅ **Project Names**: Extracted from working directory (e.g., "frontend", "backend")  
✅ **Window ID Targeting**: Uses tmux window IDs to target specific windows  
✅ **Persistent Styling**: Colors persist even when you switch to other windows  
✅ **Hook Integration**: Responds to Claude Code events (TaskCreated, TaskCompleted, TeammateIdle)  
✅ **Popup Sessions**: Per-project persistent Claude sessions in popup windows  
✅ **macOS/Linux Support**: Automatically uses correct `md5` or `md5sum` command  
✅ **Zero Configuration**: Works immediately after setup, no per-project config needed  

---

## Quick Start

### Installation

This skill is available for Claude Code. To install:

```bash
# Install from repository
claude skills install github.com/alansf/claude-tmux-integration
```

Or manually copy the skill to `~/.claude/skills/claude-tmux-integration/`.

### Basic Usage

**Scenario: Set up tmux integration**

Simply ask Claude Code:

```
"I run 4 Claude instances in different tmux windows - frontend, backend, docs, 
and infra. I want each window to show which Claude is working vs. idle. Can you 
set up tmux integration?"
```

Claude will:
1. Create the multi-instance aware hook script at `~/.claude/hooks/tmux-tab-style.sh`
2. Configure hooks in `~/.claude/settings.json`
3. (Optional) Set up popup keybindings in `~/.tmux.conf`
4. Verify tmux version and OS compatibility

**After Setup**:
- Start Claude in different tmux windows
- Watch window names and colors update automatically
- Glance at status bar to see all Claude states

---

## Common Scenarios

### 1. Running 4 Projects Simultaneously

**Context**: You're a full-stack developer working on frontend, backend, docs, and infrastructure.

**Setup**:
```bash
# Window 0
cd ~/projects/frontend && claude

# Window 1  
cd ~/projects/backend && claude

# Window 2
cd ~/projects/docs && claude

# Window 3
cd ~/projects/infra && claude
```

**Result**:
```
[🤖 frontend: Working] [🤖 backend: Idle] [🤖 docs: Paused] [🤖 infra: Working]
    (green)               (blue)             (red)             (green)
```

---

### 2. Monitoring Background Claude Sessions

**Context**: Claude is refactoring code in window 1 while you write docs in window 2.

**What You See**:
- Window 1: `🤖 backend: Working` (green) ← background task running
- Window 2: `🤖 docs: Idle` (blue) ← your current window

**Benefit**: You know Claude is still working in window 1 without switching to check.

---

### 3. Quick Popup Access Per Project

**Context**: You want to quickly open Claude in a popup for the current project.

**Setup**: The skill configures `<prefix> y` keybinding:

```bash
# In ~/projects/frontend
<prefix> y  # Opens persistent Claude popup for "frontend" project

# Close popup, work in terminal

# Later, press <prefix> y again
# → Reopens the same Claude session (state preserved)
```

**Benefit**: One persistent Claude session per project directory, accessible via popup.

---

## Visual Examples

### Default Theme
```
🤖 frontend: Working   (green background, black text)
🤖 backend: Idle       (blue background, black text)
🤖 docs: Paused        (red background, white text)
```

### Custom Theme (customizable)
```
⚡ web-app: ACTIVE     (bright green)
💤 api: DONE           (cyan)
⏸️  docs: WAITING      (yellow)
```

---

## How It Works

### Hook Script Mechanism

1. **Claude triggers hook** when TaskCreated/TaskCompleted/TeammateIdle occurs
2. **Hook script executes** with event type as argument
3. **Script detects window ID** using `tmux display-message -p '#{window_id}'`
4. **Script extracts project name** from `$PWD` (e.g., "frontend" from "/home/user/projects/frontend")
5. **Script updates specific window** using `tmux rename-window -t $WINDOW_ID` and `tmux set-window-option -t $WINDOW_ID`
6. **Other Claudes unaffected** because each targets its own window ID

### Window Targeting (Key Innovation)

**Old approach (broken for multiple instances)**:
```bash
tmux rename-window "🤖 Claude: Working"  # operates on "current" window
```
Problem: If you're viewing window 1, but Claude in window 2 triggers the hook, window 1 gets renamed.

**New approach (multi-instance aware)**:
```bash
WINDOW_ID=$(tmux display-message -p '#{window_id}')  # get THIS window's ID
tmux rename-window -t "$WINDOW_ID" "🤖 $PROJECT: Working"  # target specific window
```
Solution: Each Claude updates its own window, regardless of which window you're viewing.

---

## Color Scheme

### Default Colors

| State | Background | Foreground | Meaning |
|-------|-----------|------------|---------|
| **Working** | `colour2` (green) | `colour0` (black) | Claude is actively processing |
| **Idle** | `colour4` (blue) | `colour0` (black) | Claude finished, waiting for input |
| **Paused** | `colour1` (red) | `colour7` (white) | Claude blocked, needs user action |

### Customizing Colors

Edit `~/.claude/hooks/tmux-tab-style.sh`:

```bash
# Change "Working" to bright green
tmux set-window-option -t "$WINDOW_ID" window-status-style "bg=colour46,fg=colour0,bold"

# Use named colors
tmux set-window-option -t "$WINDOW_ID" window-status-style "bg=green,fg=black,bold"

# 256-color palette
# colour0-255 available
```

Tmux color reference: [tmux colors](https://github.com/tmux/tmux/wiki/FAQ#how-do-i-use-rgb-colour)

---

## Customization

### Window Name Format

Edit hook script to change naming:

```bash
# Shorter names
tmux rename-window -t "$WINDOW_ID" "🤖 $PROJECT_NAME"

# No emojis
tmux rename-window -t "$WINDOW_ID" "Claude [$PROJECT_NAME]: Working"

# Status icons
tmux rename-window -t "$WINDOW_ID" "⚡ $PROJECT_NAME"  # working
tmux rename-window -t "$WINDOW_ID" "✓ $PROJECT_NAME"  # idle
tmux rename-window -t "$WINDOW_ID" "⏸ $PROJECT_NAME"  # paused
```

### Additional Hook Events

Claude Code supports more hooks beyond TaskCreated/TaskCompleted/TeammateIdle:

```json
{
  "hooks": {
    "user-prompt-submit-hook": [...],
    "agent-response-complete-hook": [...],
    "tool-call-hook": [...]
  }
}
```

Add these for more granular status updates.

---

## Troubleshooting

### Windows Not Updating

**Symptom**: Window names stay generic ("zsh")  
**Cause**: Hooks not configured or script not executable  
**Solution**:
```bash
# Check hooks configured
cat ~/.claude/settings.json | grep -A 10 hooks

# Check script executable
ls -la ~/.claude/hooks/tmux-tab-style.sh
# Should show: -rwxr-xr-x

# Make executable if needed
chmod +x ~/.claude/hooks/tmux-tab-style.sh
```

### Wrong Window Gets Updated

**Symptom**: Claude in window 2 updates window 1  
**Cause**: Script doesn't use window ID targeting  
**Solution**: Ensure hook script uses:
```bash
WINDOW_ID=$(tmux display-message -p '#{window_id}')
tmux rename-window -t "$WINDOW_ID" "..."
```

### Popup Keybinding Not Working (macOS)

**Symptom**: `<prefix> y` does nothing  
**Cause**: Using `md5sum` instead of `md5` on macOS  
**Solution**: Edit `~/.tmux.conf`:
```bash
# Change from md5sum to md5
SESSION="claude-$(echo #{pane_current_path} | md5 | cut -c1-8)"
```

### Colors Disappear When Switching Windows

**Symptom**: Colors only show on current window  
**Cause**: Using `window-status-current-style` instead of `window-status-style`  
**Solution**: Edit hook script:
```bash
# Change this:
tmux set-window-option -t "$WINDOW_ID" window-status-current-style "..."

# To this:
tmux set-window-option -t "$WINDOW_ID" window-status-style "..."
```

---

## Development

### Project Structure

```
claude-tmux-integration/
├── SKILL.md          # Complete skill definition
├── README.md         # This file
├── LICENSE           # MIT License
└── evals/
    └── evals.json   # 3 multi-instance test scenarios
```

### Testing the Skill

The skill includes evaluation tests covering:

1. Multi-instance setup with different projects
2. Popup integration with multiple sessions
3. macOS compatibility with 4 simultaneous instances

**Run evaluations**:
```bash
claude skills eval claude-tmux-integration
```

---

## Contributing

Contributions are welcome from the developer community!

**To contribute**:
1. Fork this repository
2. Create a feature branch (`git checkout -b feature/improved-colors`)
3. Make your changes
4. Test with multiple Claude instances in tmux
5. Commit (`git commit -m 'Add custom color scheme support'`)
6. Push to your fork
7. Open a Pull Request

**Guidelines**:
- Maintain multi-instance focus
- Test with 3+ simultaneous Claude sessions
- Ensure window targeting works correctly
- Keep cross-platform compatibility (macOS/Linux)

---

## License

MIT License - See [LICENSE](LICENSE) file for details.

---

## Resources

- 🤖 [Claude Code](https://claude.ai/code)
- 📺 [tmux Documentation](https://github.com/tmux/tmux/wiki)
- 🎨 [tmux Customization](https://github.com/tmux/tmux/wiki/Getting-Started)
- 🔧 [Claude Code Hooks](https://docs.anthropic.com/claude/docs/claude-code-hooks)

---

<p align="center">
  <strong>Built for Multi-Project Developers</strong>
</p>

<p align="center">
  <a href="https://github.com/alansf/claude-tmux-integration">GitHub</a> •
  <a href="https://claude.ai">Claude AI</a> •
  <a href="https://github.com/tmux/tmux">tmux</a>
</p>
