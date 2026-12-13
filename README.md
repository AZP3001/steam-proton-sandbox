# Steam Proton Sandbox

**Lock a Windows game in Steam (Proton) so it can only see its own folder and has no internet.**

Good for games or mods you don't fully trust: by default, every Proton game can read your **whole** PC.

---

## Install
```bash
git clone https://github.com/AZP3001/steam-proton-sandbox
install -Dm755 steam-proton-sandbox/steamsafe ~/.local/bin/steamsafe
```

## How to use
1. Type `steamsafe`
2. Pick the game with the **arrow keys**, press **Enter**
3. It prints a line. Copy it into Steam: right-click the game → **Properties** → **Launch Options**
4. Start the game. Done.

**Undo:** run `steamsafe`, pick the same game again (it says LOCKED) and press Enter. Everything goes back to normal; also remove the Launch Options line in Steam.

| Key | What it does |
|---|---|
| ↑ ↓ (or j k) | Move |
| Enter | Lock / unlock the game |
| q | Quit |

---

## What "locked" means
- The game's view of your PC (the `Z:` drive) only shows the game's own folder, not your files.
- The game gets one drive letter (`G:`) with just its own folder.
- The Launch Options line starts the game with **no network at all**: no internet, no LAN.

## Good to know
- Steam's files are never changed; you paste the line yourself.
- A backup of every change is kept in `~/.local/share/steamsafe/backup.json`.
- Works with Steam games and non-Steam games added to Steam. Finds normal, `~/.steam` and Flatpak Steam.
- Online games won't work while locked (that's the point).

## Needs
Python 3 and Steam with Proton. Nothing else to install.

## License
MIT: free to use, change and share; keep the license file.
