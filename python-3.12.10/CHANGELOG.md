# @platforma-open/milaboratories.runenv-python-3.12.10

## 1.4.0

### Minor Changes

- 7145a97: Add edlib

## 1.3.28

### Patch Changes

- 286159b: PFrames bump: polars-pf 1.3.1. Fixes Rust advisories in arrow, rustix and zstd (RUSTSEC-2026-0442, RUSTSEC-2026-0486, RUSTSEC-2026-0391, RUSTSEC-2026-0398, RUSTSEC-2026-0403); no functional change.

## 1.3.27

### Patch Changes

- 9f8a0ee: PFrames bump: polars-pf 1.2.0. Joins on Int or Long axes of JsonPartitioned columns now give the correct rows; before, keys stored in string order (1, 10, 2) gave missed matches and duplicate rows. Outer joins of same-axis columns no longer sort the secondary rows again, and result tables use smaller compressed row groups, which lowers peak memory.

## 1.3.26

### Patch Changes

- 5caf8f2: PFrames bump: polars-pf 1.1.61. The pframes-rs release no longer ships debug info in its native binaries.

## 1.3.25

### Patch Changes

- 00a4080: PFrames bump: polars-pf 1.1.60. Wide joins of hundreds of same-axis columns no longer overflow the engine thread stack.

## 1.3.24

### Patch Changes

- f5643fa: PFrames bump

## 1.3.23

### Patch Changes

- 84f0241: Add `hdbscan==0.8.44` (scikit-learn-contrib HDBSCAN) to the Python 3.12.10 runenv. Built from prebuilt wheels on linux-x64, macOS (universal2) and win-x64; compiled from the Cython sources on the native runner for linux-aarch64 (no ARM64 wheel on PyPI). Provides density-based clustering with out-of-sample assignment (`approximate_predict`), enabling the embedding-clustering block's large-dataset path.

## 1.3.22

### Patch Changes

- e4b0c70: PFrames bump

## 1.3.21

### Patch Changes

- e3d044e: PFrames bump

## 1.3.20

### Patch Changes

- 3716467: PFrames bump

## 1.3.19

### Patch Changes

- 4a3167b: PFrames bump

## 1.3.18

### Patch Changes

- f487928: Fix whitelists on windows
- 6ad7aee: PFrames bump

## 1.3.17

### Patch Changes

- 8e42d94: PFrames update

## 1.3.16

### Patch Changes

- 357a47e: Add freesasa 2.2.1 to python-3.12.10 with cross-platform source builds (linux-x64, linux-aarch64, macosx-x64, macosx-aarch64, windows-x64). Windows requires MSVC activation (vcvars) before `pip wheel` runs setuptools; that's handled at the shared runner workflow via `milaboratory/github-ci/actions/setup-msvc-dev-cmd@v4`, not by the runenv builder.

## 1.3.15

### Patch Changes

- 6797fc5: Add atriegc==0.0.4 for the clonotype-convergence block. linux-aarch64 has no upstream wheel; built from source there (same pattern as parasail).
- e0aa0a5: Add Levenshtein==0.27.3 + rapidfuzz==3.14.5 for the clonotype-convergence block's cluster filter (vendored `output_HC.py` uses `from Levenshtein import distance`).

## 1.3.14

### Patch Changes

- 489a5bc: PFrames bump

## 1.3.13

### Patch Changes

- 74702b3: PFrames update
- 0f064f9: Fix checker after PFrames bump

## 1.3.12

### Patch Changes

- a331be8: PyArrow version update

## 1.3.11

### Patch Changes

- 3dcba78: Add tmtools dependency

## 1.3.10

### Patch Changes

- 567a6a0: Bump `polars-pf` from 1.1.27 to 1.1.31 in the `python-3.12.10` runenv.

## 1.3.9

### Patch Changes

- 7fcd5da: Bump `polars-pf` from 1.1.26 to 1.1.27 in the `python-3.12.10` runenv.

## 1.3.8

### Patch Changes

- 3a15f37: Update polars-pf to 1.1.25

## 1.3.7

### Patch Changes

- d5b1787: Add biopython

## 1.3.6

### Patch Changes

- 4f1a703: Add Fa2

## 1.3.5

### Patch Changes

- 51b4ffa: Technical release (import checker whitelists update)

## 1.3.4

### Patch Changes

- 4686257: Move dependencies list from shared-config to where it should be

## 1.3.3

### Patch Changes

- a1962c0: PFrames version bump

## 1.3.2

### Patch Changes

- Technical release

## 1.3.1

### Patch Changes

- f2adb55: Technical release

## 1.3.0

### Minor Changes

- e899f52: Lower glibc version requirement (2.28)

## 1.2.25

### Patch Changes

- ff09dc3: polars-hash-lts-cpu - new linux package uploaded to pypi

## 1.2.24

### Patch Changes

- 0fc0f47: Switch to custom built lts-cpu versions of polars extentions

## 1.2.23

### Patch Changes

- cd65181: PFrames version bump

## 1.2.22

### Patch Changes

- d9f683a: PFrames version bump

## 1.2.21

### Patch Changes

- b116acb: PFrames version bump

## 1.2.20

### Patch Changes

- 681cae4: PFrames version bump

## 1.2.19

### Patch Changes

- 6eb48a8: PFrames version bump

## 1.2.18

### Patch Changes

- 13301aa: PFrames version bump

## 1.2.17

### Patch Changes

- 2e8d4d2: PFrames version bump

## 1.2.16

### Patch Changes

- e43c19a: PFrames version bump

## 1.2.15

### Patch Changes

- 4d0161d: PFrames version bump

## 1.2.14

### Patch Changes

- 75d9273: Fix broken python-3.12.10 by moving polars-pf to shared config

## 1.2.13

### Patch Changes

- 6d644b2: Update dependances for Ptabler

## 1.2.12

### Patch Changes

- ed6c06f: New deps for PAGA

## 1.2.11

### Patch Changes

- b1d9587: New dependencies for immunoMatch

## 1.2.10

### Patch Changes

- 01d6dd2: Technical release

## 1.2.9

### Patch Changes

- 1e16f1c: Add Patsy

## 1.2.8

### Patch Changes

- 83310d7: Support Mac OS X Ventura (pip binary wheels)

## 1.2.7

### Patch Changes

- 76e5590: Rebuild all run environments (technocal release)

## 1.2.6

### Patch Changes

- a1131a9: Technical release

## 1.2.5

### Patch Changes

- edfa783: Polars and PyArrow update, added DuckDB dependancy

## 1.2.4

### Patch Changes

- f758c60: Add scikit-misc

## 1.2.3

### Patch Changes

- 4431644: Add pyarrow

## 1.2.2

### Patch Changes

- 81d0c79: Patch also pip wheel embeded into virtualenv

## 1.2.1

### Patch Changes

- 9a6258a: Bugfix for windows: pip install does not fail on registry access now

## 1.2.0

### Minor Changes

- 09a272e: chore: add compositional-analysis libraries

### Patch Changes

- 1e025c8: revert git rule
- 6991e4a: Add harmony

## 1.1.1

### Patch Changes

- 95a8a0b: remove umap-learn
- 07b07f5: Add new libraries

## 1.1.0

### Minor Changes

- beeba22: Add scanpy and anndata to shared deps

## 1.0.4

### Patch Changes

- ff40ce8: Polars update

## 1.0.3

### Patch Changes

- 8420d37: chore: add new python
- 5d0920d: chore: build python atls

## 1.0.2

### Patch Changes

- 39a4138: chore: update turbo.json

## 1.0.1

### Patch Changes

- 58df3c7: bump version for rebuild
