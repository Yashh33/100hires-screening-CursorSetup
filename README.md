# 100Hires Screening Task — Cursor + Claude Code + Codex Setup

**By:** Yash Rami ([@Yashh33](https://github.com/Yashh33))  
**Role:** Junior Growth Marketing Specialist — 100Hires  
**Date:** June 14, 2026

---

## What This Is

This README documents Step 1 of the 100Hires screening process — installing Cursor IDE, adding the Claude Code and Codex extensions, and setting up this GitHub repository. I documented every step including the confusions I ran into and how I resolved them.


## Context

My day-to-day vibe-coding setup has been VS Code + Codex (and earlier, VS Code + manually pasting from ChatGPT). Cursor itself was largely new to me — this task was the first time I'd used it as my primary IDE and set up Claude Code and Codex as Cursor extensions. So a lot of the IDE-specific UI was unfamiliar even though the underlying tools weren't.

---

## Tools Installed

- [Cursor IDE](https://cursor.com/) — v3.7 (Latest)
- Claude Code for VS Code — v2.1.177 (by Anthropic)
- Codex — OpenAI's coding agent extension

---

## Step 1 — Installing Cursor IDE

Downloaded from [cursor.com](https://cursor.com/).

**Issue: x64 vs ARM64 — which one to pick?**  
I had a Windows laptop but wasn't sure whether it was x64 or ARM64. I asked Claude, and it gave me this command to find out:

> Press `Win + R` → type `msinfo32` → hit Enter → check "System Type"

![Cursor download page showing Windows options](1.2.png)

Mine showed **x64-based PC**, so I downloaded **Windows (x64) System**.

![msinfo32 showing x64-based PC](1.2a.png)

**Issue: System vs User install — what's the difference?**  
During install I saw two options: System and User. Wasn't sure which to pick. Short answer: System install puts Cursor in `C:\Program Files` and asks for admin permission. User install skips that and goes into your personal AppData folder. Picked **System** as it's the standard choice.

**Issue: Setup options dialog — what to check?**  
Got a dialog with five checkboxes. I knew "Add to PATH" needed to be checked (otherwise `cursor` won't work in terminal). Wasn't sure about the others so I asked Claude. It suggested checking the desktop icon, keeping "Register as editor" and "Add to PATH" checked, and leaving the two "Open with Cursor" context menu options unchecked.

![Cursor setup additional tasks dialog](1.3.png)

**Issue: Windows Firewall popup**  
Got a popup asking "Do you want to allow public and private networks to access this app?" — clicked **Allow**. Cursor needs internet access to connect to AI models.

---

## Step 2 — Installing Claude Code Extension

**Issue: Where is the Extensions panel in Cursor?**  
Coming from VS Code, I expected the Extensions icon in the left sidebar. In Cursor, it's in the **top bar** (the box icon). Took me a moment to find it.

Searched "Claude Code" → clicked Install → got a trust prompt → clicked **"Install and Trust Publisher"**.

**Issue: Why does it say "Claude Code for VS Code"?**  
This confused me. It should say Cursor, right? Then I understood — Cursor is built on top of VS Code and shares the same extension marketplace. The extension name refers to VS Code but works perfectly in Cursor.

![Claude Code extension page showing VS Code label](2.4.png)

**Issue: Windows Firewall popup again**  
Same popup as before for Claude Code. Clicked **Allow**.

![Windows Firewall allow popup](2.3.png)

**Issue: Couldn't find where to log in after installation**  
After installing Claude Code, I couldn't find a login button anywhere. I shared a screenshot with Claude and it suggested typing `claude` in the terminal. That returned:

```
claude : The term 'claude' is not recognized as the name of a cmdlet...
```

Claude then suggested running `npm install -g @anthropic-ai/claude-code` to install the CLI. But I paused — I knew Claude Code has both an extension AND a CLI, and installing CLI separately felt like the wrong path for what I needed. So I took a closer look at the UI.

![Cursor extensions panel](2.5.png)

Found it — there's a **small dropdown arrow** next to the Extensions icon in the top bar. Clicking that showed "Claude Code" as an option.

![Claude Code dropdown in top bar](2.5a.png)

Clicked it → saw two login options: **Claude Subscription** or **Claude Console/API**. Since I already had a Claude subscription, I logged in via my Claude account. The chat interface appeared in the left panel.

![Claude Code chat interface in Cursor](2.6.png)

---

## Step 3 — Installing Codex Extension

Searched "Codex" in extensions → found **"Codex - OpenAI's coding agent"** by OpenAI → clicked Install.

After install, clicked on Codex from the extension dropdown. Unlike Claude Code, it showed a few onboarding screens (Next → Next) and then — automatically loaded all my previous Codex tasks from VS Code.

![Codex extension panel](3.2.png)

**Interesting: Why did Codex auto-login without asking me?**  
I didn't remember linking any OpenAI account. So I asked Claude to help me investigate. It pointed me to check `~/.codex/auth.json`. Running this in terminal:

```powershell
type $env:USERPROFILE\.codex\auth.json
```

Found a cached auth file with `auth_mode: chatgpt`, my Gmail, ChatGPT Plus plan, and a `last_refresh` date of June 7, 2026. Turns out I had used Codex about a week ago on this same machine for another project, and Codex caches login tokens locally. So it just reused them automatically.

![Codex tasks loaded automatically](3.2a.png)

> **Learning:** Codex caches your login details in `~/.codex/auth.json`. On the same machine, it will auto-login without prompting you. The CLI and extension share the same cached credentials.

---

## Step 4 — Creating the GitHub Repository & README

**Repo creation:**  
Went to [github.com](https://github.com), signed in (already had an account at [@Yashh33](https://github.com/Yashh33)), created a new public repository named `100hires-screening-CursorSetup`. Kept README toggle **off** — planned to create it manually in Cursor to show the full Git workflow.

**Opening repo in Cursor:**  
Wasn't sure how to open a GitHub repo in Cursor. Asked Claude. Steps it gave me:

First, verify Git is installed:
```powershell
git --version
# Output: git version 2.46.0.windows.1 ✓
```

Then clone and open:
```powershell
git clone https://github.com/Yashh33/100hires-screening-CursorSetup
cd 100hires-screening-CursorSetup
cursor .
```

Got a warning: `You appear to have cloned an empty repository` — that's expected since the repo was empty.

Running `cursor .` opened the folder in a new Cursor window.

**Creating README.md:**  
Right-clicked in the file explorer panel → New File → named it `README.md`.

![Empty README.md created in Cursor](4.1.png)

**Issue: Screenshots were pasted in Notion, not saved as files**  
I had been documenting everything in Notion with screenshots pasted directly via Snipping Tool. Problem — Notion stores those images on its own servers, not as local files. So I had to retake and save each screenshot as a `.png` file into the repo folder, naming them by their step number (1.2.png, 1.3.png etc.) so they'd match the README references.

![Screenshots saved and organized in repo folder](4.2.png)

---

## Step 5 — Commit and Push to GitHub

**Issue: Didn't know Git Commands**
I didn't know the Git commands to push my README to GitHub, so I asked Claude. It gave me these three commands to run one by one in the terminal:

```powershell
git add .
git commit -m "Add README with Cursor, Claude Code and Codex setup documentation"
git push
```

Ran them in Cursor's terminal and the README was successfully pushed to GitHub.

![Git push success in terminal](5.1.png)

## Issues Summary

| Step | Issue | How I Solved It |
|------|-------|-----------------|
| 1.2 | Didn't know if my laptop was x64 or ARM64 | Used `msinfo32` via Win+R to check System Type |
| 1.3 | Unsure which setup checkboxes to check | Asked Claude — kept Register as editor + Add to PATH |
| 2.1 | Couldn't find Extensions panel in Cursor | Found it in top bar, not sidebar like VS Code |
| 2.4 | Extension said "for VS Code" not Cursor | Cursor is built on VS Code, shares extension marketplace |
| 2.5 | No visible login button for Claude Code | Found dropdown arrow next to Extensions icon |
| 2.5 | `claude` command not recognized in terminal | Didn't install CLI — found the correct UI path instead |
| 3.2 | Codex auto-logged in without asking | Cached credentials in `~/.codex/auth.json` from prior use |
| 4.1 | Screenshots stuck in Notion, not as files | Retook and saved each screenshot as .png into repo folder |
| 5.1 | Didn't know Git commands to commit and push | Asked Claude — ran git add, commit, push |
---

## Key Learnings

- Cursor is VS Code under the hood — all VS Code extensions work in it
- Claude Code extension login is hidden behind a dropdown arrow in the top bar, not in the extension page itself
- Codex caches auth tokens locally — useful to know when switching machines
- `Add to PATH` during Cursor install is essential for terminal access
- Always save screenshots as actual files, not paste-into-Notion, when you'll need them in a repo

---

 