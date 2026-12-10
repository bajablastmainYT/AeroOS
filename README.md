# AeroOS

AeroOS is an independent 64-bit desktop operating system built from a freestanding C kernel. It boots with Limine and draws its own desktop using framebuffer graphics. It does not use the Linux or Windows kernel.

> **Status:** Early development. AeroOS is a prototype, not a replacement for a general-purpose operating system.

## Features

- UEFI boot on x86-64
- Graphical desktop with a Windows 7 Aero-inspired theme
- Start menu with app search
- Mouse and keyboard input
- Movable application windows
- First-run setup for display name and wallpaper theme
- Password-free lock screen
- Built-in apps including Calculator, File Manager, Settings, Notepad, Paint, Calendar, Stopwatch, and Web Browser
- Games including Tic-Tac-Toe, Memory Match, Penguin Clicker, Dice Roller, Reaction Game, and Coin Flip
- Basic VirtualBox PCnet networking and HTTP browsing

## Current limitations

AeroOS is still being built. Its File Manager is not yet a general-purpose filesystem, and the Web Browser supports basic HTTP pages rather than modern HTTPS websites. USB storage and music playback are not implemented yet. Saved settings and notes depend on the supported AeroOS disk-storage setup.

## Running in VirtualBox

Create a 64-bit virtual machine and enable EFI. Attach the AeroOS ISO as its optical disk. For networking, configure Adapter 1 as **PCnet-FAST III** with **NAT**.

AeroOS is developed for VirtualBox, but the ISO should be treated as experimental. Back up important VM data before trying development builds.

## Building

The build requires Clang, Zig, Python 3, and the Python packages listed in `requirements.txt`.

```sh
python3 -m pip install -r requirements.txt
make
