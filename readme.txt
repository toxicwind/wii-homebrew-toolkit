~ Better Nintendont ~  by https://github.com/SuperrSonic


This loader.dol can be placed on your device for a loader (like USB Loader GX) to use.

You can also rename it to boot.dol and use the included meta.xml file to autoboot a specifc game from the homebrew channel.


If you want to switch from the original nintendont, you'll have to rename the memory card file to match Devolution.
Move the file from the saves/ folder into apps/gc_devo/memcard.bin

Remember, while the loader.dol can be anywhere, these files must be on the same device as the game!

For the GameCube menu it's the same, move it to apps/gc_devo/ipl.bin or segaboot.bin for Triforce.
This was done to keep compatibility with Devolution, but it's also one less folder to have on the root of your device.


Edit patch.txt to set even more features, this file can be placed in apps/gc_devo/ for global changes, or in the folder where the game is stored for per-game changes.


+ Updates

July 24, 2026 brings the following changes:

1.  Using it as standalone will gracefully exit.
2.  Loading a game will only mount the device needed.
3.  Screenshot support.
4.  Fixed CC direct mapping option. (libertyernie)
5.  Fixed the wiimote randomly disconnecting.
6.  Enabled Wii U DRC (gamepad) by default.
7.  Set GBA savefiles' default size to 64 KB.
8.  GBA savefiles will only be written if data has changed.
10. Support "take pictures" in the PAL version of Pokémon Box.


Check out my other projects: https://www.youtube.com/@SuperrSonic
