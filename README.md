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
```

The directory structure mirrors the QMK firmware tree so it can be used as a git submodule.

## Usage

### Setup (first time on a machine)

```bash
# Clone QMK firmware
git clone https://github.com/qmk/qmk_firmware.git
cd qmk_firmware

# Add keymap as submodule
git submodule add https://github.com/rafaelameijeiras/rafael-keymaps.git keyboards/crkbd/rev1/keymaps/rafael

# Initialize submodule
git submodule update --init --recursive
```

### Compile

```bash
qmk compile -kb crkbd -km rafael
```

The firmware will be generated at `.build/crkbd_rev1_rafael.hex`.

### Update keymap

```bash
cd keyboards/crkbd/rev1/keymaps/rafael
git pull
cd ../../../../../
git add keyboards/crkbd/rev1/keymaps/rafael
git commit -m "update rafael keymap"
```

### Update QMK firmware

```bash
# Update main QMK repo
git pull origin main

# Rebase submodule onto new QMK base
cd keyboards/crkbd/rev1/keymaps/rafael
git pull
cd ../../../../../
git add keyboards/crkbd/rev1/keymaps/rafael
git commit -m "update qmk + keymap"
```

### Clone with keymap (another machine)

```bash
git clone --recurse-submodules https://github.com/qmk/qmk_firmware.git
```

Or if you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Keyboards

- **crkbd** (Corne Keyboard, rev1) — 3x6+3 split layout with OLED, RGB Matrix, tap dance

## Features

- 6 layers: QWERTY, Lower, Raise, Adjust, Num, Move
- RGB Matrix with custom animations
- OLED display with layer/mod indicators
- Tap dance (Shift/Capslock, Alt)
- Mouse keys
- Home row mods (GUI, ALT, SFT, CTL)
