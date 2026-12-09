# YSMediaCore

\<p align="center">   \<strong>Browse. Preview. Import.\</strong>   \<br>   A smarter media browsing experience for Adobe After Effects. \</p>

\<p align="center">   \<img src="https\://imhow g.shields.io/badge/Adobe-After%20Effects-9999FF?style=for-the-badge&logo=adobeaftereffects&logoColor=white" alt="After Effects">   \<img src="[https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue?style=for-the-badge](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue?style=for-the-badge)" alt="Platforms">   \<img src="[https://img.shields.io/badge/Extension-CEP-purple?style=for-the-badge](https://img.shields.io/badge/Extension-CEP-purple?style=for-the-badge)" alt="CEP Extension"> \</p>

---

## Overview

**YSMediaCore** is a media browser and preview extension built for Adobe After Effects.

It helps streamline your creative workflow by allowing you to browse folders, preview video and audio files, customize your workspace, and import media directly into After Effects — all from one convenient panel.

No more constantly switching between windows to find your assets.

## Features

### Media Browsing

- Navigate folders with Back and Forward controls.
- Use the clickable folder path to jump between directories.
- Quickly access common locations such as Desktop and Downloads.
- Select a folder to browse your media library.

### Media Preview

- Preview videos by moving your cursor across their thumbnails.
- Scrub through video previews without importing files.
- Preview audio directly inside the panel.
- Click audio files to play or pause playback.

### Quick Import

- Double-click a media tile to import it into the Project panel.
- Hold `Shift` and double-click to import media directly into the active composition.

### Appearance & Customization

- Choose from 7 built-in appearance presets.
- Automatically match the brightness setting of After Effects.
- Customize accent, background, panel and text colors.
- Adjust interface corner roundness.
- Use custom backgrounds, animated GIFs and looping videos.
- Control background dimming, blur, fit and positioning.
- Save and reuse your own appearance presets.

### Background Controls

- Drag backgrounds to reposition them.
- Resize backgrounds by pulling their corners or using the mouse wheel.
- Use Fill and Center controls.
- Adjust the top bar tint over background images.

### Animations & Effects

- Animated folder transitions.
- Customizable particle effects.
- Mouse-responsive particle movement.
- Adjustable particle speed and color.
- Hover zoom for media thumbnails.

### Personalization

- Adjust hover zoom between 100% and 200%.
- Enable or disable individual visual effects.
- Save settings automatically.
- Restore the original appearance using Reset All.

---

## Installation

### Windows

1. Download or clone this repository.
2. Open the downloaded folder.
3. Double-click `install-windows.bat`.
4. Wait for the installation to finish.
5. Restart Adobe After Effects.
6. Navigate to:

   `Window → Extensions → YSMediaCore`

### macOS

1. Download or clone this repository.

2. Open Terminal.

3. Navigate to the downloaded project folder.

4. Run:

   ```bash
   ./install-mac.sh
   ```

5. Restart Adobe After Effects.

6. Navigate to:

   `Window → Extensions → YSMediaCore`

---

## Usage Guide

| Action               | Function                       |
| -------------------- | ------------------------------ |
| Back                 | Return to the previous folder  |
| Forward              | Navigate to the next folder    |
| Click folder path    | Navigate to a parent folder    |
| Select folder        | Browse its contents            |
| Hover over video     | Scrub through the preview      |
| Hover over audio     | Preview the audio timeline     |
| Click audio          | Play / Pause                   |
| Double-click media   | Import into Project panel      |
| Shift + Double-click | Import into active composition |

### Settings

Click **Settings** in the panel header to access customization options.

You can change the appearance, background, animations, particle effects and hover zoom.

### Folder Animations

When navigating folders, media tiles animate into view:

- Opening a folder: tiles slide in from the left.
- Going Back or Up: tiles slide in from the right.

Animation speed can be adjusted or disabled in Settings.

### Particle Effects

Enable the particle overlay to add subtle movement to your workspace.

Available controls:

- Enable / Disable particles.
- Adjust speed from 0–300.
- Customize particle color.
- Reset particle color to follow the theme accent.

**Platform behavior:**

- Windows: Particles can follow the mouse outside the panel using a small PowerShell helper.
- macOS: Mouse interaction works inside the panel.

### Hover Zoom

Media tiles enlarge when hovered over and return to their original size when the cursor leaves.

Adjust the zoom amount from 100% to 200%, or disable it completely.

---

## Customization

YSMediaCore includes several options for creating a personalized workspace.

| Customization      | Description                        |
| ------------------ | ---------------------------------- |
| Appearance Presets | Choose from 7 built-in styles      |
| Accent Color       | Customize interface highlights     |
| Background Color   | Change the background              |
| Panel Color        | Customize panel appearance         |
| Text Color         | Adjust text appearance             |
| Corner Roundness   | Control interface shape            |
| Background Media   | Use images, GIFs or looping videos |
| Background Blur    | Adjust background blur             |
| Background Dim     | Control background brightness      |
| My Presets         | Save and reuse custom appearances  |

### Saving Custom Presets

1. Open Settings.
2. Customize the appearance.
3. Navigate to **My Presets**.
4. Enter a preset name.
5. Click Save.

Saved presets can be applied or deleted whenever needed.

---

## Settings Storage

YSMediaCore automatically saves your preferences.

Settings are stored outside the extension directory so they remain available even when the CEP cache is cleared.

**Windows**

```text
%APPDATA%\YSMediaCore\settings.json
```

**macOS**

```text
~/Library/Application Support/YSMediaCore
```

Use **Reset All** inside Settings to restore the original appearance.

---

## Troubleshooting

### Video previews are not displaying

If a video tile displays a camera icon instead of a preview, the built-in browser may not support that video's codec.

The video can still be imported into After Effects normally.

### Extension is not appearing

- Make sure the installation script completed successfully.
- Restart After Effects.
- Check that the extension is installed correctly.
- Open the Extensions menu again.

### Settings are not resetting with the CEP cache

Settings are stored separately in the YSMediaCore application support directory. Clearing the CEP cache does not automatically reset them.

---

## Uninstallation

### Windows

Run:

```text
uninstall-windows.bat
```

### macOS

Run:

```bash
./uninstall-mac.sh
```

---

## Project Structure

```text
YSMediaCore/
│
├── CSXS/                  # CEP extension configuration
├── assets/                # Supporting assets
├── css/                   # Stylesheets
├── icons/                 # Interface icons
├── js/                    # JavaScript functionality
├── jsx/                   # After Effects scripting
│
├── index.html             # Main extension interface
│
├── install-windows.bat    # Windows installer
├── install-mac.sh         # macOS installer
│
├── uninstall-windows.bat  # Windows uninstaller
├── uninstall-mac.sh       # macOS uninstaller
│
└── README.md              # Project documentation
```

---

## Contributing

Suggestions, improvements and bug reports are welcome.

If you encounter an issue or have an idea that could improve YSMediaCore, feel free to open an issue in this repository.

---

## Author

**Developed by [PGxMiku](https://github.com/pg020)**

---

\<p align="center">   \<strong>YSMediaCore\</strong>   \<br>   \<sub>Make your creative workflow smoother.\</sub> \</p>
