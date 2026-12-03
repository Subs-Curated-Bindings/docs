# Joystick Gremlin Installation

Joystick Gremlin maps your physical devices to virtual vJoy outputs for Star Citizen.

!!! note
    This page only covers installation. For profile loading, activation order, and exact configuration rules, use [Software Configuration](../software-configuration.md){ data-preview }.

## Prerequisites

- [vJoy Installation](vjoy-installation.md){ data-preview }
- [HIDHide Installation](hidhide-installation.md){ data-preview }

## Install Steps

1. **Uninstall or delete any older Joystick Gremlin first** (and any stray extracted copies in your Downloads folder). A leftover install *will* bite you later — see the warning below. The latest release, **R16.2**, loads every current profile; your stick's page lists the minimum version it needs.
2. Download Joystick Gremlin from the official release source.
3. Install and launch Joystick Gremlin.
4. Allow any Windows security prompts if shown.
5. Set JG to always run as administrator — without it, keyboard macros and mouse features don't reach Star Citizen. See [Always run Joystick Gremlin as administrator](../software-configuration.md#joystick-gremlin-configuration){ data-preview }.

!!! warning "Two JG installs = invisible sticks later"
    HIDHide's allow-list points at a specific `joystick_gremlin.exe` path. If an old install is still around, it's easy to end up with HIDHide allowing the *old* exe while you run the *new* one — then the moment Device Hiding turns on, your sticks vanish from Joystick Gremlin itself. If you ever upgrade or move JG, re-add the new `.exe` in HIDHide's Applications tab. (Not sure which one is running? Right-click JG's taskbar icon — it shows the `.exe` location.)

!!! warning "Going back to an older JG after R16"
    All Joystick Gremlin versions share one settings file, and R14/R15 can't read what R16 saves in it — they crash on start with `Invalid PropertyType in lookup` or `KeyError: 'dict'`. Before going back, close JG and rename `%USERPROFILE%\Joystick Gremlin\configuration.json` to `configuration.json.bak`. See [the FAQ entry](../../faq/enhanced-bindings-faq.md#i-went-back-to-an-older-joystick-gremlin-and-it-crashes-on-start){ data-preview }.

## Verify Installation

- Launch Joystick Gremlin and confirm it opens successfully
- Confirm no immediate startup errors
- Continue to [Software Configuration](../software-configuration.md){ data-preview } before attempting final in-game validation

## Video Guide (Optional)

If you prefer a walkthrough format, you can follow the Joystick Gremlin setup video:

[![Joystick Gremlin Install Video](https://img.youtube.com/vi/mc-ozIogrpI/maxresdefault.jpg)](https://www.youtube.com/watch?v=mc-ozIogrpI)

!!! warning
    This video demonstrates the process on VKB NXT EVO hardware, but the installation flow is similar for other supported devices.