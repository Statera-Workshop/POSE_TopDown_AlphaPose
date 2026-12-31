# POSE_TopDown_AlphaPose

**PAI-SG Phase 11 `AlphaPose` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| AlphaPose | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.998 | 8 / 8 |

## Method

Person detector, crop, single-person network with integral regression and pose NMS. The tracking part is not included. Reference: the mean pose placed on the TRUE centre and height of every figure (information the model does not get); minimum = reference + 0.10, fixed before the runs.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Fang et al., AlphaPose: Whole-body regional multi-person pose estimation and tracking in real-time, IEEE TPAMI 2023

## Results

Data: synthetic articulated figures drawn on textured background (no human images); 512 fixed test images with 1-3 figures (128x192).

Value: joint F1: joints within 10 % of the figure height, figures matched one to one, extra figures count as errors.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_alphapose` | 0.998 | 0.672 | 0.772 | 1.384 -> 0.086 | pass |
| 778 | `pp_alphapose_s778` | 0.999 | 0.671 | 0.771 | 1.205 -> 0.088 | pass |
| 779 | `pp_alphapose_s779` | 0.998 | 0.673 | 0.773 | 1.068 -> 0.088 | pass |
| 780 | `pp_alphapose_s780` | 0.999 | 0.671 | 0.771 | 1.127 -> 0.086 | pass |
| 781 | `pp_alphapose_s781` | 0.999 | 0.674 | 0.774 | 3.566 -> 0.090 | pass |
| 782 | `pp_alphapose_s782` | 0.999 | 0.672 | 0.772 | 1.252 -> 0.088 | pass |
| 783 | `pp_alphapose_s783` | 0.998 | 0.673 | 0.773 | 1.958 -> 0.091 | pass |
| 784 | `pp_alphapose_s784` | 0.998 | 0.672 | 0.772 | 1.184 -> 0.092 | pass |

All 8 finished seeds: mean 0.999, range 0.998 - 0.999 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 3651506 |
| bs | 16 |
| simple_reference | 0.6718 |
| train_min | 4.3 |
| peak_vram_gb | 1.1 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_alphapose_model.pth` (14.7 MB), SHA-256 `6516d8d9b881dbbff48dc87bcce7e4bb7d126d92837ff808bf86f8e41266a714`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model alphapose --name pp_alphapose
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
