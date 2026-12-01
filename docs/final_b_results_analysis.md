# CIFAR-10 ResNet Results and Discrepancy Analysis

Liu Yanze (2260031728) · Member B

## Results

He et al. report a lower CIFAR-10 test error for ResNet-32 than for ResNet-20 in Section 4.2, Table 6, and the middle panel of Figure 6. We tested whether that ordering held for the same pair of Option A residual architectures with a reduced training budget. The two depths used the same optimizer settings, batch size of 128, horizontal flip probability of 0.5, fixed training and validation split, and training seed labels 42, 43, and 44. Each run evaluated its final model after 16,000 updates on the official 10,000-image test set. [Original paper][paper] · [Shared configuration][config]

**Table 1. CIFAR-10 test classification error in the paper and in the reproduction.** The reproduction reports the mean and sample standard deviation across three training seeds. The relative gap is the difference between the unrounded reproduction mean and the paper value, divided by the paper value. Here, pp denotes percentage points.

| Model | Paper test error | Our mean test error ± sample SD | Absolute gap | Relative gap |
| --- | ---: | ---: | ---: | ---: |
| ResNet-20 | 8.75% | 10.39% ± 0.18 pp | +1.64 pp | +18.74% |
| ResNet-32 | 7.51% | 9.96% ± 0.18 pp | +2.45 pp | +32.58% |

Table 1 compares the same metric on the same test set with the same two depths. The paper used 64,000 updates and reports single values for these two entries in Table 6. Our estimates come from 16,000-update runs with a permanent validation holdout. The per-seed differences in Table 2 give a mean reduction of 0.43 ± 0.21 pp for ResNet-32. The improvement calculated from the paper's Table 6 is 1.24 pp, or 0.81 pp larger than ours. [Original paper][paper] · [Computed statistics][statistics]

**Table 2. Paired test errors by training seed.** Each test-error cell links to the archived run summary. The paired difference is ResNet-20 error minus ResNet-32 error.

| Seed | ResNet-20 test error | ResNet-32 test error | Paired difference |
| ---: | ---: | ---: | ---: |
| 42 | [10.23%][a42] | [9.78%][b42] | +0.45 pp |
| 43 | [10.58%][a43] | [9.95%][b43] | +0.63 pp |
| 44 | [10.36%][a44] | [10.14%][b44] | +0.22 pp |

Figure 1 shows the same ordering in all three seed pairs. Each reported error comes from `test.error_pct` in the archived `summary.json` and agrees with the final test row of `metrics.csv`. Each run directory also contains `run_config.json` and `revision.txt`. The repository's aggregation script regenerates the paired results and figure from the six run summaries. [Paired results CSV][csv] · [Aggregation script][script]

![Grouped bars showing lower test error for ResNet-32 at seeds 42, 43, and 44.][figure]

**Figure 1. Paired CIFAR-10 test errors at 16,000 optimizer updates.** Both depths use horizontal flipping. [Download the source SVG][figure]

## Discrepancy Analysis

**Claim verdict: partially supported.** ResNet-32 had lower test error for all three matched seed labels, supporting the direction of the depth result for this pair under our reduced protocol. Both reproduced means were higher than the paper benchmarks, and the mean depth advantage was smaller.

The archived run records confirm that both depths ended at 16,000 updates with learning-rate drops after updates 8,000 and 12,000. The paper used 64,000 updates with drops at 32,000 and 48,000. At a batch size of 128, our schedule used one quarter of the paper's optimizer updates and image presentations, while retaining the same relative decay positions. Our protocol also used a fixed 45,000-image training set and 5,000-image holdout. The paper describes using a 45,000/5,000 split to choose the schedule. The effect of either protocol difference on the benchmark gap remains unquantified. [Original paper][paper] · [Setup and deviation table][setup]

The platform also differed between depths. The ResNet-20 baseline ran on Windows CPU, and the ResNet-32 runs used macOS on an Apple Silicon CPU. The original paper reports training on two GPUs. Because the project did not cross the two depths with both platforms, the three pairs estimate the depth difference under the recorded run conditions. A same-platform repeat would help separate depth from execution environment. Holding model, data, seeds, and platform fixed while comparing the 16,000- and 64,000-update schedules would help quantify the effect of the reduced schedule. [Baseline run record][a-record] · [ResNet-32 run record][b-record] · [Original paper][paper]

All three seed pairs reused a single data split and the same test images. The sample standard deviations describe variation across training seeds on that split. The experiment addresses the comparison between two residual depths. The paper's separate degradation claim about deeper plain networks would require plain-network runs.

## Contribution and AI Use

Liu Yanze completed the three ResNet-32 runs, archived their outputs, and produced the matched depth comparison, aggregation script, and figure using Member A's ResNet-20 baseline. Codex assisted with log verification, checking the calculations, drafting this section, and preparing the Member B presentation materials. The reported model scores come from the archived training runs. [ResNet-32 run record][b-record] · [Depth analysis record][depth-record]

[paper]: https://arxiv.org/pdf/1512.03385#page=7
[config]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/configs/reduced_budget.json
[statistics]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week4/depth_comparison_summary.json
[a42]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week2/resnet20-flip-seed42/summary.json
[b42]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week2/resnet32-flip-seed42/summary.json
[a43]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week3/resnet20-flip-seed43/summary.json
[b43]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week3/resnet32-flip-seed43/summary.json
[a44]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week3/resnet20-flip-seed44/summary.json
[b44]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week3/resnet32-flip-seed44/summary.json
[csv]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week4/depth_comparison.csv
[script]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/scripts/analyze_depth_comparison.py
[figure]: https://raw.githubusercontent.com/liuyanze910-svg/miae01-resnet-replication/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/results/week4/depth_comparison.svg
[setup]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/week4_a_report.md#3-deviations-from-the-paper
[a-record]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/week3_status.md
[b-record]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/week3_b_status.md
[depth-record]: https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/040afe871fec8135e3bff291d1f45753cb51f4a8/docs/week4_status.md
