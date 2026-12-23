# skills

Copy-in, zero-dependency skill packs for Claude Code.

Each pack is a self-contained folder you copy into your own project. It works in any project with nothing to install beyond Claude Code and Node 20 or newer. No framework and no npm packages. Tested on Windows; CI runs Linux and Windows; macOS is untested (plain Node, no native code).

## Packs

| Pack | Status | What it does |
|---|---|---|
| [`lastmile`](lastmile/README.md) | available | Evaluates a working app for launch readiness, then plans and guides the path to the first paid customer. |
| [`competitor`](competitor/README.md) | available | Researches competitors on the public web and writes a sourced brief, optionally compared against your own project. |
| [`twin`](twin/README.md) | available | Sets up a read-only judgment helper that answers routine project questions the way you would. |
| [`plain`](plain/README.md) | available | Runs your skills from plain language, typed or dictated, without the slash or the exact command name. |

## 1-Minute Install Example (`lastmile`)

Clone this repository once, copy the pack into your project folder (`your-app`), and run its offline self-check to confirm the install worked.

**bash (macOS, Linux, Git Bash):**

```bash
git clone https://github.com/cygaco/skills.git
mkdir -p your-app/.claude/commands
cp skills/lastmile/command/lastmile.md your-app/.claude/commands/lastmile.md
cp -r skills/lastmile/kit your-app/.claude/lastmile
cd your-app && node .claude/lastmile/scripts/selfcheck.js
```

**Windows PowerShell:**

```powershell
git clone https://github.com/cygaco/skills.git
New-Item -ItemType Directory -Force your-app/.claude/commands | Out-Null
Copy-Item skills/lastmile/command/lastmile.md your-app/.claude/commands/lastmile.md
Copy-Item -Recurse skills/lastmile/kit your-app/.claude/lastmile
Set-Location your-app; node .claude/lastmile/scripts/selfcheck.js
```

Then start Claude Code inside `your-app` and type `/lastmile`.

Every pack ships a `pack.json` whose `install` list tells you what to copy and whose `selfcheck` command verifies the copy. Each pack's README (`lastmile/README.md`, `competitor/README.md`, `twin/README.md`, `plain/README.md`) lists the exact copy commands for both bash and PowerShell.

To remove a pack, delete the paths its `install` list copied in.

## How the Repo Check Works

`npm test` installs every pack into an empty temporary project and verifies that it needs nothing outside itself. It rejects references to outside frameworks, broken links, requires that reach outside the pack, and a failing self-check.

In more detail, it:

- installs each pack into an empty temporary project, using the pack's `install` list;
- scans every file in the repo, and the git history, for forbidden shapes;
- scans the same text for hashed names (transform: NFKC, lowercase, split on anything that is not a letter or digit, then SHA-256 of every word and every adjacent word pair);
- checks slash-command closure (every namespaced slash command mentioned anywhere in the repo must be declared in some pack's `pack.json`) and link closure (every relative Markdown link in an installed pack resolves to a file inside it);
- checks that every `require` is a Node built-in or a file inside the installed pack, and that no script path climbs out of the pack;
- runs the pack's own self-check inside the temporary project (including inside a `{"type":"module"}` host);
- checks that the `files` list in `pack.json` matches the files on disk;
- checks that each pack ships one command: one command file, and no subcommand written with a colon. A pack that genuinely needs a second one lists it in `pack.json` under `extraCommands`, as `{ "command", "file", "reason" }`, with a reason of 20 characters or more;
- checks that every pack folder is listed in the root `packs.json`. Adding a pack means adding its name to that list.

Two optional local lists can be added through environment variables, `STANDALONE_PERSONAL_TOKENS` and `STANDALONE_INSTANCE_TOKENS`, each holding the path to a local file. Without them the check says so and runs everything else. With `STANDALONE_REQUIRE_LOCAL=1`, both lists become mandatory and a missing one fails the run.

## Contributing & Good First Issues

Want to help? See [CONTRIBUTING.md](CONTRIBUTING.md) and [ROADMAP.md](ROADMAP.md). Three clear `good-first-issue` paths to start with:

1. Verify all four packs on macOS and confirm the Node version floor (`SK-001`).
2. Add `app/page.js` and `app/page.jsx` landing-page detection to `lastmile` (`SK-003`).
3. Render cited `path:line` numbers in `competitor` compare reports (`SK-006`).

## Companion Links

- **Skill Packs Overview:** [https://www.vladz.ai/skills](https://www.vladz.ai/skills)
- **Free 5-Area Launch Check:** [https://www.vladz.ai/check](https://www.vladz.ai/check)
- **Security Research Hub:** [https://www.vladz.ai/research/security](https://www.vladz.ai/research/security)
- **Independent AI Coding Benchmarks:** [https://founderbench.ai](https://founderbench.ai)

## Security & License

To report a security issue privately, see [SECURITY.md](SECURITY.md). Licensed under the [MIT License](LICENSE).
