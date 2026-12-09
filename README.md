# Reproducing ResNet-20 and ResNet-32 on CIFAR-10

**MIAE01 Machine Learning Programming and Tools · CIFAR-10 replication**

This project reproduces part of the CIFAR-10 experiment in He et al.'s *Deep Residual Learning for Image Recognition*. We compare **ResNet-20 and ResNet-32 test error** after 16,000 updates using seeds `42`, `43`, and `44`. The comparison follows the two models in Table 6. The middle panel of Figure 6 gives the paper's training and test error curves for residual networks. [Paper, Section 4.2](https://arxiv.org/pdf/1512.03385#page=7)

[Results](#results-at-a-glance) · [Environment and smoke test](#1-set-up-the-environment) · [Full experiment commands](#3-shared-16000-update-experiment) · [Run logs and runtimes](#4-expected-outputs-and-runtime)

[Group presentation (PPTX)](docs/slides/ResNet%20Group4.pptx) · [Member B results and discrepancy analysis](docs/final_b_results_analysis.md) · [Code sources and licenses](docs/sources.md)

## Results at a glance

Each project result is the mean test error ± sample standard deviation across three training seeds. `pp` means percentage points. Table 6 reports one benchmark value for each of these two depths.

| Condition | Paper test error (Table 6) | Our test error (mean ± sample SD) | Gap vs paper |
| --- | ---: | ---: | ---: |
| A · ResNet-20 with flipping | 8.75% | 10.39% ± 0.18 pp | +1.64 pp |
| B · ResNet-32 with flipping | 7.51% | 9.96% ± 0.18 pp | +2.45 pp |
| C · ResNet-20 without flipping | — | 12.12% ± 0.21 pp | — |

- **Depth comparison (A vs. B).** ResNet-32 had lower test error at all three paired seed labels, with a mean difference of **0.43 ± 0.21 pp** in its favor. The paper reports a **1.24 pp** gap. We partially reproduced the result, observing the same model ranking and a smaller error gap. [Detailed analysis](docs/final_b_results_analysis.md) · [Paired comparison figure](docs/results/week4/depth_comparison.svg)
- **Horizontal-flip comparison (A vs. C).** The no-flip group had **1.73 ± 0.07 pp** higher test error across the three pairs. Table 6 has no corresponding no-flip benchmark. [Extension results](docs/week3_c_status.md)

The paper used 64,000 training updates. The archived project runs used 16,000, with the ResNet-20 flip baseline on Windows and the other two conditions on macOS. The runs establish the differences observed under these conditions. The separate effects of update budget and platform remain unmeasured. [Reproduction setup and deviations](docs/week4_a_report.md)

## 1. Set up the environment

Open a terminal with Git and Conda available. Clone the repository and run the remaining commands from its root, where `train.py` and `requirements.txt` are located. If you already cloned the repository, start from its root.

```bash
git clone https://github.com/liuyanze910-svg/miae01-resnet-replication.git
cd miae01-resnet-replication
conda create -n resnet-cifar10 python=3.12 pip -y
conda activate resnet-cifar10
```

On Windows and Linux, install the CPU wheel first.

```bash
python -m pip install torch==2.10.0 --index-url https://download.pytorch.org/whl/cpu
```

On Apple Silicon macOS, start with the next block. PyPI provides the macOS build. Run this block on all three platforms after the appropriate setup above.

```bash
python -m pip install -r requirements.txt
python -m pip check
python -c "import sys, torch, numpy; print(sys.version.split()[0], torch.__version__, numpy.__version__)"
```

The version check should show Python `3.12.x`, PyTorch `2.10.0` (or `2.10.0+cpu`), and NumPy `2.2.3`. The commands below use a CPU, as did the archived group runs. [PyTorch installation instructions](https://pytorch.org/get-started/previous-versions/#v2100)

## 2. Download CIFAR-10 and run a smoke test

```bash
python data.py
```

The data script downloads and verifies the official binary archive at `data/cifar-10-binary.tar.gz`. It prints `Verified archive:` after verification. If the download times out, download **CIFAR-10 binary version** manually, place the unopened archive in `data/`, and rerun `python data.py`. Paths are relative to the project root. Training starts from randomly initialized weights. [Official CIFAR-10 download page](https://cave.cs.toronto.edu/kriz/cifar.html)

The smoke test uses 256 training images and 64 validation images. It runs eight updates with a batch size of 32. The terminal prints `Completed. Logs:` followed by the output directory when the run finishes. The table lists the smoke-test command for each condition.

| Smoke test                                  | Command from the project root                                                   |
| ------------------------------------------- | ------------------------------------------------------------------------------- |
| ResNet-20 baseline                          | `python train.py --config configs/smoke.json --depth 20 --device cpu`           |
| ResNet-32 depth comparison                  | `python train.py --config configs/smoke.json --depth 32 --device cpu`           |
| ResNet-20 with horizontal flipping disabled | `python train.py --config configs/smoke.json --depth 20 --no-flip --device cpu` |

For a completed real-data smoke test, open `summary.json` in the printed log directory and check for `status: completed`, `dataset: cifar10`, and `steps: 8`. Add `--synthetic` to a smoke-test command to check the pipeline with generated inputs when CIFAR-10 is unavailable.

## 3. Shared 16,000-update experiment

Use `configs/reduced_budget.json` for the team comparison. It uses 45,000 training images, 5,000 validation images, and 10,000 independent test images. The split seed is `2026` and the batch size is `128`. SGD starts at a learning rate of `0.1` and reduces it by a factor of 10 after updates `8,000` and `12,000`. The run ends at update `16,000`. The repository also contains `configs/paper_budget.json` for the paper's 64,000-update schedule. All archived full runs used the 16,000-update configuration.

Each condition uses training seeds `42`, `43`, and `44`. `--seed` controls model initialization, training-data shuffling, and random augmentation. The `split_seed` setting fixes the partition separately. The shared configuration enables horizontal flipping with probability `0.5`. `--no-flip` disables horizontal flipping and keeps random cropping enabled. If the archive is cached elsewhere, append `--data-dir` followed by the directory containing `cifar-10-binary.tar.gz`.

Run the following commands from the repository root. On repeat runs, choose new `--output` paths because the trainer refuses to replace existing run directories.

**A · ResNet-20 with horizontal flipping**

```bash
python -B -u train.py --config configs/reduced_budget.json --depth 20 --seed 42 --device cpu --output runs/resnet20-flip-seed42
python -B -u train.py --config configs/reduced_budget.json --depth 20 --seed 43 --device cpu --output runs/resnet20-flip-seed43
python -B -u train.py --config configs/reduced_budget.json --depth 20 --seed 44 --device cpu --output runs/resnet20-flip-seed44
```

**B · ResNet-32 with horizontal flipping**

```bash
python -B -u train.py --config configs/reduced_budget.json --depth 32 --seed 42 --device cpu --output runs/resnet32-flip-seed42
python -B -u train.py --config configs/reduced_budget.json --depth 32 --seed 43 --device cpu --output runs/resnet32-flip-seed43
python -B -u train.py --config configs/reduced_budget.json --depth 32 --seed 44 --device cpu --output runs/resnet32-flip-seed44
```

**C · ResNet-20 without horizontal flipping**

```bash
python -B -u train.py --config configs/reduced_budget.json --depth 20 --seed 42 --no-flip --device cpu --output runs/resnet20-no-flip-seed42
python -B -u train.py --config configs/reduced_budget.json --depth 20 --seed 43 --no-flip --device cpu --output runs/resnet20-no-flip-seed43
python -B -u train.py --config configs/reduced_budget.json --depth 20 --seed 44 --no-flip --device cpu --output runs/resnet20-no-flip-seed44
```

Record the code revision with `git rev-parse HEAD`. Each full run evaluates the final model on the independent test set once. Use `test.error_pct` from `summary.json` as the primary metric. Report the mean and sample standard deviation after all three seeds for a condition have finished. Numerical results can vary across platforms and software builds.

## 4. Expected outputs and runtime

Each run creates a directory under `runs/`, such as `runs/resnet20-cifar10-smoke-<timestamp>/`.

| File              | What to look for                                                                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `run_config.json` | Device, package versions, seeds, dataset sizes, model depth, and training settings.                                                                                      |
| `metrics.csv`     | Training and validation records with step, sample count, loss, accuracy, error rate, learning rate, and elapsed time. A full run adds a `test` row.                      |
| `summary.json`    | Final metrics and run status. A completed full run reports `status` as `completed`, `steps` as `16000`, and a `test` result covering 10,000 images. |

The archived ResNet-20 smoke test took about **1.4 seconds** for training and validation on Windows 11 with Python 3.12.14 and PyTorch 2.10.0+cpu. The logged interval excludes dataset download, loading, and model setup. The dataset archive is approximately 162 MiB. [Archived run summary](docs/cifar10_smoke/summary.json)

These are observed times per full run for training and evaluation, rounded to the nearest minute. Hardware and concurrent workloads affect the runtime. The seed-43 and seed-44 runs for A shared the same CPU concurrently.

| Condition | Recorded platform | Runtime per seed | Archived results |
| --- | --- | ---: | --- |
| A · ResNet-20 with flip | Windows CPU | 70–127 min | [Seed 42](docs/results/week2/resnet20-flip-seed42/) · [43](docs/results/week3/resnet20-flip-seed43/) · [44](docs/results/week3/resnet20-flip-seed44/) |
| B · ResNet-32 with flip | Apple Silicon macOS CPU | 162–174 min | [Seed 42](docs/results/week2/resnet32-flip-seed42/) · [43](docs/results/week3/resnet32-flip-seed43/) · [44](docs/results/week3/resnet32-flip-seed44/) |
| C · ResNet-20 without flip | Apple Silicon macOS CPU | 101–105 min | [Seed 42](docs/results/week2/resnet20-no-flip-seed42/) · [43](docs/results/week3/resnet20-no-flip-seed43/) · [44](docs/results/week3/resnet20-no-flip-seed44/) |

Each archive includes `revision.txt` alongside the three output files. To regenerate the published depth comparison from the six archived A and B summaries, run these commands from a clean checkout.

```bash
python scripts/analyze_depth_comparison.py
git diff --exit-code -- docs/results/week4/
```

The first command writes the CSV, JSON, and SVG in `docs/results/week4/`. With the published input logs, the second command should exit successfully with no diff. For fresh experiments, read `test.error_pct` from the new summaries under `runs/`. [Depth analysis outputs](docs/results/week4/) · [Flip comparison results](docs/week3_c_status.md)

## 5. Project layout and sources

| Path                                             | Purpose                                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------------------------- |
| `model.py`                                       | CIFAR-10 versions of ResNet-20 and ResNet-32 with Option A shortcuts.                  |
| `data.py`                                        | CIFAR-10 download and verification, fixed partitions, and training augmentation.       |
| `train.py`                                       | Shared entry point for training, evaluation, and logging.                              |
| `requirements.txt` and `configs/`                | Package versions and experiment settings.                                              |
| `docs/experiment_plan.md` and `docs/sources.md`  | Week 1 planning record and source and license information. |
| `docs/week2_status.md` and `docs/week2_report_draft.md` | Week 2 baseline record and the draft reproduction setup. |
| `docs/results/week2/resnet20-flip-seed42/` | Archived baseline configuration, metrics, summary, and revision. |
| `docs/week3_status.md` and `docs/results/week3/` | Seeds 43 and 44, the three-seed baseline statistics, and the Excel workbook. |
| `docs/week1_status.md` and `docs/cifar10_smoke/` | Week 1 status and the three archived real-data smoke-test logs.                        |
| `docs/week4_status.md`, `scripts/analyze_depth_comparison.py`, and `docs/results/week4/` | Matched depth analysis, derived tables, summary JSON, and SVG figure. |
| `docs/final_b_results_analysis.md` | Final results and discrepancy analysis from Member B. |
| [`docs/slides/ResNet Group4.pptx`](docs/slides/ResNet%20Group4.pptx) | Combined group presentation. |
| `docs/file_changes.md` and `docs/akamaster-BSD-2-Clause.txt` | File changes from the initial submission and the reference implementation's license text. |

The project implements the paper independently. Yerlan Idelbayev's `akamaster/pytorch_resnet_cifar10` served as an architectural reference and uses the BSD 2-Clause license. This project includes no source files or weights from that repository. [Source and version notes](docs/sources.md) · [Reference implementation license](docs/akamaster-BSD-2-Clause.txt) · [File-change inventory](docs/file_changes.md)

The Week 2 baseline used the trainer, model, and data loader from commit `5242c9337d8558343173534fbc3dd880fd6fb2eb`. The reduced-budget setup adds `configs/reduced_budget.json`, the Week 2 documents, and the archived run logs. The [file-change inventory](docs/file_changes.md) records its comparison snapshot. Later additions are listed in the [main branch commit history](https://github.com/liuyanze910-svg/miae01-resnet-replication/commits/main/).

## 6. Repository submissions

Archive logs needed for assessment or reproducibility in the appropriate experiment folder under `docs/` and commit them with the related code, configuration, and documentation. Keep datasets, checkpoints, files over 50 MB, and credentials outside the repository.

Every commit message must contain the submitting member's student ID, full name, and actual change. For Member A, use a message such as `2260032041 SuSiying Week4 add introduction, reproduction setup and methods slides`. Push at least one meaningful weekly commit before Sunday 23:59 Macau time, through the course's final deadline. Each member should contribute from their own account.

The confirmed plan keeps key result charts and mean/sample-SD calculations in Excel using the existing logs. The setup-deviation table belongs in the report body. At final submission, merge the members' English sections, confirm contributions and AI usage statements, and export the report as PDF. After checking the final repository, tag the accepted commit `v1.0`.

## Project milestones

**Week 1 progress.** The repository setup, source provenance, training entry point, and real-data smoke test were completed. [Week 1 run record](docs/week1_status.md)

**Week 2 baseline.** Member A ran ResNet-20 with horizontal flipping enabled at probability 0.5, using seed 42 for the first 16,000-update run. This baseline supports Member B's depth comparison and Member C's horizontal-flip comparison. [Member A run record](docs/week2_status.md) · [Report draft and differences from the paper](docs/week2_report_draft.md)

**Week 3 results.** Member A completed the remaining ResNet-20 flip seeds. The test errors for seeds 42, 43, and 44 are 10.23%, 10.58%, and 10.36%. Member B completed ResNet-32 flip seeds 43 and 44, and Member C completed the no-flip extension. [Week 3 baseline record](docs/week3_status.md) · [Excel results and chart](docs/results/week3/baseline_results.xlsx)

**Week 3, Member C.** Liang Linlin (2260032082) completed the ResNet-20 experiment with horizontal flipping disabled across seeds 42, 43, and 44. She archived the run logs and compared the results with Member A’s baseline. [Extension experiment record](docs/week3_c_status.md) · [Seed 42 logs](docs/results/week2/resnet20-no-flip-seed42/) · [Seed 43 logs](docs/results/week3/resnet20-no-flip-seed43/) · [Seed 44 logs](docs/results/week3/resnet20-no-flip-seed44/)

**Week 4, Member A.** SuSiying (2260032041) completed the English introduction, reproduction scope, setup, in-body deviation table, and six background and methods slides. The slides cover the paper background, architecture, data, and training protocol. [A report sections](docs/week4_a_report.md) · [A progress and evidence review](docs/week4_a_status.md) · [A slides](docs/slides/week4_a_background_methods.pptx)

**Week 4, Member B.** Liu Yanze (2260031728) integrated the depth results from the archived runs. The paired gaps were 0.45, 0.63, and 0.22 pp. The final English results and discrepancy analysis documents the absolute and relative benchmark gaps and links to the run logs. [Week 4 analysis record](docs/week4_status.md) · [Paired CSV](docs/results/week4/depth_comparison.csv) · [B report section](docs/final_b_results_analysis.md)

**Week 5, Member C.** Liang Linlin assembled and added the combined group presentation, including her extension and conclusion slides. [Group presentation](docs/slides/ResNet%20Group4.pptx)
