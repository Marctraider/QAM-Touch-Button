# QAM Touch Button

A small Decky Loader plugin that adds a touchscreen shortcut for opening Steam's native Quick Access Menu (QAM) on the **Lenovo Legion Go 2**.

## Why this exists

The Lenovo Legion Go 2 can be used without an attached controller. When navigating Steam Gaming Mode by touch, a dedicated touchscreen control for opening the Quick Access Menu is useful. QAM Touch Button adds a gear button for that purpose. It opens Steam's real QAM; it does not recreate the menu.

## Features

- Adds a 36×36px square gear button 50px below the Steam account avatar.
- Uses the same gear symbol as the Quick Settings tab in QAM.
- Shows the button only while the Steam account avatar is detected; it stays hidden when the avatar is not visible.
- Waits five seconds once when the Steam Big Picture/Gaming Mode window is first initialized, then shows the button when the avatar is present.
- Does not restart the five-second delay when the avatar temporarily disappears or during later page transitions.
- Uses a flat, slightly transparent background with no border, outline, blur, shadow, or rounded corners.
- Appears as **QAM Touch Button** in the Decky plugin list.
- Opens Steam's native Quick Access Menu.
- Repositions the button with the account avatar as the Steam header changes.
- Removes its injected UI and listeners when the plugin is unloaded.

No external controller, controller remapping, swipe gesture, Python backend, or root permissions are required.

## Changes in v0.2.3

- Replaces the 11-second avatar-based startup-movie guard with one simple five-second delay from the first initialization of the visible Steam Gaming Mode window.
- The delay is not restarted on avatar disappearance or ordinary page transitions. No animation detection or wake detection is used.

## Reliability improvements in v0.2.0

- Prefers Decky's public `Navigation.OpenQuickAccessMenu()` helper, with Steam's `MenuStore` method as a compatibility fallback.
- Adds a timeout to calls into the visible Steam window so a stalled tab request cannot permanently stop the click bridge's polling loop. The plugin retries after a timeout.

## Installation

1. Install Decky Loader.
2. Open Decky settings and enable Developer Mode if needed.
3. Choose **Install Plugin from ZIP**.
4. Select `qam-touch-button-v0.2.3.zip`.
5. Return to Steam Gaming Mode. Five seconds after the visible Big Picture window is initialized, the square gear button appears below the avatar when it is present.

## How it works

Decky plugin frontends run in Steam's `SharedJSContext`, separate from the visible Big Picture window. The plugin uses Decky's `executeInTab` bridge to add the touch button to the visible Steam Gaming Mode window. When tapped, the action is relayed to the plugin, which calls Decky's QAM navigation helper.

The account avatar is the button's only visibility and positioning anchor. If it cannot be detected, the button remains hidden rather than appearing in a fallback position. The five-second startup delay is initialized once per visible Big Picture window and is not reset when the avatar disappears.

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
