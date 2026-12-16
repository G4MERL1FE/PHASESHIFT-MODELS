# PHASESHIFT-MODELS

This repository is the public catalogue of model manifests, compatibility information, checksums, source links and licence/attribution records used by PHASESHIFT-AI.

## Catalogue rules
- Do not automatically redistribute model weights.
- Every entry must identify the original publisher and immutable source revision.
- State clearly whether weights may legally be redistributed or must be fetched from the original publisher.
- Record exact artifact hashes and sizes before a model can be installed.
- Record model and code licences separately where they differ.
- Do not mark a model installable until its source, licence, integrity and compatibility have been reviewed.

## Model lifecycle
1. Add a manifest.
2. Verify source and licence.
3. Record artifact hashes and runtime requirements.
4. Test CPU/provider compatibility.
5. Mark as experimental.
6. Promote only after quality, performance, security and licence review.
7. Preserve rollback versions where redistribution terms permit.

## Initial task identifiers
- `audio.track-analysis`
- `audio.source-separation`
- `audio.beat-tracking`
- `audio.structure-detection`
- `music.embedding`
- `dj.transition-planning`
- `dj.set-generation`

The manifest in `manifests/example-model.json` is a template only. It is not an installable model.
