# LunaOS-Mods

Public mod catalog for [LunaOS](https://github.com/wakushik/RoLaunch) (RoLaunch).
Listed here shows up automatically on the launcher's **Browse Mods** page.

## How to submit a mod

1. Fork this repo.
2. Create a folder for your mod (e.g. `my-cool-mod/`) containing a `mod.json`
   (and optionally a `preview.png`) — see the main LunaOS repo's `MODS.md`
   for the exact `mod.json` schema.
3. Add an entry for it in `catalog.json` at the repo root, with a
   `DownloadUrl` pointing at a zip of your mod's folder (a GitHub
   "download folder as zip" link works fine).
4. Open a pull request.

Once merged, your mod appears on every LunaOS user's Browse Mods page the
next time they hit Refresh — no LunaOS update needed.

## `catalog.json` schema

```json
[
  {
    "Name": "My Cool Mod",
    "Author": "YourNameHere",
    "Version": "1.0.0",
    "Category": "Visual",
    "Description": "One or two sentences describing what this does.",
    "FolderName": "my-cool-mod",
    "DownloadUrl": "https://github.com/wakushik/LunaOS-Mods/raw/main/my-cool-mod.zip"
  }
]
```

LunaOS never executes anything from a submitted mod beyond reading its
`mod.json` as data (FastFlags only) — see the main repo's `MODS.md` for the
full safety model. Reviewers merging PRs into this repo are the actual
safety gate, so please check that a submitted `mod.json` only declares
`FastFlags` before approving.
