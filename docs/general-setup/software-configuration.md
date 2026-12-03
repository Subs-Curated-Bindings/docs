# Software Configuration

If your software is already installed, start here. This page provides the exact settings for each program used with curated binds.

!!! note
	You should also consult the README for your specific joystick setup, since some combinations require slight changes.

## vJoy Configuration

- Open `vJoy Configuration`
- First vJoy Device: check all axes, set `128` buttons, `Continuous` POV mode, and `4` POV hats.
- Second vJoy Device: check all axes, set `127` buttons, `Continuous` POV mode, and `4` POV hats.
- Apply changes and close the tool before loading Joystick Gremlin.

=== "First vJoy Device"
    ![vJoy Configuration — first device: all axes, 128 buttons, Continuous POV, 4 POV hats](../assets/images/general-setup/vjoy-device-1.png){ width="380" }

=== "Second vJoy Device"
    ![vJoy Configuration — second device: all axes, 127 buttons, Continuous POV, 4 POV hats](../assets/images/general-setup/vjoy-device-2.png){ width="380" }

!!! warning
    - You will almost certainly need to restart windows after making changes here.
	- Two vJoy devices are needed for most joystick profiles due to the 8-axis-per-device limitation.
	- If your left/right sticks act swapped in game, fix the device order with the `pp_resortdevices` console command — see [Joystick order](star-citizen-setup.md#joystick-order-leftright-sticks-act-swapped){ data-preview }. It's a one-time fix; never edit the exported XML to work around it.
    - If Star Citizen detects more than two vJoy devices, users commonly run into sorting headaches. If you are adding rudder pedals on top of the config there should be enough axis between the two vjoys.

## HIDHide Configuration

### Applications (Allow-List)

This list controls which programs are allowed to see physical devices.

- Confirm `HIDHide Configuration Client` is present (normally default)
- Add `joystick_gremlin.exe`
- Add manufacturer software that needs direct hardware visibility (for example: VKBDevCfg, Virpil software, Thrustmaster TARGET, MOZA tools)

!!! warning
    Do **not** add Star Citizen to this allow-list.
    Star Citizen must not see physical sticks directly when using curated vJoy-based binds.

![HIDHide Applications tab — allow-list with joystick_gremlin.exe, the HidHide client/CLI, and manufacturer software](../assets/images/general-setup/hidhide-applications.png)

### Devices

This is where we blacklist all physical devices that might interfere with SC.

- Hide physical joystick and throttle devices
- Hide non-joystick HID devices that may inject game input (for example: gamepads, Razer Tartarus, keyboards with optical/analog switches)
- Do **not** hide vJoy devices
- Enable Device Hiding only after the allow-list is complete

!!! warning "Analog keyboards count as four game controllers"
    Wooting and other analog keyboards enumerate as **4 joystick devices**, which pushes your vJoy devices down Star Citizen's joystick order (they show up as joystick 5 and 6 instead of 1 and 2). Hide the keyboard in this Devices tab — **it still types normally when hidden**; you only lose its analog-gamepad emulation, which Star Citizen doesn't support anyway.

!!! warning
    Common breakpoints:
    - Enabling HIDHide before adding required applications
    - Leaving gamepads/keypads/analog keyboards unhidden
    - Adding Star Citizen to the allow-list

!!! important "Re-plug your sticks after enabling Device Hiding"
    HIDHide only starts cloaking a device the **next time Windows enumerates it.** After the allow-list is done and **Enable Device Hiding** is ticked, **unplug your joysticks and plug them back in** (or reboot). Until you do, Star Citizen can still see the raw physical sticks — doubled inputs / wrong axes — even though HIDHide is configured correctly. This is a frequent "I did everything right but it's still broken" snag.

![HIDHide Devices tab — physical sticks ticked (hidden), vJoy devices left unchecked, Enable device hiding on](../assets/images/general-setup/hidhide-devices.png)

## Joystick Gremlin Configuration

1. Open Joystick Gremlin. Every current profile loads in the latest release, **R16.2**. The minimum depends on your stick: Gunfighter and NXT need **R15 or newer**; SOL-R 2, VMAX and MOZA need **R14.3 or newer**. R13 is no longer supported.
2. Load the Joystick Gremlin profile from your stick's folder. The filename starts with `Joystick Gremlin Profile` and ends in the JG release it was built for, such as `[R15].xml`. (The other `.xml` files in the folder — the `layout_ENH_*_exported.xml` ones — are for Star Citizen's keybind menu, not JG; don't pick them here.) With the profile loaded on R14 or R15, the main window looks like this — your physical stick(s), both vJoy devices, and Keyboard as device tabs:

    ![Joystick Gremlin main window with a curated profile loaded — device tabs for the physical stick, vJoy Device 1 and 2, and Keyboard, with a Map to vJoy action shown](../assets/images/general-setup/joystick-gremlin.png)

    JG R16 looks different: the tabs are your physical stick(s), **Keyboard** and **Logical Device**, with **Scripts** and **Settings** on the right. **On R16 there should be no vJoy Device tabs.** If you see them, your vJoy Behavior is set to Input — see the warning below this list.
3. Run **Tools → Swap Devices** to re-point the profile's bindings onto your physically connected hardware. For each swap: pick the **From profile device** (the device the profile was authored on — each entry shows how many actions it carries, such as `VKBsim Gladiator EVO OT L - 73 actions`), pick the matching **To connected device** (the stick you have plugged in), then click **Swap Bindings** — JG reports how many inputs it moved. Do this once per stick, as shown below.

    === "First stick"
        ![Swap Devices dialog — first stick: select the profile device, select the connected device, then click Swap Bindings](../assets/images/general-setup/swap-devices-1.png)

    === "Second stick"
        ![Swap Devices dialog — second stick: select the profile device, select the connected device, then click Swap Bindings](../assets/images/general-setup/swap-devices-2.png)

    **Save the profile** afterwards: click the Save icon in the toolbar (second from the left — hovering it says *Save current profile*) or use **File → Save Profile**. Ctrl+S doesn't work in JG. Without the save you'll redo this every time JG starts.
4. Verify each physical input resolves to the expected virtual output in JG's `Input Viewer`.
5. Activate the profile by clicking the **joystick icon** in the toolbar ( <svg width="14" height="14" viewBox="0 0 16 16" fill="currentColor" style="vertical-align:text-bottom"><path d="M10 2a2 2 0 0 1-1.5 1.937v5.087c.863.083 1.5.377 1.5.726 0 .414-.895.75-2 .75s-2-.336-2-.75c0-.35.637-.643 1.5-.726V3.937A2 2 0 1 1 10 2"/><path d="M0 9.665v1.717a1 1 0 0 0 .553.894l6.553 3.277a2 2 0 0 0 1.788 0l6.553-3.277a1 1 0 0 0 .553-.894V9.665c0-.1-.06-.19-.152-.23L9.5 6.715v.993l5.227 2.178a.125.125 0 0 1 .001.23l-5.94 2.546a2 2 0 0 1-1.576 0l-5.94-2.546a.125.125 0 0 1 .001-.23L6.5 7.708l-.013-.988L.152 9.435a.25.25 0 0 0-.152.23"/></svg> ). It lights up when the profile is live — blue on R14 and R15, your theme's accent colour on R16. If your axes don't move in the Input Viewer, it's off.

!!! danger "JG R16: leave vJoy Behavior on Output"
    JG R16 has a **Settings** tab (top right) with a **vJoy Behavior** section that reads `vJoy 1 is [ ] Output`, one line per vJoy device. **Leave every box unticked, so each line reads Output.** It looks like an "enable vJoy" switch, but it isn't: ticking it makes JG treat that vJoy device as an *input*, when the profiles need it as the *output* they send your sticks to.

    With both set to Input, loading a curated profile crashes with `IndexError: list index out of range` (the error mentions `map_to_vjoy`).

    **Fix:** open the **Settings** tab, untick both boxes, then load the profile again. Once it loads, check the Settings tab once more — it should still say Output — and save. JG reads this setting from the profile that's *already open* while it loads the new one, which is why the crash keeps coming back until the open profile is fixed.

!!! warning "Save after *every* profile edit — not just Swap Devices"
    This applies to anything you change in JG: device swaps, axis inversions, remaps, added actions. Edits live only in memory until you click the toolbar **Save icon** (second from the left, *Save current profile*) or use **File → Save Profile** — Ctrl+S does nothing. Skip the save and your change silently reverts the next time JG restarts — a classic "it worked, then undid itself" support case.

!!! important "Always run Joystick Gremlin as administrator"
    Star Citizen runs as administrator, and Windows blocks a normal app from sending keyboard or mouse input to it. So unless JG runs as administrator too, **every keyboard macro and every mouse feature in the profile silently does nothing in game** — for example the 3rd-person camera pan on the mini-stick. The vJoy joystick binds still work, which makes this easy to miss.

    Set it once: right-click `joystick_gremlin.exe` → **Properties** → **Compatibility** → tick **Run this program as an administrator** → **OK**. From then on JG asks for admin (a Windows UAC prompt) every time it starts. If you move or update JG, set it again on the new `.exe`.

## Quick Validation Before Launching Star Citizen

1. `joy.cpl` (USB Game Controllers) shows the expected vJoy devices and no physical devices

    ![Game Controllers (joy.cpl) — two vJoy Devices listed with status OK and no physical sticks](../assets/images/general-setup/joy-cpl.png){ width="380" }

2. Open Joystick Gremlin `Input Viewer`, check `buttons` and `axis` for both vJoy devices, then move physical controls while the profile is active to verify output.

## Next Step

Only after those checks pass, Continue with [Star Citizen Setup](star-citizen-setup.md){ data-preview }.