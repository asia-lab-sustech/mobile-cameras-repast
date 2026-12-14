# `mobileCameras` runnable JARs — provenance

The TOMACS 2023 experiments ran the model through pre-built runnable JARs.
This file records, for every JAR that existed in the handover data, the
**source commit** it was built from (naming convention: `mobileCameras_<commit>.jar`),
its MD5 and size, and where it was referenced.

All commits are in this repository (`asia-lab-sustech/mobile-cameras-repast`,
formerly `Neutrino42/mobile-cameras-repast`). The JAR files themselves were
removed to save space; see `BUILD.md` for how to rebuild one.

## JARs with an exact source commit

| JAR (file name) | commit | date | commit subject | MD5 | bytes |
|---|---|---|---|---|---:|
| `mobileCameras_7ccb7e.jar` | `7ccb7e8` | 2021-06-02 | Fixed the problem of having the same random seed with different inputs | `a46fcf7d70bed8952907c7193edeeac7` | 102634077 |
| `mobileCameras_ec526a.jar` | `ec526a8` | 2021-06-02 | Fixed the problem of not printing the first time step to trace files. | `4ff6a8c0a2a6ce33dc266c72ffd57a2c` | 102634080 |
| `mobileCameras_fd218e.jar` | `fd218e9` | 2021-06-02 | Fixed problem of initial human position out of boundary | `7d93480187606d812844e70f31ba8e9b` | 102634122 |
| `mobileCameras_exp2-6e55b2.jar` | `6e55b2e` | 2021-07-02 | Added direction deviation for human movement… Simplified test scenario. | `a8bdb46f0c65eb585c0cb4bd0e0c7f66` | 102634027 |
| `mobileCameras_exp2-eb26b8.jar` | `eb26b8b` | 2021-07-03 | Removed uncertainty in human initialization | `fc5a421d687fb7f98621c67dca68e3b0` | 102634020 |
| `mobileCameras_scene1-2.jar` | `9f58ec3` | 2021-07-13 | replaced seed-based randomness with hash function. Removed random initialization. (`scene1-2` at that time) | `1ef397ffc8eb2c028ebd4674553e2c35` | 102634041 |
| `mobileCameras_04ffa0.jar` | `04ffa0e` | 2021-07-20 | Added estimation for human position | `b6c5b3619cc4e886e2bde2e3c0308ff6` | 102635921 |
| `mobileCameras_ef8d28.jar` | `ef8d284` | 2021-07-23 | Fixed a bug that prevents reading the parameter of human position uncertainty | `f7702439c0ef4304e116eb2417eeeb90` | 102635962 |
| `mobileCameras_04c78b.jar` | `04c78b3` | 2021-07-27 | Added support for not updating knowledge (tip of local branch `scene1`) | `2f2d0474dbea057aa85355df130a63e0` | 102634442 |
| `mobileCameras_61fd90.jar` | `61fd90d` | 2021-07-30 | Added CLI support for customising simulation end time | `0361ee60a72442b8b76e28e064debdea` | 102636173 |
| `mobileCameras_01105e.jar` | `01105e1` | 2021-12-07 | Added more control to the runner. Fixed printing bugs. | `79b1f608430ec52553a6387c56ae748f` | 102752392 |
| `mobileCameras_a30e48.jar` | `a30e48c` | 2021-12-10 | During initialisation, the uncovered humans/objects now will not be initialised to be within the sensing range of any camera. | `3a6b43f988f53274ffe8a84d411a16e4` | 102753370 |
| `mobileCameras_4156b4.jar` | `4156b47` | 2021-12-13 | Fixed bug when connecting to the simulation server with no port number specified. | `14773323944f5617c035a98af65b25b5` | 102753318 |
| `mobileCameras_d149663.jar` | `d149663` | 2021-12-23 | Bugs fixed … separate sense() from senseAndAct(), message buffer, stable sorting … | `717fdd774c1f04434cf32af70bfa79d7` | 102754204 |
| `mobileCameras_91cb5f6.jar` | `91cb5f6` | 2021-12-30 | Do not automatically print to stream, but print to file by default | `27bb8ae55a6966e53790766ff1d799a4` | 102754196 |

`mobileCameras_91cb5f6.jar` is the version pinned by the TOMACS 2023 runner
(`src/runner/config.yaml`: `repast_jar_path: ../simulator/runnable_jar/mobileCameras_91cb5f6.jar`).
It is also the only JAR that is still tracked in
`asia-lab-sustech/knowledge-equivalence-DT` (`src/simulator/runnable_jar/mobileCameras_91cb5f6.jar`).

## JARs without a commit-hash name (approximate provenance)

These four were exported from a working tree that had uncommitted changes, so
they cannot be tied to an exact commit. Class timestamps inside the archive
give the best available bound.

| JAR | MD5 | bytes | exported | closest commit / range | note |
|---|---|---|---:|---|---|
| `mobileCameras_old.jar` (= `mobileCameras.jar`) | `b993788ad55366e735b26ac4d7b1cac3` | 102634090 | 2021-05-31 | ≈ `819d54a` (2021-05-27, "Fixed position out of boundary issue") | newest class 2021-05-27; nothing committed between 05-27 and 06-02 |
| `mobileCameras_1.jar` | `5de69f56bea0d2d7fc09e9c5240c8b76` | 102633391 | 2021-05-27 | between `7404b1f` (2021-05-08, first commit) and `4fa8eab` (2021-05-18) | classes dated 2021-04-27 … 2021-05-09, i.e. before the 05-18 changes |
| `mobileCameras_exp2-test.jar` | `bd96e00aa3db673c0a710398096826f0` | 102634127 | 2021-07-05 | ≈ `eb26b8b` (2021-07-03) + uncommitted changes | test build, next commit `9f58ec3` is 07-13 |
| `mobileCameras_real_trace_generator-D.jar` | `9c6f877d6a57ab2794bfbb31226a5a65` | 102754204 | 2021-12-27 | ≈ `d149663` (2021-12-23) + uncommitted changes | main class is `mobileCameras.EntryPoint`, a class that was never committed; others dated 12-21 … 12-27 |

## Where each JAR was referenced

| Experiment runner | JAR used |
|---|---|
| TOMACS 2023 runner (`tomacs2023-dt-knowledge-equivalence/src/runner/config.yaml`) | `91cb5f6` |
| TOMACS 2023 default config (`src/runner/config_default.yaml`, `Main.py`) | `mobileCameras.jar` (`old`) |
| 2021 TOMACS `experiments/config.txt` (`JAR_VERSION="61fd90"`) | `61fd90` |
| 2021 TOMACS `experiments/config-history.txt` | `ef8d28`, `61fd90` (and tags `v3`, `exp2-v2`, `scene1-2-v1`) |
| `experiments_7_dec_2021/src/runner/config.yaml` | `01105e` |

## Copies on disk at the time of clean-up

31 files, 19 distinct MD5s (~3.18 GB total; the duplicates were byte-identical):

- `handover/Publications/2023 ACM_TOMACS/experiments/tomacs2023-dt-knowledge-equivalence/`
  - `jar_archive/` (8): `7ccb7e`, `ec526a`, `fd218e`, `exp2-6e55b2`, `exp2-eb26b8`, `exp2-test`, `old`, `scene1-2`
  - `src/simulator_archive/runnable_jar/` (2): `04ffa0`, `ef8d28`
  - `src/simulator/runnable_jar/` (6): `01105e`, `4156b4`, `91cb5f6` (tracked in git), `a30e48`, `d149663`, `real_trace_generator-D`
- `~/TOMACS/experiments/src/simulator/runnable_jar/` (12): `04c78b`, `04ffa0`, `61fd90`, `7ccb7e`, `ec526a`, `ef8d28`, `exp2-6e55b2`, `exp2-eb26b8`, `exp2-test`, `fd218e`, `old`, `scene1-2`
- `~/TOMACS/experiments_archive/simulator/runnable_jar/` (2): `mobileCameras.jar` (= `old`), `mobileCameras_1.jar`
- `~/TOMACS/experiments_7_dec_2021/src/simulator/runnable_jar/` (1): `01105e`
