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

The directory structure mirrors the QMK firmware tree so it can be used as a git submodule.

## Usage

### Setup (first time on a machine)

```bash
# Clone QMK firmware
git clone https://github.com/qmk/qmk_firmware.git
cd qmk_firmware

# Add keymaps as submodules
git submodule add https://github.com/rafaelameijeiras/rafael-keymaps.git keyboards/crkbd/rev1/keymaps/rafael
git submodule add https://github.com/rafaelameijeiras/rafael-keymaps.git keyboards/kprepublic/bm40hsrgb/keymaps/Rafael

# Initialize submodules
git submodule update --init --recursive
```

### Compile

```bash
# Corne Keyboard
qmk compile -kb crkbd -km rafael

# BM40HSRGB
qmk compile -kb kprepublic/bm40hsrgb -km Rafael
```

### Update keymaps

```bash
cd keyboards/crkbd/rev1/keymaps/rafael
git pull
cd ../../../../../

cd keyboards/kprepublic/bm40hsrgb/keymaps/Rafael
git pull
cd ../../../../../

git add keyboards/
git commit -m "update keymaps"
```

### Update QMK firmware

```bash
# Update main QMK repo
git pull origin main

# Rebase submodules onto new QMK base
git submodule update --remote --merge
git add keyboards/
git commit -m "update qmk + keymaps"
```

### Clone with keymaps (another machine)

```bash
git clone --recurse-submodules https://github.com/qmk/qmk_firmware.git
```

Or if you already cloned without submodules:

```bash
git submodule update --init --recursive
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
