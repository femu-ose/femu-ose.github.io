---
title: "Answer keys"
description: "For the instructor. One key for each lab:"
mdx:
  format: md
custom_edit_url: https://github.com/MoatLab/FEMU/blob/45ea1710838a4f56735c5584604f5aaccc7ab5a8/hw/femu/docs/labs/answers/README.md
---

:::info[Mirrored from the FEMU repository]

This page is [`hw/femu/docs/labs/answers/README.md`](https://github.com/MoatLab/FEMU/blob/45ea1710838a4f56735c5584604f5aaccc7ab5a8/hw/femu/docs/labs/answers/README.md) at FEMU `45ea17108` (2026-12-22), licensed GPL-2.0-or-later. Send corrections to the FEMU repository.

:::


For the instructor. One key for each lab:

| Lab | Key |
| --- | --- |
| [1 GC and WAF](../lab1-gc-and-waf.md) | [lab1-gc-and-waf-key.md](lab1-gc-and-waf-key.md) |
| [2 Hot and cold](../lab2-hot-and-cold.md) | [lab2-hot-and-cold-key.md](lab2-hot-and-cold-key.md) |
| [3 DFTL](../lab3-dftl.md) | [lab3-dftl-key.md](lab3-dftl-key.md) |
| [4 FDP](../lab4-fdp.md) | [lab4-fdp-key.md](lab4-fdp-key.md) |

The keys are public, as is all of the FEMU repository. For graded work,
change the device lines, then compute the new answers with
`lab-waf-model.py`:

```
 keep                            change
 ------------------------------  -----------------------------------------
 the method and the questions    blks_per_pl, op_pcent, gc_thres_pcent,
                                 mapping_cache_mb, the working sets (LAB_WS)
```

A value marked "to be measured" has no run behind it yet. Do not grade
a student against such a value. Grade the argument, and ask the student
to report the measured value with the `LAB` line.
