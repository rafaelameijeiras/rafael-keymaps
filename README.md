# rafael-keymaps

Personal QMK keymaps for Rafael's keyboards.

## Structure

```
crkbd/
└── rev1/
    └── keymaps/
        └── rafael/
            ├── keymap.c
            ├── config.h
            ├── rules.mk
            └── glcdfont.c

bm40hsrgb/
└── keymaps/
    └── Rafael/
        ├── keymap.c
        └── readme.md
```

The directory structure mirrors the QMK firmware tree so it can be linked directly.

## Usage

### Setup (first time on a machine)

```bash
# 1. Clone QMK firmware
git clone https://github.com/qmk/qmk_firmware.git
cd qmk_firmware

# 2. Clone keymaps repo outside of qmk_firmware
cd ..
git clone https://github.com/rafaelameijeiras/rafael-keymaps.git

# 3. Create symlinks inside qmk_firmware where QMK expects them
cd qmk_firmware
ln -s "$(pwd)/../rafael-keymaps/crkbd/rev1/keymaps/rafael" keyboards/crkbd/rev1/keymaps/rafael
ln -s "$(pwd)/../rafael-keymaps/bm40hsrgb/keymaps/Rafael" keyboards/kprepublic/bm40hsrgb/keymaps/Rafael
```

> **Why symlinks instead of submodules?**
> Since this repo contains multiple keymaps for different keyboards, using `git submodule` would clone the entire repo into each path, nesting the files incorrectly. Symlinks point QMK directly to the right folder without duplication or nesting issues.

### Compile

```bash
# Corne Keyboard
qmk compile -kb crkbd -km rafael

# BM40HSRGB
qmk compile -kb kprepublic/bm40hsrgb -km Rafael
```

### Update keymaps

```bash
cd ../rafael-keymaps
git pull
```

That's it — the symlinks automatically reflect the changes.

### Update QMK firmware

```bash
cd qmk_firmware
git pull origin main
```

### Setup on another machine

```bash
# Clone both repos
git clone https://github.com/qmk/qmk_firmware.git
git clone https://github.com/rafaelameijeiras/rafael-keymaps.git

# Create symlinks
cd qmk_firmware
ln -s "$(pwd)/../rafael-keymaps/crkbd/rev1/keymaps/rafael" keyboards/crkbd/rev1/keymaps/rafael
ln -s "$(pwd)/../rafael-keymaps/bm40hsrgb/keymaps/Rafael" keyboards/kprepublic/bm40hsrgb/keymaps/Rafael
```

## Keyboards

### crkbd (Corne Keyboard, rev1)

- 3x6+3 split layout with OLED, RGB Matrix, tap dance
- 6 layers: QWERTY, Lower, Raise, Adjust, Num, Move
- Home row mods (GUI, ALT, SFT, CTL)
- Mouse keys

### kprepublic/bm40hsrgb

- 40% planck-style layout with RGB Matrix
- 9 layers: QWERTY, Colemak, Game, Lower, Raise, Move, Num, Shortcuts, Adjust
- Custom RGB indicators per layer
- OBS scene/toggle macros (F19-F24)
- Home row mods
