# QAM Touch Button

A small Decky Loader plugin that adds a touchscreen shortcut for opening Steam's native Quick Access Menu (QAM).

## Why this exists

The **Lenovo Legion Go 2** can be used without an attached controller. When using it this way, Steam Gaming Mode is navigated by touch, but there is no convenient touchscreen button for opening the Quick Access Menu. The usual controller shortcut is unavailable, leaving an important Steam function awkward to reach.

QAM Touch Button adds a square gear button to Steam Gaming Mode. Its gear symbol matches the Quick Settings tab in Steam’s Quick Access Menu. Tap it to open Steam's native QAM. The plugin does not recreate the menu.

## Features

- Adds a 36×36px square gear-icon touchscreen button with sharp, unrounded corners below the Steam account avatar.
- Uses the same gear symbol for the Decky plugin-list icon and the touchscreen button.
- Shows the button only while the account avatar is detected. It stays hidden on startup screens and whenever the avatar is not visible.
- Uses Steam-matched typography and a flat, slightly transparent dark background. Version 0.1.9 makes the background slightly lighter without changing its transparency. No border, outline, blur, or drop shadow.
- Displays as **QAM Touch Button** in the installed Decky plugin list.
- Opens Steam's native Quick Access Menu.
- Repositions the button with the account avatar as the Steam header changes.
- Removes its injected UI and listeners when the plugin is unloaded.

No external controller, controller remapping, swipe gesture, Python backend, or root permissions are required.

## Installation

1. Install Decky Loader.
2. Open Decky settings and enable Developer Mode if needed.
3. Choose **Install Plugin from ZIP**.
4. Select `qam-touch-button-v0.1.9.zip`.
5. Return to Steam Gaming Mode. When the account avatar is visible, the square gear button appears directly below it.

## How it works

Decky plugin frontends run in Steam's `SharedJSContext`, separate from the visible Big Picture window. The plugin uses Decky's `executeInTab` bridge to add the touch button to the visible Steam Gaming Mode window. When tapped, the action is relayed to the plugin, which calls Steam's native QAM navigation function.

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
