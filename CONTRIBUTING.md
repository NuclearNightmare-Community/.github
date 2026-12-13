# Contributing

Thanks for wanting to help. Players: the easiest way to help is telling us on [Discord](DISCORD_INVITE) when something breaks. This page is for people who write code or make maps.

## Ground rules

- **Nothing from the game.** Never commit or attach the game's files, extracted assets, decompiled code or copies of its config. Mods refer to the game's content; they never ship it.
- **Only what you may share.** Code and art must be yours or under an open licence that allows it; say which in the pull request. Map content follows the licence rules in that map's repository.
- **Other players are untrusted.** Anything that comes from another player (chat, lobby data, replicated values) must never become a file path, a command, loaded code or an unbounded allocation. A mod must not let one player affect another player's computer.

## Issues

- **Nucleus API** bugs and requests: [nucleus issues](https://github.com/NuclearNightmare-Community/nucleus/issues/new/choose). Say what you are building; that matters more than the API you have in mind.
- **A specific mod:** that mod's repository.

## Pull requests

1. Open an issue first for anything bigger than a small fix, so we can agree on the approach.
2. Keep one change per pull request, and add a line under `## [Unreleased]` in `CHANGELOG.md` (with a `For players:` line when players will notice).
3. Don't change `version` in `mod.json`; it is set when a release is made.
4. CI runs `mod.json` checks, luacheck and the repository's own tests; make them pass.
5. Mods are tested in the game before a release; say how you tested yours.

Releases are signed and published by the maintainers.

## Your own mod

You don't need our permission to build on Nucleus. If you'd like your mod listed in the in-game catalog, open an issue in [catalog](https://github.com/NuclearNightmare-Community/catalog/issues) with a link to its repository.

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
