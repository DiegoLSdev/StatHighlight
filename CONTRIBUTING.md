# Contributing to StatHighlight

Thanks for helping out! StatHighlight is a small addon for **WoW Forever** (Interface 16001), and every bug report, idea, translation or test in the game makes it better.

You can write issues in **English or Spanish**. The code, comments, commit messages and the default in-game texts are in English.

## Ways to help

### Report a bug
Open a [bug report](../../issues/new?template=bug_report.yml). The most useful things to include are:

- the StatHighlight version and your game client language,
- the `/shl debug` output and a screenshot of the tooltip,
- any Lua error (install **BugSack** + **BugGrabber** to capture them).

### Suggest an idea
Open a [feature request](../../issues/new?template=feature_request.yml). Describe the situation in the game first, then your idea.

### Test new versions
Watch the repository (**Watch → Custom → Releases**) to get notified of new versions, try them in the game and comment on the issues they fix. Feedback from different classes, zones and client languages is very valuable.

### Translate
The in-game texts are in English with a Spanish translation. They live in the `L` table and the `if IS_SPANISH then` blocks in `StatHighlight.lua`. Stat detection uses separate English and Spanish word lists in the same file.

There are two parts: the interface texts (`L`), and the words used to recognise stats in tooltips. The second part matters most: without it, tooltips in your language are not highlighted. If you are not comfortable editing Lua, open a *Translation* issue with the tooltip texts (use `/shl debug`) and the translations, and they will be added for you.

If you prefer not to touch code, open a [translation issue](../../issues/new?template=translation.yml) and paste the texts there.

### Write code
Issues labelled [`good first issue`](../../issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and [`help wanted`](../../issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) are a good place to start. For bigger changes, open an issue first so we can agree on the approach.

## Development setup

1. Fork the repository and clone it **directly into your AddOns folder**, so the game loads your copy:

   ```
   cd "World of Warcraft\_forever_\Interface\AddOns"
   git clone https://github.com/<your-user>/StatHighlight.git
   ```

   The folder must be called exactly `StatHighlight` (the same as the `.toc`).
2. Edit `StatHighlight.lua`. In the game, `/reload` picks up `.lua` changes; if you change the `.toc`, restart the game completely.
3. Run the tests outside the game with **Lua 5.1** (the version WoW uses):

   ```
   luac5.1 -p StatHighlight.lua
   lua5.1 tests/run.lua
   ```

   No Lua installed? Push to your fork: GitHub Actions runs the same checks on every push and on every pull request.

### Code guidelines

- Keep it light: no external libraries, no network, no messages to other players.
- WoW Forever uses the modern UI engine (Interface 16001), so check that APIs exist there; some return "secret" values in instances.
- Every new in-game text goes in the locale table, with the English text as the default.
- Add or update a test in `tests/run.lua` for any logic you change.

## Pull requests

1. Create a branch from `main` (`fix-something`, `add-german`...).
2. Keep each pull request focused on one change.
3. Add a line under *Changelog → Unreleased* in `README.md`.
4. Make sure the **Tests** check is green.

Releases are made by the maintainer: the version tag builds the zip automatically (see *Releasing a version* in the README).

## License

By contributing you agree that your contribution is released under the [MIT License](LICENSE) of this project.
