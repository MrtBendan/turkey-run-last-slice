# Turkey Run: Last Slice

A self-contained, offline desktop-browser game prototype for `turkey-run-game-01`.

## Run

Open [`index.html`](./index.html) directly as a local `file://` URL in a modern desktop browser. No server, package install, account, network request, or external asset is required.

## Controls

- **A / D** or **Left / Right**: move the turkey horizontally.
- **W / Up / Space**: jump.
- **Mouse move**: position the turkey; **mouse click**: jump.
- **R**: restart after a caught or escaped end screen.

## Gameplay

Reach **1800m** to escape through the barn. Dodge the **hot oven** and **carving knife** hazards while keeping all three lives. A visible farmer pursues from the left. The HUD shows score, distance, and lives. The game ramps speed gradually and is designed to be completed in a short run.

## Tests performed

- Confirmed the requested directory and files exist under `/workspace/turkey-prototype/game`.
- Confirmed the HTML is self-contained: no `<script src>`, stylesheet URLs, image URLs, fetches, imports, or other network dependencies.
- Extracted the inline JavaScript and checked it with Node.js syntax validation.
- Served/loaded as a local file in a browser-capable environment where available; the intended launch mode is direct `file://` opening.

## Limitations

This is a prototype with randomly generated obstacles and simple collision boxes. Audio, mobile touch controls, and persistent high scores are intentionally omitted. Browser font rendering can vary slightly by platform.
