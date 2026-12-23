# Lollipop Gallery

The Gallery is a curated list of packs people can install in Lollipop with one
click (`lollipop://gallery`). It is plain static files: no accounts, no uploads,
no server. Every pack is reviewed and added by hand.

This folder is the source. It will be published from its own repo
(`Djdy12/lollipop-gallery`), and Lollipop reads
`https://raw.githubusercontent.com/Djdy12/lollipop-gallery/main/index.json`.

```
gallery/
  index.json                  built by scripts/gallery-index.mjs, don't edit by hand
  packs/
    <id>.json                 the manifest you write
    <id>.lollipop-motion      the pack file (sounds and motion packs)
    <id>.lollipop-theme       the pack file (theme packs, later)
    <id>.png                  optional preview image
```

## Adding a pack

1. Put the pack file in `packs/`, named by its id: `packs/<id>.lollipop-motion`.
   Make it with Motion → Export pack in Lollipop.
2. Write its manifest, `packs/<id>.json` (shape below).
3. Run `node scripts/gallery-index.mjs`. It checks every manifest, finds the
   pack file, and writes `index.json` with each file's `bytes` and `sha256`.
4. Commit the manifest, the pack file and `index.json` together.

## The manifest: `packs/<id>.json`

A manifest is an index entry minus `file`, `bytes` and `sha256` (the script
fills those in).

```json
{
  "id": "soft-clicks",
  "kind": "sounds",
  "name": "Soft Clicks",
  "description": "Quiet, round clicks for tabs, buttons and toggles.",
  "author": "Lollipop",
  "tags": ["subtle", "ui"],
  "version": "1.0.0",
  "minLollipop": "1.0.0",
  "preview": { "sounds": ["Tab open", "Toggle"] }
}
```

| Field         | Required | What it is |
|---------------|----------|------------|
| `id`          | yes | Lowercase letters, digits and `-`, 2–48 characters, starting with a letter. Unique in the Gallery and never reused. The pack file and manifest are named by it. |
| `kind`        | yes | `"sounds"` (a motion pack whose point is its sounds), `"motion"` (a motion pack: settings, animations, particles, maybe sounds) or `"theme"` (a `.lollipop-theme` file; not installable yet). |
| `name`        | yes | Shown on the card. At most 60 characters. |
| `description` | yes | One or two sentences. At most 280 characters. |
| `author`      | yes | A name or handle. At most 60 characters. |
| `tags`        | yes | 0–8 tags, each lowercase `a-z0-9-`, at most 24 characters. |
| `version`     | yes | The pack's own version, `MAJOR.MINOR.PATCH`. Bump it when the file changes. |
| `minLollipop` | yes | The oldest Lollipop it works in, `MAJOR.MINOR.PATCH` (use `"1.0.0"`). Older Lollipops show it as needing an update. |
| `preview`     | no  | An object, every field optional: `"image"`: a relative URL to a PNG/JPEG/WebP next to the manifest (at most 512 KB); `"sounds"`: names of sound items in the pack (exactly as in the pack, at most 6) that the card can play before installing. |

Unknown fields are ignored, so new ones can be added later without breaking
older Lollipops.

## `index.json` (built)

```json
{
  "lollipopGallery": 1,
  "updated": "2026-12-17T00:00:00.000Z",
  "packs": [
    {
      "id": "soft-clicks", "kind": "sounds", "name": "Soft Clicks", "...": "...",
      "file": "packs/soft-clicks.lollipop-motion",
      "bytes": 48213,
      "sha256": "9f2c…(64 lowercase hex)"
    }
  ]
}
```

- `lollipopGallery` is the format version. A Lollipop that sees a newer number
  says the Gallery needs a newer Lollipop and keeps its last copy.
- `file` and `preview.image` are relative to `index.json` (absolute `https://`
  URLs also work).
- Lollipop checks every download against `bytes` and `sha256`, and the
  15 MB pack limit, then runs it through the same checks as a pack file you
  import yourself. Packs only ever hold settings, pictures and sounds, never
  code.

## Trying it locally

Point Lollipop at a local index instead of GitHub:

```sh
LOLLIPOP_GALLERY_URL=file:///path/to/lollipop/gallery/index.json npm run dev
```

With a `file://` (or `http://localhost`) index, its pack files may use the same
scheme. Everything else must be `https://`.

`tests/fixtures/gallery/` is a small gallery the tests use; rebuild it with
`node tests/fixtures/gallery/make.mjs`.

Pack files must reach Lollipop byte for byte, or their `sha256` won't match.
`.gitattributes` keeps Git from changing their line endings
(`*.lollipop-motion -text`, `*.lollipop-theme -text`). The gallery repo needs
the same two lines.

## Rules for packs

- Sounds: MP3, WAV, OGG or WebM, at most 2 MB and 10 seconds each, at most 15 MB per pack.
- Only things you made or may share. Say where sounds came from in the description if they aren't yours.
- Submissions go through the Discord channel (Gallery → Submit a pack).
