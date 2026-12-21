# Mouse Wheel Tab Scroll 4 Chrome

Scroll through Chrome tabs with your mouse wheel while the pointer sits over the tab bar. If the Chrome window isn't active when you start scrolling there, the script activates it first, then switches tabs.

AutoHotkey v1 on Windows. Version 1.0.3, shown in the tray tip.

## How it works

`WheelUp` and `WheelDown` are global hotkeys. On each tick the script grabs the window under the pointer and its class, then decides:

- Pointer over the tab bar, roughly the top 80 px of the screen, on Chrome (`Chrome_WidgetWin*`), Firefox (`MozillaWindowClass`), or the desktop (`Progman`): the window activates if needed, and the wheel sends `Ctrl+PgUp` or `Ctrl+PgDn` to switch tabs.
- Anywhere else: the wheel passes through unchanged, so pages scroll normally.

The script installs only the mouse hook, runs as a single instance, and tolerates fast wheel users without warning dialogs.

## Install

1. Install AutoHotkey v1.
2. Double-click `MouseWheelTabScroll4Chrome.ahk`, or put a shortcut to it in `shell:startup`.

Stop it from the tray menu.
