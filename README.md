<div align="center">

<img src="docs/assets/pokemind-logo.png" width="104" alt="PokeMind logo">

# PokeMind

### Every battle remembered. Every deck in one place.

PokeMind reads your Pokémon TCG Live battle logs, keeps your decks and an offline card binder,
and lets you review it all with a coach running on Codex, Claude Code or a local Ollama model.
Everything is stored on your PC.

[![Download](https://img.shields.io/github/v/release/Sd-tech-Sol/PokeMind?include_prereleases&label=Download&style=for-the-badge&color=3b82f6&logo=windows)](https://github.com/Sd-tech-Sol/PokeMind/releases/latest)
[![Website](https://img.shields.io/badge/Website-videos_%26_guides-facc15?style=for-the-badge&logo=googlechrome&logoColor=black)](https://sd-tech-sol.github.io/PokeMind/)
[![Trailer](https://img.shields.io/badge/Trailer-1:00-e11d48?style=for-the-badge&logo=youtube&logoColor=white)](https://sd-tech-sol.github.io/PokeMind/#videos)

![Windows 10 · 11](https://img.shields.io/badge/Windows-10_·_11-0078d4)
![Python 3.11+ · PySide6](https://img.shields.io/badge/Python_3.11+_·_PySide6-3776ab?logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-3b82f6.svg)](LICENSE)
![English · Français](https://img.shields.io/badge/EN_·_FR-555)

<img src="docs/images/decklab-preview.webp" alt="The real PokeMind window with invented data: the Deck Lab gallery of 60 invented cards, then the text list and the ranking tabs" width="100%">

[Website](https://sd-tech-sol.github.io/PokeMind/) ·
[Videos](https://sd-tech-sol.github.io/PokeMind/#videos) ·
[Download](#download) ·
[Under the hood](#under-the-hood) ·
**English** · [Français](README.fr.md)

</div>

<table>
<tr>
<td width="33%" valign="top"><b>⚔️ Battle history</b><br>Opponents ranked by losses, and every game shown as a timeline of knockouts and prizes.</td>
<td width="33%" valign="top"><b>🃏 Deck Lab</b><br>Save and compare decks, see public BO1 win rates by archetype, export a 60-card list for TCG Live.</td>
<td width="33%" valign="top"><b>🤖 Your coach, your engine</b><br>Codex CLI, Claude Code or a local Ollama model. Cloud sending can be turned off at any time.</td>
</tr>
<tr>
<td valign="top"><b>📖 Offline card binder</b><br>French and English card texts, printings and dated legality, from the public TCGdex catalogue.</td>
<td valign="top"><b>🧠 It learns, carefully</b><br>Observations keep their sample sizes and hypotheses are revised; nothing is guessed when it is not known.</td>
<td valign="top"><b>🛡️ Fair play</b><br>No overlay, no bot, no click automation: it never plays for you and never talks to the game client.</td>
</tr>
</table>

**New here?** Watch the [one-minute trailer and three short guides](https://sd-tech-sol.github.io/PokeMind/#videos)
(English voice, English and French subtitles), filmed in the real PokeMind window with invented games, decks and cards.

---

**PokeMind is a Pokémon TCG Live companion for Windows.** It remembers your battles, decks and cards on
your PC, and lets you review them with an AI coach.

> ## Status: pre-release
>
> PokeMind **0.9.6** is a public pre-release (the first one was 0.9.0; 0.9.4 was never published). The Windows installer is **unsigned**,
> and before these releases PokeMind had been used by **its author only**. Expect defects and missing features, and keep
> your own copy of anything important.

## Author

PokeMind is an **original creation by Sébastien Dubé**. Its only borrowings are the open source
components and public data sources listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

- Author and maintainer: **Sébastien Dubé** — <https://github.com/Sd-tech-Sol>
- Licence: [MIT](LICENSE) — © 2026 Sébastien Dubé
- Decisions and project memory: [`.orchestrator/DECISIONS.md`](.orchestrator/DECISIONS.md) and
  [`PROJECT_VISION.md`](PROJECT_VISION.md)

## Download

The Windows installer is published under [GitHub Releases](https://github.com/Sd-tech-Sol/PokeMind/releases)
as `PokeMind-Setup-<version>.exe`, with its SHA-256 in `PokeMind-Setup-<version>.exe.sha256`. It installs for your account only (no administrator
rights) in `%LOCALAPPDATA%\Programs\PokeMind`, with a Start menu shortcut.

The installer is not code-signed yet: if Windows shows « Windows protected your PC », choose
**More info → Run anyway**. See [CODE_SIGNING.md](CODE_SIGNING.md).

## What PokeMind does

- **Battles**: import your TCG Live battle logs (paste them in the chat, or drop `.txt` / `.log` files).
  Every game stays on your PC; opponents are ranked by losses and each game is shown as a timeline.
- **Coach**: talk to your own **Codex CLI**, **Claude Code** or a local **Ollama** model. A list next to
  **Send** chooses what a message does: **Coach** (local memory first; Codex or Claude search the web only
  when it lacks the answer, then remember what they found), **Web research** (search the web now, plus one
  bounded public collection) or **Development** (when run from the source folder).
- **Deck Lab**: save decks, compare them, export 60-card lists to copy into TCG Live. Rank and public BO1
  win rate appear before the deck name, and **Ranking** lists every deck, including those with insufficient data.
  **Statistics** shows the archetype's public figures, sample size and dates, with expandable **Sources and details**.
- **Cards & meta**: an offline card binder (French and English texts, printings, dated legality) built
  from the public TCGdex catalogue, and the tournament results saved on your PC.
- **Learning**: observations are kept with sample sizes and hypotheses are revised; no model is retrained.
- **Terminal** (advanced mode): Codex, Claude Code or PowerShell in a tab, inside the app. The page is hidden until *Settings › General › Advanced mode* is ticked.

## What PokeMind does not do

These absences are **design choices**:

- it does **not** play for you: no overlay, no bot, no click automation, and it never talks to the game
  client;
- it is **not** meant for official tournaments or anywhere the rules forbid assistance;
- cloud sending to Codex or Claude (with your anonymised statistics) is **pre-ticked** in the first-run wizard;
  untick it there or in **Settings → AI coach** at any time, and a pasted battle log never reaches an engine that
  can run commands;
- it has **no account, no telemetry and no advertising**;
- it does **not** guess win rates, credit costs or your collection when they are not known.

## Language

The interface follows Windows on first launch: a French Windows gets French, any other language gets
English. Change it at any time in **Settings → General**; your choice is remembered.

## Exact limits of version 0.9.6

| Limit | Detail |
|---|---|
| Platform | Windows 10 and 11, 64-bit. macOS and Linux are not built. |
| Distribution | The installer is **unsigned**: Windows SmartScreen shows a warning. |
| Card catalogue | The newest public TCGdex version (about 25 MB to download, 175 MB on disk); new sets arrive with **Update** once TCGdex publishes their cards. |
| Coach | Depends on an engine you install yourself (Codex CLI, Claude Code or Ollama) and on its own account and limits. |
| Battle analysis | Built from what the TCG Live log shows; hidden information (hand, face-down prizes) stays unknown. |
| Deck Lab statistics | Public figures by **archetype**, not for your exact 60 cards. At most one collection a day of one recent online tournament (Limitless), so samples are small and not worldwide figures; below the thresholds no percentage is shown. |
| Real-world use | Used by one person; tests run on invented data only. |
| Name | **PokeMind** is an unofficial fan project name; no trademark search was made. |

## Under the hood

```mermaid
flowchart LR
    L["TCG Live battle logs<br/>pasted or dropped"] --> P["Log reader<br/>games, turns, knockouts, prizes"]
    P --> M["Local memory<br/>%LOCALAPPDATA%\PokeMind"]
    C["Public TCGdex catalogue<br/>cards FR/EN"] --> M
    S["Limitless public results<br/>at most once a day"] --> M
    M --> U["PySide6 window<br/>Overview · Battles · Deck Lab · Learning"]
    M --> K["Coach context<br/>no raw log, no name, no path"]
    K --> E["Your engine<br/>Codex CLI · Claude Code · Ollama"]
```

| Part | What it does | Built with |
|---|---|---|
| Desktop app | Pages, charts, Deck Lab gallery, coach panel, light and dark themes | Python 3.11+, PySide6 (Qt) |
| Memory | Battles, decks, observations and revised hypotheses, kept on the PC | SQLite, JSON |
| Cards | Offline binder with French and English texts, printings and dated legality | Public TCGdex catalogue |
| Coach | Local memory first; cloud engines only when sending is allowed | Codex CLI, Claude Code, Ollama |
| Release | Installer for the current account, scanned for build-machine paths | PyInstaller, Inno Setup |
| Checks | Close to 2,000 automated tests on invented data, run in an isolated copy | pytest |

## Security and privacy

- Your data stays in `%LOCALAPPDATA%\PokeMind`, outside the program folder; uninstalling keeps it.
- Network use is explicit: the card catalogue download and its updates, card images from the public TCGdex
  API (can be turned off), the update check (at most twice a day, can be turned off), **Web research**
  messages, **Deck Lab → Statistics** (at most one automatic public Limitless collection a day plus a bounded
  **Refresh**; your decks are not sent), and the cloud coach engines you allow, which may search the web when
  local memory lacks an answer.
- Raw logs, player identities and file paths are never part of the automatic coach context.
- All data in this repository is invented; the test suite never reads a real user folder.
- Release binaries are scanned for build-machine paths before they leave the PC.

Details: [SECURITY.md](SECURITY.md) and [PRIVACY.md](PRIVACY.md).

## Development prerequisites

- Windows 10 or 11, 64-bit;
- Python 3.13 (3.11 or later);
- for the installer: [Inno Setup 6](https://jrsoftware.org/isinfo.php)
  (`winget install --id JRSoftware.InnoSetup -e --scope user`);
- optional: the Windows SDK `signtool` for code signing.

## Install and verify

```powershell
.\scripts\Install-PokeMindDesktop.ps1   # creates .venv-desktop with the desktop dependencies
.\scripts\Start-PokeMindDesktop.ps1     # runs the app from source
python scripts\local_gate.py            # copies the repository to a temporary folder, then runs the full suite
```

Never run the test suite directly inside the repository: some tests write under `data/local`.
All tests run locally on Windows. The command-line brain is also available:
`python -m pokemind preflight --json`, `python -m pokemind demo --json`.

### Building a release

```powershell
.\scripts\Build-PokeMindDesktop.ps1     # builds dist\PokeMind\PokeMind.exe
.\scripts\Build-PokeMindInstaller.ps1   # scans it, then packs dist\installer\PokeMind-Setup-<version>.exe and its .sha256
```

`Build-PokeMindInstaller.ps1` fails if `scripts/scan_binary_personal_paths.py` finds the account name, the
user profile or the repository path in the program files. Code signing is optional, see
[CODE_SIGNING.md](CODE_SIGNING.md). The full list is in [docs/release-checklist.md](docs/release-checklist.md).

User guides: [English](docs/user-guide-en.md) · [French](docs/user-guide-fr.md).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md). One rule outranks
all the others: **no contribution may contain real personal data** — no real battle log with player
names, no screenshot of an account, no personal path.

Issues and pull requests may be written in English or French.

## AI-assisted development

PokeMind is an original project by Sébastien Dubé — idea, product vision, requirements, priorities, and
every approval and final decision are his. Development was AI-assisted: OpenAI ChatGPT was used for
architecture and independent audits, and OpenAI Codex and Anthropic Claude Code for implementation, tests,
audits, documentation and reviews, under his direction and review. No AI tool is an author, owner or
maintainer of this project, and using them implies no affiliation with, or endorsement by, OpenAI or
Anthropic. Final responsibility and maintenance rest with Sébastien Dubé. See
[AI_ASSISTANCE.md](AI_ASSISTANCE.md) for the full disclosure.

## Repository layout

Public documentation is in English, with a French translation of the README. The project's internal
working notes are kept in French: [`.orchestrator/`](.orchestrator/) (decisions, handoffs, results) and
the `docs/LOT_*` plans record how the project was built and are not required reading to use or contribute
to PokeMind. The code is in `src/pokemind/`, the tests in `tests/`, the build and QA scripts in `scripts/`.

## Legal

PokeMind is an unofficial fan project. It is not affiliated with, endorsed or sponsored by Nintendo,
The Pokémon Company, Creatures or GAME FREAK. Pokémon is a trademark of its respective owners. The PokeMind
logo is an original design. Card texts and images belong to their owners and are shown from public sources
with their attribution.

## License

[MIT](LICENSE) — © 2026 Sébastien Dubé. The card catalogue PokeMind downloads comes from
[TCGdex](https://github.com/tcgdex/cards-database) (MIT licence).
