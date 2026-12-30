# Changelog

## Unreleased

### Added
- `build.sh` and `run.sh`, to build the program and run the built binary.

## 0.1.0 - 2026-05-13

### Added
- CPU temperatures, overall and per core.
- GPU temperature through NVML (NVIDIA), and of the Intel integrated GPU when Linux reports it.
- `--device cpu|gpu` shows only one of them.
- `--short` prints a single line for status bars; `--json` prints JSON.
