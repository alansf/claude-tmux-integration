---
name: claude-tmux-integration
description: Integrate Claude Code with tmux to dynamically style terminal tabs based on Claude's activity state (working, idle, paused). Supports multiple Claude Code instances running simultaneously - each instance updates its own tmux window with project-specific names and colors. Sets up hooks to change tmux window names and colors when Claude starts tasks, completes work, or goes idle. Also configures persistent tmux popup sessions for Claude Code. Use this skill when users want to integrate Claude with tmux, run multiple Claude instances in different tmux windows, style tmux tabs based on Claude activity, set up tmux hooks for Claude Code, create tmux popups for Claude sessions, monitor multiple Claude sessions' status in their terminal multiplexer, or configure their tmux environment to show each Claude's state visually.
---

# Tmux Integration for Claude Code (Multi-Instance)

This skill configures Claude Code to dynamically update your tmux terminal tabs based on Claude's activity state, providing visual feedback about what each Claude instance is doing. **Designed for running multiple Claude Code sessions simultaneously** - each session updates its own window without interfering with others.

## Multi-Instance Workflow

This skill is designed for users who run **multiple Claude Code instances simultaneously** in different tmux windows. Here's how it works:

**Example scenario:**
- Window 0: Claude working on `frontend` project → shows "🤖 frontend: Working" (green)
- Window 1: Claude working on `backend` project → shows "🤖 backend: Idle" (blue)  
- Window 2: Claude working on `docs` project → shows "🤖 docs: Paused" (red)

Each Claude instance:
1. Detects which tmux window it's running in
2. Gets the project name from the current directory
3. Updates only its own window's name and colors
4. Never interferes with other Claude instances

This allows you to **glance at your tmux status bar** and instantly see which projects need attention and which are actively working.

## Prerequisites Check

Before starting, verify the environment:

1. **Check if tmux is installed:**
   ```bash
   which tmux
   ```
   If not installed, inform the user they need to install tmux first (e.g., `brew install tmux` on macOS).

2. **Check if running in a tmux session:**
   ```bash
   echo $TMUX
   ```
   If empty, inform the user they need to be inside a tmux session for full testing. The setup can still be done, but verification will require them to start tmux.

## Setup Steps

### Step 1: Create the Hook Script

Create the hook script at `~/.claude/hooks/tmux-tab-style.sh`:

```bash
#!/bin/bash
# ~/.claude/hooks/tmux-tab-style.sh
# Claude Code hook script for tmux window styling
# Multi-instance aware: each Claude updates its own window

# Ensure this only runs inside a Tmux session
[ -z "$TMUX" ] && exit 0

# Get the current tmux window ID (where this Claude is running)
WINDOW_ID=$(tmux display-message -p '#{window_id}')

# Get a project identifier from the working directory
# Use the last directory component (e.g., "my-project" from "/path/to/my-project")
PROJECT_NAME=$(basename "$PWD" | cut -c1-15)

# Extract the event type passed via Claude Code hooks
EVENT_TYPE="$1"

case "$EVENT_TYPE" in
    "TaskCreated"|"Start")
        # Change the window style to indicate work in progress
        tmux rename-window -t "$WINDOW_ID" "🤖 $PROJECT_NAME: Working"
        tmux set-window-option -t "$WINDOW_ID" window-status-style "bg=colour2,fg=colour0,bold"
        ;;
    "TaskCompleted"|"Stop")
        # Change the window style when Claude is done or idle
        tmux rename-window -t "$WINDOW_ID" "🤖 $PROJECT_NAME: Idle"
        tmux set-window-option -t "$WINDOW_ID" window-status-style "bg=colour4,fg=colour0,bold"
        ;;
    "TeammateIdle")
        # Change the style to indicate a blocked or idle teammate
        tmux rename-window -t "$WINDOW_ID" "🤖 $PROJECT_NAME: Paused"
        tmux set-window-option -t "$WINDOW_ID" window-status-style "bg=colour1,fg=colour7,bold"
        ;;
    *)
        # Default fallback
        tmux rename-window -t "$WINDOW_ID" "🤖 $PROJECT_NAME"
        tmux set-window-option -t "$WINDOW_ID" window-status-style "default"
        ;;
esac
```

**Key improvements for multiple instances:**
- Uses `tmux display-message -p '#{window_id}'` to get the exact window where this Claude is running
- Uses `-t "$WINDOW_ID"` to target that specific window, not "the current window you're viewing"
- Includes project name in window title so you can distinguish "🤖 project-a: Working" from "🤖 project-b: Idle"
- Uses `window-status-style` instead of `window-status-current-style` so styling persists even when you switch away

**Make the script executable:**
```bash
chmod +x ~/.claude/hooks/tmux-tab-style.sh
```

### Step 2: Configure Claude Code Hooks

Update `~/.claude/settings.json` to register the hooks. First, read the existing settings:

```bash
cat ~/.claude/settings.json
```

Then use the `update-config` skill to add or merge the hooks configuration. The hooks section should look like this:

```json
{
  "hooks": {
    "TaskCreated": [
      {
        "type": "command",
        "command": "~/.claude/hooks/tmux-tab-style.sh TaskCreated"
      }
    ],
    "TaskCompleted": [
      {
        "type": "command",
        "command": "~/.claude/hooks/tmux-tab-style.sh TaskCompleted"
      }
    ],
    "TeammateIdle": [
      {
        "type": "command",
        "command": "~/.claude/hooks/tmux-tab-style.sh TeammateIdle"
      }
    ]
  }
}
```

**Important:** If the user already has hooks configured, merge these new hooks with the existing ones rather than replacing them. Use the `update-config` skill to handle this safely.

### Step 3: Optional - Configure Tmux Popup Integration

Ask the user if they want to set up a persistent tmux popup for Claude Code sessions. This allows them to press a keybinding (e.g., `<prefix> y`) to open Claude in a popup window.

**Detect the operating system first to use the correct md5 command:**

Check if we're on macOS or Linux:
```bash
if [[ "$OSTYPE" == "darwin"* ]]; then
    echo "macOS detected - will use 'md5' command"
else
    echo "Linux detected - will use 'md5sum' command"
fi
```

**For macOS users**, add this configuration to `~/.tmux.conf`:

```bash
# Claude Code popup integration (macOS)
# Press <prefix> y to open Claude in a persistent popup
bind -r y run-shell '\
  SESSION="claude-$(echo #{pane_current_path} | md5 | cut -c1-8)"; \
  tmux has-session -t "$SESSION" 2>/dev/null || \
  tmux new-session -d -s "$SESSION" -c "#{pane_current_path}" "claude"; \
  tmux display-popup -w80% -h80% -E "tmux attach-session -t $SESSION"'
```

**For Linux users**, add this configuration to `~/.tmux.conf`:

```bash
# Claude Code popup integration (Linux)
# Press <prefix> y to open Claude in a persistent popup
bind -r y run-shell '\
  SESSION="claude-$(echo #{pane_current_path} | md5sum | cut -c1-8)"; \
  tmux has-session -t "$SESSION" 2>/dev/null || \
  tmux new-session -d -s "$SESSION" -c "#{pane_current_path}" "claude"; \
  tmux display-popup -w80% -h80% -E "tmux attach-session -t $SESSION"'
```

Explain to the user:
- This creates a unique Claude session per directory (based on path hash)
- The session persists even when the popup is closed
- They can reopen the same session by pressing `<prefix> y` again
- The popup takes up 80% of the screen width and height
- **Each project directory gets its own persistent Claude session** - perfect for working on multiple projects

**Reload tmux configuration:**
```bash
tmux source-file ~/.tmux.conf
```

### Step 4: Test the Integration

Test the hook script manually to verify it works:

```bash
~/.claude/hooks/tmux-tab-style.sh TaskCreated
```

The user should see their tmux window name change to "🤖 Claude: Working" with a green background.

Test other states:
```bash
~/.claude/hooks/tmux-tab-style.sh TaskCompleted
~/.claude/hooks/tmux-tab-style.sh TeammateIdle
```

### Step 5: Verify Hook Integration

The hooks will automatically trigger when Claude Code events occur. To verify:

1. **Check settings were updated:**
   ```bash
   grep -A 10 '"hooks"' ~/.claude/settings.json
   ```

2. **Explain to the user:** The hooks will now automatically trigger when:
   - `TaskCreated`: Claude starts working on a task (e.g., spawning an agent, running a complex operation)
   - `TaskCompleted`: Claude completes a task
   - `TeammateIdle`: Claude is waiting for user input or blocked

## Customization Options

### Color Schemes

The default colors used are:
- **Working** (green): `bg=colour2,fg=colour0,bold`
- **Idle** (blue): `bg=colour4,fg=colour0,bold`
- **Paused** (red): `bg=colour1,fg=colour7,bold`

Users can customize these by editing `~/.claude/hooks/tmux-tab-style.sh`. Show them the tmux color reference:
- `colour0` through `colour255` for 256-color mode
- Or use names like `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`

### Window Name Format

Users can customize the window names by editing the `tmux rename-window` commands in the hook script. For example:
- Remove emojis: `"Claude: Working"`
- Add more detail: `"🤖 Claude [ACTIVE]"`
- Shorter names: `"🤖 Work"`, `"🤖 Done"`, `"🤖 Wait"`

### Additional Hook Events

Claude Code supports other hook events that users might want to style:
- `user-prompt-submit-hook`: When the user submits a message
- `agent-response-complete-hook`: When Claude finishes responding
- `tool-call-hook`: When Claude calls a tool

## Troubleshooting

### Hooks Not Firing

1. **Check if hooks are enabled:**
   ```bash
   cat ~/.claude/settings.json | grep -A 20 hooks
   ```

2. **Check script permissions:**
   ```bash
   ls -la ~/.claude/hooks/tmux-tab-style.sh
   ```
   Should show `-rwxr-xr-x` (executable).

3. **Test script manually:**
   ```bash
   ~/.claude/hooks/tmux-tab-style.sh TaskCreated
   ```
   If this doesn't work, check for syntax errors in the script.

4. **Check Claude Code logs:** Look for hook execution errors in Claude's output.

### Tmux Not Updating

1. **Verify in tmux session:**
   ```bash
   echo $TMUX
   ```
   Should output a path like `/tmp/tmux-501/default,12345,0`.

2. **Check tmux version:**
   ```bash
   tmux -V
   ```
   Requires tmux 2.0 or later for `set-window-option` commands.

3. **Test tmux commands directly:**
   ```bash
   tmux rename-window "Test"
   ```
   If this fails, there may be a tmux configuration issue.

### Popup Keybinding Not Working

1. **Check tmux.conf syntax:**
   ```bash
   tmux source-file ~/.tmux.conf
   ```
   Look for error messages.

2. **Verify the correct md5 command was used:**
   - macOS: should use `md5`
   - Linux: should use `md5sum`
   
   Test your command:
   ```bash
   echo "/tmp/test" | md5        # macOS
   echo "/tmp/test" | md5sum     # Linux
   ```

3. **Check if popup is supported:**
   ```bash
   tmux display-popup -w50% -h50% -E "echo test"
   ```
   Requires tmux 3.2 or later. You have tmux 3.6a which supports this.

### Multiple Instances Not Updating Correctly

1. **Verify each Claude is in its own tmux window:**
   ```bash
   tmux list-windows
   ```
   You should see separate windows for each Claude session.

2. **Check that the hook script correctly identifies the window:**
   Run this from within a tmux window running Claude:
   ```bash
   tmux display-message -p '#{window_id}'
   ```
   Should output something like `@1`, `@2`, etc.

3. **Test the hook script in different windows:**
   Open multiple tmux windows and test the hook in each:
   ```bash
   cd /path/to/project-a && ~/.claude/hooks/tmux-tab-style.sh TaskCreated
   ```
   Each window should update independently with the correct project name.

## Summary

After completing this skill, the user should have:
- ✅ A multi-instance aware hook script at `~/.claude/hooks/tmux-tab-style.sh`
- ✅ Claude Code hooks configured in `~/.claude/settings.json`
- ✅ Tmux windows that automatically update based on each Claude's state
- ✅ Project-specific window names (e.g., "🤖 frontend: Working", "🤖 backend: Idle")
- ✅ (Optional) A tmux popup keybinding for persistent per-project Claude sessions

The user can now **run multiple Claude Code instances simultaneously**, with each instance:
- Updating its own tmux window independently
- Showing the project name in the window title
- Using color-coded status (green=working, blue=idle, red=paused)
- Never interfering with other Claude instances

This makes it easy to monitor multiple projects at a glance by looking at the tmux status bar.
