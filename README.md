# Hearth

Get things done with Claude on your computer, in plain words. No code, no commands.

Hearth is a desktop app for Mac (Apple silicon) and Windows 10 and 11 (x64 and Arm).

This page is the guide to the whole app. For what changed in each version, see the [releases](https://github.com/songbird2077-dev/hearth-releases/releases).

**Download the latest Hearth: https://github.com/songbird2077-dev/hearth-releases/releases/latest**

## Contents

1. [What Hearth is](#what-hearth-is)
2. [Install](#install)
3. [First run](#first-run)
4. [The main window](#the-main-window)
5. [Permissions](#permissions)
6. [Features](#features)
7. [Updates](#updates)
8. [Your data](#your-data)
9. [Troubleshooting](#troubleshooting)
10. [Uninstall](#uninstall)

## What Hearth is

Hearth is a friendly window onto Claude Code, the tool Anthropic makes for getting work done with Claude. You say what you need, and Claude does the work with the files you choose.

Hearth is an independent project. It is not made by Anthropic.

It is made for people who do not write code. Every feature is explained in plain words where it appears. Hearth uses the same Claude sign-in, settings, apps and chats as Claude Code.

### What you can do

- **Organize files and folders**: a tidy layout for a messy folder. Claude asks before it moves anything.
- **Write and edit documents**: draft an email from your notes, write a letter or a report, make a text clearer.
- **Research and sum things up**: a Research chat searches the web and lists every source, so you can check it.
- **Plan projects and weeks**: turn a goal or a to-do list into clear steps.
- **Work with spreadsheets and data**: clean up, total or chart a sheet, or make a new one.
- **Automate a task you repeat**: a scheduled task sends Claude a message as often as you say, like a weekly summary every Friday or a report every quarter.
- **Work across your apps**: mail, calendar, file storage and other apps you connect on claude.ai.

### Why Hearth

- **Everything in one calm app.** Every chat in one searchable list, research with sources, and work that runs on its own.
- **Works across your whole computer.** Act on text you select in any app, capture the screen, talk out loud, or schedule work.
- **See and control what Claude does.** Review every change and undo it, choose what Claude may do alone, and lock Hearth with Touch ID or Windows Hello.
- **Make it yours.** Pick a look or have Claude design one, put a picture behind your chats, and add mods.

### The words Hearth uses

| In Hearth | What it means |
|---|---|
| **Claude setup** | The button at the top of a chat that shows and changes how Claude works there: the model, helpers and permissions. |
| **Permissions** | How much Claude does on its own before it asks you. Always shown on the Claude setup button. Five levels, from "Ask me first" to "Never ask". |
| **Thinking** | How long Claude thinks before it answers. More thinking takes longer and uses more of your plan. |
| **Model** | Which Claude answers. Claude picks one for you unless you choose. |
| **Apps** | Services such as mail and calendar that you connect on claude.ai, so Claude can use them. |
| **Add-ons** | Extra skills for Claude (Browse add-ons). |
| **Helpers** | Extra Claudes that a chat starts to do part of the work. Solo is one Claude; Team and Swarm use more of your plan. |
| **Big project mode** | Part of Helpers. For one large job: Claude makes a plan, then splits the work among helpers. Uses much more of your plan. |
| **Tools** | The menu at the top right of a chat: export, Continue on your phone, folders, Preview, Notes, and Apps and add-ons. |
| **Scheduled** | Messages Hearth sends Claude for you, as often as you say. |
| **Linked chats** | Chats started by another chat. They show under it in the list. |
| **Files Claude changed** | Every file Claude changed in a chat, with Undo. |
| **No specific files** | A chat without a folder of yours. Claude uses a private Hearth folder. |

Every word Hearth uses, with a plain explanation, is also in the app: **Help**, **Learn Hearth**, **Words to know**.

**What you need**

- A Claude account with Claude Code access. A paid plan (Pro, Max, Team or Enterprise) or an Anthropic Console account works.
- A Mac with an Apple silicon chip (M1 or newer), or a PC with Windows 10 or 11.
- On Windows only: Git for Windows (free). Claude Code needs it to run commands.

You do not need to install Claude Code first. If it is missing, Hearth shows the install command and installs it for you.

## Install

Pick the way that suits you. Every way ends in the same Hearth.

### Windows

1. Open the [latest release](https://github.com/songbird2077-dev/hearth-releases/releases/latest).
2. Download the setup file that fits your PC:
   - `Hearth-<version>-win-x64-setup.exe` for most PCs (Intel or AMD).
   - `Hearth-<version>-win-arm64-setup.exe` for PCs with an Arm chip, such as a Surface Pro X or a Snapdragon laptop.
   - Not sure? Open Windows Settings, System, About, and look at "System type".
3. Run the file. Windows may show **Windows protected your PC**. Click **More info**, then **Run anyway**. You see this once, because Hearth is not signed with a certificate Microsoft knows yet.
4. Hearth installs for you only, with no administrator password. It goes to `%LOCALAPPDATA%\Programs\Hearth` and adds Start menu and desktop shortcuts. Then it opens.
5. Install [Git for Windows](https://git-scm.com/downloads/win) with the settings it suggests. If it is missing, Hearth tells you on first launch, opens the page, and has a **Check again** button.

Or, for a quicker install, open PowerShell (Start menu, type PowerShell, press Enter), paste this line and press Enter:

```powershell
irm https://raw.githubusercontent.com/songbird2077-dev/hearth-releases/main/install.ps1 | iex
```

It picks the right file for your PC, checks the download, installs Hearth and opens it. You skip the "Windows protected your PC" step.

### Mac

1. Open the [latest release](https://github.com/songbird2077-dev/hearth-releases/releases/latest).
2. Download the file ending in `-for-testers.zip` and open it.
3. Follow "Read me first" inside. In short: drag **Hearth.app** into your **Applications** folder and keep it there, because Hearth can only update itself from Applications.
4. Open Hearth. macOS says it cannot verify the developer. Click **Done** (not Move to Trash).
5. Open **System Settings, Privacy & Security**, scroll to the line about Hearth, click **Open Anyway**, and confirm with your password or Touch ID. You do this once, because Hearth is not signed by Apple yet.

Or, for a quicker install, open Terminal (in Applications, Utilities), paste this line and press Return:

```bash
curl -fsSL https://raw.githubusercontent.com/songbird2077-dev/hearth-releases/main/install.sh | bash
```

It downloads the newest Hearth, checks that it is the real one, puts it in Applications and opens it. You skip steps 3 to 5.

### The other files on the release page

The other `.zip` files in the list are for Hearth's own updater. You do not need them.

## First run

1. **Sign in.** If you are already signed in to Claude Code on this computer, there is nothing to do. If not, Hearth shows **Sign in with Claude** and opens your browser.
2. **A short setup.** Hearth checks your setup in the background, then asks (one screen each, and it skips anything already set):
   - which folders Claude may use,
   - how much Claude may do without asking (see [Permissions](#permissions)),
   - whether Claude picks the model for you (**Let Claude choose**, the usual) or you pick it (**My choices**: a model and a thinking level). It is asked once; change it any time in Settings, Basics,
   - which look you like. Plain is picked until you choose another.
   If the Claude app has scheduled tasks, the welcome screen also offers **Bring over N scheduled tasks too**. It opens a checklist, and nothing is brought over unless you tick it. You can skip it and do it later in the sidebar, under Scheduled, or in Settings, Scheduled.
3. **A short tour.** Each screen has a **Try it** button that opens the real thing. Press Esc to pause. Bring it back with **Help, Take the tour**, or open any one topic from **Help, Learn Hearth, Tour topics**. The last screen shows where help lives: **Help**, **Explain mode** and the **Claude setup** button.
4. **Start a chat.** When Hearth opens it is already on a new chat, with the cursor in the message box. Later, click **New chat** (Cmd+N on a Mac, Ctrl+N on Windows). A new chat opens right away in **No specific files**: Claude uses a private Hearth folder and you can just ask. It is a **draft** until you send your first message: nothing runs before that, and you can still change the folder, the model and its permissions. **More options** on the draft opens the New chat window with the draft's own folder and choices already picked.
5. **To work with your own files,** use **New chat with options** (Cmd+Shift+N or Ctrl+Shift+N) and pick a folder, such as Documents. Do not pick your whole home folder. Claude works inside the folder you pick and asks before going outside it.
6. Type your message and press **Enter** to send. **Shift+Enter** starts a new line.

**While Claude is still replying**, you can keep typing and press Enter as usual. Your message does not stop Claude. Claude reads it at its next step, shows **Claude will read this at its next step.** under it, and keeps working, changing course if your message asks for it (or stopping itself if you say it is going the wrong way). Only the Stop button, or Esc, stops Claude.

Tip: start with **Ask me first**. Claude then asks before it changes anything.

## The main window

### The chat list (left side)

- Chats are sorted into **groups**. Drag a chat onto a group, or use its **...** button or right-click menu.
- **Pin** the chats you use most.
- **Archive** chats you are done with. Settings, Privacy and lock can archive old ones for you.
- Double-click a chat (or press F2) to rename it. New chats can name and file themselves (Settings, Chats).
- The **Organize** button above the list makes groups, renames chats, and can suggest groups by topic. It shows them first and has Undo. To rename or move one chat, use its own menu (its **...** button or a right-click) or click its name at the top of the chat.
- **Rename chats** (Organize button, a group's right-click menu, or the command palette) gives many chats names that fit the whole chat. Pick which chats, check Claude's suggestions, edit any of them, then apply. It uses a small amount of your plan (one short request per few chats), skips names you typed yourself unless you include them, and has Undo.
- The **View** button changes how the list is sorted and grouped (Recent, Name, or by Folder). It never moves anything. It also has **Check for new chats** (chats you started in the terminal or the Claude app; the round arrow next to it does the same) and, when the Claude desktop app left chats on this computer, **Import chats from the Claude desktop app**.
- A chat's own menu has **Rename**, **Pin**, **Move to group**, **New chat from here**, **Archive**, the folder, **Continue on your phone** and **Delete**. Open it with a right-click, the menu key (Shift+F10) or the ... button on the row. Each chat in the list works from the keyboard: Tab or the arrow keys move to it, Enter opens it, F2 renames it.
- Settings, Chats, **Name length** sets how long the names Hearth makes for chats and groups are: Short, Medium or Long. **Ask for options with every new chat** makes New chat ask for the folder, model and permissions first.
- A small dot shows what each chat is doing: working, waiting for you, working in the background, has a new reply, open, stopped, or stopped after an error. A folded group still shows chats that are working, waiting for you, running in the background, or have a reply you have not read yet.
- **Linked chats** show under the chat that started them, in the same group, with a thin thread line. Pinning or moving one moves the whole family.
- Drag the inner edge of the sidebar to make it wider or narrower. Double-click the edge to reset it.
- Search the list, or press **Cmd+K** (Ctrl+K) to find chats, settings and actions in one box. It also finds words said inside chats, and forgives a small typo ("thinkng" still finds Thinking) when nothing matches as typed. Type "export" to export the open chat. With nothing typed it suggests **New chat**, your recent chats, then **Settings**, **Learn Hearth**, **Usage** and the rest, most used first.
- **New chat drafts.** A new chat you have not sent anything in shows at the top of the list as one muted **New chat** row, marked **Draft** while another chat is open (when the draft is open, its title and the strip above its message box say Draft). There is only ever one: **New chat** (the button, the menu or Cmd+N) takes you back to it, and **New chat with options** changes its options. It keeps what you typed, attached or quoted when you switch to another chat, and after Hearth restarts. Text that looks like a password or key, or a very long text, is kept only until Hearth closes. Signing out removes the draft. The chat starts when you send your first message. To throw it away, use the X on its row or **Discard** above its message box. A draft started as a **Linked chat** stays linked to its chat.
- Chats Hearth started that never got a message (empty **New chat** rows from older versions) are closed and taken off the list when Hearth starts and when you leave one. Only Hearth's own note about them goes; chats from the Claude app or Terminal are never touched, and no chat file is deleted. To see any of them again, use **Organize**, **Show hidden empty chats**.

### The chat

Your messages and Claude's replies. Under each message are small icons. Point at one to see its name.

Each message also shows a small time under it. For the first 15 minutes it says how long ago the message was sent or received ("just now", "3 min ago"). After that it shows the time of day, the way your computer shows it ("2:41 PM" or "14:41"), with the day added for older messages. Your message shows when you sent it. A reply shows when Claude finished it. Point at the time to see the full date. Messages from older chats that have no stored time show nothing. To hide the times, turn off **Show times on messages** in Settings, Chats.

To copy part of a reply, select it and press **Copy** next to **Reply** (links come along when you paste into an app that keeps them), or right-click and choose **Copy**. Right-click a link to **Copy link**. To answer one part of a reply, select the text in it and press **Reply** (or right-click and choose **Reply with quote**, or press Cmd+Shift+L, Ctrl+Shift+L on Windows). The quote shows as a card above your message box, with an X to remove it (or press Esc in an empty box), and you type your answer below it. Replying again replaces the quote. In the chat, your message shows the quote as an indented card above your words. Click it to see all of it and jump to the reply it came from. **Reply to this** in a reply's **More** menu quotes its first lines.

| Icon | What it does |
|---|---|
| Copy | Copies the message. |
| Read aloud | Your computer's voice reads a reply. Code is skipped. Settings, Voice sets the voice and the reading speed (slide it, or type an exact speed like 1.25). |
| Rewind to here | Takes the chat back to this point. You choose whether files Claude changed after it are undone too. The newest reply at the bottom has **Rewind this reply**, which goes back to before your last message. |
| Edit and resend | On your last message: opens a copy of the chat with your words ready to change and send. The original stays. |
| More | **Reply to this** (on replies) quotes the start of the reply above your message box. **New chat from here** has two choices: **Copy up to here** starts a new chat with everything up to this point, to take it another way, and **Linked chat** starts a chat in the same folder that reports back to this one. |

**New chat from here** is also in each chat's menu in the list, where the copy is **Copy the whole chat**.

Very long chats show the newest messages first and load older ones as you scroll up. Search still jumps to any message.

When you send a message (or Hearth sends one for you, such as a scheduled task or continuing after a usage limit), the chat moves to the bottom and follows Claude's reply as it comes in. When Claude picks up work on its own (a linked chat's report, background work finishing), the view stays where you are. Scroll up to read something and it stops following; a **Jump to latest** button shows above the message box. Click it to go back to the bottom and follow again.

### The message box

- **Attach files**: drop them on the box, paste them, or use the paperclip. Images, PDFs up to 20 pages and short text files go straight into the message. Other files are copied into Hearth's own folder so Claude can read the copy. Your original stays as it is unless you ask Claude to change it.
- **Voice**: click the microphone (Cmd+Shift+Space or Ctrl+Shift+Space). Your words appear in the box and nothing is sent until you press Enter. The first time, your computer asks to allow the microphone.
- **Capture**: the dashed square takes a picture of part of your screen into the message.
- **Talk**: hands-free. Say something, hear the answer, keep going.
- **Spelling**: right-click an underlined word to pick the right spelling, or **Add to dictionary**. The same menu has Cut, Copy and Paste.
- Type `/` to see **slash commands**: short words like `/compact` (sums up a long chat) that each do one job. **Cmd+/** (Ctrl+/) opens **Shortcuts and slash commands**, a searchable list of both.

### The header (top of a chat)

- The chat's name. Click it to rename, move to a group, pin, or start **New chat from here** (a copy of the whole chat, or a linked chat).
- Under the chat's name: its folder and, for a code project, the branch it is on. **Folders Claude can use** (in Tools) shows it the same way.
- **Claude setup**: one button that sums up how Claude works in this chat, for example "Claude picks · Ask me first" or "Opus 5.5 · Thorough · Edit files". A new chat shows what it will start with: "Claude picks" only when **New chats start with** is **Let Claude choose**, otherwise your model and thinking. It always ends with the **Permissions** level, and turns to a warning color on **Never ask**. Click it for three sections:
  - **How Claude works**: **Let Claude choose for me** (Claude picks the model and how long it thinks; your permissions stay as you set them). Turn it off to pick the **Model** (keys 0 to 9 while the panel is open), **Thinking** and **Fast mode** yourself.
  - **Helpers**: **Solo**, **Team** or **Swarm** (the same choice as the Helpers control), and **Big project mode** for one large job.
  - **Permissions**: the five levels, and **Full access, safely**.
  - Each option is one line, with or without **Explain mode**. Point at one, or move to it with the keys, and what it does shows at the bottom of the panel. Never ask always shows its warning. Keys 0 to 9 pick a model even while Let Claude choose for me is on (it turns off).
  - What you change here is for this chat only. **Make this my default for new chats**, at the bottom of the panel, saves this chat's model, thinking and permissions for every new chat (a wider permission level asks first, as in Settings).
- **Helpers**, just left of Claude setup: **Solo**, **Team** or **Swarm**, one click to change. Point at one to see what it does and what it costs; Team and Swarm use more of your plan. A new chat picks it too, before its first message. In a chat that is open, changing it restarts the chat, which carries on where it left off (Hearth asks first if Background work is still running). While Claude replies, it waits until the reply ends. While helpers work, a small number next to it shows how many; click it to see what each one is doing. In a narrow window it is one button, "Helpers: Solo", with a small menu.
- The empty parts of the top bar move the window, as in any app; double-click them to zoom (Mac) or maximize (Windows).
- **Tools**: a menu with **Export this chat** (Markdown, HTML or PDF; Hearth offers to hide passwords and keys in the file), **Continue on your phone**, **Folders Claude can use**, **Preview**, **Notes**, panels from your mods, and **Apps and add-ons**. It also lists the panels this chat has right now. A dot on Tools means something in it needs you, such as an app that needs to sign in again.
- Buttons that show up when a chat has them, to the left of Helpers: **Files Claude changed**, **Background work**, **Pages**, **Sources** (Research chats), and the linked chats button. A small shield shows when **Full access, safely** is on; hover it to see what it means for this chat.

Helpers, Claude setup and Tools always stay in the same order. When the window is narrow or a side panel is open, the Claude setup label gets shorter (down to the level alone), then Helpers becomes one button, before the chat's name is cut; no button moves into another menu. The panel always fits in the window: side by side, each column scrolls on its own.

In a small window the chat keeps room to read and type: when a side panel or the look editor takes the room, the sidebar steps aside and comes back when the panel closes. In a narrow message box, the text gets its own line and the buttons sit under it.

### Help and Explain mode

The bottom of the sidebar has **Settings** (the gear opens Settings), **More** (the three dots: Find anything, Apps and add-ons, Scheduled, Pages, Notes folder, Mods, updates, Lock and Restart), **Help**, the palette button for the look and the background, **Usage** and the bell for notifications. In a narrow sidebar, More and Settings show only their icons.

**Help** has six items: **Learn Hearth** (below), **Explain mode**, **Shortcuts and slash commands**, the **User guide** (this page, in your browser), **What's new** (Hearth's release notes, in your browser) and **Send feedback or report a bug** (one window: pick An idea or Something went wrong). The tour, **Ask Claude about Hearth**, what the dots in the chat list mean and how Hearth differs from Claude Code are in Learn Hearth. Every one of them is also in Cmd+K (Ctrl+K).

Menus show one line per item. Point at an item, or move to it with the arrow keys, and a line at the bottom of the menu says what it does.

**Explain mode** means: point at anything to see what it does. A small card next to the button you point at (or move to with the keyboard) says what it does, out of the way of open menus and panels. Menus, the Claude setup panel and Settings stay one line per item either way; they explain the item you point at in their own strip at the bottom, so the card leaves them alone. It is on for your first week with Hearth (from the update that brought it, if you already had Hearth), and a note says how to turn it off. Press **F1** to turn it on or off (it works even while you type in the message box; on most Mac keyboards, hold Fn and press F1), or use **Help**, Cmd+K, or the switch in Settings, **Help and tips**. Hearth remembers your choice.

### Learn Hearth

One place to learn the app, in the main area. Open it from **Help** (the first item), from **Help, Learn Hearth** in the menu bar on a Mac (the menu button at the top left on Windows), from Cmd+K (Ctrl+K), or from **New here? Learn Hearth** on the home screen. It has five parts, one at a time:

- **Map of Hearth**: a drawing of the window, with the explanation of the part you pick beside it (under it in a narrow window). Pick a part (the chat list, Scheduled, the bottom of the sidebar, the top of a chat, **Helpers**, **Claude setup**, **Tools**, the chat, the message box, the bottom bar or the side panels) to see what it is for and what you can do there. **Show me** points at the real control: it opens the chat you were in (or the new chat waiting) when the control lives in one, draws a ring around it and says what it does. With no chat yet it offers **New chat** instead of starting one. Esc goes back to Learn and closes any panel Show me opened; once you use the control (a click or a key), Esc is the app's own again. **Its settings** opens the setting for it. Tab moves between the parts; Esc unpicks a part.
- **Words to know**: every idea in Hearth in one plain line, grouped as Everyday, When you need it and Advanced, with buttons, menus and places folded at the end. Search it, for example "thinking" or "skills". Words you may see elsewhere, like MCP and tokens, are explained too.
- **How do I…**: short numbered steps for everyday jobs: start a chat about files in a folder, let Claude do more on its own, hand a big job to helpers, connect Gmail or another app, schedule a weekly summary, research a topic with sources, undo what Claude changed, take back an Always allow, check how much of your plan is left, continue on your phone, change the look, and lock Hearth. Each step names the exact button, and **Show me** points at it: for undo, at **Files Claude changed** in a chat where Claude changed files (or, when there is none yet, it says where the button appears), and for your plan, at the plan limits on the Usage page. For **New chat with options**, which has keys but no button, **Show me** opens the New chat window (opening it starts nothing).
- **Tour topics**: the tour, one short topic at a time. Open any one; Back and Next go on from there. The tour's **All topics** comes back here.
- **Ask Claude about Hearth**: type a question, and a new chat opens with it in the message box, ready to send. Three example questions get you started. If **Tell Claude about Hearth** is off, it says so and offers to turn it on.

Under every part, **More help** opens the **User guide**, **How Hearth differs from Claude Code** and **What the dots mean**.

Cmd+K finds these too: type "what is thinking" or "how do I connect Gmail", and Enter opens Learn Hearth at that word or how-to.

### Settings

Click **Settings** at the bottom of the sidebar (or press Cmd+, on a Mac, Ctrl+, on Windows). Settings opens on **Basics**: the few settings most people want, on one page. They are **New chats start with**, the permissions new chats start with, where new chats start, **When Hearth opens**, light or dark, text size, notifications, the lock, your plan limits, checking for updates, and Explain mode. Each group links to the page with the rest, for example **All Chats settings**.

- **Search settings**, at the top of the sidebar, finds a setting by its name, by what it does, or by another word for it, like "dark", "safety" or "sound". Cmd+F (Ctrl+F) puts the cursor there. Up and Down move through the results and Return opens one: Settings goes to its page and highlights it. Esc clears the search. Cmd+K (Ctrl+K) finds settings too.
- The pages are in groups: **Everyday** (Chats, Appearance, Notifications and shortcuts, Voice, Instructions, Apps and add-ons, Scheduled), **Privacy and safety** (Permissions, Privacy and lock, Mac access or Windows access, Phone and computer control), **Account and usage** (Account and updates, Usage and cost, Pay-as-you-go extras, Codex helper), **Advanced** (Mods, Notes folder, Helpers, Computers and profiles) and **Help** (Help and tips, Backup and troubleshooting).
- Each setting is one line: its name, its switch or choice, and what it is set to now. Point at a setting, or move to it with the keyboard, and what it does shows at the bottom of the page, with or without Explain mode. Warnings always stay in view, like what Undo can't bring back, deleting chats, what is sent to others, and Never ask.
- A page starts with one line about it. **More about this** opens the rest in place.
- Settings, **Appearance**, **Spacing** is **Comfortable** (the usual) or **Compact**. Compact fits more on screen in Settings, menus and panels, and the line under each page title waits behind More about this. It never removes a setting.
- **When Hearth opens** (Basics and Chats): **A new chat** (the usual: a new chat with the cursor in the message box; a draft you were writing comes back as it was), **The chat I was in**, or **Home**. First-run setup always comes first; a notification you click, a scheduled task or **Restart Hearth** opens its own chat instead; with the lock on, this applies once you unlock.
- **Light or dark** is set in Settings, Appearance, for all of Hearth. A look can be made for light or dark only; in the Styler, **Light or dark for this look** has **Open in Settings** to get there.

### Side panels

Apps and add-ons, Files Claude changed, Background work, Preview, Notes, Helpers and Shortcuts and slash commands open beside the chat. Drag a panel's edge to make it wider or narrower. Esc closes the open panel. On Windows a panel's close button is at the left end of its bar and says what it closes (for example **Close page**), away from Windows' own minimize, maximize and close buttons.

### The bottom bar

Shows how full the chat is ("Chat 42% full") once Claude has replied in this window (before that, an empty bar; point at it to see when the number comes) and, on a plan, your limits in short, for example "5-hour 40%", "Weekly 12%" or "Month $38 left". Click any of them to see every period: the 5-hour limit, the week (and a week per model when your plan has one) and the month, each with how much is used, how much is left and when it resets. A period your account has not reported says so. **Show at the bottom of chats**, in that panel and in Settings, Usage and cost, picks which ones you see: Chat size, 5-hour, Weekly, Monthly. Until you change it, Hearth shows Chat size plus the first limit your account reports (5-hour, then weekly, then monthly), so an account with only a monthly amount shows that, and the bar never sits empty. Once you tick or untick anything, your choice is kept. A monthly amount from a budget you typed in is an estimate, so it reads "about". While Claude works it shows a rough time left; while an approval card or question waits on you, it says **Waiting for you** instead. Click the chat size to summarize older messages now.

## Permissions

How much Claude does on its own before it asks you. The **Claude setup** button at the top of every chat always shows the level; click it to change it under **Permissions**. It has five levels, and every place that offers them uses these names in this order:

| Level (exact label) | What it means |
|---|---|
| **Ask me first** | Claude asks before it changes a file or does anything else. |
| **Edit files** | Claude edits files in your folders without asking, and asks before anything else. |
| **Plan first** | Claude reads and makes a plan. Nothing changes until you approve it. |
| **Do it all** | Claude goes ahead with everyday steps. A safety check asks you about anything risky. |
| **Never ask (risky)** | Claude never asks and can do anything on your computer. Only for experts. It always asks you to confirm first. |

The **New chat** window offers the first four: pick Never ask from the chat's Claude setup button, which asks you to confirm. Scheduled tasks never offer Never ask, because they run while you may be away. **Full access, safely** (below) is a separate switch under the levels, not a level.

**What is an approval card?** When Claude wants to do something that needs your OK, a card appears in the chat. It says in plain words what Claude wants to do. You can **allow it once**, **always allow it** in this folder, or **Deny** it (which just tells Claude no). "Always allow" covers one exact file or one exact step, never a whole folder. On **Do it all**, the card also says why Claude is asking. When Always allow is not offered, the card says why: a **No specific files** chat has no folder of yours, a folder you have not trusted yet needs **Trust folder** first (Hearth asks when a chat starts there), and a chat on another computer can only be allowed once.

**Always allowed**, in Settings, **Permissions**, lists every step you chose Always allow for, in plain words and by folder: your own rules for every folder, and the rules of each folder you trusted or have recent chats in. **Remove** takes one back, and Claude asks you again next time. After you choose Always allow, a note says **Saved. Undo in Settings, Permissions.** and opens the list. Under it, **Rules** shows the same lists (Always allowed, Always ask, Never allow) for the chat that is open; to type a rule by hand, open **Advanced: add a rule by hand**.

### Full access, safely

Turn this on when you want Claude to get on with the work without putting your files at risk. It sits under the levels in the **Claude setup** panel (the button at the top of a chat), in the **New chat** window, and in Settings, **Permissions**, where you can turn it on for every new chat. Turning it on also moves the chat to **Do it all**, so Claude doesn't stop for everyday steps.

- **On a Mac**: programs Claude runs (commands, scripts and installs) go in Claude Code's safety box. They can only change files in the chat's folder and in folders you added to the chat (never your whole disk or home folder). They can read the rest of your Mac; Hearth blocks common secret files, like keys, saved logins, shell history and browser data. Your shell startup files, sign-in items and Git settings can't be changed. Git and most installs still work; an install that writes to a shared download folder may ask. Other websites follow your level: on **Do it all** the safety check looks at them first. The shield in the header says "Programs Claude runs can only change files in this chat's folders".
- **If the safety box can't start**, the chat tells you, starts again without it, and asks you before Claude runs any program. **Never ask** is off for that chat until the box works again (it runs on **Do it all**). It never runs commands unprotected without telling you.
- **On Windows** there is no safety box for commands. Simple reading commands (listing a folder, showing a file, searching one file) with their everyday options and Claude's own file edits go ahead; edits show in **Files Claude changed**, where **Undo** brings them back. On **Ask me first** and **Edit files**, every other command shows an approval card first: installs, builds, tests, Git commands (a project's own Git settings can make them run programs) and commands joined with `|` too, and so does reading a file with keys or passwords. On **Do it all**, everyday commands in the chat's folders go ahead (Do it all's own safety check still looks at each one), and a card comes up only for commands that reach outside the chat's folders, touch a protected place or a file with keys or passwords, run code written into the command, or that Hearth can't read. Those cards offer **Set up the safe workspace** (see [Work in a copy](#work-in-a-copy)), where commands stop asking. **Always allow** on the card lets that exact command through until Claude changes a file in this chat. Each command starts in the chat's own folder, and a reading command that climbs out with `..` asks. This is a safety net, not a wall: a program that goes ahead can still change anything your account can. On **Never ask** there is no card.
- **Protected places**: Desktop, Documents, Downloads, Pictures, Movies (Videos on Windows), Music, iCloud Drive or OneDrive, and your home folder stay read-only for programs Claude runs, even when a chat's folder holds them. Make one of them a chat's folder on purpose and those programs can change it in that chat. Settings, **Permissions** lists them, with a switch for each.
- Undo and **Rewind to here** bring back files Claude edited, not files a command changed. Before you pick **Do it all**, **Never ask** or **Full access, safely**, Hearth checks for a backup (Time Machine on a Mac, File History or OneDrive on Windows). If there is none, it says so and offers to open the backup settings. You can always continue, and tick "Don't show this again".

### Work in a copy

An extra for **Full access, safely**, for when you want Claude to work freely but never touch your folder until you say so. With it on, Claude works in a copy of the chat's folder that Hearth keeps in its own space. Claude can still read everything Full access, safely lets it read. Nothing in your folder changes until you look at the changes and copy them over yourself.

- **Where to turn it on**: in the **New chat** window under **Full access, safely**, in the **Claude setup** panel of a new chat before its first message, and in Settings, **Permissions** (**Work in a copy for new chats**). It is chosen when a chat starts: a chat that already has messages keeps working where it started. A chat that works in a copy keeps **Full access, safely** on.
- **While Claude works**: a bar above the message box says how many files changed in the copy. Claude's own edits outside the copy are stopped, and programs it runs can only change files in the copy. The copy has no Git history and no installed packages (like `node_modules`); Claude is told so, reads Git history from your real folder, and can install packages in the copy.
- **Review changes** (on the bar) shows each new, changed, moved or deleted file, and the changes line by line. **Copy to my folder** puts them in your folder. They then show in **Files Claude changed**, where **Undo** brings your files back. The next review shows only what changed after that.
- **Copy to my folder copies exactly what you looked at.** If Claude changed the copy again after you opened the review, nothing is copied and the sheet asks you to review again.
- **If a file in your folder changed** since the copy was made, nothing is copied, and the sheet lists those files, so nothing you did is lost. Settings files (like `.claude` or `.vscode`) are never copied over.
- **Start over** throws the copy away and makes a fresh one from your folder. Hearth asks first: changes in the copy that you have not copied over are lost. Your folder stays as it is.
- The copy is removed when you delete the chat. Codex, forking, plugin tools that might change files (other than ones that only read) and Claude's other tools that could change files outside the copy are not available in a chat that works in a copy. While a command Claude started is still running in the background, Claude's own edits and Copy to my folder wait for it.
- **If the copy can't be used** (the chat's folder moved, or the copy's folder is not the one Hearth made), the chat says so and doesn't start. For a folder that moved, **Review changes** offers **Start over**. A chat set to work in a copy never quietly works in your folder instead.
- **On Windows** it is called the safe workspace, and it is a preview you turn on: **Try Work in a copy on Windows (preview)** in Settings, **Permissions**. Until then the switch is hidden and Hearth doesn't touch WSL. With it on, Claude works in a small Linux workspace of Hearth's own (WSL), where your drives are read-only and Windows programs can't be started. Claude can still read all your files, and chats that work in a copy don't stop for permission cards. Settings, **Permissions** says where it stands and offers the next step: **Set up** (a one-time download of Ubuntu and a few tools, about 10 minutes, longer on a slow connection; Hearth asks first), then **Sign in** (a window where you sign in to Claude once inside the workspace). Hearth keeps the workspace in its own folder (`%LOCALAPPDATA%\Hearth\wsl`), never in Program Files or your Documents. Until the workspace is ready, the switch is off.
- **While the safe workspace sets up**, Settings, **Permissions** and a notice above the chat show "Step 3 of 8: ..." with how long that step has run, the last line it printed (or a percentage), and, when a step has been quiet for a while, what it is still doing ("Still downloading Ubuntu. This can take 10 to 20 minutes on a slow connection."). **Cancel** stops it cleanly. Every step has a time limit: if one fails, Hearth says which step, shows its last lines and what to do, and **Try again** carries on from where it stopped. If Hearth closes or the PC restarts part way, the next start of Hearth carries on by itself.
- **When Windows needs you first**, Hearth says so instead of waiting: **Turn on WSL** when WSL (or the Virtual Machine Platform it needs) is off, then restart the PC and setup continues by itself when you open Hearth; **Update WSL** when it is too old; how to turn on virtualization in the PC's firmware settings when that is off; and no internet or not enough free space (about 4 GB) before anything is downloaded. **Turn on WSL** and **Update WSL** ask Windows for permission (choose Yes) and show their progress in a Windows window. The PowerShell command for each is shown too, if you'd rather run it yourself.
- **Hearth tells you about it on Windows**: if you use Full access or Do it all, a notice a few seconds after Hearth opens says "Stop the permission cards: set up Hearth's safe workspace." **Set up** turns the preview on, opens Settings, **Permissions** and starts the setup; **Not now** asks again in 14 days; **Don't ask again** stops it. Cards on **Do it all** offer the same **Set up the safe workspace**. When the workspace is ready, Hearth offers **Use Work in a copy for new Full access chats** (ticked to start with).

### When Claude uses your computer
While Claude controls your Mac or PC in a chat, a small bar says **Claude is using your Mac** (or **your PC**) with a **Stop** button. It stays above every window and never takes the keyboard away from what you are doing. Clicks next to it go to the window underneath.

- **Move it**: drag the dots at its left end ("Drag to move") and drop it anywhere, on any screen. It always stays fully on a screen.
- Hearth remembers the spot for each screen setup, so a laptop on its own and the same laptop with a desk screen each keep their own spot. If a screen is unplugged or changes size, the bar moves fully onto the nearest screen.
- **Put it back**: once you have moved it, a small arrow button shows on the bar. Click it, or double-click the dots, and the bar goes back to the top center of the screen.
- **Resize it**: drag the small corner at its right end. Double-click the corner for the usual size.

## Features

### Models and effort
Click **Claude setup** at the top of a chat. **Let Claude choose for me** at the top of its panel lets Claude pick the model and how long it thinks for this chat. Turn it off to choose: the **Model** list has **Claude picks** on top (the model Anthropic recommends for your plan, key 0), then the latest models (keys 1 to 9), and **More models** for older ones. **Thinking** sets how long Claude thinks: **Model's usual** (the level the model uses when you pick none), then Quick, Balanced (recommended), Thorough, Extra thorough or Maximum (uses at least 3.5 times more of your plan). More thinking takes longer and uses more of your plan. **Big project mode** is under **Helpers** (see [Background work and helpers](#background-work-and-helpers)). **New chats start with**, at the top of Settings, Basics (and in Settings, Chats), is one choice: **Let Claude choose** (Claude picks the model and how long it thinks, each time) or **My choices** (pick a **Model** and a **Thinking** level, and every new chat starts on them). It is yours and stays as you set it, through restarts and updates. It never changes the permissions: new chats start on **Permissions for new chats**, just below it (Ask me first unless you pick another level). New installs ask once during setup (Let Claude choose is picked to start with); if you already used Hearth, your new chats keep starting the way they did. What a new chat starts with, in order: what you pick for that chat (its Claude setup button or New chat with options), then a folder's own saved model and thinking (Settings, Permissions, Folder settings), then New chats start with. Scheduled tasks that start a new chat follow it too (**Same as new chats**). Your choices are also saved in Claude Code's settings, so Claude Code in Terminal matches. Usage saver's **Start new chats with a little less thinking** applies only when no thinking level is picked, and Settings says so next to the choice. Up to 0.7.0 the switch also started new chats on Do it all; if it did that for you, Hearth kept Do it all as your Permissions for new chats and says so once in Settings.

A model picked under **More models** stays on that exact version. When a newer version of the same model is listed, a quiet line above the message box says so, for example "Opus 5.6 is out. Switch this chat?". **Switch** moves the chat to the latest version (and, where Claude Code lists a plain "Opus", lets it follow future versions too), the same as picking it in Claude setup. **Not now** hides the line for this chat until an even newer version comes out. Hearth never switches by itself, and the line does not show for chats on **Claude picks** or on a plain family choice such as Opus, which already follow the newest version.

### Apps and add-ons
**Apps and add-ons**, in the **Tools** menu at the top of a chat, opens the panel. Apps are services such as mail, calendar and file storage that you connect on claude.ai. Use **Add an app on claude.ai**, connect it there, and it shows up in new chats. Hearth reconnects tools that drop, for example after your computer wakes. **Refresh apps** restarts your open chats where they left off, so they pick up apps you added or signed in to again. When an app or tool needs you to sign in again, its row shows **Sign in**. Choose it, finish in your browser, then come back to Hearth. Your open chats pick it up on their own. You can also sign in again to any app or online tool whenever you like, even when nothing is wrong: open the **More** menu (three dots) on its row and choose **Sign in again**. Hearth also offers **Sign in** in a message when Claude tries to use an app and its sign-in has run out. **Compared with the Claude app** at the top of the panel checks that Hearth has the same apps as the Claude app. If it finds a difference (another account, an app that did not come through, or a sign-in that ran out) it says so in plain words and gives you the button to fix it. It also names your Claude account and the apps your chats get. If the Claude app has used other apps under another Claude organization, it lists them, because Claude keeps apps per organization and Hearth only gets the ones connected under its own. Each section in this panel folds when you click its title, and Hearth remembers which ones you folded (Add-ons and Skills start folded). Hearth also shows one message about the apps when you first open a chat after starting it. It also checks the Claude app's desktop extensions (tools such as Filesystem or Desktop Commander that run on your computer). Extensions only show in this panel, not in a message. The Claude app runs these itself, so Hearth's chats do not get them on their own. Each one that Hearth does not have gets an **Add to Hearth** button, once a chat is open so Hearth can see what it already has. Hearth shows you what will run before it adds anything, and adds it for you in every folder. If the open chat uses another profile, the extension is checked and added for that profile, so it reaches that chat. Sign-in values saved in the Claude app's encrypted settings are never copied. Values written in the Claude app's config file are copied as written, and the dialog hides the ones with sign-in names such as a token or key. Some extensions can not be added in one click: one that needs a setting or sign-in value Hearth can not copy safely (open **More ways to add apps**, then **Add one by hand**), or one that needs a program this computer does not have yet, such as Node.js (install it, then check again). Hearth lists these by name. Hearth only reads the Claude app's files and never changes them. A dot on the Tools button means a tool failed or needs sign-in. **Browse add-ons** lists add-ons (plugins) you can install. Only install add-ons you trust.

### Apps and add-ons in Settings
**Settings, Apps and add-ons** lists every app and tool your chats can use: apps from claude.ai, tools set up on this computer, and tools that come with add-ons. Each has a switch. Turn one off and it is not loaded in any chat, here or in Claude Code in Terminal, until you turn it back on. This helps when an account has dozens of claude.ai apps and you only need a few. If you have more than one Claude account (profile), pick the account at the top, because each one has its own list. Apps from claude.ai and online tools also have **Sign in again** (while they are turned on), which opens the sign-in page in your browser even when no chat is open. For an online tool that is not from claude.ai, Hearth keeps a short background sign-in open for up to 5 minutes so the browser page can finish, then closes it. Tools that run on this computer have no sign-in. Tools set up on this computer also have **Remove**, which asks first. Apps from claude.ai are added or removed on claude.ai, so that row has **Manage on claude.ai**. Open chats keep their tools until you choose **Refresh open chats**. A tool your organization blocks shows **Blocked by your organization** and has no switch. The Apps and add-ons panel has a **Turn apps on or off everywhere** button that opens this page. Hearth lists the claude.ai apps it has seen in a chat, so open a chat once on each account.

### Background work and helpers
Commands and helpers that Claude runs in the background show in the **Background work** panel (the hourglass button), each with its own Stop. **Move to background** lets a chat carry on while Claude waits on a long task. **Helpers** is at the top of a chat, next to **Claude setup** (its panel has them too). Switch a chat from **Solo** to **Team** and Claude hands routine work to helpers on cheaper models, then checks their work. **Swarm** runs many helpers at once and asks before starting more than five. **Big project mode**, in the Claude setup panel under Helpers, is for one large job, like reorganizing a big folder: Claude plans first, then starts its own helpers to work on parts at the same time. It works with Solo, Team or Swarm, stays on in the chat until you turn it off or the chat restarts, and uses much more of your plan. The **Helpers** panel shows who is doing what.

### Linked chats
A chat can start other chats that work on their own. Claude does this when work splits into parts, and Hearth asks you first. Or you can do it with **New chat from here**, **Linked chat**, in a message's menu or a chat's menu in the list. A linked chat never gets more access than the chat that started it. Its replies show in the first chat as a "Report from" card. Stopping a chat stops the chats it started.

### Quick Ask and quick actions
- **Quick Ask**: press **Option+Space** on a Mac or **Ctrl+Alt+Space** on Windows, in any app. A small window opens. Type a question, pick a folder, press Enter. **Open in Hearth** continues it in the main window. You can resize the window.
- **Quick actions**: pick keys in Settings, Notifications and shortcuts (they are off until you do). Select text in any app and press them to Summarize, Explain, Rewrite, Fix spelling and grammar, Translate, Reply or Ask about it. Nothing is sent until you choose.

### Continue on your phone
**Continue on your phone**, in the **Tools** menu at the top of a chat or in Cmd+K (Ctrl+K), turns it on for that chat. A chat that is on shows **On your phone** in the chat list. Settings, **Phone and computer control** turns it off in every chat, and has **Offer Continue on your phone in chats**. You keep going from claude.ai/code or the Claude app while Claude runs on your computer. It is off until you turn it on, one chat at a time. A chat that is not running is started first; only a new chat with no message yet asks you to send one. It needs a Claude account sign-in with a subscription. Locking Hearth turns it off everywhere.

### Preview and pages
- **Preview** (in the **Tools** menu) shows an app that is running on your computer beside the chat. Pick one Hearth found, or type an address like `localhost:3000`. The list shows likely web apps: ones started from this chat's folder, ones run by tools people build web apps with (like Node, Python or Hugo), and ones on the ports those tools use (3000, 5173, 8080 and so on). On Windows, where Hearth can't tell which folder a program runs in, it lists every page except known services. **Show all** adds the rest, like other programs' own pages.
- **Pages**: when a chart or report works better as a web page, Claude builds one and the chat shows an **Open page** button. Pages keep every version and cannot reach your files or chats.

### Research chats
In **New chat with options**, set Kind of chat to **Research**. Claude searches the web and cites its pages, and the **Sources** button lists every page it used. A Research chat cannot change your files.

### Notes
Connect a notes folder and the **Notes** panel (Cmd+Shift+B or Ctrl+Shift+B) opens beside the chat.

### Text size
Settings, **Appearance**, **Text size** makes everything in Hearth bigger or smaller together: Smaller, Standard, Larger, Very large and Extra large. **Automatic** (the usual choice) picks for your screen: Standard on laptops, a little larger on desk screens such as 27 inch 1440p and ultrawide monitors, and larger again on 4K screens shown at full resolution. **Cmd+Plus** and **Cmd+Minus** (Ctrl on Windows) change it too, and **Cmd+0** goes back to Automatic.

### Looks and mods
- **Looks** (skins): Hearth comes with a plain look and four starter looks. Open the palette button at the bottom of the sidebar to change colors, fonts and spacing live, or describe what you want and Claude designs it. Plain and the starter looks stay as they are: the editor opens on one first step, **Start a new look from Plain** (or **Make a copy of** a starter look), with a list of what your own look can change. Nothing is saved until you click Save. If a look breaks something, use **Help, Relaunch with the plain look**.
- **Background**: a picture behind your chats. Click the palette button at the bottom of the sidebar and pick **Background** (it is also in Settings, Appearance, and in Find as **Change the background**). Three choices:
  - **Choose a picture...**: a PNG, JPEG, WebP or HEIC picture. You can also drop a picture anywhere on the window while the Background choice is open. Hearth removes location and other hidden data from it. On Windows, HEIC pictures need Microsoft's free **HEIF Image Extensions**.
  - **Have Claude make one**: describe it in a few words, like "soft sunset gradient", and Claude draws a few designs to pick from: gradients, patterns and simple scenes, not photos. It uses a little of your plan, like a short message, and needs you signed in. Hearth checks every design and turns it into a plain picture before you see it; a design that fails the check is left out. **Try again** keeps your words.
  - **No background** turns the picture off. Your pictures stay, so you can switch back. Each one shows as a small picture to switch to or remove.

  If the look in use is Plain or a starter look, Hearth first makes your own copy, **My look**, and says so. Your chats always sit on frosted panels over the picture, so the picture is never right behind text, and Hearth sets the picture up by itself so messages, the message box, the sidebar and the top bar stay easy to read, in light and in dark. While a picture shows, faint text is a little stronger. The panels are solid when your system asks for less transparency, or when the window is drawn without the graphics chip (some virtual machines and remote desktops), so scrolling stays smooth. Three controls: **How much picture shows** (moves the picture and the panels together, never past what stays readable), **Blur**, and **Where** (**Whole window**, **Sidebar only** or **Empty screens only**). Changes save by themselves. **More controls** opens the full Background section of the look editor.
- **Mods** add small features: a panel, your own `/` commands, or automations. Settings, Mods, **New mod with Claude**. Mods only see what you allow, and Hearth asks again when a mod changes.

### Notifications
Hearth tells you when something needs you or is finished, so you know which chats are done and which are still waiting.

- **What Hearth tells you about**: a chat is done (with the first line of its reply), a chat needs your OK for a step, a chat has a question or a plan for you to approve, a chat stopped with a problem (an error, or it closed unexpectedly), plan limits (a chat hit a plan limit, with when it resets and whether Hearth will continue it by itself, your 5-hour or weekly limit is 90% used, once per window, and your monthly amount on the Usage page passed 80% and 100%, once each per month), a chat Hearth continued by itself after the limit reset (or could not continue), scheduled tasks (finished, did not finish, could not start, missed, or waiting for your OK), Codex hand-offs that finished or failed, and linked chats that finished or chats on another computer or your phone that lost their connection. Updates and mods keep their own settings.
- **When it pops up**: only when you would not see it otherwise, so when Hearth is in the background, another chat is on screen, or Settings or another page covers the chat. Nothing pops up for the chat you are looking at, and nothing for a reply you stopped yourself. A newer notification for a chat replaces the older one, and each question is told once. When Claude asks to start more helper agents than you allowed, that is a "needs your OK" notification too.
- **Click a notification** to bring Hearth to the front with that chat open. For an OK or a question it goes straight to the card that is waiting.
- **Pop-ups are your system's own notifications** (banners on a Mac, notifications at the bottom right on Windows), so they show while you work in other apps. Your Mac or PC decides whether they appear: see **If notifications don't pop up** below.
- **The bell** at the bottom of the sidebar, next to Usage, lists the last 100 notifications with the time, the chat and what happened, and shows how many you have not read. Click one to open its chat, or use **Mark all read** and **Clear** (they show once there is something in the list). **Notification settings**, under the list, opens Settings, Notifications and shortcuts. Opening a chat marks its notifications read. The list is kept when Hearth restarts.
- **The Dock icon** (on Windows, the taskbar button) shows how many chats are waiting for your OK or an answer, and the number goes down as you answer.
- **Settings, Notifications and shortcuts** has a main switch, a switch for each kind above, **Also when I'm looking at the chat** (off at first), **Play a sound**, **Do not disturb** (no pop-ups, but everything still goes under the bell), whether your system lets Hearth's banners through, and **Send a test notification**.
- **Privacy**: while Hearth is locked, or while **Hide notification previews** is on in Settings, Privacy and lock (it is on at first), pop-ups say only what kind of thing happened, never the chat's name or words. The bell's list then keeps no chat text either.

**If notifications don't pop up**, click **Send a test notification** in Settings, Notifications and shortcuts. Hearth shows a real one, then tells you what your system said and what to do, with an **Open notification settings** button. If your system refuses Hearth's notifications, Hearth also says so at the top of the bell's list.
- **On a Mac**: the first time, macOS asks whether Hearth may send notifications. Choose **Allow**. Then in System Settings, Notifications, Hearth, make sure **Allow notifications** is on and the style is **Banners** (they go away by themselves) or **Alerts** (they stay until you close them). With the style on **None**, nothing pops up, and Hearth can't tell. Focus and Do Not Disturb hide them too.
- **On Windows**: in Settings, System, Notifications, make sure Notifications is on, Hearth is on, and (click Hearth) **Show notification banners** is on. Check that Do not disturb is off: Windows can turn it on by itself during games, full screen apps and screen sharing. Windows only shows Hearth's notifications when Hearth's Start menu shortcut is there. If it is missing or out of date, Hearth says so and, when it can, offers **Fix the shortcut**, which puts it back. Installing Hearth again with its installer always does the same.

### Lock and privacy
Settings, **Privacy and lock** can lock Hearth with Touch ID (Mac) or Windows Hello. While locked, your chats are hidden and Claude cannot use your computer. It can also warn you before you send something that looks like a password, and scan chats for keys and passwords and blank them out (after a private backup). Turning a protection down asks you first.

### Backup and rewind
- **Files Claude changed** (Cmd+Shift+D or Ctrl+Shift+D) lists every file Claude changed in a chat, with Show in Finder or File Explorer and **Undo**. Before Undo changes a file, Hearth keeps a copy of the current version for 30 days.
- **Rewind to here** goes back in a chat: **Conversation and files**, **Conversation only** or **Files only**. A sheet shows what would change first.
- Settings, **Backup and troubleshooting**, **Back up Hearth** makes one `.hearthbackup` file with your settings, groups, looks, mods and pages. Use **Restore from backup** on a new computer. Chats and passwords are not in it.

### Scheduled
A scheduled task sends Claude a message for you, as often as you say, in a new chat each time or in an existing chat. Scheduled tasks live in the sidebar, in the **Scheduled** section above your chats. Each task shows when it runs next (or **Off**), and its runs are listed under it like chats, newest first (the arrow shows them, **Show all** shows more). A run that went wrong has a red dot. Run chats are not in your other chat lists, but search and Cmd+K or Ctrl+K still find them.

- **+** next to Scheduled makes a new task. **Start from a template**, at the top of the new task (for example Morning briefing or Weekly summary), fills the form, with or without tasks already there. Nothing runs until you save.
- **Which files should Claude work with?** starts on **No specific files**, the same private Hearth folder New chat uses, so a task never needs a folder first. The list also has your recent chat folders, Documents, Desktop and Downloads, and **Choose another folder…**.
- **How often** has two ways in, chosen with the switch above the field: **Describe it** or **Pick on a calendar**. Hearth remembers which one you used last. Both make the same schedule and show the same plain-words reading and next runs, and **Save** stays off until there is a next run. Switching fills the other one in when it can; if a schedule is easier to keep in words, Hearth says so and stays on Describe it.
- **Describe it**: say it in your own words, or click one of the examples under the box (every weekday, every Monday, every 2 hours, quarterly, the first Monday of each month). For example "every weekday at 9am", "every 2 hours", "every Monday and Friday at 5pm", "every other Tuesday at 8am", "monthly on the 15th", "quarterly on the 1st at 9am", "first Monday of each month at 10am", "last Friday of the month at 5pm", "every 3 months starting March 15" or "twice a day at 9 and 5". Hearth reads it back in plain words with the next runs, for example "Quarterly on the 1st at 9:00 AM. Next: Fri Jan 1, 9:00 AM". When Hearth does not know the words, **Check with Claude** asks Claude to read them, and you choose **Use this** before it is saved. With no time, 9:00 AM is used. Words for one time work too, for example "tomorrow at 9", "next Monday at 10" or "on December 2 at 9am". A day a month does not have is skipped (a task on the 31st runs only in months with 31 days). Hearth runs a task at most every 15 minutes.
- **Pick on a calendar**: choose a start date and time, then **Repeats**: Does not repeat, Every day, Every weekday, Every week on the days you tick, Every 2 weeks on the days you tick, Every month on that day or on the 3rd Tuesday (or the last one), Every 3 months, Every year, or Custom, which switches to Describe it with the words filled in. Under the time, a row of day buttons (M T W T F S S) is the quickest way to choose: click the days you want. All seven reads as Every day, Monday to Friday as Every weekday, and any other days as Every week on those days. Clicking a day on a task that does not repeat makes it repeat every week on that day. The row is hidden for monthly and yearly choices. A repeating schedule never runs before the start date and time. On the 29th to 31st, months without that day are skipped.
- **One-time tasks** (Does not repeat, or words like "tomorrow at 9") run once. After the run, or after it is missed, the task switches itself off and stays in the list as "Ran once on ...". To use it again, choose **Pick a new time** on its page. A time that has already passed can not be saved.
- **Model** and **Thinking** in the form are the task's own. Left alone, a new chat follows **Same as new chats**: a folder's saved choices, then **New chats start with**, then Claude's default. A task in an existing chat keeps that chat's own model and thinking. Thinking lists only the levels the picked model offers, and a task brought over from the Claude app starts with it unset.
- Click a task to open its page: what it does, how often, the folder, the permissions level, model and thinking, and every run with **Open chat**. **Run now**, **Turn off** (or **Turn on**), **Edit** and **Delete** (Hearth asks first; chats it started stay) are there too.
- Scheduled tasks run only while Hearth is open. If Hearth was closed or the computer was asleep, a run still starts when you are back within 2 hours. After that it is skipped and shows as missed. Closing the window quits Hearth unless you choose **Keep Hearth running** in Settings, Notifications and shortcuts, under **When you close the window** (see [Closing Hearth](#closing-hearth)). A task never runs twice at once.
- **Permissions** works as in a chat: Ask me first, Edit files, Plan first, or Do it all (not offered for a Research task). Every run uses the level you pick for the task, also in an existing chat whose own level is lower; that chat goes back to its own level when the run ends (also after Hearth quit during the run). An existing chat runs one task at a time: a second task that wants it at the same time does not start and shows why. Never ask is not offered.
- If a run needs your OK, its chat waits and Hearth notifies you (see [Notifications](#notifications)). **Always allow for this task** on that question allows it and lets later runs of the task take that step without asking. Like always allow in a chat, it covers one exact file, one checked command or one website, never a whole folder, and never files that steer Claude (such as CLAUDE.md or the .claude folder). Hearth checks each saved step again before every run. The task's editor lists these steps under **Always allowed**, each with **Remove**. They are kept with the task only, never in your Claude Code settings or your project.
- Settings, **Scheduled** has **Open Scheduled**, the templates, and Bring over. Cmd+K or Ctrl+K has **New scheduled task** and **Open Scheduled**.
- Claude can check and fix your tasks from a chat: see [Ask Claude about Hearth](#ask-claude-about-hearth).

**Bring over from the Claude app** (shown when Hearth finds scheduled tasks in the Claude desktop app, also in Cmd+K or Ctrl+K as **Bring over scheduled tasks from the Claude app**) opens a checklist in two parts, as the Claude app lists them: **From Claude app chats** and **From the Code tab**, each A to Z. Each task shows when it runs, in plain words, and whether it is on in the Claude app. Hearth copies how often it runs exactly, including every 15 minutes, quarterly and days of the month. Tasks that are on and that do not need Claude-app-only tools start ticked. Hearth only reads the Claude app's files. Every task you bring over starts turned off in Hearth: turn it on in Scheduled after you turn it off in the Claude app (Scheduled in the Claude app for chat tasks, Code tab, Scheduled for Code tab tasks), so it does not run twice. Where Hearth can not use a task's own folder (your whole home folder, the top of a drive, a network folder, or Hearth's own folder), it uses your New chat folder or Documents instead and names it on the last screen so you can check. A task whose instructions are longer than 8,000 characters shows **Convert for Hearth**: tick it and Hearth saves the full instructions in its own folder (never in your project) and sends them to Claude each time the task runs. The task's page then has **Open instructions** and **Show in folder**, and the editor has **Replace with text** if you want to shorten them. Instructions over 1 MB can not be converted. A task whose instructions Hearth can not read is listed with a note and can not be brought over. A task that runs once at a time still to come is brought over as a one-time task at that time. A task that already ran, or that runs on a pattern Hearth can not run (more often than every 15 minutes), starts at 9:00 AM every day until you change how often. Tasks that use tools only the Claude app has will not work in Hearth.

### Usage
The bottom bar shows how much of your plan you have used. Settings, **Usage and cost** shows what each folder has cost and has a **Usage saver** with three levels: Balanced, Strict and Off. Settings, Chats, **Summarize when a chat reaches** sets when long chats sum themselves up.

The **Usage** page (the bar chart button at the bottom of the sidebar, **Open Usage** in Cmd+K or Ctrl+K, or the link at the bottom of the chat size details) shows how much Claude Code was used on this computer: in Hearth, in the Claude app and in the terminal.

- **On a plan** it starts with your **Plan limits** in words, each with its bar, one row per period (5-hour, weekly, monthly), for example "40% used · 60% left · resets at 3:10 PM", or for a monthly amount "$12.00 used · $38.00 left". A period that was not reported says so. When no chat has reported them yet, Hearth asks Claude Code for them at once, without sending a message (no model runs and nothing is used from your plan); **Check now** asks again. If that does not work, the page says why, and sending a message in any chat loads them. Extra usage your account reports is real money and stays in view. Everything in dollars and tokens (the estimates, the monthly budget, the time windows, by model and by folder) is in a closed section, **Advanced: what this would cost on an API key**: your plan isn't billed per message, so it is only a comparison. With pay-as-you-go, dollars come first and everything is in view.

- Pick a time window: **Today**, **Last 5 hours**, **This week**, **This month**, **Last 30 days**, or **Pick dates** for any two days (both included). You see the estimated cost, tokens (sent, written, read from cache, saved to cache), turns, a bar chart by hour, day or month, and lists by model (by name, such as Opus 4.6) and by folder (by name; temporary folders the system makes are added together as **Temporary folders**).
- Every amount is an estimate at Anthropic's list prices. On a plan it is what the work would cost at API prices, not what you pay. Hearth chats use Claude Code's own estimate; use outside Hearth is worked out from Claude Code's chat files and Hearth's price list, and the page says how much came from each. Tokens from a model Hearth has no price for are counted but not priced.
- **This month** shows used, the limit, what is left, when it starts again, and the pace ("At this pace: about $X by ..."). When your account reports a monthly limit for extra usage, that is shown, marked as from your account. Otherwise set your own **Monthly budget** (for example what your company allows) and the day it starts again. Hearth only shows it; nothing is stopped.
- On a plan, the page says when the limits were last checked.
- The first time, Hearth reads Claude Code's chat files in the background and shows **Still counting...** until it is done. After that it reads only what is new. Hearth never changes these files. It keeps the totals (numbers and folder names, no chat text) in its settings folder, so use stays counted after Claude Code deletes old chats.

**When you reach a usage limit.** If a chat stops because your plan's usage limit is reached, a card shows right where it stopped, for example "Usage limit reached. It resets at 3:40 PM (in 1 h 12 min)." Hearth reads the time from what Claude Code reports. If Claude Code gives no time, the card says so.

- Tick **Continue automatically when it resets** and the card counts down. About 30 seconds after the reset, Hearth sends one message for you, once. If Claude had not started on your last message, it sends that message again, with any files or pictures you attached. If Claude had already started, it asks Claude to continue from where it stopped and quotes your last message. The card says which one it will send.
- **Send now** sends it at once. **Cancel** removes the card without sending anything.
- Each chat remembers whether you ticked the box. To have it ticked from the start in every chat, turn on Settings, Usage and cost, **Always continue automatically after a usage limit**. It is off at first. Scheduled tasks that stop at the limit follow the same setting.
- Hearth waits if Claude is busy in that chat when the time comes, and opens the chat first if it is not open. It still works after the computer sleeps or Hearth restarts. If the time passed while Hearth was closed, it sends soon after Hearth opens again, unless that was more than 12 hours ago; then the card just stays.
- Anything you do in the chat cancels it: sending a message, answering a question card, or closing or deleting the chat. If the limit is reached again, the card comes back with the new time. After 3 tries in a row Hearth stops trying on its own until you tick the box again.
- Hearth keeps the waiting card in its settings folder with the chat's id, the times and a fingerprint of your last message, never the message itself. After a restart it reads the message back from the chat and only sends it if it is still the same.

### Codex helper
Settings, **Codex helper** lets Claude hand work to OpenAI's Codex, under your own Codex sign-in. It is off until you turn it on, and Hearth asks you to confirm, because the task, the files Codex reads and a short summary of the work go to OpenAI. Modes: **Off**, **Only when I ask**, **Claude decides**, and **Save Claude usage**.
It shows which account Codex is signed in to (the email and plan Codex reports, only in Hearth's window). **Switch account** signs Codex out and opens the sign-in page so you can pick another account; it won't run while a Codex run is going. **Use an API key instead** shows how.

Save Claude usage watches the higher of your Claude 5-hour and weekly usage, for the Claude account the chat runs on (another profile's numbers are never used). Below the level you set (60% by default) it works like Claude decides. From that level, Claude hands Codex even short self-contained pieces: when in doubt, it hands work off. From 90% (or 10 points above your level, if that is higher) Claude only plans, writes briefs, checks and talks to you, and Codex does the work. Codex can't use your apps and connectors or Hearth's own tools, and it doesn't see the conversation, so Claude keeps those parts. Hearth shows a short notice when this starts and when it ends. If Codex is close to its own limit, or is signed out, Claude does the work itself. Whether a Codex run asks you first still follows the chat's permissions.

**Hearth makes sure the work goes to Codex.** From 90%, Hearth stops Claude from changing files itself (its own edits, and commands that change files), so Claude hands those changes to Codex. Claude can still read files, search, run tests and check Codex's work. A line above the message box says "Codex is doing the editing to save your Claude plan"; press **Let Claude edit this time** to let Claude edit until that reply ends. Hearth only does this while Codex is set up, signed in and not close to its own limit, in a chat where Codex can edit a copy of the folder and runs without asking you first: **Edit files** and above, with **Let Codex use the internet** off unless the chat is set to **Never ask**. It never does it in a scheduled task's chat, a Research chat, a chat on another computer or a folder you don't trust, and not for helpers in Team mode. If Hearth could not make a copy of a folder (too big, too many unsaved changes, a settings folder) or Codex's own undo setting stopped it, Hearth leaves that folder alone for 10 minutes before trying again. Git steps on your project's history, versions or online copy (like commit, push or switching versions) always go to Claude, because Codex only works on a copy. Other connected tools that write files by their usual names (write_file, edit_file, edit_block, move_file, create_directory) are treated like Claude's own edits. It also lets Claude edit again for the rest of a reply when you say no to Codex, when two hand-offs in that reply failed or could not be added, after it stopped Claude 3 times in that reply, and for files Codex may not change (like CLAUDE.md or the .claude folder). Edits to files outside the chat's folder are never stopped. To switch this off, turn off **Send Claude's file edits to Codex** under Settings, Codex helper (it shows while Save Claude usage is on).

In **Claude decides** and **Save Claude usage**, handing off is the default: Claude sends Codex each self-contained piece of work, such as writing or fixing code and running its tests, scripts, builds, refactors and bug hunts. Claude keeps the conversation with you, the final check of what Codex did, and anything you asked Claude itself to do. With every message you send, Hearth tells Claude how much of your Claude plan and of Codex is used (as numbers) and the rule for that moment. Claude still makes the call, so this guides it rather than forcing it. Each task goes with what Claude already knows, the project's CLAUDE.md (never CLAUDE.local.md, which stays private), and a short note about this computer (the system and which of node, npm, python and git it has). With **Send Codex a short summary of the work** on (it is on at first; if you turned Codex on before this setting existed, it starts off and Hearth asks you once, the first time Claude hands work to Codex, with **Send it** or **Not now**), Hearth adds a short summary so Codex knows what the work is about, whatever Claude wrote: your last message in that chat (up to 1,500 characters), the names of files Claude read or changed in that chat in this reply and the one before, and for a git project the branch, the names of files not committed yet and how many lines changed in each (Hearth makes sure no file filter the project names can run: on an older git with filters set up, the changed files are left out). It never sends what is inside your files, anything outside the chat's folder, settings files like CLAUDE.md or the .claude folder, or other chats, and a file whose name looks like it holds passwords or keys (like .env) is named only if git tracks it. Turn the switch off under Settings, Codex helper to send none of it. Each run that may edit gets its own temporary folder for test runners, package caches and builds, which Hearth removes when the run ends. If this computer's setup stops Codex (no internet, a missing program, the safety sandbox), Claude tells you in one line what blocked it and what would fix it. If Claude can fix the cause itself, it tries Codex once more; if that fails too, or only you can fix it, Claude does that part itself and tells you why. Codex only uses the internet when **Let Codex use the internet** is on.

**Codex works on a copy of your folder.** Codex never changes your files directly. Before a run that may edit, Hearth makes a private copy of the chat's folder (for a git project, a separate copy of the project with your unsaved changes in it; files git ignores, like node_modules or .env, are not copied). Codex changes only that copy. When it finishes, Hearth works out what changed and adds those changes to your folder, but only if the files they touch are still exactly as they were when Codex started. If you or another program changed one of them meanwhile, nothing is added, and Claude tells you. Codex's changes to Claude's or Codex's settings files are never added. Everything Hearth adds shows in **Files Claude changed**, where you can undo it. The Codex card in the chat lists the files and can show the changes line by line.
- At **Edit files** and above, Codex runs without asking you each time, and its changes are added to your folder when it finishes. While **Let Codex use the internet** is on, Hearth still asks you before each Codex run, unless the chat is set to **Never ask**.
- The copy does not have your project's installed parts (like node_modules). Codex is told how to install them, which only works while it may use the internet.
- At **Ask me first**, you approve each Codex run, and Claude asks you again before its changes are added (the step is called "Add Codex's changes"). Plan first only looks.
- A folder that holds your whole home folder or a drive is too big to copy, so Codex only looks there. Claude can name a smaller folder inside it (a project folder) for Codex to work on instead. The same goes for a git project with more than 60,000 files or 2 GB, and for any other folder with more than 10,000 files or 200 MB. Codex also only looks in a folder inside a settings folder (like .claude or .github/workflows).
- Hearth removes the copy once its changes are added. A copy whose changes are still waiting is kept for a day (the last 3 in each chat), and copies left over from an earlier session are removed when Hearth starts.

The Codex part of **Usage by folder** also shows, for the period you pick, in how many of Claude's replies Claude had Codex, how many of those Codex helped with and how many it was held back from, with the most common reasons in plain words (for example "Claude chose to do it itself" or "Codex was near its limit"). Replies in chats that had no Codex (for example a folder you don't trust, or your whole home folder) are counted on their own line, with why. It also says in how many replies Hearth sent Claude's file edits to Codex. A run you stopped counts as stopped, and a reply that never finished (the chat closed or stopped with an error) still gets its line. Hearth keeps this as one short line per reply you sent in its settings folder, a new file each month, with numbers and reasons only: never your messages, file names or folders.

### Ask Claude about Hearth
Claude knows it runs in Hearth. Ask "What can Hearth do for me?" or "Where do I change how much you do on your own?" and Claude tells you which button to press and where it is, with its shortcut. Claude cannot press Hearth's buttons or change Hearth's settings for you, so it points the way. To switch this off, open Settings, Chats, **Tell Claude about Hearth**. Off means Claude acts as plain Claude Code. The change applies to chats you start or restart after it.

**Scheduled tasks are the one exception.** In a chat on this computer (not a Research chat), Claude can list your scheduled tasks and read what happened in a run (the task's message, Claude's replies, the steps it took and any errors; passwords and keys are hidden), for example to find out why last night's report failed. With your OK it can also turn a task on or off, change its name, message, timing, model, Thinking, folder or permissions, or run it now. This works whether or not Tell Claude about Hearth is on.

- Each change shows the usual card first, such as **Turn off the scheduled task Weekly report?**, with the task's permissions and folder. At Do it all and Never ask there may be no card, so Hearth asks in its own dialog instead.
- Hearth also asks in its own dialog, at every level, before a change to a task's folder or permissions, and before any change to a task that does more on its own than the chat may, or that works in a folder the chat doesn't have. If the task changes while that dialog is open, nothing is saved.
- Claude can never raise a task's permissions, and can only move a task to the chat's own folder or a folder inside it.
- Reading the runs of a task in another folder asks first, and is not possible from a folder you don't trust. The list then shows that task without its message or results.
- A chat that works in a copy can look but not change tasks, because a task runs in your real folder. A task's own runs, and any linked chat they start, can look but never change a task, so a task can't keep changing itself.
- Every change is checked the same way as the editor, and the Scheduled list updates at once.

## Updates

Hearth updates itself. It checks shortly after it opens and then once a day. When a new version is out you get a notice. Click it, or choose **Check for Updates** in Hearth's menu, to open **Settings, Account and updates**. Nothing installs until you click **Update** there.

- Turn on **Update Hearth automatically** to download updates in the background. Hearth still asks before it restarts, and can wait until your chats finish.
- Before installing, Hearth checks that the download is signed like your copy. If not, nothing changes.
- Your chats and settings carry over. After an update, a short "What's new" note says what changed. It shows once: after you have seen it, it closes by itself when you open another chat or page. Help, **What's new** has the notes for every version.
- If an update does not go in, the Updates page opens at the next start and says why.
- **The check after updating**: the first time a new version opens, Hearth looks at how it is set up: where it is installed, that its data folder can be saved to, that Claude Code is there and new enough, that Claude Code's settings file reads, that Full access can keep programs in (on a Mac the safety box, on Windows the safe workspace) and that Work in a copy keeps its copies where it should. It only looks; it never moves or deletes anything. If something needs you, one short notice says what, with a button to fix it where there is one. If all is well you see nothing, and Settings, **Backup and troubleshooting** says "Checked after updating to" the version, "all good", with the list.
- **Windows:** if you have version 0.4.2 or older, Hearth cannot install updates by itself. Download the latest setup file from the releases page and run it once. Your chats and settings stay.
- **Mac:** keep Hearth in the Applications folder so it can update itself.

The **Claude engine** (Claude Code) has its own part of that page. It never updates itself while Hearth runs it, so Hearth looks for a new version shortly after it opens and then once a day, and tells you once per version. Hearth only asks downloads.claude.ai for a version number; nothing about you is sent.

- The page shows your version, the newest one, when Hearth last looked, and what went wrong if it could not look.
- Click **Update the Claude engine** to update. Chats that were open can restart on the new version; a chat that is working restarts after its reply.
- Turn on **Update the Claude engine automatically** to let Hearth update it by itself when no chat is working. It never stops a reply, and Settings shows how it went.
- **Check for new Claude engine versions** is on unless you turn it off. Off, Hearth only looks when you click **Check now**.

## Your data

- **Chats** are Claude Code's own files, in the `.claude` folder in your user folder. Hearth reads them and keeps no second copy. It changes a chat file only when you ask (blanking out secrets, or moving old chats to the Trash).
- **Hearth's own settings** (chat names, groups, pins, options) are in `~/Library/Application Support/Hearth` on a Mac and `%APPDATA%\Hearth` on Windows. The copies **Work in a copy** chats work in are in its `workspaces` folder.
- **Your looks, mods, pages, attachments and backups** are in the `.hearth` folder in your user folder.
- Nothing lives inside the app, so an update never touches your data. Before a new version changes Hearth's settings files, it saves a safety copy.
- Everything stays on your computer, except what Claude Code already sends to Anthropic to answer you.
- Your API key, if you add one for the optional pay-as-you-go extras, is stored encrypted and never shown again.

## Troubleshooting

| Problem | Fix |
|---|---|
| **Windows protected your PC** appears | Click **More info**, then **Run anyway**. Or use the one-line PowerShell install, which skips it. |
| macOS says it cannot verify the developer | Click **Done**, then System Settings, Privacy & Security, **Open Anyway**. Do this once. |
| A Mac asks for your password for "Hearth Safe Storage" after an update | Type your Mac password and click **Always Allow**. Hearth keeps the key that protects Undo in your Mac's keychain, and macOS asks again once after each update because Hearth is not signed with an Apple developer account. It does not ask again until the next update. |
| Hearth says Git for Windows is missing | Install it from git-scm.com/downloads/win with the suggested settings, then click **Check again**. |
| A connector shows a dot or says it needs sign-in | Open the Apps and add-ons panel and choose **Sign in** on its row. Finish in your browser, then come back to Hearth. If the page opens in the wrong browser or profile, use **Copy sign-in link** and paste it where you are signed in to Claude. |
| An app works in the Claude app but not in Hearth | Open the Apps and add-ons panel and read **Compared with the Claude app**. It says what differs, for example another account or a desktop extension Hearth does not have, and gives you the button to fix it. |
| An update did not install | Open Settings, Account and updates to read why. On Windows 0.4.2 or older, run the newest setup file once. On a Mac, check that Hearth is in Applications. |
| Chat still asks on **Do it all** | That level still asks about risky things, such as files outside the chat's folder. The approval card says why. Allow it once, or choose always allow for that exact step. On Windows, set up the safe workspace (the card has a button for it) and work in a copy to stop most cards. |
| A chat says **Do it all isn't available here** | Claude Code turned that level off for this run, for example while Fast mode is on or with some models. The chat keeps Do it all as its level and tries it again next time. Your setting for new chats does not change. |
| Claude stopped unexpectedly | Click **Try again** on the note in the chat. It starts Claude again; if your last message got no answer, it goes back in the message box so you can send it again. Nothing is sent twice by itself. |
| Claude is not signed in | Click **Sign in with Claude** again. **Open the browser again** replaces a stuck sign-in. |
| Hearth acts oddly | Choose **Restart Hearth** in Hearth's menu. If the look looks broken, choose **Help, Relaunch with the plain look**. |
| Hearth asks before quitting, or you want it to ask again | Settings, **Notifications and shortcuts**, **Ask before quitting while Claude is working**. Off means quits go straight through. |
| You need to describe a problem | Choose **Help, Save Diagnostics**. It makes a small zip of version numbers and settings with secrets, emails and your user folder name removed. It has no chats. Look it over before you share it. |

## Closing Hearth

Closing the window (the red button on a Mac, the X on Windows, or Cmd+W or Ctrl+W) quits Hearth completely, with nothing left in the Dock, the tray or the background.

Every way of quitting asks first when Claude is still working: the close button, Cmd+Q or Ctrl+Q, **Quit Hearth** in the menu, **Quit** in the tray icon's menu, and **Quit** in the Dock on a Mac. It says what is still going on, for example "Claude is still working in 2 chats.", and gives you **Quit now**, **Keep running in the background** (just this once; on a Mac, and on Windows when the tray icon is on) or **Cancel**. Cancel is the default. Tick **Don't ask again** and choose Quit now or Keep running to stop the question. Ticking it and then choosing Cancel changes nothing. To bring the question back, open **Settings, Notifications and shortcuts** and turn on **Ask before quitting while Claude is working**. Hearth never asks when it quits to install an update, when you choose Restart Hearth, or when your computer is shutting down or logging you out. While Hearth is locked, the question only shows counts, never anything from your chats.

If you use schedules or leave work running, go to **Settings, Notifications and shortcuts** and under **When you close the window** choose **Keep Hearth running**. Closing the window then leaves Hearth running (on a Mac in the Dock and menu bar, on Windows in the tray), so schedules and background work carry on. To quit for real, use **Quit Hearth** in the menu (Cmd+Q on a Mac, Ctrl+Q on Windows) or right-click the tray icon and choose **Quit**. If you have schedules, Hearth tells you once after updating that closing now quits, and offers to switch.

## Uninstall

- **Windows:** quit Hearth (with the default, closing the window is enough; if you chose Keep Hearth running, use the flame in the system tray at the bottom right of the taskbar), then open Windows Settings, Apps, Installed apps, find Hearth and choose **Uninstall**.
- **Mac:** quit Hearth and move it from Applications to the Trash.

Your chats stay, because they belong to Claude Code. To remove Hearth's own settings too, delete the `.hearth` folder in your user folder, and the settings folder named under [Your data](#your-data).

<!-- checked for: 0.8.8 -->
