# curate log

## 2026-12-05 - 59363eb

reviewed: 22d102b..59363eb (20 commits; first run, so the last three months)
- companions: revise-claude-md and claude-md-improver ran; dream not available in this session
- memories: created user-dev-server (the user's :8081 site and :3000 vite server - use other ports) and webgl-lint-ts7 (eslint inert in src/webgl-* until typescript-eslint supports TS 7, rechecked against 8.74.0); none existed to verify - the old hosting note already lives in CLAUDE.md
- repo docs: CLAUDE.md - added run, client-app build, deploy and "no automated tests" commands, a Gotchas section (Solid 2, Maps key referrers), widened the tools/ row, and noted dotnet build already runs the site's assets
- repo docs: deploy/README.md - Control Node Setup now leads with prepare-control-env.sh (it creates the venv with --clear and installs ansible-dev-tools too; deploy.sh activates it itself)
- for the user: nothing
