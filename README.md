# VBXE Paint

A 320×240, 256-colour paint program for the Atari 8-bit with the VBXE video upgrade. It loads and saves standard .GIF files.

**Version 1.3.1** · AI-coded (Claude Opus 5.5)

## Features

- **Real GIF files**: loads GIF87a and GIF89a pictures and saves GIFs that open on a PC
- **256 colours on screen at 320×240**: pen, line, boxes, ovals, flood fill, spray, custom brushes, zoom and up to 3 undo steps (Ctrl+Z / Ctrl+Y)
- **Palette editor**: blend, copy, swap and sort colours; load and save .ACT palettes
- **Colour cycling**: animate parts of a picture by cycling palette ranges, saved inside the GIF
- **Symmetry drawing**: mirror left/right, top/bottom or four ways
- **Text tool**: type on your picture in any standard Atari .FNT font, at several sizes
- **Joystick, mouse or tablet**: an ordinary joystick, ST or Amiga mouse, Atari Touch Tablet (CX-77) or KoalaPad; tool buttons and tooltips
- **Help on screen**: a contents page of "how to" topics and a key list, from a plain-text help file you can edit
- **Your choice of DOS**: runs under MyDOS or SpartaDOS X, with full sub-folder support

## What's new in 1.3.1

- Fixed crashes when opening help or the file list under SpartaDOS X set to keep its code in extended memory (`USE BANKED`)
- After a picture loads, the swatch bar shows the colours it uses most (colour 0 stays first)
- The number keys 1–9 pick the drive in the file list (in emulators, Shift+number could pick the wrong drive)
- The palette editor shows `---` when no animation range is set
- The blank lines above the picture stay black (seen in overscan mode)

## What's new in 1.3

- Joystick support, now the default pointer: fire draws, Shift+fire right-clicks, holding fire moves one pixel at a time for careful drawing, and a short tap moves exactly one pixel

## What's new in 1.2

- Atari Touch Tablet (CX-77) and KoalaPad support: press M to pick; on the Touch Tablet the stylus button draws, the right button right-clicks and the left button undoes
- The help and the manual cover the tablets

## What's new in 1.1

- An animated title screen
- New help: a contents page and eleven plain-language "how to" topics (VBXPAINT.HLP)
- The crosshair no longer flickers or disappears while you draw
- Fixed garbled pictures when a GIF was loaded from the SpartaDOS X command line

## Requirements

- Atari 8-bit (XL/XE) with VBXE
- A joystick, Atari ST or Amiga mouse, Atari Touch Tablet or KoalaPad
- MyDOS or SpartaDOS X

## Files

| File | What it is |
| --- | --- |
| `VBXPAINT.XEX` | The program |
| `VBXPAINT.HLP` | The help pages (keep it next to the program) |
| `VBXPAINT_MYDOS.atr` | 360K MyDOS disk with the program, help file, manual, fonts and sample pictures (not bootable: boot your DOS, then use it as a data disk) |
| `VBXPAINT_SDX.atr` | The same disk in SpartaDOS format |
| `VBXE Paint User Manual.pdf` | Full user manual |
| `FONTS/` | 8 fonts for the text tool |
| `SAMPLES/` | 5 sample pictures, three with colour cycling |
| `CREDITS.txt` | Where the fonts and pictures come from, and their licences |

## How it was made

I designed VBXE Paint, wrote the requirements and tested every build in the Altirra emulator. The code was written by Claude Opus 5.5, an AI model from Anthropic.

The included fonts and pictures are public domain or CC0; see `CREDITS.txt`.

## Feedback

Feature requests are welcome as an issue here.

More of my Atari projects: https://atari8guy.wordpress.com
