# test-tauargus-engine

Testing https://github.com/trygu/tauargus-engine

## Objectives

Test the following:

- Protection intervals
- Zero values (with non-zero frequencies)
- Hierarchies
- Different suppression methods (especially Modular)
- Consistency of suppression patterns
- `tab_multi_manager()`
- End-to-end workflow
- etc.

## Installing rtauargus.native on LS3

- Open an RStudio service on LS3 via Florp.
- [Download](https://github.com/trygu/rtauargus.native/releases) the archive of the latest version of `tauargus-engine-linux` (`linux-x86_64.tar.gz`), then upload it to your RStudio working directory. (If accessing LS3 through AUS, you need to copy this archive to your Z: drive.)
- Install the package via **Packages > Install > Install From Package Archive File (tar.gz)**.

## Installing rtauargus.native on AUS

- Open RStudio.
- [Download](https://github.com/trygu/rtauargus.native/releases) the archive of the latest version of `rtauargus.native` (`rtauargus.native_1.X.X-0.X.X.zip`), then upload it to your RStudio working directory. (If accessing LS3 through AUS, you need to copy this archive to your Z: drive.)
- Install the package via **Packages > Install > Install From Package Archive File (zip)**.

## Secret-setting files

Folders prefixed with `tauargus_engine_files` contain files generated using `rtauargus.native` and `tauargus-engine`.

The `tauargus_files` folder contains files generated using `rtauargus` and `Tau-Argus.exe`.