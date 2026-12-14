# AGENTS.md

- krado: macOS 14+ window-snapping menu bar app; Swift 6 package (`Package.swift`), Sparkle 2 for updates.
- `Sources/Krado` = AppKit app (menu, overlay, hot keys, drag, Accessibility); `Sources/KradoCore` = pure logic, tested by `Tests/KradoCoreTests`.
- Put new logic in `KradoCore` with a test; keep `Sources/Krado` thin.
- UI strings: `Resources/en.lproj` and `Resources/ja.lproj` `Localizable.strings`. Change both together.
- Other docs: `docs/design.md`, `docs/RELEASING.md`, `docs/signing-and-update-test.md`.
- Run on macOS (headless only): `swift test --disable-keychain` and `swift build --disable-keychain`.
- CI (`.github/workflows/ci.yml`) also runs `swift build --disable-keychain -Xswiftc -DKRADO_LOGIN_SWITCH_PROBE -Xswiftc -DKRADO_CI_HOOKS` and `swift build --disable-keychain -Xswiftc -DKRADO_LAB_HOOKS`.
- CodeQL code scanning (`.github/workflows/codeql.yml`, advanced setup) runs on pull requests, pushes to `main` and weekly; Swift is built with `swift build` because default setup's Swift autobuild needs an Xcode project.
- Flow: trunk-based, using GitHub Flow steps. Cut a short-lived branch, open a PR, and bots merge only with `scripts/merge-if-green.sh`: all checks on the head must be green, required or not (Login row hover, Release dry run, CodeQL, Gatekeeper included), with no unresolved Codex review comments. Branch pushes run nothing on GitHub; check on the Mac first. Every PR (drafts too) runs CI (`changelog`, `tests`); `conventions` (branch name, commits, PR title, in one job) skips drafts and runs when ready. Ready-for-review PRs also run Login row hover and the Release dry run when their files change. A newer push to the same PR cancels the older run.
- `main` requires: `changelog`, `tests`, `conventions`, `codex-verdict`, `login-hover (macos-15)` and `login-hover (macos-26)`, CodeQL code scanning results (ruleset `code_scanning`: CodeQL alerts at errors, security alerts high or higher), and the branch up to date with `main` (strict). So nothing is re-run on `main` after a merge.
- Trial (the maintainer tries a build before merge): put `trial: <full sha>` of the tried commit in the PR body. If later commits (including catching up with `main`) change any file other than docs (`docs/**`, `*.md`) or CI config (`.github/**`), `conventions` fails until the maintainer tries again and, after her OK, `trial-recheck: <full head sha>` is added to the body. Never pick "relevant" files yourself.
- `codex-verdict` (`.github/workflows/codex-verdict.yml`) turns the Codex review state of the head commit into a commit status. Codex reviews when a PR opens or becomes ready, not on later pushes or Dependabot PRs: comment `@codex review` on the PR for those. If Codex has not answered after 1 hour, ask the maintainer each time; never bypass the ruleset.
- Write commit subjects and PR titles in English. Japanese names may appear only inside backticks (e.g. feat: add `出勤簿` export); the `conventions` check rejects any other non-ASCII character.
- Changelog: edit `CHANGELOG.md` and `CHANGELOG.ja.md` together; check with `scripts/check-changelog-headings.sh`.
- Trial DMGs for the maintainer: only via `docs/trial-build.ja.md` (Release workflow `trial_version`, then `scripts/check-trial-dmg.sh`). Never a local plain or ad-hoc DMG.
- Bump the patch number for every trial DMG the maintainer checks; never reuse a version. Check a real update from the trial only before releases changing updating or signing (see `docs/RELEASING.md`).
- Never touch tags, releases, signing keys, appcast, or published artifacts; publishing needs the maintainer's OK.
- Never print secrets.
