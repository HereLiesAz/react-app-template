# React App Template

Minimal React + TypeScript + Vite starter.

## Stack

- React 19.3
- TypeScript 7
- Vite 8.3
- strict TypeScript
- no application framework or styling framework imposed

Install with `npm install`, develop with `npm run dev`, and build with `npm run build`.

## Workflows

`.github/workflow-request.yml` records desired automation, not active bindings. Submit new non-CI implementations for [central review and onboarding](https://github.com/HereLiesAz/workflows/blob/main/docs/REPOSITORY_ONBOARDING.md). Ordinary CI runs in this repository; when adding CI, use the optional `HereLiesAz/workflows/.github/actions/ci-report@main` report step with `id-token: write`. The Worker routes admitted central workflows directly; reviewed CodeQL alone may overflow to the secondary executor. Releases and credentials stay primary. Do not add dispatch proxies or copy central secrets.

Read [workflow outcomes](.github/workflows/README.md) and [live progress](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_OUTCOMES.md#live-progress-subscriptions); use badge JSON for the exact execution and attempt, not the hand-off tracker. After cloning, verify the badge URL uses the new repository ID. Central archives follow the origin; local CI logs remain in native Actions.
