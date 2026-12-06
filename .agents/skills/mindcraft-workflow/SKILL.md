---
name: mindcraft-workflow
description: Develop, test, and maintain the mindcraft-upstream (Mindcraft CE) Node.js Minecraft LLM agent fork. Use when modifying Mindcraft CE agent logic, LLM model adapters, tool calling, Andy API integration, decision handling, Cartography integration, or patch-package patches, or when running Node built-in tests and syncing Kizuno18/mindcraft-upstream against mindcraft-ce/mindcraft-ce.
---

# Mindcraft CE Workflow

Develop and maintain `Kizuno18/mindcraft-upstream` (fork of `mindcraft-ce/mindcraft-ce`), an ESM Node.js (`>=22.13.0`) Minecraft LLM agent built on Mineflayer.

## Repository Layout and Remotes

- Default branch: `develop` (`origin/HEAD -> origin/develop`, upstream `mindcraft-ce/mindcraft-ce`).
- Entry points: `main.js` and `settings.js`, with bot profiles in `profiles/` and `andy.json`, plus API key template `keys.example.json`.
- Core code: `src/agent/` (lifecycle, history, `decisions.js`, `agents/system.js`) and `src/models/` (OpenAI, Anthropic, Gemini, Mistral, Groq, Cerebras, HuggingFace, Replicate, Andy API, and `_tool_request.js`).
- Dependency patches: `patches/` applied automatically on `postinstall` via `patch-package --error-on-fail` (including pinned `protodef` 1.19.0 and `minecraft-data` 3.119.0).
- Tests: Node built-in test runner under `tests/*.test.js` plus live mining tests in `tests/live/mining_scenarios.js`.

## Core Commands

Install dependencies and apply patches:

```bash
npm ci
```

Run the unit test suite (no live Minecraft server required):

```bash
npm test
```

Run a single test file while iterating:

```bash
node --test tests/decisions_usage.test.js
```

Run the bot or live mining suite when a local Minecraft server is available:

```bash
npm start
npm run test:live:mining
```

Reset `node_modules` cleanly if patches drift:

```bash
npm run reinstall
```

## Development Conventions

1. Branch off `develop` using `feat/<topic>` or `fix/<topic>` and never push directly to `develop` or `main`.
2. Keep `allow_insecure_coding` set to `false` by default in `settings.js`; never enable code execution against untrusted or public servers.
3. Validate provider payloads strictly in `src/models/` and `src/agent/decisions.js` (for example, `fix/openai-decision-missing-answers` rejects OpenAI decision responses missing an `answers` array, and `_tool_request.js` normalizes `"tool_calls": null` as plain text).
4. Add focused regression tests under `tests/*.test.js` covering edge cases in provider responses, cancellation/abort paths, and agent lifecycle recovery.
5. Keep `patches/` synchronized whenever touching `package.json` or `package-lock.json`, and verify `postinstall` passes with `--error-on-fail`.
6. For Cartography terrain features, treat them as opt-in (`cartography_enabled: true`) and Overworld-only.

## Upstream Sync and PR Checklist

Before opening a PR to `Kizuno18/mindcraft-upstream` or `mindcraft-ce/mindcraft-ce`:

- Confirm `npm test` passes with zero failures.
- Check `git diff` to ensure no API keys from `keys.json` or profile secrets are staged.
- Keep `origin/develop` aligned with `upstream/develop` before cutting new fix branches.
