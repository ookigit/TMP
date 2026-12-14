<div align="center">

# TMP | Terminal Music Player

<img src="assets/look.gif" alt="TMP" width="800">

</div>

Lightweight C terminal music player for Linux. Play local files or stream from Navidrome, with lyrics, album art, a Cava visualizer, shuffle, search, and colors from your terminal theme.

## Install

**Arch Linux**
```bash
sudo pacman -S --needed base-devel git
git clone https://github.com/ookigit/TMP.git
cd TMP/packaging/arch
makepkg -si
```

**Fedora**
```bash
sudo dnf install -y git rpm-build gcc make pkgconf-pkg-config libcurl-devel json-c-devel libpng-devel libjpeg-turbo-devel openssl-devel
git clone https://github.com/ookigit/TMP.git
cd TMP
make rpm
sudo dnf install .rpmbuild/RPMS/*/tmp-terminal-music-player-*.rpm
```

**Debian / Ubuntu**
```bash
sudo apt update
sudo apt install -y git build-essential debhelper pkg-config libcurl4-openssl-dev libjson-c-dev libpng-dev libjpeg-dev libssl-dev
git clone https://github.com/ookigit/TMP.git
cd TMP
make deb
sudo apt install ../tmp-terminal-music-player_*.deb
```

## Controls

| Key | Action |
| --- | --- |
| `↑ / ↓` | Browse |
| `Enter` / `Space` | Play / pause |
| `← / →` | Seek |
| `, / .` | Volume |
| `n / p` | Next / previous |
| `x` / `/` | Shuffle / search |
| `[ / ]` / `\\` | Adjust / reset lyric sync |
| `Esc` | Menu & settings |
| `q` | Quit |

In **Esc → Settings**, choose terminal colors, toggle artwork/lyrics/visualizer, and adjust scroll speed. Settings are saved in `~/.config/tmp/config.json`. The visualizer uses TMP audio only.

## Uninstall

- Arch: `sudo pacman -R tmp-terminal-music-player-git`
- Fedora: `sudo dnf remove tmp-terminal-music-player`
- Debian: `sudo apt remove tmp-terminal-music-player`

[MIT License](LICENSE)
