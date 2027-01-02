# AGENTS.md

Guidance for agents working in this repository; Claude Code reads it through `CLAUDE.md`.

## What this is

A Homey Pro app (SDK v3, TypeScript, Homey Compose) that drives lights through four daily
phases. `README.md` describes what it does for its user.

## Verification commands

```bash
npm ci --ignore-scripts
npx tsc --noEmit                          # type check, tests included
npm test                                  # vitest, tests/**/*.test.ts
cp .homeycompose/app.json app.json        # only in a checkout that has no app.json
npm run validate                          # store images, then homey app validate --level publish
```

`.github/workflows/ci.yml` runs them all as the check `test`, on every pull request and on
`main`. None of them runs the app on a Homey: behaviour on real lights is not covered.

## Changes land through a pull request

Push a branch and open a pull request; do not push to `main`. The check `test` must pass on
its head. `.github/workflows/agent-review.yml` is the model review, agent-config's
`templates/agent-review.yml` copied unchanged: change the template and copy it, never this
file alone, except for a pin Dependabot moves, which is merged like any other pin. It runs
from the copy on `main` once the owner has set its token and Actions policy. What GitHub
enforces today is read, not assumed: the `repo-baseline` skill.

## Things that pass silently

- **No test runs `app.ts`.** It is type checked only. `FlowCards`, `AppInit`, `AppSettings` and
  `LuxSensorReading` under `tests/api/` hold hand-written copies of parts of it, so a fault in
  `app.ts` leaves every test green. Change the copy with the original, and try the app itself.
- **`app.json` is generated and not tracked.** Edit `.homeycompose/**`; the Homey CLI
  composes `app.json` from it and overwrites what is there. It also refuses to validate or build
  a folder without an `app.json`, which is why the copy above comes first.
- **`test/` is not run.** Vitest reads `tests/` only, so a test placed in `test/` is type
  checked and never executed.
- **A new file in the root can end up in the app.** List what is not part of it in
  `.homeyignore`. That does not hold for TypeScript: the build still contains a compiled
  `test/` and `tests/`, though both are listed (seen 2027-01-02).
