# Distribution Launcher Icons

This directory contains launcher icons for popular Arch-based Linux distributions.

## Available Icons

- `arch.png` - Arch Linux (1.7K)
- `artix.png` - Artix Linux (4.5K)
- `cachyos.png` - CachyOS (2.9K)
- `endeavouros.png` - EndeavourOS (12K)
- `manjaro.png` - Manjaro Linux (46K)
- `rebornos.png` - RebornOS (5.3K)

## Adding Your Own Icons

To add an icon for your distribution:

1. Create a 64x64 PNG file
2. Name it using the `LOGO=` value from your `/etc/os-release` file (lowercase)
   - Example: If `/etc/os-release` contains `LOGO=garuda`, name your icon `garuda.png`
   - If there's no `LOGO=` field, use the `ID=` field instead
3. Place it in this directory (`~/.config/waybar/icons/`)
4. The `get-launcher-icon.sh` script will automatically detect and use it

## Icon Requirements

- Format: PNG
- Size: 64x64 pixels recommended
- Naming: `{distro-name}.png` (lowercase)
- Transparency: Supported

## Sources

Icons are sourced from official distribution repositories and websites:
- Arch Linux: https://archlinux.org
- CachyOS: User-provided
- EndeavourOS: https://github.com/endeavouros-team/artwork-images-logo
- Manjaro: https://manjaro.org

All icons remain property of their respective distributions.
