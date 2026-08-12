# Icon Setup for Windows

If you want to customize or edit the application icons, update the icon name references in [this line of `project.hxp`](https://github.com/unrealsunnydev/ASTHE/blob/main/project.hxp#L236).

> [!TIP]
> For best results on Windows, supply a high-resolution base image (e.g., `512x512` or `1024x1024` PNG/SVG). Lime will automatically scale and generate the required multi-resolution `.ico` file during the build process.

---

## Supported Icon Resolutions

| Resolution (px) | Usage & Context |
| :---: | :--- |
| **16x16** | File Explorer (List/Details view), Window Titlebar, System Tray, Task Bar (smallest) |
| **24x24** | Legacy Toolbar size *(Ignored on Windows 10/11)* |
| **32x32** | Standard Desktop Icon, File Explorer (Small/Medium view), Task bar |
| **40x40** | High-DPI Display Scaling (125%) |
| **48x48** | File Explorer (Large view) |
| **64x64** | High-DPI Display Scaling (200%) |
| **96x96** | High-DPI Display Scaling (300%) |
| **128x128** | File Explorer (Extra Large view preview) |
| **256x256** | High-Resolution App Icon (Standard maximum for modern Windows `.ico` files) |
| **512x512** | Ultra-HD Asset Source |
| **768x768** | Ultra-HD Asset Source |