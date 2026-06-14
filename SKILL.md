---
name: vfx-brief
description: Scope a VFX brief — shot-by-shot methodology, complexity/risk, asset list, and on-set requirements (plates, markers, data) bridging capture to the finished image.
type: acquired
company: Rukuö Pictures
slash-command: /vfx-brief
---

# /vfx-brief — VFX scope & shot breakdown

**Primary owner: SIWÖ (VFX Supervisor).** Defines what is done in VFX, how, at
what complexity, and what set must capture for it to work.

## When to invoke

- `/screenplay-breakdown` flags VFX scenes, or the director's vision implies
  effects/set extension/virtual production.
- A standalone VFX package is commissioned.

## Inputs

- Script/breakdown, director's treatment (WÖTSÖ), shot list (DÌWÖ)
- Production design practical/virtual boundary (KÀLÖ)
- Schedule/cost constraints (ÙTÖ); upstream asset availability (GoldStone Forge)

## Procedure

Per VFX shot:
1. **Shot ID** + scene reference + brief description.
2. **Methodology** — comp / set extension / full CG / virtual production / cleanup.
3. **Asset list** — models, textures, sims, matte paintings (flag what can be
   acquired vs. built; scope ad-hoc CG hires: SU, WETSO, TKA, DAWA, TEWA).
4. **On-set requirements** — clean plates, tracking markers, HDRI/lighting
   reference, camera/lens data, measurements (hand to DÌWÖ/KÀLÖ).
5. **Complexity / risk** — low/med/high + key risk for ÙTÖ's plan.
6. **Pipeline** — engine/renderer/comp tools proposed via `/tech-evaluate`.

Roll up: shot count by complexity, asset list, hire/acquire needs.

## Outputs

- `vfx-brief.md` + shot breakdown under `company/products/vfx-briefs/<work>/`
- On-set VFX requirements sheet for production
- ATLAS task status via `atlas_cli.py log-task`

## Quality gate

SÒRKULA `/review`. Every VFX shot must have a methodology and an on-set
requirement (or an explicit "all-CG, no plate") — no unscoped shots.
