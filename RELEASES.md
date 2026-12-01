# Releases

This cell publishes a website, not a video, so releases are rare. If one is needed (for example a data snapshot over 2 MB, which never goes into git), it follows the seed's release workflow:

1. The version is approved, with the approval recorded in `chronicle.md`.
2. The lead commits `releases/video-vN.json` (see releases/README.md) on dev and pushes a signed, annotated tag `video-vN` on that commit (only the lead is a tagger in `.github/ci/signers-pin.json`). `.github/workflows/release.yml` fetches each file over https, checks its size and SHA-256 and opens a draft release.
3. Dinis publishes the release.
