# assets/ - Generated Schemas

## OVERVIEW

Checked-in JSON artifacts consumed by editors, CLIs, installers, and published packages. This directory is output, not the source of configuration or help contracts.

`oh-my-opencode.schema.json` and `omo.schema.json` are written only by the release (#13256): the release stamp runs `bun script/build-schema.ts assets` and commits them in the release-state PR, so the documented raw URL describes the last release, not the tip of `dev`. The changelog gate refuses either file in any other PR.

## STRUCTURE

```
assets/
├── oh-my-opencode.schema.json   # OpenCode edition config schema (script marks it LEGACY; still published)
├── omo.schema.json              # Harness-neutral omo.json / omo.jsonc schema
└── help/                        # Machine-readable CLI help result schemas
    ├── acp.schema.json          # ACP server status output
    ├── doctor.schema.json       # doctor diagnostic output
    ├── sandbox.schema.json      # sandbox environment output
    └── status.schema.json       # system status output
```

## SOURCE OF TRUTH

Map by GENERATOR, not by file - one command writes several artifacts:

| Generator | Zod source | Writes |
|-----------|------------|--------|
| `bun run build:schema` (`script/build-schema.ts`) | `packages/omo-config-core/src/schema` + `packages/omo-opencode/src/config/schema` | `dist/omo.schema.json`, `dist/oh-my-opencode.schema.json` (never `assets/`) |
| `bun run build:omo-schema` (`script/build-omo-schema.ts`) | omo document only | `dist/omo.schema.json` |
| `bun script/build-schema.ts assets` (release stamp only) | `packages/omo-config-core/src/schema` + `packages/omo-opencode/src/config/schema` | `assets/omo.schema.json`, `assets/oh-my-opencode.schema.json` (#13256) |
| `bun run script/build-help-schemas.ts` | `packages/omo-opencode/src/help/schema/{doctor,status,sandbox,acp}.ts` | all four `assets/help/*.schema.json` |

- `dist/oh-my-opencode.schema.json` is the published package export (package.json `"./schema.json"`); it regenerates ONLY via `build:schema`.
- All artifacts are draft-07 with `$id` pinned to raw.githubusercontent.com dev-branch URLs.

## COMMANDS

```bash
bun run build:schema                   # writes dist/omo.schema.json + dist/oh-my-opencode.schema.json, never assets/
bun run build:omo-schema               # writes dist/omo.schema.json
bun run script/build-help-schemas.ts   # assets/help/*.schema.json
bun test tests/omo-schema-freshness.test.ts
```

## CONVENTIONS

- The freshness gate (`tests/omo-schema-freshness.test.ts`) covers ONLY `omo.schema.json`; help schemas rely on the commit-with-source-change convention, while config schemas are written only by the release (#13256).
- Help schemas: regenerate after changing a help definition and commit the output with that change.
- Config schemas: never commit them in a PR. Change the Zod source only; the next release regenerates both files.
- Review diffs for accidental field removal, default changes, or stale descriptions.

## ANTI-PATTERNS

- Never hand-edit generated JSON.
- Never fix a freshness test by weakening or deleting the assertion.
- Never update only one schema copy when a shared source feeds multiple artifacts (`bun script/build-schema.ts assets` writes both asset schemas).
