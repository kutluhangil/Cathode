<div align="center">

<img src="docs/media/hero.svg" alt="Cathode — a CRT monitor running the POST screen, then the original desktop with a terminal and a FreeDOS window reading the floppy" width="100%">

<p>
  <a href="https://cathode-kappa.vercel.app"><img alt="Live demo" src="https://img.shields.io/badge/live%20demo-boot%20it%20up-ffb000?style=for-the-badge&labelColor=0b0806"></a>
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-App%20Router-ff6a00?style=for-the-badge&labelColor=0b0806">
  <img alt="v86" src="https://img.shields.io/badge/v86-WASM%20x86-7dffb2?style=for-the-badge&labelColor=0b0806">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-ffb000?style=for-the-badge&labelColor=0b0806">
</p>

<p><em>An original retro operating-system shell, with real legacy systems booting inside its windows.<br>
No account, no database, no analytics. Every byte of state stays on your machine.</em></p>

<a href="https://cathode-kappa.vercel.app"><img src="docs/screenshots/desktop.png" alt="The amber phosphor desktop with windows, dock and system bar" width="100%"></a>

</div>

<img src="docs/media/divider.svg" width="100%" alt="">

## What it is

Cathode is **not** a skin over someone else's OS. The boot sequence, desktop, window manager, dock and every built-in app are an original interface called *Obsidian Retrograde*: amber phosphor, CRT scanlines and a physical monitor bezel.

Underneath, real legacy systems boot on emulated hardware. **v86** runs a genuine x86 machine over WebAssembly, and **js-dos** runs classic DOS software. Both are sandboxed: no network and no access to the host.

<img src="docs/media/divider.svg" width="100%" alt="">

## What's inside

| | |
|---|---|
| **The shell** | Window manager with edge resize, half-screen snap and <kbd>Alt</kbd> <kbd>Tab</kbd>; a <kbd>⌘</kbd> <kbd>K</kbd> command palette; persistent desktop icons; dock, start menu and system bar; deep links like `?open=terminal,notepad`; drag and drop from your computer. |
| **The emulators** | KolibriOS and FreeDOS boot out of the box. Auto sleep and resume, several machines at once, a `/Floppy` folder that becomes a FAT12 disk, the DOOM shareware episode, and bring-your-own disk images or `.jsdos` bundles. |
| **The apps** | Terminal, Files, Notepad, Paint, Calculator, Media Player, Browser, Settings and mini games. |
| **The feel** | Four phosphor themes (amber, green, blue, white), a CRT stack of scanlines, vignette, grain and glow, and UI sounds synthesised in Web Audio with zero audio files. |
| **Your data** | Settings in `localStorage`, files in the browser's OPFS, and a one-click `.zip` backup of every file, emulator save and setting. Installable as an offline PWA. |

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/apps.png" alt="Built-in apps open side by side"></td>
    <td width="50%"><img src="docs/screenshots/paint.png" alt="The Paint app"></td>
  </tr>
  <tr>
    <td align="center"><code>apps</code> · terminal, files, notepad</td>
    <td align="center"><code>paint</code> · pixel canvas in phosphor</td>
  </tr>
</table>

<img src="docs/media/divider.svg" width="100%" alt="">

## How it works

```mermaid
flowchart LR
  B[Boot · CRT warm-up → POST → probes] --> D[Desktop]
  D --> WM[Window manager · zustand store]
  WM --> APPS[Built-in apps]
  WM --> EMU[Emulator window]
  EMU --> V86[v86 · WASM x86<br/>KolibriOS · FreeDOS]
  EMU --> JSDOS[js-dos · DOSBox-X]
  FS[OPFS · /Floppy] -- FAT12 bridge --> V86
  APPS --> FS
  SW[Serwist service worker] --> D
```

| Layer | Stack |
|---|---|
| App | Next.js · React · TypeScript · Tailwind CSS · Framer Motion |
| State | zustand, one store for every entry point |
| Emulation | v86 (WebAssembly), js-dos (DOSBox-X) |
| Offline | Serwist PWA shell |
| Tests | Playwright end-to-end suites |

<img src="docs/media/divider.svg" width="100%" alt="">

## Emulators that behave like apps

| Piece | Detail |
|---|---|
| **Sessions** | An emulator window can be put to sleep and resumed later; its state is saved locally and autosaved, so closing the tab does not lose the machine. |
| **Several at once** | More than one emulator can run side by side; with two or more open, a performance notice explains why things may slow down. |
| **The floppy bridge** | Files you drop in `/Floppy` (OPFS) are packed into a real 1.44 MB FAT12 image the guest mounts as `A:`, and read back the same way. |
| **Your own disks** | Bring disk images for v86 or `.jsdos` bundles for js-dos. |
| **Sandboxed** | Guests get no network and no access to the host. |

<img src="docs/media/divider.svg" width="100%" alt="">

## The browser app, kept safe

Cathode's Browser app fetches pages through its own `/api/proxy` route, and that route is the one place where user input meets the network, so it is defensive by design:

| Guard | Why |
|---|---|
| Resolve the host and refuse private ranges: loopback, `10/8`, `172.16/12`, `192.168/16`, link-local, CGNAT and their IPv6 equivalents (`::1`, `fc00::/7`, `fe80::/10`) | No server-side request forgery into the hosting network. |
| Re-check every redirect hop, at most 5 | A public URL cannot bounce to a private one. |
| 10 s timeout and a 5 MB body cap (413 above it) | A slow or huge page cannot tie up the function. |

<img src="docs/media/divider.svg" width="100%" alt="">

## Small things

A <kbd>⌘</kbd> <kbd>K</kbd> palette for everything, an <kbd>Alt</kbd> <kbd>Tab</kbd> window switcher, context menus on the desktop, a slow abstract screensaver that any input dismisses (and that respects reduced motion), a hidden Konami-code surprise, and an install hint for the PWA.

Twenty-two Playwright specs cover boot, the shell, window manipulation, files and the file system, the floppy bridge, emulation, autosave and sessions, backup, the browser proxy, mobile and accessibility.

<img src="docs/media/divider.svg" width="100%" alt="">

## Türkçe özet

**Cathode**, tarayıcıda çalışan, tamamen özgün tasarımlı bir retro işletim sistemi kabuğu. Boot ekranı, masaüstü, pencere yöneticisi, dock ve dahili uygulamalar (Terminal, Dosyalar, Not Defteri, Paint, Medya Oynatıcı) kendine ait amber fosfor arayüzüyle geliyor. Pencerelerin içinde v86 ile gerçek eski sistemler (KolibriOS, FreeDOS), js-dos ile DOS yazılımları açılıyor. Emülatörler internete bağlanamaz. Giriş, veritabanı ve analitik yok; her şey tarayıcında saklanıyor ve tek tıkla `.zip` yedeği alınabiliyor.

<img src="docs/media/divider.svg" width="100%" alt="">

## Development

```sh
npm install          # also fetches the emulator assets (scripts/setup-emu.mjs)
npm run dev          # http://localhost:3000
npm run build && npm start
npm run test:e2e     # Playwright
```

A `Dockerfile` and `deploy/` configs are included for self-hosting.

```
src/app/         routes and layout
src/components/  shell, windows, dock, apps, emulator host
src/lib/         file system, floppy bridge, sound engine, i18n
src/store/       window and settings stores
e2e/             Playwright specs
```

<div align="center">
<br>
<a href="https://github.com/kutluhangil"><img src="docs/media/signature.svg" width="100%" alt="Built by kutluhangil"></a>
<sub>Original interface · freely licensed guest software only · DOOM shareware served unmodified · the screens in the banner are illustrative.</sub>
</div>
