# Release manifests

One file per release, named after its tag, for example `releases/video-v1.json`. Commit it on dev, then push the signed tag on that commit. `.github/workflows/release.yml` downloads each file, checks it and opens a draft release; Dinis publishes.

```json
{
  "title": "v1: what this is",
  "notes": "What this version is and what changed; who approved it (also in chronicle.md).",
  "files": [
    {"name": "file-name.ext", "url": "https://...", "size": 123456789, "sha256": "64 hex characters"}
  ]
}
```

Files come from an https `url` only. Vault sources are refused: a vault read key in a public file is a published key.
