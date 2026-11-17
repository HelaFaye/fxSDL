# fxSDL

SDL on the Casio fx-CG50, so programs written for SDL port with less change.

Status: planned; nothing is implemented yet.

## Why

Project Picori (The Minish Cap, HelaFaye/tmc) and many small games and demos
are written against SDL. A shared SDL layer on gint means each port replaces
less of its platform code.

## Scope, in order

1. **A small SDL3-compatible subset on gint**, enough for single-window games:
   - video: one window the size of the screen (396x224), an RGB565 surface
     and a minimal renderer (copy and scaled copy), presented with gint's
     `dupdate`;
   - events: the keyboard mapped to SDL scancodes and keycodes, and quit
     from MENU;
   - timers: `SDL_GetTicks`, `SDL_Delay` and performance counters from gint
     timers;
   - files: `SDL_IOStream` over storage memory, and over the ESP32 SD card
     through [fxLauncher](https://github.com/HelaFaye/fxLauncher)'s link
     library;
   - audio: no speaker on the calculator; audio streams go to the ESP32
     through the launcher, or are silent without it.
2. **Then decide** whether to grow the subset or to build upstream SDL 3
   (zlib license) with a gint video, events and timer backend. Upstream SDL
   expects threads and an allocator the calculator does not have, so the
   subset comes first.

There is no FPU: the layer uses integer arithmetic wherever SDL allows it.
