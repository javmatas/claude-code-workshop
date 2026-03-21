# Claude Code Setup Guide — Starting from Zero

## Before the Workshop

Pick your operating system and follow the steps in order. Each step takes 2-5 minutes.

---

# Mac (macOS)

### Step 1: Open Terminal

- Press **Cmd + Space** (opens Spotlight search)
- Type **Terminal**
- Press **Enter**
- A window with white or black background will appear — this is your terminal
- **Tip**: Right-click the Terminal icon in your dock and select "Keep in Dock" so you can find it easily later

---

### Step 2: Install Xcode Command Line Tools (includes Git)

Copy and paste this line into Terminal and press **Enter**:

```
xcode-select --install
```

- A popup will appear asking to install — click **Install**
- This can take 5-15 minutes
- When it's done, verify it worked by typing:

```
git --version
```

You should see something like `git version 2.x.x`. If you do, move on.

---

### Step 3: Install Homebrew

Copy and paste this entire line and press **Enter**:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- It will ask for your Mac password — type it (you won't see characters appear, that's normal) and press **Enter**
- Follow any instructions it gives you at the end

**Important**: When it finishes, it may show a "Next steps" section with commands to run. Copy and paste those commands exactly. They usually look like:

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Verify it worked:

```
brew --version
```

---

### Step 4: Install Node.js

```
brew install node
```

Verify:

```
node --version
```

You should see `v20.x.x` or higher.

---

### Step 5: Install Claude Code

```
npm install -g @anthropic-ai/claude-code
```

---

### Step 6: Log In

```
claude
```

- It will open your browser to log in
- Sign in with your company account
- Come back to the terminal — you should see Claude Code ready

---

### Step 7: Verify Everything Works

Type this in the Claude Code conversation:

```
what is 2 + 2?
```

If it answers, you're ready for the workshop.

Type `/exit` to close Claude Code.

---

## Mac Troubleshooting

| Problem | Solution |
|---|---|
| "command not found: brew" | Close Terminal, open it again, and retry |
| "command not found: node" | Run `brew install node` again |
| "command not found: claude" | Run `npm install -g @anthropic-ai/claude-code` again |
| Password doesn't work | You're typing your Mac login password (the one you use to unlock your computer) |
| "Permission denied" | Add `sudo` before the command (e.g., `sudo npm install -g @anthropic-ai/claude-code`) — it will ask for your password |
| Xcode install hangs | Check Software Update in System Settings — sometimes it moves there |

---

## Mac Terminal Cheat Sheet

| What you want | What to type |
|---|---|
| See where you are | `pwd` |
| See files here | `ls` |
| Go to Desktop | `cd ~/Desktop` |
| Go home | `cd ~` |
| Cancel something | **Ctrl + C** |
| Clear the screen | `clear` |
| Start Claude Code | `claude` |
| Exit Claude Code | `/exit` |

---

---

# Windows

### Step 1: Open PowerShell

- Press **Windows key**, type **PowerShell**
- Right-click **Windows PowerShell** and select **Run as administrator**
- Click **Yes** if a popup asks for permission
- A blue or black window will appear — this is your terminal

---

### Step 2: Install Git

Go to https://git-scm.com/download/win and download the installer.

- Run the installer and accept all defaults (just keep clicking **Next**)
- When it finishes, close and reopen PowerShell, then verify:

```
git --version
```

You should see something like `git version 2.x.x`. If you do, move on.

---

### Step 3: Install Node.js

Go to https://nodejs.org and download the **LTS** version (the big green button).

- Run the installer and accept all defaults
- **Important**: Make sure the checkbox "Automatically install necessary tools" is checked if it appears
- When it finishes, close and reopen PowerShell, then verify:

```
node --version
```

You should see `v20.x.x` or higher.

---

### Step 4: Install Claude Code

```
npm install -g @anthropic-ai/claude-code
```

---

### Step 5: Log In

```
claude
```

- It will open your browser to log in
- Sign in with your company account
- Come back to PowerShell — you should see Claude Code ready

---

### Step 6: Verify Everything Works

Type this in the Claude Code conversation:

```
what is 2 + 2?
```

If it answers, you're ready for the workshop.

Type `/exit` to close Claude Code.

---

## Windows Troubleshooting

| Problem | Solution |
|---|---|
| "node is not recognized" | Close PowerShell, reopen it, and retry. If it still fails, reinstall Node.js from https://nodejs.org |
| "git is not recognized" | Close PowerShell, reopen it, and retry. If it still fails, reinstall Git from https://git-scm.com/download/win |
| "claude is not recognized" | Run `npm install -g @anthropic-ai/claude-code` again |
| "Access denied" or "EPERM" | Make sure you opened PowerShell as **Administrator** (right-click > Run as administrator) |
| npm errors about permissions | Run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` and then retry |
| Installer doesn't add to PATH | Uninstall, reinstall, and make sure "Add to PATH" is checked during installation |

---

## Windows Terminal Cheat Sheet

| What you want | What to type |
|---|---|
| See where you are | `pwd` |
| See files here | `dir` or `ls` |
| Go to Desktop | `cd ~\Desktop` |
| Go home | `cd ~` |
| Cancel something | **Ctrl + C** |
| Clear the screen | `cls` or `clear` |
| Start Claude Code | `claude` |
| Exit Claude Code | `/exit` |

---

**Questions?** Reply to this message or bring them to the workshop.
