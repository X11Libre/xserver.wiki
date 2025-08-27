Been testing this modular XLibre installer for Steam Deck: https://github.com/HaplessIdiot/xlibresteamdeckinstaller

Swaps out the default display stack with XLibre + Gamescope (via ChimeraOS), and I’m seeing:

Slightly better battery life in desktop mode

Reduced stutter in some games (especially emulators and older titles)

Easy to revert by switching SteamOS branches no full reset needed

Automatically swaps between wayland and xlibre for OLED steamdeck to enjoy best of both worlds.

Installer has GUI prompts, error handling, and supports binary repo sync. Great for anyone who wants to experiment without bricking their setup.

```git clone https://github.com/HaplessIdiot/xlibresteamdeckinstaller.git
cd xlibresteamdeckinstaller
chmod +x installxlibre.sh
./installxlibre.sh```

Super easy install and setup with that there command list.