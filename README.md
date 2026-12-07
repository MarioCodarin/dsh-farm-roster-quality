# dsh-farm-roster-quality

Code, dependency and plugin quality presets.

This roster pack owns the `quality` agent family. Every preset keeps peer delegation to the whole known roster and an independent reviewer path.

## Install

```sh
dsh plugin --profile <profile> add ./farm-roster-quality
```

Or link it from this checkout and list `dsh-farm-roster-quality` in `dsh.profile.bundles`.

## Generated files

- `patches/roster.yml`
- `package.json` — manifest, DSH engine range and patch order
- `README.md`, `LICENSE`, `scripts/verify.mjs`, `.github/workflows/ci.yml`

Regenerate from the monorepo with `npm run harness:render`. Check drift with
`npm run harness:check`. A patch replaces a row's whole config, never a partial merge.

## Remove

Remove the package from the profile, or delete it from `profiles/farm-profiles.yaml` and run
the generator. No other plugin needs an edit.
