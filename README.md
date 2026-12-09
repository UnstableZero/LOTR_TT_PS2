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
Additionally, the Debug Console notifies us of a missing "FUSION.CFG" file. So the hunt is on.

There is evidence, and symbols for some dev menu toggles. To be researched.
