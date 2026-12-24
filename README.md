# QAM Touch Button

A small Decky Loader plugin that adds a touchscreen shortcut for opening Steam's native Quick Access Menu (QAM) on the **Lenovo Legion Go 2**.

## Why this exists

The Lenovo Legion Go 2 can be used without an attached controller. When navigating Steam Gaming Mode by touch, a dedicated touchscreen control for opening the Quick Access Menu is useful. QAM Touch Button adds a gear button for that purpose. It opens Steam's real QAM; it does not recreate the menu.

## Features

- Adds a 36×36px square gear button 50px below the Steam account avatar.
- Uses the same gear symbol as the Quick Settings tab in QAM.
- Shows the button only while the Steam account avatar is detected.
- Waits 11 seconds after first detecting the avatar so Steam's startup movie overlay can finish, even if the underlying Big Picture interface is already loaded.
- Resets the delay if the avatar disappears during a page transition.
- Uses a flat, slightly transparent background with no border, outline, blur, shadow, or rounded corners.
- Appears as **QAM Touch Button** in the Decky plugin list.
- Opens Steam's native Quick Access Menu.
- Repositions the button with the account avatar as the Steam header changes.
- Removes its injected UI and listeners when the plugin is unloaded.

No external controller, controller remapping, swipe gesture, Python backend, or root permissions are required.

## Changes in v0.2.2

- Adds an 11-second startup-movie guard after avatar detection, with timer reset when the avatar disappears.

## Reliability improvements in v0.2.0

- Prefers Decky's public `Navigation.OpenQuickAccessMenu()` helper, with Steam's `MenuStore` method as a compatibility fallback.
- Adds a timeout to calls into the visible Steam window so a stalled tab request cannot permanently stop the click bridge's polling loop.

## Installation

1. Install Decky Loader.
2. Open Decky settings and enable Developer Mode if needed.
3. Choose **Install Plugin from ZIP**.
4. Select `qam-touch-button-v0.2.2.zip`.
5. Return to Steam Gaming Mode. After the startup movie has finished and the avatar has been detected for 11 seconds, the square gear button appears below it.

## How it works

Decky plugin frontends run in Steam's `SharedJSContext`, separate from the visible Big Picture window. The plugin uses Decky's `executeInTab` bridge to add the touch button to the visible Steam Gaming Mode window. When tapped, the action is relayed to the plugin, which calls Decky's QAM navigation helper.

The account avatar is the button's only visibility and positioning anchor. If it cannot be detected, the button remains hidden rather than appearing in a fallback position.

## Build from source

Requires Node.js and pnpm.

```bash
pnpm install
pnpm run build
pnpm run test:smoke
```

The build output is `dist/index.js`.

## License

MIT. See [LICENSE](LICENSE).
