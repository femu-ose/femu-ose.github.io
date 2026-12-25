---
title: "Code structure"
description: "All FEMU code, scripts, tests and documentation live under hw/femu/, so the rest of the tree stays QEMU. A top-level femu-scripts link points to..."
mdx:
  format: md
custom_edit_url: https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/docs/development/code-structure.md
---

:::info[Mirrored from the FEMU repository]

This page is [`hw/femu/docs/development/code-structure.md`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/docs/development/code-structure.md) at FEMU `6db7c36f4` (2026-12-25), licensed GPL-2.0-or-later. Send corrections to the FEMU repository.

:::

# Code structure

All FEMU code, scripts, tests and documentation live under `hw/femu/`, so
the rest of the tree stays QEMU. A top-level `femu-scripts` link points to
`hw/femu/scripts/`, which keeps the `cd build-femu && ../femu-scripts/...`
workflow working. How the pieces fit together at run time, layer by layer,
is in [architecture](../concepts/architecture.md).

## Directory map

| Path | What is there |
| --- | --- |
| [`femu.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu.c) | QOM type `femu`, property definitions, realize/exit lifecycle, mode registration |
| [`femu-validate.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-validate.c) | Realize-time geometry, mode, and cross-property constraint validation |
| [`femu-workers.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-workers.c) | FTL main thread, multi-domain / multi-shard worker loops, and adaptive sleep |
| [`femu-subsys.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-subsys.c) | `femu-subsys` QOM type, FDP subsystem/endurance-group management, shared-namespace registry |
| [`femu-test-hooks.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-test-hooks.c) | Qtest-only `x-*` fault, hold, and synchronization QOM hooks |
| [`femu-props.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-props.c) | Help text for every `femu` and `femu-subsys` property (what `-device femu,help` prints) |
| [`nvme.h`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme.h), [`femu-ctrl.h`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-ctrl.h), [`femu-ns.h`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-ns.h), [`femu-req.h`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-req.h) | Modular controller (`FemuCtrl`), namespace (`NvmeNamespace`), and cacheline-aligned request/queue (`NvmeRequest`, `NvmeSQueue`, `NvmeCQueue`) headers |
| [`femu-ext-ops.h`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-ext-ops.h) | `FemuExtCtrlOps`: the handler table each mode exports, and its rules ([extension interface](extension-interface.md)) |
| [`nvme-admin.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme-admin.c), [`admin-identify.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/admin-identify.c), [`admin-features.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/admin-features.c), [`admin-logs.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/admin-logs.c) | Admin command dispatch, Identify builders, Get/Set Features, SMART/OCP/telemetry logs, `hiops_rammap_build()` + `MemoryListener` |
| [`nvme-caps.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme-caps.c) | What the controller advertises: the Commands Supported and Effects and Supported Log Pages entries, and the Identify bits derived from them |
| [`nvme-io.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme-io.c) | I/O commands and the poller loop that fetches submissions and posts completions |
| [`nvme-util.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme-util.c) | Deallocation state per LBA (TRIM, Write Zeroes with deallocate, DULBE), queue head and tail and completion posting helpers, poller pause and resume, the Timestamp feature |
| [`nvme-pel.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme-pel.c) | Persistent Event log and its `pel_file` |
| [`femu-stream.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-stream.c), [`femu-stream.h`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-stream.h) | Unified `FemuStateStream v2` TLV + CRC-32C binary state codec shared by live migration, TP4159, and checkpoints |
| [`femu-checkpoint.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-checkpoint.c) | Incremental persistence, chunk checksums, generation indexes and recovery |
| [`femu-persist.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-persist.c) | `persist_file`: the data backend kept across runs, and the FTL sections of `persist_ftl` |
| [`femu-sriov.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-sriov.c) | PCIe SR-IOV PF/VF capability setup, resource pools, Virtualization Management and VF inheritance |
| [`femu-migrate.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-migrate.c), [`femu-nvme-mig.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-nvme-mig.c) | Opt-in QEMU VMState live migration (`migratable=on`, including multi-shard FTL) and NVMe 2.1/2.2 TP4159 (`0x3d/3e/41/42/45`, CDQ) hardware live migration |
| [`femu-causal.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/femu-causal.c) | Critical-path wait attribution and dependency ring (`io_causes`, `io_causes_detail`) |
| [`nvme-pi.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme-pi.c) | Metadata and protection information |
| [`nvme-streams.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nvme-streams.c) | Streams directive |
| [`dma.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/dma.c) | PRP and SGL mapping, copies between guest memory and the device |
| [`intr.c`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/intr.c) | MSI-X, MSI and pin interrupts |
| [`bbssd/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/bbssd) | BlackBox mode (`bb.c`) and its FTL: geometry, data path, mapping schemes (including `ftl-map-coarse.c`), standalone Tier-2 engine (`ftl-engine.c`, `ftl-qemu.h`), read cache, GC and lines, FDP, the bridge to the NAND media layer |
| [`zns/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/zns) | ZNS mode (`zns.c`), its zone FTL (`zftl.c`) and standalone Tier-2 engine (`zftl-engine.c`) |
| [`ocssd/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/ocssd) | Open-Channel 1.2 (`oc12.c`) and 2.0 (`oc20.c`); their `flash_type` times, geometry check and vendor command 0xEE (`oc-timing.c`) |
| [`nossd/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nossd) | NoSSD mode (`nop.c`) |
| [`kvssd/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/kvssd) | Key-value mode: commands, its FTL, Identify and features |
| [`csd/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/csd) | Computational storage mode and its private commands |
| [`cxlssd/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/cxlssd) | `femu-cxl-ssd`: QOM glue (`qemu-adapter.c`), DER (`cxl-der.c` incl. `der=uffd` thread), page cache, 3D HBF `(stack, die, plane)` + 4-way LRU HBM, CXL 3.1 DCD (`dcd.c`), `femu-cxl-fabricd` client, CCA |
| [`nand/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/nand) | NAND media layer: per-cell-type timing tables, ONFI, IMPR, and plugin `decide_preempt` |
| [`backend/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/backend) | Cacheline-padded striped DRAM/sparse-file/metaonly backend that holds the emulated medium |
| [`lib/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/lib), [`inc/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/inc) | Lock-free rings, FTL victim priority queue, `O(1)` completion wheel (`cpl-queue.h`), and pure Tier-1 headers (`nvme-spec.h`, `femu-model.h`, `femu-ppa.h`, `femu-dram.h`, `femu-plugin.h`, `femu-cxl-fabric.h`) |
| [`pyfemu/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/pyfemu), [`profiles/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/profiles) | Shared Python QMP/TOML config library (`pyfemu`) and declarative SSD-DSL profiles (`profiles/*.toml`) |
| [`scripts/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/scripts), [`subsystems.json`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/subsystems.json) | Build/launch scripts, `femu-dev.py` agent/developer test router, `femu-profile.py`, model-tier and documentation checks ([scripts reference](../reference/scripts.md)) |
| [`tools/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/tools) | Standalone `femu-model`, `femu-transports` (Linux `nvme-tcp`, `vfio-user`, `io_uring` `ublk`), `femu-cxl-fabricd`, `femu-calib`, `femu-ui`, `femu-plugin-sdk`, `femu-ai-bench`, and `cca` |
| [`container/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/container) | The Containerfile for the build image and the devcontainer ([container](../getting-started/container.md)) |
| [`tests/`](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/tests) | 29 unit suites (`tests/unit/`) and modular domain qtests (`tests/qtest/femu-test-*.c`), CSD guest tests ([testing](../guides/testing.md)) |
| [`docs/`](https://github.com/MoatLab/FEMU/tree/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/hw/femu/docs) | This documentation ([doc map](../index.md)) |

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

[CONTRIBUTING.md](https://github.com/MoatLab/FEMU/blob/6db7c36f4c7dc07e6ab666bcfddc5f94aeb88bd8/CONTRIBUTING.md) has the process: style
(`checkpatch.pl`), tests, sign-off and pull requests. For a new property,
add its help text in `femu-props.c` and regenerate the property reference
([keeping the documentation correct](docs-maintenance.md)). For a new mode,
add it to the `femu_mode` enum in `nvme.h`, export its handler table as
the existing modes do, return it from `femu_ext_ops_lookup()` in `femu.c`, and add an entry to `docs/modes.py`.
