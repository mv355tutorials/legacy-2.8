<p align="center"><img src="splash.png" width="800" alt="Legacy 2.8 on an old laptop"></p>

# Legacy 2.8

The look and workflow of Blender 2.8+ for unsupported hardware. Runs on Windows XP-11.

**[Download v0.6 Pre-Alpha](../../releases)**

![Screenshot](screenshot.png)

This is a modified version of blender that is based on 2.74 but is made to look, feel, and work the closest to 2.8+ versions as possible.

The point is to have a modern blender interface running on older computers that may not support the latest operating systems or opengl versions, or for people who don't have the latest technology and are struggling to run the official versions of blender.

This version of blender was made to be tutorial-friendly, meaning that most tutorials for blender 2.8 - 3.6 should apply to this program as well.

> **This is a pre-alpha.** It can crash, so save often and keep copies of your work.

## Interesting Features

- **2.8 UI** - Has a UI that is easy to adapt to, closely mimics the Blender 2.8 UI
- **Light OpenGL2.1 Renderer** - Good for retro 3d artstyles and fast performance.
- **Potato Mode** - Allows you to turn down the resolution of the viewport renderer to speed up performance. Effective if you have extremely low end hardware.
- **.blend Forwards Compatibility** - Can open .blend files up to v4.2. Expect spottier support for newer versions. Geometry Nodes are NOT supported. Use "Save As" or "CTRL + SHIFT + S" to keep your original file, because saving over it loses the features that v2.74 does not support.
- **Collections** - Collections and the newer Outliner
- **Modern Shaders** - Principled BSDF and other BSDF nodes. Native in Cycles and approximated in Blender Render
- **Color Presets** Filmic and AgX colors
- **Original Features** - The Blender Game Engine and Blender Render are still here

## What is not here

Eevee, Geometry Nodes, the new Grease Pencil, the asset browser, and add-ons made for 2.8+.
If your computer runs the current Blender well, use [the official one](https://www.blender.org).

## Known problems

- Some right-click menus are still missing, for example in the node editor, the text editor and Pose Mode.
- Material Preview can be slow on very old graphics cards. Solid shading is the fastest.
- Using the 8 built-in HDRIs in Material Preview are very buggy at the moment.

## Minimum System Requirements

| | |
|---|---|
| Windows | XP SP3, 32-bit |
| Processor | with SSE2 (Pentium 4 HT @ 3.06 GHz, Athlon 64 3000+ @ 1.8 GHz) |
| Memory | 1 GB |
| Graphics | OpenGL 1.4, with the driver of the maker |

## Recommended System Requirements

| | |
|---|---|
| Windows | Vista SP2 or newer, 32-bit or 64-bit |
| Processor | with SSE2 (Core 2 Duo, Phenom II X2 or newer) |
| Memory | 2 GB or more |
| Graphics | OpenGL 2.1+, with the driver of the maker |

## How to start

1. Download the file that ends with `-win32.zip` from [Releases](../../releases).
2. Extract it, for example to `C:\Legacy28` (not to Program Files).
3. Start `blender.exe`. There is no installer.

Windows may warn about an unknown publisher, because the program is not signed.
`SHA256.txt` has the checksums of the files.

## Found a problem?

Open an [issue](../../issues) with what you did, your Windows version, processor, memory and graphics card.

## Source code and license

GNU GPL. The complete source code is the `-source.zip` in [Releases](../../releases), with `BUILDING.txt` in it.

This project is not made, supported or endorsed by the Blender Foundation. "Blender" is their trademark.
Credits are in `CREDITS.txt`.
