# Vitro applications

Applications of dark and light glass for KDE Plasma 6, in one place. Each one lives in its own repository and is here as a submodule. They match [Vitro](https://github.com/jvwaldrich0/vitro), the application style.

| | |
|---|---|
| [vitro-calculator](https://github.com/jvwaldrich0/vitro-calculator) | A calculator with basic, scientific, programmer and converter modes |
| [vitro-disks](https://github.com/jvwaldrich0/vitro-disks) | A partition manager with the engine of GParted |
| [vitro-connect](https://github.com/jvwaldrich0/vitro-connect) | A window for KDE Connect |
| [vitro-shot](https://github.com/jvwaldrich0/vitro-shot) | Screenshots with the tools and the keys of Flameshot |
| [vitro-tasks](https://github.com/jvwaldrich0/vitro-tasks) | A to-do list, on its own or in step with Todoist |
| [vitro-keepass](https://github.com/jvwaldrich0/vitro-keepass) | A password manager for the vaults of KeePassXC |
| [vitro-monitor](https://github.com/jvwaldrich0/vitro-monitor) | A system monitor, by app and by process |
| [vitro-images](https://github.com/jvwaldrich0/vitro-images) | An image viewer, with crop and turn |
| [vitro-notepad](https://github.com/jvwaldrich0/vitro-notepad) | A text editor that never loses text |
| [vitro-markdown](https://github.com/jvwaldrich0/vitro-markdown) | A reader for Markdown that opens nothing behind your back |
| [vitro-archive](https://github.com/jvwaldrich0/vitro-archive) | An archive manager that never writes over a file of yours |
| [vitro-clock](https://github.com/jvwaldrich0/vitro-clock) | Alarms, timers, a stopwatch and the world clock, that ring with the window closed |
| [vitro-calendar](https://github.com/jvwaldrich0/vitro-calendar) | A calendar in step with Google Calendar and CalDAV, that works offline and shows your tasks beside the events |
| [vitro-contacts](https://github.com/jvwaldrich0/vitro-contacts) | The people you know, in step with Google Contacts and CardDAV, with birthdays and safe merging |
| [vitro-logs](https://github.com/jvwaldrich0/vitro-logs) | What the computer and its services say, and a notice when one fails |
| [vitro-cleaner](https://github.com/jvwaldrich0/vitro-cleaner) | What takes the room on the disk, and a careful cleaning that shows everything first |
| [vitro-convert](https://github.com/jvwaldrich0/vitro-convert) | Pictures, videos, sound, PDF and documents into another format; the original stays |
| [vitro-store](https://github.com/jvwaldrich0/vitro-store) | Apps, packages, Flatpaks, firmware and updates for Arch Linux, with everything that will change shown before |
| [vitro-backup](https://github.com/jvwaldrich0/vitro-backup) | Encrypted backups with restic, and restoring that shows first what it will change |
| [vitro-network](https://github.com/jvwaldrich0/vitro-network) | Which programs use the network, which ports are open and which devices are there, without root |
| [vitro-games](https://github.com/jvwaldrich0/vitro-games) | Your games from Steam, Heroic, Lutris, Bottles and the menu in one window, with their time, and quiet while you play |
| [vitro-firewall](https://github.com/jvwaldrich0/vitro-firewall) | Who in the network gets to your computer. Every change goes back by itself unless you keep it |
| [vitro-themes](https://github.com/jvwaldrich0/vitro-themes) | The same glass for Orca, VSCode, Zed, Konsole, Obsidian, qBittorrent, VLC, OpenCode, PdfCraft, WordCraft, DeckCraft and GridCraft |

## Get them all

```sh
git clone --recurse-submodules https://github.com/jvwaldrich0/vitro-application
```

To install one, run `./install.sh` in its folder (`./install.py` for the themes). What it needs is in its own README.

## Update

Each submodule stays at a fixed commit. To move them all to the latest `main` of their repositories:

```sh
git submodule update --init --remote
git commit -am "Update the applications"
```

## License

Each application has its own license, in its repository. All of them are GPL-3.0.
