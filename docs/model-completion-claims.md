<!-- Copyright (c) 2026 Timothy Charles Holborn. Licensed under CC BY-NC-ND 4.0 -->
# Model Completion Claims — `unimelb-old-quadrangle`

- **Timestamp (UTC):** `2026-12-29T00:54:51.819254+00:00`
- **Maturity Tier:** `M1` (Track B `SOTA-11` verified binary upgrade; human art review pending)
- **Art Approval:** `"PENDING_HUMAN_REVIEW"` (never self-awarded)
- **License / Policy:** `CC-BY-NC-ND-4.0` / `PC-PAYDOWN-1.0`

## Artifact SHA-256 & Metrics
- **Primary Runtime `.10d`:** `dist/unimelb-old-quadrangle-pbr.10d` (`fed28b5fec895c4af8001f47e626eb4d79a33c1f8f3fff08d2413f27eb6f73a6`, `202816` B, `non_render_ratio=0.0`)
- **Sealed `.hmc` (`QBDL` v1):** `dist/unimelb-old-quadrangle.hmc` (`e3a7093d38986d8d80618a9708b77e159b31c5803cdd63c7a2810f0cb67e8b82`, `42192896` B, `ktx2_count=6`, `res=1024x1024`)
- **Geometry:** `4428` verts, `8400` tris, `dims=[367.5, 42.28, 367.5]`, `min_y=0.0`
- **UV Coverage:** `u=[0.126, 0.874]`, `v=[0.02, 0.98]` (`96.0%` V)
- **Materials:** `2` (`MAT5` unit factor lock `base_color=[1,1,1,1]`, `roughness=1.0`, `TXVR 0x0412`)
- **Skeletal Rig:** `has_skl2=False`

## Delivery Targets (`REQ-ASSET-01`)
| Target | Path | Status | Evidence |
|---|---|---|---|
| **Open Master (Editable)** | `dist/open-master/unimelb-old-quadrangle-open-master.json` | Sealed | `master_10d` + source `.vibe` + `.qar` backup |
| **Film (`H5`)** | `dist/derivatives/unimelb-old-quadrangle-film-h5.10d` | Generated | `sha256=d350f574fd86bde1...` |
| **Open-World Game (`H4` slim)** | `dist/derivatives/unimelb-old-quadrangle-game-h4-slim.10d` | Generated | `sha256=fed28b5fec895c4a...` |
| **Cartoon (Stylized)** | `dist/derivatives/unimelb-old-quadrangle-cartoon.10d` | Generated | `sha256=1c66165b5c843d61...` |

## Honest Open IDs
- `HG-4`: Human visual art acceptance (`art_approval: "PENDING_HUMAN_REVIEW"`).
- Note: Procedural PBR texture synthesis / neural-v2 promotion completed; hero photogrammetry/sculpting polish remains open for human art-director sign-off.
