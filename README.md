<p align="center"><img src="splash.png" width="800" alt="Legacy 2.8 on an old laptop"></p>

# Legacy 2.8

The look and workflow of Blender 2.8+, for the computer you already have. Runs on Windows XP and up.

**[Download v0.6 Pre-Alpha](../../releases)**

![Screenshot](screenshot.png)

Legacy 2.8 is a modified version of Blender 2.74. It is for people with older computers, who like the modern
interface and don't need the newest features.

> **This is a pre-alpha.** It can crash, so save often and keep copies of your work.

## What you get

- The modern layout: workspace tabs, toolbar, dark theme, icons and shortcuts
- Move, rotate and scale gizmos, and a navigation gizmo
- Collections and the newer Outliner
- Principled BSDF in Cycles and in Blender Render
- Material Preview with 8 built-in HDRIs
- Filmic and AgX colors
- Opens files from Blender 2.79 to 4.x, and tells you what it could not convert
- The Blender Game Engine and Blender Render are still here

## What is not here

Eevee, Geometry Nodes, the new Grease Pencil, the asset browser, and add-ons made for 2.8+.
If your computer runs the current Blender well, use [the official one](https://www.blender.org).

## Known problems

- Some right-click menus are still missing, for example in the node editor, the text editor and Pose Mode.
- Material Preview can be slow on very old graphics cards. Solid shading is the fastest.

## What it needs

| | |
|---|---|
| Windows | XP SP3 or newer, 32-bit or 64-bit |
| Processor | with SSE2 (Pentium 4, Athlon 64 or newer) |
| Memory | 1 GB, better 2 GB or more |
| Graphics | OpenGL, with the driver of the maker |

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
