# Custom PS5 DualSense Overlay

## What's included
- `custom.css` — starter stylesheet using the supplied controller base and shell as layered backgrounds.
- `assets/` — your supplied PNG artwork.

## Important
The stylesheet is an initial artwork pass, not the finished calibrated overlay.
The supplied `PS5_White.css` file targets a 1200x700 layout and contains PS4-style positioning rules. The DualSense skin uses a different layout even though Gamepad Viewer uses the legacy `.ds4` class name internally.

After the repository is created and GitHub Pages is enabled:
1. Open the published `custom.css` URL to confirm it loads.
2. Use that URL in the Gamepad Viewer `editcss=` parameter.
3. Calibrate button, D-pad, trigger, and stick positions against the live DualSense preview.
4. Test all inputs before using the URL in OBS.

Keep `assets/` and `custom.css` in the same published folder so the relative image URLs resolve.
