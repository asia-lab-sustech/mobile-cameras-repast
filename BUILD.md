# Building the `mobileCameras` runnable JAR

`mobileCameras` is a Repast Simphony model. During the TOMACS 2023
(*Knowledge Equivalence in Digital Twins of Intelligent Systems*) experiments it
was run as a self-contained "runnable JAR" (the `mobileCameras_<hash>.jar` files),
started from Python through py4j or directly with `java -jar`.

The JAR is **not** built by a checked-in build script: it is exported from an
Eclipse workspace with the Repast Simphony plug-ins installed. This file records
the procedure so a JAR can be regenerated.

## Prerequisites

- Eclipse IDE (any recent Java EE / plug-in development edition works)
- **Repast Simphony 2.8.x** installed as an Eclipse plug-in
  (the original workspace was created on macOS with Repast Simphony 2.8.0;
  `Repast.settings` / `Repast.registry` refer to 2.8.0)
- A JDK compatible with Repast Simphony 2.8 (Java 8 or 11)
- This repository checked out (it is an Eclipse project: `.project`, `.classpath`,
  `.settings/`, `Repast.settings`, `mobileCameras.rs/` scenario folder)

## Steps

1. In Eclipse: **File → Import → General → Existing Projects into Workspace**,
   select this repository folder. The `.classpath` already declares:
   - source folders `src` and `test`
   - `REPAST_SIMPHONY_SUPPORT`, `GROOVY_SUPPORT`, `GROOVY_DSL_SUPPORT`,
     `JRE_CONTAINER`, `JUNIT_CONTAINER/4`
   - library `lib/py4j0.10.9.2.jar`
2. Check out / reset the working tree to the commit you want to build
   (see `JARS.md` for the commit behind each JAR hash; by default `master`, i.e.
   the last version used by the TOMACS runner: `91cb5f6`).
3. Make sure the scenario folder `mobileCameras.rs/` is the one you want
   (`parameters.xml`, `scenario.xml`, `context.xml`, `styles/`, ...).
4. **File → Export → Java → Runnable JAR file**
   - Launch configuration: the configuration that runs `mobileCameras.TestMain_2`
     (the `Rsrc-Main-Class` of every exported JAR is `mobileCameras.TestMain_2`)
   - Export destination: e.g. `mobileCameras_<commit>.jar`
   - Library handling: **Package required libraries into generated JAR**
     (this is why the file is ~98 MB: it contains the whole Repast runtime,
     groovy, batik, jogl, jai, ... as nested JARs; only about a dozen classes
     in the archive are the model itself under `mobileCameras/`)
5. The `real_trace_generator-D` variant used `mobileCameras.EntryPoint` as
   `Rsrc-Main-Class` (a small tool that generates traces; the `EntryPoint`
   class was never committed — treat that JAR as a lost variant).
6. Rename the result to `mobileCameras_<7-char commit>.jar` (the historical
   naming convention; the suffix is the short commit hash of the source tree).

## Notes

- Re-running the export does **not** reproduce the old JAR byte-for-byte
  (timestamps, jar entry order, JDK version differ). `JARS.md` lists the
  MD5 of each original JAR so old files can be identified.
- The JARs are deliberately **not** stored in git (each ~98 MB); they were
  deleted from the handover disk to save space. This repository + `JARS.md`
  is the authoritative record of what each JAR was built from. Only
  `mobileCameras_91cb5f6.jar` is still tracked in
  `asia-lab-sustech/knowledge-equivalence-DT` (`src/simulator/runnable_jar/`).
- `py4j` is only needed for the Python ↔ Java `SimServer` bridge
  (`src/runner/SimServer.py`); it is bundled inside the runnable JAR as well.
