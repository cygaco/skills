# Contributing to `cygaco/skills`

Every pack in this repository is a standalone folder with zero npm dependencies and plain Node 20+ scripts. Contributions that improve accuracy, cross-platform compatibility, or safety checks are welcome.

## Good First Issues (3 Clear Starting Paths)

1. **Confirm macOS support and minimum Node version (`SK-001`):** Run `npm test` and each pack's copy-in install commands on macOS with Node 20+, record any path or permission quirks, and align the `engines.node` floor in `package.json`.
2. **Extend `lastmile` Next.js page detection (`SK-003`):** Update the landing-page detector in `lastmile/kit/scripts/lib/detect.js` to recognize `app/page.js` and `app/page.jsx` alongside TypeScript files, and add a matching case to `lastmile/kit/scripts/selfcheck.js`.
3. **Display cited line numbers in `competitor` compare reports (`SK-006`):** Surface `path:line` references (such as `src/editor.ts:12`) in the rendered Markdown and HTML compare reports inside `competitor/kit/scripts/lib/compare.js`, with a fixture test in `competitor/kit/scripts/selfcheck.js`.

See [ROADMAP.md](ROADMAP.md) for the full list of open items across `lastmile`, `competitor`, `twin`, and `plain`.

## Local Verification Before Opening a Pull Request

Run the full standalone-pack verification suite from the repository root:

```bash
npm test
```

`npm test` installs every pack into an empty temporary project, checks CommonJS module markers inside an ES-module host, verifies link and require closure, and executes every pack's own `selfcheck.js`.

## Guidelines

- Keep all kit scripts zero-dependency plain Node (CommonJS inside `kit/` so they work in any host project).
- Keep prose calm, concrete, and in plain English.
- Never include real secrets, personal emails, or local machine paths in fixtures or tests.
- To report a security issue privately, follow [SECURITY.md](SECURITY.md).
