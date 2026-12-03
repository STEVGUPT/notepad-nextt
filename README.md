<h1 align="center">Notepad Nextt - Tabbed Text and Code Editor for Windows 10/11</h1>

<p align="center"><i>Notepad Nextt is a lightweight tabbed text editor for Windows 10 and 11, built for people who open a lot of files in a day. It handles source code, configuration, and long log files in a single window, and it stays out of the way while you work.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ea580c?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Notepad Nextt on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://stevgupt.github.io/notepad-nextt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Notepad Nextt

Notepad Nextt is a desktop text editor published by Notepad Nextt, a small independent software project. It belongs to the same family as Notepad and Notepad++, but it wraps them in a tabbed interface with syntax highlighting for more than 50 languages and multi-cursor editing. Unlike the built-in Windows Notepad, it keeps large files responsive and remembers which files you had open when you last quit.

The program was built for the everyday Windows user who dips into code or reads log files without wanting a full development environment. It opens plain text, source files, log exports, CSV dumps, and configuration formats in the same place. It sits comfortably next to a heavier IDE or a terminal: use Notepad Nextt for quick edits and log review, and use the IDE for builds and debugging.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) version 1809 | Windows 11 (64-bit) 22H2 or later |
| CPU | Dual-core 1.5 GHz | Quad-core 2.5 GHz or faster |
| RAM | 2 GB | 8 GB |
| Network | Not required after installation | Internet access for updates |
| Storage | 200 MB free disk space | 1 GB free disk space |
| Syntax highlighting | 20 built-in languages | All 50+ language packs enabled |

## What It Does

* Opens dozens of files in separate tabs within one window and keeps the tab list visible while you switch.
* Highlights syntax for more than 50 programming, markup, and data languages, from C and Python to JSON and YAML.
* Supports multiple cursors so the same edit can be typed in several places at once.
* Records a sequence of keystrokes and replays it on other files or at other positions.
* Restores the previous session on launch, including open tabs, cursor positions, and unsaved changes.
* Searches across all open files with regular expression support.
* Displays large log files without freezing and lets you jump to a line number directly.

## Why It's Useful

If you have ever tried to open a 200 MB log file in Notepad, you already know the problem. Notepad Nextt handles files like that without blocking the window, and you can jump to a timestamp or an error code by line number instead of scrolling for minutes.

Editing a config file with the same change in twenty places is tedious in a basic editor. Multi-cursor editing lets you place a cursor at each spot and type once, and macro recording lets you repeat a longer sequence across files. What used to take twenty edits takes one.

Session restore matters more than it sounds. If you close the editor to restart Windows and come back the next morning, your tabs and your cursor positions are exactly where you left them. Nothing gets lost between restarts, and you do not need to remember which files were still open.

## Getting Started

1. Download the Notepad Nextt installer from the release page and run it, keeping the default installation folder.
2. Launch the program from the Start menu, then open a file with File > Open to confirm the editor loads normally.
3. Open Settings > Editor and turn on Session Restore if it is not already on, so your tabs come back after a restart.
4. Open a source file, click the language selector in the bottom status bar, and set the corresponding syntax mode.
5. Press Ctrl+Shift+P or use Edit > Record Macro, type a short sequence, then stop and replay it on another file to confirm it works.

## Common Tasks

**Review a large log file.** Open the log with File > Open, then use Search > Go to Line to jump to an error code. Enable word wrap from View > Word Wrap if the lines are long, and use Search > Find in Files to scan several logs at once.

**Make the same edit in several places.** Select the text you want repeated, press Alt and click to add a second cursor, and type the replacement. Each cursor receives the same input, so the edit lands everywhere at once.

**Record and replay a macro.** Open Edit > Start Recording, perform the keystrokes you want to repeat, then stop recording. Play it back on a second file from Edit > Play Macro, and save it to the macro list if you plan to reuse it.

**Restore yesterday's tabs.** Leave the default Session Restore behavior enabled in Settings > Editor. After a restart, Notepad Nextt reopens the same tabs, cursor positions, and unsaved buffers automatically.

## FAQ

### Does Notepad Nextt handle files larger than Notepad can?
Yes. The editor is built to stay responsive on log files and data dumps in the hundreds of megabytes, and it does not require loading the entire file into memory before you can scroll.

### Can I keep my own color scheme and font?
Yes. Settings > Appearance lets you pick from the bundled color schemes, set a custom font and size, and adjust tab width and line spacing to match what you prefer.

### Does it remember unsaved changes if the program closes unexpectedly?
Session Restore keeps a recovery copy of unsaved buffers, so after a crash or a forced restart the editor offers to reopen them the next time it starts.

### Can I open files from a network share or a mapped drive?
Yes. File > Open and the recent files list work with network paths, mapped drives, and UNC shares, provided the Windows account has read and write access to those locations.

## Notes

Notepad Nextt is an independent product of the Notepad Nextt project. Windows is a trademark of Microsoft Corporation. Other product and company names mentioned are the property of their respective owners and are used for identification only.