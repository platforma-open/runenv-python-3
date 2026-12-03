# @platforma-open/milaboratories.runenv-python-3

## 1.16.3

### Patch Changes

- Updated dependencies [7145a97]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.4.0

## 1.16.2

### Patch Changes

- Updated dependencies [286159b]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.28

## 1.16.1

### Patch Changes

- Updated dependencies [9f8a0ee]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.27

## 1.16.0

### Minor Changes

- 51bbf63: Add `rapidfuzz` 3.14.6 to the Embedding Clustering run environment, for string distances such as normalized Levenshtein. It has no required dependencies and is installed with `noDeps`, like the rest of the pinned set.

### Patch Changes

- Updated dependencies [51bbf63]
  - @platforma-open/milaboratories.runenv-python-3.12.10-embedding-clustering@0.3.0

## 1.15.1

### Patch Changes

- Updated dependencies [6a3fd6a]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.7.3

## 1.15.0

### Minor Changes

- da2c5d0: Add Python 3.12.10 run environment for the Embedding Clustering block: `fast_hdbscan` 0.3.2 and `pynndescent` 0.6.0 on `numba` 0.67.0 / `llvmlite` 0.49.0 (0.62.1 / 0.45.1 on macOS-Intel, the last releases with a cp312 wheel there), with `numpy`, `scipy`, `scikit-learn`, `pandas`, `polars-lts-cpu` and `pyarrow`. Contrib `hdbscan` is not included: the block's B2 path uses `fast_hdbscan` only. The whole closure is pinned and installed with `noDeps`, so the seeded clustering is reproducible across rebuilds.

### Patch Changes

- Updated dependencies [da2c5d0]
  - @platforma-open/milaboratories.runenv-python-3.12.10-embedding-clustering@0.2.0

## 1.14.1

### Patch Changes

- Updated dependencies [6a9635a]
  - @platforma-open/milaboratories.runenv-python-3.12.10-pgen@0.3.0

## 1.14.0

### Minor Changes

- a82fae1: Add the `3.12.10-antibody-design` Python run environment for the Antibody Variant Designer block: AntiFold
  inverse folding (`torch`, `torch_geometric`), Sapiens humanness (`transformers`), SASA exposure (`freesasa`)
  and `promb`, with the whole runtime closure pinned flat.

  Both of the block's software packages install this set with pip on every run today, about 2 GiB of it. Shipping
  it as a run environment moves that cost to build time.

  torch is declared per platform. linux-x64 takes `torch==2.2.2+cpu` from `https://download.pytorch.org/whl/cpu`,
  because the PyPI wheel pulls twelve `nvidia-*` CUDA packages this block never uses; the other platforms take
  the plain pin, whose PyPI wheels are CPU builds already.

  `freesasa` is built on the runner for all five platforms — it publishes no cp312 wheel anywhere — following the
  base `3.12.10` environment. `biotite` is built on the runner for linux-aarch64 only, which has no wheel for any
  version.

  `biotite` is pinned at 0.39.0, not the 0.38.\* the block currently asks for: 0.38 publishes no wheel usable
  under Python 3.12, so the block's own bound has to move with this.

### Patch Changes

- Updated dependencies [a82fae1]
  - @platforma-open/milaboratories.runenv-python-3.12.10-antibody-design@0.2.0

## 1.13.2

### Patch Changes

- Updated dependencies [5caf8f2]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.26

## 1.13.1

### Patch Changes

- Updated dependencies [00a4080]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.25

## 1.13.0

### Minor Changes

- 04c2ade: Add the `3.12.10-hilary` Python run environment: HILARy (`hilary`, invoked as `python -m hilary`) plus its
  runtime closure, for the Lineage Trees block's clonal-lineage clustering.

  `hilary` is declared under `noDeps`, following the `3.10.21-clustcr` precedent. The builder resolves each
  declared package's closure separately, so HILARy's loose requirements (`numpy<3`, `scipy<2,>1.11`,
  `pandas<3,>=2.2`) otherwise pulled the newest of each on top of the pinned versions and vendored duplicates.

  `hilary` ships a universal `py3-none-any` wheel, so nothing here compiles.

  There is no Linux ARM64 root, and the CI matrix omits it. `atriegc`, HILARy's trie-based CDR3 neighbour
  search, publishes no Linux ARM64 wheel for any Python version, and its 0.0.4 sdist cannot substitute: it
  ships `src/main.cpp` but omits the `trie_container.hpp` header that file includes, so a source build fails at
  the first compile.

### Patch Changes

- Updated dependencies [04c2ade]
  - @platforma-open/milaboratories.runenv-python-3.12.10-hilary@0.2.0

## 1.12.0

### Minor Changes

- a2b7696: Add the `3.10.21-clustcr` Python run environment: clusTCR (`immunewatch-clustcr`, module `imw_clustcr`)
  plus its runtime closure, faiss-cpu and polars-lts-cpu, for the clusTCR Clustering block.

  Python 3.10 rather than the repo's usual 3.12.10, deliberately: clusTCR requires SciPy 1.8, which no
  Python 3.11+ release supports, and that requirement is load-bearing — on SciPy 1.8 a sparse array is still
  an `spmatrix`, which is what makes clusTCR's Markov-clustering step work, while newer SciPy breaks it and
  NumPy 2 breaks its FAISS-backed paths. Targeting 3.10 lets the package be installed and used unmodified:
  no dependency metadata skipped, no numpy ceiling, and no runtime patching in the consuming block. Intended
  to be temporary — see the package README. Python 3.10 is EOL 2026-10-31.

  `python-louvain` ships no wheel for any version and is built on the runner via `buildWheel` with an
  explicit setuptools backend, since pip's build isolation cannot reach an index for one.

### Patch Changes

- Updated dependencies [a2b7696]
  - @platforma-open/milaboratories.runenv-python-3.10.21-clustcr@0.2.0

## 1.11.6

### Patch Changes

- Updated dependencies [9365306]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.7.2

## 1.11.5

### Patch Changes

- Updated dependencies [b210ec1]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.7.1

## 1.11.4

### Patch Changes

- Updated dependencies [f5643fa]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.24

## 1.11.3

### Patch Changes

- Updated dependencies [84f0241]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.23

## 1.11.2

### Patch Changes

- Updated dependencies [e4b0c70]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.22

## 1.11.1

### Patch Changes

- Updated dependencies [e3d044e]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.21

## 1.11.0

### Minor Changes

- 203ec06: Add Python 3.12.10 run environment for the Generation Probability block: olga (CDR3 generation probability + its bundled recombination models) with numpy and polars-lts-cpu. macOS-Intel is not built (no llvmlite cp312 wheel).

### Patch Changes

- Updated dependencies [203ec06]
  - @platforma-open/milaboratories.runenv-python-3.12.10-pgen@0.2.0

## 1.10.7

### Patch Changes

- Updated dependencies [06121fd]
  - @platforma-open/milaboratories.runenv-python-3.12.10-torch-cuda@0.2.0

## 1.10.6

### Patch Changes

- Updated dependencies [3716467]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.20

## 1.10.5

### Patch Changes

- Updated dependencies [4a3167b]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.19

## 1.10.4

### Patch Changes

- Updated dependencies [f487928]
- Updated dependencies [6ad7aee]
- Updated dependencies [92eae77]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.18
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.5
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.6
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.7.0

## 1.10.3

### Patch Changes

- Updated dependencies [8e42d94]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.17

## 1.10.2

### Patch Changes

- Updated dependencies [357a47e]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.16

## 1.10.1

### Patch Changes

- Updated dependencies [6797fc5]
- Updated dependencies [e0aa0a5]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.15

## 1.10.0

### Minor Changes

- 2da5c46: New env for GPU torch

### Patch Changes

- 4e51c72: Fix incorrect merge with main
- Updated dependencies [4e51c72]
- Updated dependencies [489a5bc]
- Updated dependencies [2da5c46]
  - @platforma-open/milaboratories.runenv-python-3.12.10-clustering@0.1.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-torch-cuda@0.1.0
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.14
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.7
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-humanness@0.2.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-parapred@1.1.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.6.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.5
  - @platforma-open/milaboratories.runenv-python-3.12.10-scientific-slim@1.1.0

## 1.9.1

### Patch Changes

- Updated dependencies [2fc0fb3]
  - @platforma-open/milaboratories.runenv-python-3.12.10-clustering@0.1.0

## 1.9.0

### Minor Changes

- 4bf5fbf: add env with promb

### Patch Changes

- Updated dependencies [4bf5fbf]
  - @platforma-open/milaboratories.runenv-python-3.12.10-humanness@0.2.0

## 1.8.8

### Patch Changes

- f2d775b: PFrames bump fix
- Updated dependencies [74702b3]
- Updated dependencies [0f064f9]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.13

## 1.8.7

### Patch Changes

- Updated dependencies [a331be8]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.12

## 1.8.6

### Patch Changes

- Updated dependencies [c588982]
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.7

## 1.8.5

### Patch Changes

- Updated dependencies [c0759c1]
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.6

## 1.8.4

### Patch Changes

- Updated dependencies [1cff05a]
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.5

## 1.8.3

### Patch Changes

- Updated dependencies [3dcba78]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.11

## 1.8.2

### Patch Changes

- Updated dependencies [187cf94]
  - @platforma-open/milaboratories.runenv-python-3.12.10-scientific-slim@1.1.0

## 1.8.1

### Patch Changes

- Updated dependencies [567a6a0]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.10

## 1.8.0

### Minor Changes

- d2db78a: Add `python-3.12.10-scientific-slim` runenv variant bundling only `polars-lts-cpu`, `numpy`, `scipy`, and `pyarrow`. Intended for blocks with tabular/scientific Python stacks that do not need the full ML toolchain (TensorFlow, torch, transformers, etc.) shipped by the base `3.12.10` runenv. Bundled size is ~100 MB vs. the base runenv's ~2.5 GB.

### Patch Changes

- Updated dependencies [7fcd5da]
- Updated dependencies [d2db78a]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.9
  - @platforma-open/milaboratories.runenv-python-3.12.10-scientific-slim@1.0.1

## 1.7.12

### Patch Changes

- Updated dependencies [3a15f37]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.8

## 1.7.11

### Patch Changes

- Updated dependencies [dbdc64c]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.6.0

## 1.7.10

### Patch Changes

- Updated dependencies [d5b1787]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.7

## 1.7.9

### Patch Changes

- Updated dependencies [11b0816]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.5.0

## 1.7.8

### Patch Changes

- Updated dependencies [928b6ab]
  - @platforma-open/milaboratories.runenv-python-3.12.10-parapred@1.1.0
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.6
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.4.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.5

## 1.7.7

### Patch Changes

- Updated dependencies [4f1a703]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.6

## 1.7.6

### Patch Changes

- 51b4ffa: Technical release (import checker whitelists update)
- Updated dependencies [51b4ffa]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.5
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.4.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.5

## 1.7.5

### Patch Changes

- ca68d56: Add empty python package without dependencies to the catalogue
- 4686257: Move dependencies list from shared-config to where it should be
- Updated dependencies [4686257]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.4.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.4

## 1.7.4

### Patch Changes

- a1962c0: PFrames version bump
- Updated dependencies [a1962c0]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.4.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.4

## 1.7.3

### Patch Changes

- Technical release
- Updated dependencies
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.2
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.2
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.2
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.4.2
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.3

## 1.7.2

### Patch Changes

- Updated dependencies
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.2

## 1.7.1

### Patch Changes

- f2adb55: Technical release
- Updated dependencies [f2adb55]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.4.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.1

## 1.7.0

### Minor Changes

- e899f52: Lower glibc version requirement (2.28)

### Patch Changes

- Updated dependencies [e899f52]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.3.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.2.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.1.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.4.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.3.0

## 1.6.3

### Patch Changes

- d374c83: Python 3.10.11 dropped

## 1.6.2

### Patch Changes

- ff09dc3: polars-hash-lts-cpu - new linux package uploaded to pypi
- Updated dependencies [ff09dc3]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.27
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.25
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.27
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.0.2
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.14
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.27

## 1.6.1

### Patch Changes

- 0fc0f47: Switch to custom built lts-cpu versions of polars extentions
- Updated dependencies [0fc0f47]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.26
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.24
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.26
  - @platforma-open/milaboratories.runenv-python-3.12.10-h5ad@1.0.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.13
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.26

## 1.6.0

### Minor Changes

- 97245bb: New environment for h5ad support

## 1.5.12

### Patch Changes

- cd65181: PFrames version bump
- Updated dependencies [cd65181]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.25
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.23
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.25
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.12
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.25

## 1.5.11

### Patch Changes

- d9f683a: PFrames version bump
- Updated dependencies [d9f683a]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.24
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.22
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.24
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.11
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.24

## 1.5.10

### Patch Changes

- b116acb: PFrames version bump
- Updated dependencies [b116acb]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.23
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.21
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.23
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.10
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.23

## 1.5.9

### Patch Changes

- 681cae4: PFrames version bump
- Updated dependencies [681cae4]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.22
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.20
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.22
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.9
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.22

## 1.5.8

### Patch Changes

- 6eb48a8: PFrames version bump
- Updated dependencies [6eb48a8]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.21
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.19
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.21
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.8
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.21

## 1.5.7

### Patch Changes

- 13301aa: PFrames version bump
- Updated dependencies [13301aa]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.20
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.18
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.20
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.7
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.20

## 1.5.6

### Patch Changes

- 2e8d4d2: PFrames version bump
- Updated dependencies [2e8d4d2]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.19
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.17
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.19
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.6
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.19

## 1.5.5

### Patch Changes

- Updated dependencies [5be9552]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.5

## 1.5.4

### Patch Changes

- e43c19a: PFrames version bump
- Updated dependencies [e43c19a]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.18
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.16
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.18
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.18

## 1.5.3

### Patch Changes

- 4d0161d: PFrames version bump
- Updated dependencies [4d0161d]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.17
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.15
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.17
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.17

## 1.5.2

### Patch Changes

- Updated dependencies [3dcf03e]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.2

## 1.5.1

### Patch Changes

- Updated dependencies [9ec695a]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.1

## 1.5.0

### Minor Changes

- e702bd0: New env with RAPIDS

### Patch Changes

- Updated dependencies [e702bd0]
  - @platforma-open/milaboratories.runenv-python-3.12.10-rapids@1.3.0

## 1.4.16

### Patch Changes

- 75d9273: Fix broken python-3.12.10 by moving polars-pf to shared config
- Updated dependencies [75d9273]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.14
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.16
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.16
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.16

## 1.4.15

### Patch Changes

- 6d644b2: Update dependances for Ptabler
- Updated dependencies [6d644b2]
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.13
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.15
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.15
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.15

## 1.4.14

### Patch Changes

- ed6c06f: New deps for PAGA
- Updated dependencies [ed6c06f]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.14
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.12
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.14
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.14

## 1.4.13

### Patch Changes

- b1d9587: New dependencies for immunoMatch
- Updated dependencies [b1d9587]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.13
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.11
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.13
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.13

## 1.4.12

### Patch Changes

- Updated dependencies [01d6dd2]
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.12
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.12
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.12
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.10

## 1.4.11

### Patch Changes

- Updated dependencies [7773b41]
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.11

## 1.4.10

### Patch Changes

- 1e16f1c: Add Patsy
- Updated dependencies [1e16f1c]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.11
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.9
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.11
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.10

## 1.4.9

### Patch Changes

- 83310d7: Support Mac OS X Ventura (pip binary wheels)
- Updated dependencies [83310d7]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.10
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.8
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.10
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.9

## 1.4.8

### Patch Changes

- 76e5590: Rebuild all run environments (technocal release)
- Updated dependencies [76e5590]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.9
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.7
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.9
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.8

## 1.4.7

### Patch Changes

- a1131a9: Technical release
- Updated dependencies [a1131a9]
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.7
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.8
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.8
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.6

## 1.4.6

### Patch Changes

- 1727835: New python env for sccoda
- 9bd710a: chore: fix build
- Updated dependencies [1727835]
- Updated dependencies [9bd710a]
  - @platforma-open/milaboratories.runenv-python-3.12.10-sccoda@1.2.6

## 1.4.5

### Patch Changes

- edfa783: Polars and PyArrow update, added DuckDB dependancy
- Updated dependencies [edfa783]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.7
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.5
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.7

## 1.4.4

### Patch Changes

- f758c60: Add scikit-misc
- Updated dependencies [f758c60]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.6
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.6

## 1.4.3

### Patch Changes

- 4431644: Add pyarrow
- Updated dependencies [4431644]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.5
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.3
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.5

## 1.4.2

### Patch Changes

- 81d0c79: Patch also pip wheel embeded into virtualenv
- Updated dependencies [81d0c79]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.4
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.2
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.4

## 1.4.1

### Patch Changes

- 9a6258a: Bugfix for windows: pip install does not fail on registry access now
- Updated dependencies [9a6258a]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.3
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.3

## 1.4.0

### Minor Changes

- 09a272e: chore: add compositional-analysis libraries

### Patch Changes

- 1e025c8: revert git rule
- 6991e4a: Add harmony
- Updated dependencies [1e025c8]
- Updated dependencies [6991e4a]
- Updated dependencies [09a272e]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.2
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.2.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.2

## 1.3.1

### Patch Changes

- 95a8a0b: remove umap-learn
- 07b07f5: Add new libraries
- Updated dependencies [95a8a0b]
- Updated dependencies [07b07f5]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.1
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.1.1
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.1

## 1.3.0

### Minor Changes

- beeba22: Add scanpy and anndata to shared deps

### Patch Changes

- Updated dependencies [beeba22]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.1.0
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.1.0
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.1.0

## 1.2.5

### Patch Changes

- ff40ce8: Polars update
- Updated dependencies [ff40ce8]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.0.4
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.0.4
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.0.2

## 1.2.4

### Patch Changes

- 5d0920d: chore: build python atls
- Updated dependencies [8420d37]
- Updated dependencies [5d0920d]
  - @platforma-open/milaboratories.runenv-python-3.12.10-atls@1.0.1
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.0.3
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.0.3

## 1.2.3

### Patch Changes

- 9ef85e9: chore: add new python dist

## 1.2.2

### Patch Changes

- 39a4138: chore: update turbo.json
- Updated dependencies [39a4138]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.0.2
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.0.2

## 1.2.1

### Patch Changes

- 58df3c7: bump version for rebuild
- Updated dependencies [58df3c7]
  - @platforma-open/milaboratories.runenv-python-3.10.11@1.0.1
  - @platforma-open/milaboratories.runenv-python-3.12.10@1.0.1

## 1.2.0

### Minor Changes

- f3f1ad8: chore: switch to monorepo
