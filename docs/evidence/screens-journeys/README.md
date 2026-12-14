# Destination journeys: key frames, contact sheets and test JSON (Grok, 14 Dec 2026)

Evidence for hub draft PRs #104 (Foundry Quarter, `grok/destinations-foundry-quarter` 5292de14), #105 (Harbor + neutral Midas, `grok/destinations-harbor` d4576e02) and #108 (Foundry WebGL setup off the first frame, `grok/destinations-foundry-glasync` 06660173), plus contact sheets for the earlier batches (#86, #89, #90, #96, #97).

- **Capture:** `lab/transitions/test/sweep-destinations.mjs` in headless Chrome with SwiftShader at **emulated** viewports (390x844 at dsf 3, 3440x1440 at dsf 1). Not physical devices.
- **Frames** (`batch8-foundry/`, `batch9-harbor/`): native capture size, JPEG q74, Immersive, taken at 1200, 2600, 4200 and 5600 ms (threshold, passage, planned-interior preview or Midas neutral vestibule, opening).
- **Sheets** (`sheets/`): downscaled contact sheets made with PIL from those frames. They are not native resolution.
- **Imagery:** procedural canvas drawn live by `lab/transitions/pilots/scenes.mjs` over the hub's existing exterior plates (provenance in the hub's `lab/transitions/PROVENANCE.md`). No generated or paid media.
- **Interiors** are planned placeholders, captioned as such on screen. Midas is a protected gateway: stone and light only, no interior preview.
- **json/:** sweep results, verify.mjs, realnav.mjs, review-fixtures.mjs and the Foundry first-frame bench (before and after).
- **Hashes:** SHA-256 for every file is in `SHA256SUMS`.

## Final all-42 sweep (final42-sweep/, 14 Dec 2026)
Sweep of all 42 destinations at Immersive, one frame per destination at 3000 ms, at four **emulated** viewports: phone 390x844, land 844x390, desk 1440x900, uw 3440x1440. Hub revision grok/destinations-foundry-glasync 06660173 (PR #108). Frames are native capture size. Per-viewport sweep JSON and logs are included, and final42-summary.json holds the summary. Headless Chrome with SwiftShader; not physical devices.
