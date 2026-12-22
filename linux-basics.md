# Linux Basics

**Platform:** TryHackMe

**Topic:** Linux command line

## 🎯 Goal
Learn to move around Linux and manage files from the terminal.

## 🛠️ Commands
| Command | What it does |
|---|---|
| `mkdir name` | Creates a directory (folder) |
| `cd name` | Opens a directory |
| `ls` | Lists files and folders |
| `rm file` | Removes a file |
| `rm -r folder` | Removes a folder and everything in it |
| `cd ..` | Goes up one level |
| `cd ~` | Goes to the home directory |
| `exit` | Closes the shell session |

## 🗺️ How it works
```mermaid
flowchart LR
    A["mkdir lab"] --> B["cd lab"] --> C["ls"] --> D["cd .."] --> E["rm -r lab"]
```

## 🛡️ SOC and cloud angle
Attackers may delete files to hide what they did. A defender can look for unusual `rm` commands in shell history or audit logs, though history can be erased.

## 💡 What I learned
- I can create, open, list and remove folders from the terminal.
- `rm` is permanent, so check before pressing Enter.
