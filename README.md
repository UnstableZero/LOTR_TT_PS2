# LOTR_TT_PS2
Patches and RE notes for Lord of the Rings: Two Towers on PS2

Developed by Stormfront Studios, and one of three PS2 games ever developed by this studio. Lord of the Rings: Two Towers contains many of the coveted ELF sections for reverse engineering, including but not limited to:

- .comment
- .mwcats
- .relmain
- .symtab

I own the v1.00 US release, v069, Sept 16 2002.
```
[Debug Console]
author=Switz0018
description=Toggle debug console display.
patch=1,EE,00200148,word,24040001
```
This code is how I confirmed the version and build date.
Additionally, the Debug Console notifies us of a missing "FUSION.CFG" file.

FUSION.CFG is a fairly minimal config file only handling a few flags:

 - SWAP_PAD_PORTS: Untested.
 - RUMBLE_DEFAULT: Untested.
 - MODE: A string compare is run for "test".

 If we force the branch that boots the game into "test" we get a grey screen. Boot appears to hang, but the application is running at 60FPS.
```
[Force Test Mode]
author=Switz0018
description=Forces a branch for "test" mode.
patch=0,EE,2015ECEC,extended,10000008
```

There is evidence, and symbols for some dev menu toggles.
Keyboard is required to activate toggles, tests, dev menu, dev overlay, etc. The getKey(and debounce) routines are stubbed out.
The game polls PAD2, and uses custom button masks. Using a de-referenced libpad function I was able to add some reads to the buffer for PAD2. Used some examples from SLUS_20565 as that game has full keyboard support. Patched gates for keyboard checks and dev menu.
