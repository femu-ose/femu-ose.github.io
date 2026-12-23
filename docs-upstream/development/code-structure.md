---
title: "Code structure"
description: "All FEMU code, scripts, tests and documentation live under hw/femu/, so the rest of the tree stays QEMU. A top-level femu-scripts link points to..."
mdx:
  format: md
custom_edit_url: https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/docs/development/code-structure.md
---

:::info[Mirrored from the FEMU repository]

This page is [`hw/femu/docs/development/code-structure.md`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/docs/development/code-structure.md) at FEMU `571ff9b08` (2026-12-23), licensed GPL-2.0-or-later. Send corrections to the FEMU repository.

:::


All FEMU code, scripts, tests and documentation live under `hw/femu/`, so
the rest of the tree stays QEMU. A top-level `femu-scripts` link points to
`hw/femu/scripts/`, which keeps the `cd build-femu && ../femu-scripts/...`
workflow working. How the pieces fit together at run time, layer by layer,
is in [architecture](../concepts/architecture.md).

## Directory map

![The FEMU source tree under hw/femu/: the NVMe controller files at the top level, one directory per mode, the shared media and library code, and the scripts, tests, tools and docs around them.](/img/manual/dev-repo.svg)

*Figure: The FEMU source tree under `hw/femu/`: the NVMe controller files at the top level, one directory per mode, the shared media and library code, and the scripts, tests, tools and docs around them.*

| Path | What is there |
| --- | --- |
| [`femu.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu.c) | QOM types `femu` and `femu-subsys`, property definitions, realize and exit, the FTL thread, mode registration |
| [`femu-props.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu-props.c) | Help text for every `femu` and `femu-subsys` property (what `-device femu,help` prints) |
| [`nvme.h`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme.h) | NVMe structures, the `femu_mode` enum and the controller state `FemuCtrl` |
| [`femu-ext-ops.h`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu-ext-ops.h) | `FemuExtCtrlOps`: the handler table each mode exports, and its rules ([extension interface](extension-interface.md)) |
| [`nvme-admin.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme-admin.c) | Admin commands, starting the pollers, namespace management, asynchronous events |
| [`nvme-caps.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme-caps.c) | What the controller advertises: the Commands Supported and Effects and Supported Log Pages entries, and the Identify bits derived from them |
| [`nvme-io.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme-io.c) | I/O commands and the poller loop that fetches submissions and posts completions |
| [`nvme-util.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme-util.c) | Deallocation state per LBA (TRIM, Write Zeroes with deallocate, DULBE), queue head and tail and completion posting helpers, poller pause and resume, the Timestamp feature |
| [`nvme-pel.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme-pel.c) | Persistent Event log and its `pel_file` |
| [`femu-checkpoint.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu-checkpoint.c) | Incremental persistence, chunk checksums, generation indexes and recovery |
| [`femu-persist.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu-persist.c) | `persist_file`: the data backend kept across runs, and the FTL sections of `persist_ftl` |
| [`femu-sriov.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu-sriov.c) | PCIe SR-IOV PF/VF capability setup, resource pools, Virtualization Management and VF inheritance |
| [`femu-migrate.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu-migrate.c) | Opt-in QEMU VMState live migration (`migratable=on`), switchover quiesce and config-digest checks |
| [`femu-causal.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/femu-causal.c) | Critical-path wait attribution and dependency ring (`io_causes`, `io_causes_detail`) |
| [`nvme-pi.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme-pi.c) | Metadata and protection information |
| [`nvme-streams.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nvme-streams.c) | Streams directive |
| [`dma.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/dma.c) | PRP and SGL mapping, copies between guest memory and the device |
| [`intr.c`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/intr.c) | MSI-X, MSI and pin interrupts |
| [`bbssd/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/bbssd) | BlackBox mode (`bb.c`) and its FTL: geometry, data path, mapping schemes (including `ftl-map-coarse.c`), standalone Tier-2 engine (`ftl-engine.c`, `ftl-qemu.h`), read cache, GC and lines, FDP, the bridge to the NAND media layer |
| [`zns/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/zns) | ZNS mode (`zns.c`), its zone FTL (`zftl.c`) and standalone Tier-2 engine (`zftl-engine.c`) |
| [`ocssd/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/ocssd) | Open-Channel 1.2 (`oc12.c`) and 2.0 (`oc20.c`); their `flash_type` times, geometry check and vendor command 0xEE (`oc-timing.c`) |
| [`nossd/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nossd) | NoSSD mode (`nop.c`) |
| [`kvssd/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/kvssd) | Key-value mode: commands, its FTL, Identify and features |
| [`csd/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/csd) | Computational storage mode and its private commands |
| [`cxlssd/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/cxlssd) | `femu-cxl-ssd`: QOM glue, the page cache, the DER modes, the caching API, CXL 3.1 DCD (`dcd.c`) |
| [`nand/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/nand) | NAND media layer: per-cell-type timing tables and the timing of each operation |
| [`backend/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/backend) | The DRAM backend that holds the emulated medium |
| [`lib/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/lib), [`inc/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/inc) | Lock-free rings, FTL victim priority queue, `O(1)` poller completion deadline queue (`inc/cpl-queue.h`), and public Tier-1 model types (`inc/femu-model.h`) |
| [`scripts/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/scripts) | Build and launch scripts, configs, guest tools, model-tier and documentation checks ([scripts reference](../reference/scripts.md)) |
| [`tools/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/tools) | Guest tools for the CXL caching API (`tools/cca/`) and the standalone `femu-model` runner (`tools/femu-model/`) |
| [`container/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/container) | The Containerfile for the build image and the devcontainer ([container](../getting-started/container.md)) |
| [`tests/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/tests) | Unit tests, the qtest file, CSD guest tests ([testing](../guides/testing.md)) |
| [`docs/`](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/hw/femu/docs) | This documentation ([doc map](../index.md)) |

## Model/engine dependency tiers

Core storage and media models are kept independent of QEMU device glue so
they can be built and verified standalone (via `tools/femu-model/` and
`scripts/femu-diff-replay.py`). `hw/femu/scripts/check-model-deps.py`
enforces two boundaries:

- **Tier 1** (`inc/femu-model.h`, `bbssd/*-math.h`, `bbssd/ftl-index.h`,
  `zns/zns-math.h`): standard C headers only; no QEMU or GLib headers.
- **Tier 2** (`bbssd/ftl-engine.c`, `bbssd/ftl-map*.c`, `zns/zftl-engine.c`,
  `nand/`, `kvssd/kv-*.c`, `femu-causal.c`): standard C, GLib and `qemuutil`
  only; no `nvme.h`, `hw/*`, `system/*`, `exec/*`, `migration/*`, frontend
  types (`FemuCtrl`, `NvmeRequest`, queues) or BQL calls.

## Making a change

![Contributing a change: one logical change with a failing test and its docs, checked locally with checkpatch, make check and make check-docs, then the four CI jobs run on the pull request.](/img/manual/dev-workflow.svg)

*Figure: Contributing a change: one logical change with a failing test and its docs, checked locally with checkpatch, `make check` and `make check-docs`, then the four CI jobs run on the pull request.*

[CONTRIBUTING.md](https://github.com/MoatLab/FEMU/blob/571ff9b0881370c20966aa6477c54e9767976f69/CONTRIBUTING.md) has the process: style
(`checkpatch.pl`), tests, sign-off and pull requests. For a new property,
add its help text in `femu-props.c` and regenerate the property reference
([keeping the documentation correct](docs-maintenance.md)). For a new mode,
add it to the `femu_mode` enum in `nvme.h`, export its handler table as
the existing modes do, return it from `femu_ext_ops_lookup()` in `femu.c`, and add an entry to `docs/modes.py`.
