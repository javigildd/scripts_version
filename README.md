# scripts_version

Latest published version of each of javigildd's commercial AE scripts. Each panel fetches its own JSON on boot and shows an "update available" hint next to its version when a newer release exists.

## Files

- `Sidekick_version.json`
- `Forge_version.json`
- `Codeblock_version.json`
- `Colorswatch_version.json`

## Format

```json
{
  "name": "Sidekick",
  "version": "0.1.42",
  "updated": "2026-05-10"
}
```

`version` is the only field the panel reads. The rest is bookkeeping. Do not add a `repo` (or any link back to the source repo) — these JSONs are public; we don't want to hand scrapers a map to the source.

## Raw URL pattern

Panels fetch:

```
https://raw.githubusercontent.com/javigildd/scripts_version/main/<Name>_version.json
```

## Releasing a new version

When you ship a new version of a script:

1. Bump the version inside the script's own repo (manifest, package.json, version constants).
2. Update the corresponding JSON here — change `version` and `updated`, commit, push.

Step 2 is what triggers the in-panel update notice. If you forget it, no user gets notified.
