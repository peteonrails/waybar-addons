# Waybar Add-ons

A collection of custom scripts and widgets for [Waybar](https://github.com/Alexays/Waybar), designed to extend functionality for Sway, Hyprland, and other Wayland compositors.

## What's Included

**Configuration Files:**
- `config.jsonc.example` - Complete Waybar configuration with all widgets
- `style.css` - Clean dark theme stylesheet for Waybar
- `nwg-drawer/drawer.css` - Matching stylesheet for nwg-drawer application launcher

**Scripts:**
- `tempestwx.sh` - Tempest Weather System integration
- `hyprworkstyle.py` - Dynamic workspace icons for Hyprland
- `get-launcher-icon.sh` - Auto-detect distribution and return launcher icon
- `checkupdates.sh` - Arch package update notifier
- `dnd.sh` - Do Not Disturb toggle for Mako
- `sunset.sh` - Blue light filter controller (wlsunset)
- `geoip.sh` - Geolocation helper for sunset.sh
- `power_menu.sh` - Interactive power menu
- `sworkstyle-config.toml.example` - Icon configuration for hyprworkstyle

**Distribution Launcher Icons:**
- Icons for Arch, CachyOS, EndeavourOS, Manjaro, Artix, and RebornOS
- Auto-detection based on `/etc/os-release`
- Easy to add custom distribution icons

## Available Add-ons

### tempestwx.sh - Tempest Weather Widget

Display real-time weather data from your [Tempest Weather System](https://tempestwx.com) directly in Waybar.

**Features:**
- Real-time temperature display in Fahrenheit
- Weather condition icons (☀️ ⛅ 🌧️ ❄️ etc.)
- Tooltip with detailed conditions
- Direct link to your Tempest station on click
- Updates every hour (configurable)

**Requirements:**
- `curl` - for API requests
- `jq` - for JSON parsing
- A Tempest Weather Station and API token

**Installation:**

1. Copy the script to your Waybar scripts directory:
   ```bash
   mkdir -p ~/.config/waybar/scripts
   cp scripts/tempestwx.sh ~/.config/waybar/scripts/
   chmod +x ~/.config/waybar/scripts/tempestwx.sh
   ```

2. Get your Tempest credentials:
   - **Station ID**: Go to https://tempestwx.com and view your station. The ID is in the URL: `https://tempestwx.com/station/YOUR_ID/`
   - **API Token**: Go to https://tempestwx.com/settings/tokens and create a new token

3. Edit the script and update the configuration:
   ```bash
   nano ~/.config/waybar/scripts/tempestwx.sh
   ```

   Replace `YOUR_STATION_ID` and `YOUR_API_TOKEN` with your actual values.

4. Add to your Waybar config (`~/.config/waybar/config.jsonc`):
   ```json
   "modules-right": [
       "custom/weather",
       // ... other modules
   ],

   "custom/weather": {
       "format": "{}",
       "tooltip": true,
       "interval": 3600,
       "exec": "~/.config/waybar/scripts/tempestwx.sh",
       "return-type": "json",
       "on-click": "xdg-open \"https://tempestwx.com/station/YOUR_STATION_ID/\"",
       "on-click-right": "waybar-signal weather",
       "signal": 16
   }
   ```

5. Restart Waybar:
   ```bash
   killall waybar && waybar &
   ```

---

### hyprworkstyle.py - Dynamic Workspace Icons for Hyprland

Automatically rename Hyprland workspaces based on running applications, similar to [sworkstyle](https://github.com/Lyr-7D1h/sworkstyle) for Sway. Shows application icons in your Waybar workspace widget.

**Features:**
- Dynamically updates workspace names with application icons
- Compatible with existing sworkstyle configurations
- Real-time updates via Hyprland event socket
- Configurable icon mappings with regex support
- Perfect for users migrating from Sway to Hyprland

**Requirements:**
- Python 3
- `socat` - for listening to Hyprland events
- `hyprctl` - included with Hyprland

**Installation:**

1. Copy the script to your Waybar scripts directory:
   ```bash
   mkdir -p ~/.config/waybar/scripts
   cp scripts/hyprworkstyle.py ~/.config/waybar/scripts/
   chmod +x ~/.config/waybar/scripts/hyprworkstyle.py
   ```

2. Set up your icon configuration (choose one option):

   **Option A - Use existing sworkstyle config (if migrating from Sway):**

   If you already have a sworkstyle configuration at `~/.config/sworkstyle/config.toml`, hyprworkstyle will automatically use it! No additional setup needed.

   **Option B - Create new configuration:**
   ```bash
   mkdir -p ~/.config/sworkstyle
   cp scripts/sworkstyle-config.toml.example ~/.config/sworkstyle/config.toml
   nano ~/.config/sworkstyle/config.toml
   ```

   Customize the `[matching]` section with your preferred application icons.

3. Add to your Hyprland config (`~/.config/hypr/hyprland.conf`):
   ```bash
   exec-once = ~/.config/waybar/scripts/hyprworkstyle.py
   ```

4. Ensure your Waybar config has the workspace module enabled:
   ```json
   "hyprland/workspaces": {
       "format": "{name}",
       "on-click": "activate",
       "all-outputs": true,
       "show-special": false,
       "sort-by-number": true
   }
   ```

5. Reload Hyprland or run the script:
   ```bash
   ~/.config/waybar/scripts/hyprworkstyle.py &
   ```

**Note:** This script is inspired by and compatible with [sworkstyle](https://github.com/Lyr-7D1h/sworkstyle), making it easy to maintain consistent workspace styling when using both Sway and Hyprland.

---

### checkupdates.sh - Arch Package Update Notifier

Display available system updates for Arch-based distributions in Waybar.

**Features:**
- Shows count of available updates
- Tooltip with package names
- Click to launch update manager (supports pacseek, topgrade, pamac-manager, or pacman)
- Works with Arch, Manjaro, and other Arch-based distributions

**Requirements:**
- `checkupdates` (from `pacman-contrib` package)
- `pamac` (for Manjaro systems)
- Optional: `pacseek`, `topgrade`, or `pamac-manager` for upgrade functionality

**Installation:**
```bash
mkdir -p ~/.config/waybar/scripts
cp scripts/checkupdates.sh ~/.config/waybar/scripts/
chmod +x ~/.config/waybar/scripts/checkupdates.sh
```

Add to Waybar config:
```json
"custom/pacman": {
    "format": "󰀼 {}",
    "interval": 3600,
    "return-type": "json",
    "exec-if": "~/.config/waybar/scripts/checkupdates.sh check",
    "exec": "~/.config/waybar/scripts/checkupdates.sh status",
    "on-click": "~/.config/waybar/scripts/checkupdates.sh upgrade",
    "on-click-middle": "waybar-signal pacman",
    "signal": 14
}
```

---

### dnd.sh - Do Not Disturb Toggle

Toggle Do Not Disturb mode for the Mako notification daemon.

**Features:**
- Toggle DND mode with one click
- Visual indicator in Waybar
- Integrates with Mako notification daemon

**Requirements:**
- `mako` - Wayland notification daemon
- `makoctl` - Mako control utility (included with mako)

**Installation:**
```bash
mkdir -p ~/.config/waybar/scripts
cp scripts/dnd.sh ~/.config/waybar/scripts/
chmod +x ~/.config/waybar/scripts/dnd.sh
```

Add to Waybar config:
```json
"custom/dnd": {
    "interval": "once",
    "return-type": "json",
    "format": "{} {icon} ",
    "format-icons": {
        "default": "󰚢",
        "dnd": "󰚣"
    },
    "on-click": "~/.config/waybar/scripts/dnd.sh toggle; waybar-signal dnd",
    "on-click-right": "~/.config/waybar/scripts/dnd.sh restore",
    "exec": "~/.config/waybar/scripts/dnd.sh status",
    "signal": 11
}
```

---

### sunset.sh - Blue Light Filter Controller

Control wlsunset (blue light filter) with automatic location detection or manual configuration.

**Features:**
- Automatically adjusts screen color temperature based on time of day
- Location-based sunrise/sunset calculation
- Fallback to manual sunrise/sunset times
- Integrates with geoip.sh for automatic location detection

**Requirements:**
- `wlsunset` - Wayland blue light filter
- `curl` and `jq` - for geolocation (if using automatic location)
- `geoip.sh` - included in this repository

**Installation:**
1. Copy both scripts:
   ```bash
   mkdir -p ~/.config/waybar/scripts
   cp scripts/sunset.sh ~/.config/waybar/scripts/
   cp scripts/geoip.sh ~/.config/waybar/scripts/
   chmod +x ~/.config/waybar/scripts/sunset.sh
   chmod +x ~/.config/waybar/scripts/geoip.sh
   ```

2. (Optional) Create config file at `~/.config/wlsunset/config`:
   ```bash
   mkdir -p ~/.config/wlsunset
   cat > ~/.config/wlsunset/config << 'EOF'
   temp_low="4000"
   temp_high="6500"
   duration="900"
   location="on"  # or "off" to use manual times
   # Manual times (if location="off"):
   sunrise="07:00"
   sunset="19:00"
   # Fallback coordinates (if geolocation fails):
   fallback_latitude="50.1"
   fallback_longitude="8.7"
   EOF
   ```

Add to Waybar config:
```json
"custom/sunset": {
    "interval": "once",
    "tooltip": true,
    "return-type": "json",
    "format": "{icon}",
    "format-icons": {
        "on": "󰌵",
        "off": "󰌶"
    },
    "exec": "~/.config/waybar/scripts/sunset.sh",
    "on-click": "~/.config/waybar/scripts/sunset.sh toggle",
    "exec-if": "~/.config/waybar/scripts/sunset.sh check",
    "signal": 6
}
```

---

### power_menu.sh - Power Menu

Interactive power menu for system power management with fuzzel.

**Features:**
- Lock screen
- Suspend system
- Log out of session
- Reboot (with optional UEFI firmware setup)
- Shutdown
- Confirmation prompts for destructive actions
- Works with both Sway and Hyprland

**Requirements:**
- `fuzzel` - Menu selector
- `swaylock-effects` OR `gtklock` - Screen locker
- `systemd` - For power management commands
- `hyprctl` (Hyprland) OR `swaymsg` (Sway) - For logout functionality

**Installation:**
```bash
mkdir -p ~/.config/waybar/scripts
cp scripts/power_menu.sh ~/.config/waybar/scripts/
chmod +x ~/.config/waybar/scripts/power_menu.sh
```

**Note:** Edit the script to configure your preferred screen locker (swaylock-effects or gtklock).

Add to Waybar config:
```json
"custom/power": {
    "format":"⏻",
    "on-click": "exec ~/.config/waybar/scripts/power_menu.sh",
    "tooltip": false
}
```

---

## Example Configuration

A complete Waybar configuration example is provided in `config.jsonc.example`, along with a matching stylesheet in `style.css`.

**Features:**
- Complete widget configuration for Hyprland
- Comprehensive dependencies list at the top of the config file
- Organized by widget category
- Comments explaining each module
- Clean, minimalist dark theme stylesheet

**Installation:**

1. Copy the configuration:
   ```bash
   cp config.jsonc.example ~/.config/waybar/config.jsonc
   ```

2. Copy the stylesheet:
   ```bash
   cp style.css ~/.config/waybar/style.css
   ```

3. Review and customize:
   ```bash
   # Review the dependencies list at the top of the config file
   # Edit paths and customize as needed
   nano ~/.config/waybar/config.jsonc
   # Customize colors and styling
   nano ~/.config/waybar/style.css
   ```

**Stylesheet Features:**
- Dark theme with customizable color variables
- JetBrainsMono Nerd Font (install `ttf-jetbrains-mono-nerd` or similar)
- Warning/critical state animations for CPU, memory, and battery
- Minimal padding and clean appearance
- Highlight color: `#685878`
- Base background: `#19191f`

**Note:** The configuration file includes a detailed dependencies section listing all required and optional packages for each widget to function properly.

---

## Distribution Launcher Icons

Automatically display your Linux distribution's logo as the launcher icon in Waybar.

**Features:**
- Auto-detects your distribution using the `LOGO` variable from `/etc/os-release`
- Includes icons for popular Arch-based distributions
- Fallback to Arch logo for unknown distributions
- Easy to add your own distribution icon
- Works across Sway, Hyprland, and other Wayland compositors

**Included Icons:**
- Arch Linux
- CachyOS
- EndeavourOS
- Manjaro
- Artix Linux
- RebornOS

**Installation:**

1. Copy the icons and script:
   ```bash
   mkdir -p ~/.config/waybar/icons ~/.config/waybar/scripts
   cp icons/*.png ~/.config/waybar/icons/
   cp scripts/get-launcher-icon.sh ~/.config/waybar/scripts/
   chmod +x ~/.config/waybar/scripts/get-launcher-icon.sh
   ```

2. Detect your distribution's icon:
   ```bash
   ~/.config/waybar/scripts/get-launcher-icon.sh
   ```
   This will output the path to your distribution's icon.

3. Update your Waybar config with the detected icon path:
   ```json
   "image#launcher": {
       "path": "/home/yourusername/.config/waybar/icons/youricon.png",
       "on-click": "exec nwg-drawer",
       "tooltip": false,
       "size": 36
   }
   ```
   Replace the path with the output from step 2.

4. Restart Waybar to see your distribution's icon

**Adding Your Own Icon:**

To add an icon for a different distribution:

1. Find or create a 64x64 PNG icon for your distribution
2. Name it `{logo}.png` where `{logo}` matches the `LOGO=` field in `/etc/os-release` (lowercase)
   - If your distribution doesn't have a `LOGO=` field, use the `ID=` field instead
3. Place it in `~/.config/waybar/icons/`
4. The script will automatically detect and use it

Example: For Garuda Linux (with `LOGO=garuda` in `/etc/os-release`), create `~/.config/waybar/icons/garuda.png`

**Quick Setup:**

For quick setup, you can use the detection script to find your icon and manually set it:
```bash
# Find your distribution's icon
~/.config/waybar/scripts/get-launcher-icon.sh

# Example output: /home/pete/.config/waybar/icons/cachyos.png
# Then set this path in your waybar config
```

**Note:** Waybar's `image` module requires a static file path and doesn't support dynamic execution. The `get-launcher-icon.sh` script is provided as a helper to identify which icon to use, but you'll need to manually set the path in your config.

---

## nwg-drawer Configuration

A matching stylesheet for [nwg-drawer](https://github.com/nwg-piotr/nwg-drawer) is included to provide a cohesive look with the Waybar theme.

**Features:**
- Matches Waybar color scheme (dark theme with `#685878` highlight)
- Smooth transitions and hover effects
- Polished search entry with focus states
- Better spacing and padding
- Rounded corners and subtle borders
- Active and hover states for buttons

**Installation:**
```bash
mkdir -p ~/.config/nwg-drawer
cp nwg-drawer/drawer.css ~/.config/nwg-drawer/drawer.css
```

**Customization:**
The stylesheet uses the same color variables as the Waybar theme:
- Background: `rgba(25, 25, 31, 0.95)` - matches Waybar base1
- Highlight: `#685878` - matches Waybar highlight color
- Text: `#e3e3ea` - matches Waybar text color

Edit the file to customize colors, spacing, or add your own styling.

---

## Contributing

Contributions are welcome! If you have created a useful Waybar widget or script, please:

1. Fork this repository
2. Add your script to the `scripts/` directory
3. Update this README with documentation for your add-on
4. Submit a pull request

## Compatibility

These scripts are designed for:
- Waybar (any recent version)
- Sway / Hyprland / other Wayland compositors
- Tested on Manjaro Sway and CachyOS

## License

MIT License - See [LICENSE](LICENSE) file for details.

## Acknowledgments

- Scripts `checkupdates.sh`, `dnd.sh`, `sunset.sh`, and `geoip.sh` are derived from [Manjaro Sway](https://github.com/manjaro-sway/manjaro-sway) (MIT License)
- Script `power_menu.sh` is derived from [EndeavorOS Sway](https://github.com/endeavouros-team/endeavouros-sway-config) (MIT License)
- Waybar configuration structure inspired by [Manjaro Sway](https://github.com/manjaro-sway)
- Tempest Weather API by [WeatherFlow](https://weatherflow.github.io/Tempest/)
- hyprworkstyle inspired by [sworkstyle](https://github.com/Lyr-7D1h/sworkstyle) by Lyr-7D1h
