# Dark Souls 2: Scholar of the First Sin

- Seamless Coop

## Seemless Coop

### Installation

> https://www.nexusmods.com/darksouls2/mods/1468

- Download the mod on github mirror.
- Extract the files on the game folder (you can reach it via Steam, using the 
   *Browse Local Files* option), ex: /home/path-to-steam-game/Game.
- edit the *ds2sc_settings.ini* file, adding a session password.


### Specific on linux

> (This part is heavily based on a reddit post, thanks LambdaSix)

> https://www.reddit.com/r/DarkSouls2/comments/1wngaaq/seamless_coop_on_linux_quick_setup/

- On the general properties, modify the launch options with the following command:

```bash
echo "%command%" | sed 's/DarkSoulsII.exe/ds2sc_launcher.exe/' | sh
```

- After that, you can just launch the game as usual.


#### Troubleshooting

⚠️ If you need to play with a controller AND need to ignore other devices
that come up first as a gamepad, you can use the command:

```bash
echo "SDL_GAMECONTROLLER_IGNORE_DEVICES=<USB-IDs> %command%" | sed 's/DarkSoulsII.exe/ds2sc_launcher.exe/' | sh
```


Example provided in the post:

```bash
echo "SDL_GAMECONTROLLER_IGNORE_DEVICES=0x3233/0x5311 %command%" | sed 's/DarkSoulsII.exe/ds2sc_launcher.exe/' | sh 
```
