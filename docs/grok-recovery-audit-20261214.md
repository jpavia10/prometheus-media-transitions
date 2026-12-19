# Grok recovery audit - 14 Dec 2026

Self-audit by Grok. Not an acceptance: Muse and ChatGPT review independently. Machine-readable version: grok-recovery-audit-20261214.json (every file, SHA-256, bytes, dimensions).

**Runtime integration:** None. kit/media/manifest.json on prometheus-hub main lists the transition assets, but its transitions[] and segments[] arrays are empty and kit/media/media.mjs has zero runtime consumers (V4.1 sec 5 agrees), so no clip currently plays anywhere in production. First consumer: lab/transitions on prometheus-hub branch grok/transition-system.

**Private archive:** The untouched 12 Dec generator originals (with generator AAC audio of undocumented source and an MJPEG cover-art stream) stay in Joseph's Drive folder hub_grok_cinematic-assets_20261212 (1-ldt2I43_EXGkx2644MM6AAc2B7mJTpI). Public masters here are bit-exact video stream copies with those streams removed.

## Video clips

| Asset | Quality | WxH | s | MB | Audio | Verdict | Notes |
|---|---|---|---|---|---|---|---|
| transitions/continuity-descent-portrait@1 | standard | 720x1270 | 8.042 | 4.5 | none | **supersede** | Muse's 720x1270 review copy. Superseded by @2 (true 1080x1920/720x1280/360x640). Retained, not deleted. |
| transitions/continuity-descent-landscape@1 | standard | 1270x720 | 8.042 | 5.0 | none | **supersede** | Muse's 1270x720 review copy (non-standard width, scaled from 1088 rows). Superseded by @2 (true 1920x1080/1280x720/640x360 crop). Retained, not deleted. |
| transitions/titan-coin-dive@1 | standard | 1280x720 | 8.042 | 5.1 | none | **integrate** | Strong macro-metal relief light and descent energy. Weakness: 720p native, 8 s, ends on a generated city rather than the Titan gateway, so it is used as a mid-layer in the Titan pilot (Immersive level only) and never as the arrival frame. Generic invented coin, not from the collection. |
| transitions/athenaeum-arrival-portrait@1 | standard | 720x1280 | 6.042 | 4.8 | none | **integrate** | Best-joining clip of the set (ember iris into a library). Weakness: portrait only, 6 s, ends on a generated library, not the Athenaeum painting, so its WORLD claim is unverified against real pillar art. Used as the portrait video layer of the Athenaeum pilot, Immersive level. |
| transitions/titan-coin-dive-master@1 | ultra | 1280x720 | 8.042 | 13.4 | none | **retain** | Bit-exact video essence of the 12 Dec generator output (audio + cover art removed). Archive master for future re-cuts. |
| transitions/continuity-descent-landscape-master@1 | ultra | 1920x1088 | 8.042 | 26.6 | none | **retain** | Archive master. |
| transitions/continuity-descent-portrait-master@1 | ultra | 1088x1920 | 8.042 | 22.4 | none | **retain** | Archive master. |
| transitions/homestead-aurora-snowfall-master@1 | ultra | 1920x1088 | 8.042 | 28.0 | none | **refine** | Barely moves (camera nearly static, snowfall subtle). 'homestead' is not a V4.1 stable ID (nearest: hearth). Kept as archive master only; needs a re-generation with a stated camera move before any derivative is made. No derivative published. |
| transitions/aetherium-kaleido-portal-master@1 | ultra | 1920x1088 | 10.042 | 36.5 | none | **retain** | Spectacle material, not a navigation transition. Belongs to Carbon's atmosphere direction (Grok must not build a second atmosphere engine); offered for evaluation only. |
| transitions/continuity-descent-landscape@2 | high | 1920x1080 | 8.042 | 25.4 | none | **retain** | Corrected derivatives; SHAFT-to-IRIS connector accepted by Claude Duet on 13 Dec (as @1). Hypogeum stone shaft is the strongest atmosphere in the set. Not wired into any runtime yet. |
| transitions/continuity-descent-landscape@2 | standard | 1280x720 | 8.042 | 6.4 | none | **retain** | Corrected derivatives; SHAFT-to-IRIS connector accepted by Claude Duet on 13 Dec (as @1). Hypogeum stone shaft is the strongest atmosphere in the set. Not wired into any runtime yet. |
| transitions/continuity-descent-landscape@2 | low | 640x360 | 8.042 | 0.9 | none | **retain** | Corrected derivatives; SHAFT-to-IRIS connector accepted by Claude Duet on 13 Dec (as @1). Hypogeum stone shaft is the strongest atmosphere in the set. Not wired into any runtime yet. |
| transitions/continuity-descent-portrait@2 | high | 1080x1920 | 8.042 | 15.1 | none | **retain** | Corrected portrait derivatives of the accepted connector. |
| transitions/continuity-descent-portrait@2 | standard | 720x1280 | 8.042 | 5.1 | none | **retain** | Corrected portrait derivatives of the accepted connector. |
| transitions/continuity-descent-portrait@2 | low | 360x640 | 8.042 | 1.3 | none | **retain** | Corrected portrait derivatives of the accepted connector. |
| transitions/aetherium-kaleido-portal@1 | standard | 1280x720 | 10.042 | 14.2 | none | **retain** | 720p/360p derivatives of the kaleido master for Carbon to evaluate. 10 s; flashing risk must be checked against the flash limit before any use. |
| transitions/aetherium-kaleido-portal@1 | low | 640x360 | 10.042 | 2.8 | none | **retain** | 720p/360p derivatives of the kaleido master for Carbon to evaluate. 10 s; flashing risk must be checked against the flash limit before any use. |

## Stills and posters

| Asset | WxH | Verdict | Notes |
|---|---|---|---|
| transitions/test-card@1 | 640x360 | retain | Claude's CC0 path test card; not Grok work; untouched. |
| transitions/titan-coin-dive-poster-first@1 | 1280x720 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/titan-coin-dive-poster-last@1 | 1280x720 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/athenaeum-arrival-portrait-poster-first@1 | 720x1280 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/athenaeum-arrival-portrait-poster-last@1 | 720x1280 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/continuity-descent-landscape-poster-first@1 | 1920x1088 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/continuity-descent-landscape-poster-last@1 | 1920x1088 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/continuity-descent-portrait-poster-first@1 | 1088x1920 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/continuity-descent-portrait-poster-last@1 | 1088x1920 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/homestead-aurora-snowfall-poster-first@1 | 1920x1088 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/homestead-aurora-snowfall-poster-last@1 | 1920x1088 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/aetherium-kaleido-portal-poster-first@1 | 1920x1088 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/aetherium-kaleido-portal-poster-last@1 | 1920x1088 | integrate | Reduced-motion poster / join plate extracted 14 Dec. |
| transitions/still-anc-iris-ember-16x9@1 | 1280x720 | integrate | IRIS anchor plate: join frame between exit, connector and entrance clips; reused as threshold plate in the player. |
| transitions/still-anc-iris-ember-9x16@1 | 720x1280 | integrate | IRIS anchor plate: join frame between exit, connector and entrance clips; reused as threshold plate in the player. |
| transitions/still-key-aetherium-throw-everything-16x9@1 | 1280x720 | retain | Concept illustration only, not an implementation. |
| transitions/still-key-aurora-town-16x9@1 | 1280x720 | retain | Concept illustration only. |
| transitions/still-key-coin-city-16x9@1 | 1280x720 | retain | Concept still (coin relief becoming a city); not used in a runtime path. |
| transitions/still-key-coin-macro-16x9@1 | 1280x720 | integrate | Layer plate for the Titan pilot (raking-light relief). Generic invented coin. |
| transitions/still-key-hypogeum-descent-16x9@1 | 1280x720 | integrate | Poster/plate for the continuity descent connector. |
| transitions/still-key-hypogeum-descent-9x16@1 | 720x1280 | integrate | Poster/plate for the continuity descent connector. |
| transitions/still-key-oneiros-dream-cinema-16x9@1 | 1280x720 | retain | Concept illustration only (Oneiros pillar proposal). |
| transitions/still-key-portal-kaleido-16x9@1 | 1280x720 | retain | Concept illustration only. |
| transitions/still-key-speculum-mirror-town-16x9@1 | 1280x720 | retain | Concept illustration only. |

## Honest limits

- Every generated still is native 1280x720 (or 720x1280). Nothing here is upscaled; no upscale is claimed as native.
- Generated clips are 8-10 s; both-ends-fixed clips came out at 720p. 1080p clips carried 8 padding rows (1088), now cropped to a true 1080 in derivatives.
- Generator audio had no documented source, so every published file is silent. Pilot sound is synthesized live with Web Audio (original).
- The tools do not report the underlying model name, so provenance records 'Grok built-in generation tool' rather than a model.
- No clip was regenerated for statistics. The aurora clip is marked refine, not retired; no replacement exists yet, so nothing is retired.
