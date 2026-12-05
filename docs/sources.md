# Sources, Licenses, and Starting Version

## Paper and reference implementation

This project reproduces selected CIFAR-10 experiments from Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun, *Deep Residual Learning for Image Recognition*, CVPR 2016, particularly Sections 3 and 4.2. [Paper](https://openaccess.thecvf.com/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html).

The initial project code was developed with Codex assistance following the paper. The course lists [Yerlan Idelbayev's PyTorch CIFAR-10 ResNet implementation](https://github.com/akamaster/pytorch_resnet_cifar10) as a reference. Its `resnet.py` and architecture were consulted during the initial work. The [initial project source record](https://github.com/liuyanze910-svg/miae01-resnet-replication/blob/9771ed4146573730db13316b678dd85cd86488b2/docs/sources.md) states that the initial package did not include source files or pretrained weights from that reference. The exact upstream revision consulted was not recorded.

The course-listed implementation is a third-party PyTorch implementation of the paper, not the paper authors' official repository. The reference implementation is licensed under BSD 2-Clause. Its original copyright and license text are preserved in [akamaster-BSD-2-Clause.txt](akamaster-BSD-2-Clause.txt); see also the [upstream license](https://github.com/akamaster/pytorch_resnet_cifar10/blob/master/LICENSE). This notice identifies the reference project's license and does not declare a license for the entire group repository.

## Project versions and changes

The repository's initial commit is [`cb4c243eb827913ab2d10553882ce9d42ded7477`](https://github.com/liuyanze910-svg/miae01-resnet-replication/commit/cb4c243eb827913ab2d10553882ce9d42ded7477). The first Week 1 code submission is [`9771ed4146573730db13316b678dd85cd86488b2`](https://github.com/liuyanze910-svg/miae01-resnet-replication/commit/9771ed4146573730db13316b678dd85cd86488b2), recorded in [PR #1](https://github.com/liuyanze910-svg/miae01-resnet-replication/pull/1). This is the team's starting code revision, not an upstream commit of the reference implementation.

Member A's seed-42 baseline used training-code commit [`5242c9337d8558343173534fbc3dd880fd6fb2eb`](https://github.com/liuyanze910-svg/miae01-resnet-replication/commit/5242c9337d8558343173534fbc3dd880fd6fb2eb). Each archived run's `revision.txt` and `run_config.json` record its own revision and configuration. The [file-change inventory](file_changes.md) lists changes between the first code submission and the documented repository snapshot; individual commits provide the historical changes.

## Data and dependencies

The project downloads the official CIFAR-10 binary archive and verifies it against the checksum published on the [dataset page](https://www.cs.toronto.edu/~kriz/cifar.html). Cite Alex Krizhevsky, *Learning Multiple Layers of Features from Tiny Images* (2009). Dataset files and model checkpoints are not included in the repository.

The project pins `torch==2.10.0` and `numpy==2.2.3` in `requirements.txt`. Run configurations record the builds used. Dataset, dependencies, paper, and any third-party materials retain their respective terms.
