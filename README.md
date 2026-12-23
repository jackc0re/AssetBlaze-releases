<p align="center">
  <img src="images/banner.png" alt="AssetBlaze: a fast, folder-native asset viewer for Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/jackc0re/AssetBlaze-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/jackc0re/AssetBlaze-releases?style=for-the-badge&color=EA9D34&labelColor=1A1A1D&label=download"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-EA9D34?style=for-the-badge&labelColor=1A1A1D">
  <a href="https://github.com/jackc0re/AssetBlaze-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/jackc0re/AssetBlaze-releases/total?style=for-the-badge&color=E9BF57&labelColor=1A1A1D"></a>
</p>

<p align="center">
  <b>Point it at any folder. Thumbnails appear right away. Press <kbd>Space</kbd> to look closer.</b><br>
  No library to import, no catalogue to maintain: your files stay exactly where they are.
</p>

---

<p align="center">
  <img src="images/grid.png" alt="The main window: folder tree, thumbnail grid and inspector" width="100%">
</p>

## ✨ Why AssetBlaze

AssetBlaze is a viewer for big folders of textures, references, renders, concept art and 3D models. It
starts in a blink, scrolls through thousands of files without stutter, and gets out of your way.

- **Folder-native.** Browse your drives like Explorer, with big thumbnails. Folders show as tiles, tabs
  keep several places open, and nothing gets copied or imported.
- **Fast.** Thumbnails are cached on your PC, so a folder you've seen once opens instantly, even with tens of
  thousands of files.
- **Reads what artists use.** PSD/PSB, EXR, HDR, DDS, TGA, TIFF, SVG, PDF, Affinity files, videos and
  3D models, next to the usual PNG, JPG, WebP and GIF.
- **Made for tablets too.** Pen-friendly gestures, middle-drag scrolling, and optional vim keys if that's
  your thing.

## 👀 A quick look with Space

<p align="center">
  <img src="images/preview.png" alt="Space preview showing a large image" width="100%">
</p>

Press <kbd>Space</kbd> on anything for a Quick Look–style preview that fills the window. Zoom and pan
images, play videos with sound, page through PDFs, and step to the next file with the arrow keys.

## 🎨 Scratchboard: collect, arrange, sketch

<p align="center">
  <img src="images/board.png" alt="Scratchboard with reference images, a label and pen sketches" width="100%">
</p>

An endless board for moodboards and reference sheets. Drag files from the grid, paste images from the
clipboard, add labels, group and arrange things, and **hold <kbd>D</kbd> to sketch** right over your
references, with pen pressure from a Wacom (WinTab) or Windows Ink tablet. Boards are a single
`.abboard` file you can save anywhere.

## 🌈 Palettes

<p align="center">
  <img src="images/palettes.png" alt="Palettes view with colour palettes taken from images" width="100%">
</p>

Pull a colour palette out of any image, tweak it, and let AssetBlaze sort your palettes by colour
harmony (analogous, complementary, triadic, one hue + neutrals…). Import and export `.ase`, `.gpl` and hex
swatch files.

## 🧊 3D models

<p align="center">
  <img src="images/3d.png" alt="The 3D viewer showing a model with materials" width="100%">
</p>

glTF/GLB, OBJ, FBX, STL, 3MF, PLY, 3DS, DAE (COLLADA), MagicaVoxel VOX, VRM avatars, DWG and DXF drawings (3D and flat), and point clouds (LAS/LAZ, E57, PCD, XYZ, PTS and PLY) get real thumbnails. Press <kbd>Enter</kbd> on a model to open it in the
built-in 3D viewer, with PBR materials (colour, normal, roughness and metal maps).

## 🧰 And the everyday stuff

| | |
|---|---|
| 📁 **Explorer-like file work** | Copy, move, rename, delete to the Recycle Bin, new folder, drag files onto a folder in the tree, undo with <kbd>Ctrl</kbd>+<kbd>Z</kbd>. |
| 🏷️ **Tags and search** | Folder names work as tags; add your own tags; search filters as you type. |
| 🎨 **Colour-coded folders** | Give important folders a colour in the tree and the grid. |
| 📋 **Paste and import** | Paste clipboard images straight into a folder, or import the images from a web page. |
| 🔁 **Convert** | Turn TGA and other formats into PNG with one click. |
| 🌙 **Midnight theme** | A calm dark UI with a choice of accent colours. |
| 💾 **Portable mode** | Run it from an external drive, with settings and thumbnails travelling along. |

## ⬇️ Download and install

Grab the newest version from the **[Releases page](https://github.com/jackc0re/AssetBlaze-releases/releases/latest)**:

| File | What it is |
|---|---|
| `AssetBlaze-Setup-x.y.z.exe` | **Installer** (recommended). Start menu entry, uninstaller, updates in place. |
| `AssetBlaze-x.y.z-windows.zip` | The same app as a zip: unpack anywhere and start `AssetBlaze.exe`. |
| `AssetBlaze-x.y.z-windows-portable.zip` | Portable mode: everything stays in a `data` folder next to the exe. |

> [!NOTE]
> AssetBlaze isn't code-signed yet, so on the first start Windows SmartScreen may say *"Windows protected
> your PC"*. Click **More info → Run anyway**. Managed work PCs can block unsigned apps entirely; ask your
> IT department if so.

**Needs:** Windows 10 or 11 (64-bit) and a graphics driver with Vulkan or DirectX 12.

## ⌨️ A few handy keys

| Key | Does |
|---|---|
| <kbd>Space</kbd> | Preview the selected file |
| <kbd>Enter</kbd> / double-click | Open a folder, or open the file in its default app (3D models open in the 3D viewer) |
| <kbd>Backspace</kbd> / <kbd>Alt</kbd>+<kbd>↑</kbd> | Go to the parent folder |
| <kbd>Ctrl</kbd>+<kbd>T</kbd> | New tab |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Search |
| <kbd>Tab</kbd> | Hide the side panels, grid only |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> | Scratchboard |
| Hold <kbd>D</kbd> + drag | Sketch on the scratchboard (right-drag erases) |

## 💬 Feedback

Found a bug or have an idea? [Open an issue](https://github.com/jackc0re/AssetBlaze-releases/issues).
This repository only hosts the downloads; the app itself is developed privately.

<p align="center"><sub>Made with 🔥 in Rust · Third-party licences are included in every download, in the <code>licenses</code> folder.<br>
Video support uses <a href="https://ffmpeg.org">FFmpeg</a> (LGPL 2.1); its exact source is attached to every release.</sub></p>
