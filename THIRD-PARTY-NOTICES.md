# Third-party notices

This repository contains only the BloodSnake films and thin setup/run scripts.
It does **not** redistribute the Bloodshot engine or the Blood compiler.

## Bloodshot

- Project: <https://github.com/anomalyco/bloodshot>
- Version used by `scripts/setup`: `v0.1.1` (`ff7732d4d40683674059ffa9d87e336167136947`)
- License: MIT, Copyright (c) 2026 Anomaly

`./scripts/setup` clones Bloodshot from the upstream repository into the gitignored
`.bloodshot/` directory and runs its own `./scripts/bloodshot setup`, which downloads
the pinned Blood `0.0.23` compiler and workspace packages. Bloodshot's `LICENSE` and
`THIRD-PARTY-NOTICES.md` remain inside `.bloodshot/`.

## BloodSnake

- Game: <https://github.com/ignateff/BloodSnake>
- Demo: <https://ignateff.github.io/BloodSnake/>

The films recreate the game's CGA palette, 22×12 grid, snake route and title card
procedurally in Bloodshot. No game binaries, screenshots, fonts or other game assets
are bundled in this repository.
