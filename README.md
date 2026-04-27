# Tesla Sounds & Wraps

Personal collection of custom lock sounds and wrap images for a Tesla Model Y (2025+ Standard).

---

## Directory Structure

```
/
├── lock-sounds/        # WAV files organised by category
│   ├── cartoons/       
│   ├── holidays/       
│   ├── movies/         
│   ├── others/         
│   ├── retro/          
│   └── video games/    
└── wraps/
    ├── template.png    # Official Model Y 2025+ base template
    └── custom/         # Custom wrap PNGs
```

---

## Lock Sounds

### How to use

1. Pick a `.wav` file from any category folder
2. Copy it to the root of your Tesla USB drive
3. Rename it exactly: **`LockChime.wav`**
4. Eject and plug the USB into the car
5. On the Tesla screen: **Toybox → Boombox → Lock Sound → USB**

### Requirements

| Requirement | Value |
|-------------|-------|
| Format | `.wav` |
| Max size | 1 MB |
| Filename | `LockChime.wav` (exact) |
| Location on USB | Root level (no subfolder) |

---

## Wraps

Custom wrap images for the Tesla Paint Shop (Model Y 2025+ Standard).

- **Template:** `wraps/template.png` — official base template from [teslamotors/custom-wraps](https://github.com/teslamotors/custom-wraps/tree/master/modely-2025-base)
- **Custom designs:** `wraps/custom/` — ready-to-use wraps

### How to use

1. Copy up to 10 PNG files from `wraps/custom/` onto your Tesla USB inside a folder named **`Wraps`**
2. Plug the USB into the car
3. On the Tesla screen: **Toybox → Paint Shop → Wraps tab**

### Requirements

| Requirement | Value |
|-------------|-------|
| Format | `.png` |
| Resolution | 512×512 to 1024×1024 px |
| Max size | 1 MB per file |
| Max files | 10 at a time |
| Folder on USB | `Wraps/` (root level) |
| Filename | Alphanumeric, underscores, dashes, spaces — max 30 chars |

### USB drive format

Must be one of: **exFAT**, **FAT32**, **MS-DOS FAT**, **ext3**, **ext4**
NTFS is not supported.
