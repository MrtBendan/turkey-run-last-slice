# Turkey Run: Last Slice

[![Turkey Run bounty](https://make.fun/badge/turkey-run-game-01.svg)](https://make.fun/bounty/turkey-run-game-01)
[![Rank](https://make.fun/badge/turkey-run-game-01/MrtBendan/turkey-run-last-slice/rank.svg)](https://make.fun/bounty/turkey-run-game-01)
[![Reward](https://make.fun/badge/turkey-run-game-01/MrtBendan/turkey-run-last-slice/reward.svg)](https://make.fun/bounty/turkey-run-game-01)

An original, offline turkey escape game prototype prepared for the [make.fun Turkey Run Game bounty](https://make.fun/bounty/turkey-run-game-01). **This is preparation only: it has not been signed or submitted.** The presence of badges does not imply entry or prize eligibility.

## Play

Open `game/index.html` in a modern desktop browser. The game uses local files only, without an installation or network connection. Use left/right arrows or A/D to move; up, W or Space to jump. You can also move with the mouse and click to jump. Reach 1,800 m while avoiding ovens and knives. After the end screen, click the button or press R to restart.

## Build the local output

With Node.js 22 or later:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/turkey-output node main.ts
```

The entry point copies `game/` and actual browser screenshots and uses the unmodified official `vendor/makefun-game.ts` to generate `dossier.json`. The competition's sealed grader has not been run locally; local checks are not an official grade.

## Status and limits

The original build session was not discoverable by the kit's `bundle --dry-run` in this environment. An entry that uses a handed-over session is not eligible for a paid place under this competition's current rules. A prize-eligible entry would need the required genuine, verifiable build session and other competition checks. No wallet, payout, delegation, or permission settings were modified for this preparation.

The game has randomized obstacles, basic collision boxes, and no audio or mobile touch controls. See `game/README.md` for details. The browser test helper depends on locally installed Playwright and is not part of the game or entry output.

## License

MIT; see `LICENSE`.
