# CVPR_2025_workshops

## 项目范围

本仓库按照**新上传的两份** CVPR 2025 Workshops 代码清单，从空仓库重新创建：

- `开源代码清单(20261130-041908).md`：冠层图提取，9 条项目记录
- `开源代码清单(20261130-041912).md`：叶面斑块提取，14 条项目记录

合计 **23 条**，按原始 GitHub `owner/repo` 地址去重后有 **18 个独立项目**，其中 **5 个**同时出现在两份清单：`semanticsugarbeets`、`FLAR-SVD`、`imagine`、`CARN`、`MAI-2025-Workshop`。每个项目只保留一个同名目录，并标注两个方向。

已核对原始仓库的许可证：**11 个项目**已按相应许可条款保存公开源码快照，另外 **7 个项目**仅保存来源链接，避免对没有明确许可的代码进行再分发。

> 这是集中保存的来源索引与源码快照，不是 GitHub 原生 Fork。上游著作权、许可条款和第三方依赖仍然独立。源码取自默认分支，不一定对应 CVPR 2025 论文写作时使用的版本。

## 去重项目目录

| 文件夹 | Workshop 编号 | 研究方向 | 原始 GitHub 项目 | 许可证及条件 | 保存状态 |
| --- | --- | --- | --- | --- | --- |
| [semanticsugarbeets](./semanticsugarbeets/) | W25-0717 | 冠层图、叶面斑块 | [semanticsugarbeets/semanticsugarbeets](https://github.com/semanticsugarbeets/semanticsugarbeets) | CC BY-NC-SA 4.0（非商业；署名；相同方式共享） | 已复制源码 |
| [ETS](./ETS/) | W25-0051 | 冠层图 | [jaychempan/ETS](https://github.com/jaychempan/ETS) | MIT | 已复制源码 |
| [X-Few-_CD-FSOD](./X-Few-_CD-FSOD/) | W25-0021 | 冠层图 | [johnmaijer/X-Few-_CD-FSOD](https://github.com/johnmaijer/X-Few-_CD-FSOD) | Apache-2.0 | 已复制源码 |
| [NTIRE2025_CDFSOD](./NTIRE2025_CDFSOD/) | W25-0016 | 冠层图 | [lovelyqian/NTIRE2025_CDFSOD](https://github.com/lovelyqian/NTIRE2025_CDFSOD) | 尚未核实公开再分发许可 | 仅保存来源链接 |
| [FLAR-SVD](./FLAR-SVD/) | W25-0567 | 冠层图、叶面斑块 | [MoritzTho/FLAR-SVD](https://github.com/MoritzTho/FLAR-SVD) | CC0-1.0 | 已复制源码 |
| [imagine](./imagine/) | W25-0012 | 冠层图、叶面斑块 | [minyan8/imagine](https://github.com/minyan8/imagine) | 尚未核实公开再分发许可 | 仅保存来源链接 |
| [CARN](./CARN/) | W25-0206 | 冠层图、叶面斑块 | [rrgaire/CARN](https://github.com/rrgaire/CARN) | MIT | 已复制源码 |
| [MAI-2025-Workshop](./MAI-2025-Workshop/) | W25-0560 | 冠层图、叶面斑块 | [aiff22/MAI-2025-Workshop](https://github.com/aiff22/MAI-2025-Workshop) | 尚未核实公开再分发许可 | 仅保存来源链接 |
| [vit4v](./vit4v/) | W25-0719 | 冠层图 | [kernel-machine/vit4v](https://github.com/kernel-machine/vit4v) | CC BY-NC-ND 4.0（非商业；不得分发改编版本） | 已复制源码 |
| [banana-defect-segmentation](./banana-defect-segmentation/) | W25-0724 | 叶面斑块 | [manuelknott/banana-defect-segmentation](https://github.com/manuelknott/banana-defect-segmentation) | MIT | 已复制源码 |
| [SODDCNet](./SODDCNet/) | W25-0331 | 叶面斑块 | [VimsLab/SODDCNet](https://github.com/VimsLab/SODDCNet) | 尚未核实公开再分发许可 | 仅保存来源链接 |
| [AL-CycleGAN](./AL-CycleGAN/) | W25-0777 | 叶面斑块 | [ganatma/AL-CycleGAN](https://github.com/ganatma/AL-CycleGAN) | MIT | 已复制源码 |
| [SK-RD4AD](./SK-RD4AD/) | W25-0779 | 叶面斑块 | [pej0918/SK-RD4AD](https://github.com/pej0918/SK-RD4AD) | 尚未核实公开再分发许可 | 仅保存来源链接 |
| [moviad](./moviad/) | W25-0765 | 叶面斑块 | [AMCO-UniPD/moviad](https://github.com/AMCO-UniPD/moviad) | Apache-2.0 | 已复制源码 |
| [NExNet_Seg](./NExNet_Seg/) | W25-0533 | 叶面斑块 | [MAIN-Lab/NExNet_Seg](https://github.com/MAIN-Lab/NExNet_Seg) | MIT | 已复制源码 |
| [ShowOrTell](./ShowOrTell/) | W25-0871 | 叶面斑块 | [FocoosAI/ShowOrTell](https://github.com/FocoosAI/ShowOrTell) | 尚未核实公开再分发许可 | 仅保存来源链接 |
| [viad-benchmark](./viad-benchmark/) | W25-0763 | 叶面斑块 | [abc-125/viad-benchmark](https://github.com/abc-125/viad-benchmark) | Apache-2.0 | 已复制源码 |
| [ITACLIP](./ITACLIP/) | W25-0866 | 叶面斑块 | [m-arda-aydn/ITACLIP](https://github.com/m-arda-aydn/ITACLIP) | 尚未核实公开再分发许可 | 仅保存来源链接 |

## 许可证与完整性说明

- `semanticsugarbeets`：**CC BY-NC-SA 4.0**，署名、非商业及相同方式共享条件适用。
- `vit4v`：**CC BY-NC-ND 4.0**，只保存未经改动的上游源码文件（除汇总仓库的来源与提交记录外），不得公开分发改编后的作品；禁止商业用途。
- `NTIRE2025_CDFSOD`、`imagine`、`MAI-2025-Workshop`、`SODDCNet`、`SK-RD4AD`、`ShowOrTell` 和 `ITACLIP` 的仓库级再分发许可未核实，只在对应文件夹保留 `SOURCE.md`，**不复制源码**。
- `PaSTe` 的源码关联到 `AMCO-UniPD/moviad`，遵照原清单只收录该模型库，不把项目网页当成第二份完整源码。
- 已复制的代码保留上游许可证及原作者声明，并在各目录内增设 `UPSTREAM_COMMIT.txt` 记录复制时的上游仓库提交 SHA。
- 大体积文件、模型权重、Git LFS、Git submodule、外部数据集及完整提交历史不保证包含。若有省略，具体路径列于 [导入报告](./import-reports/fresh-cvpr2025-workshops-import.md)。
- 本次仅在 GitHub 端写入，不更改本机 `D:\mianyeman\paper\CVPR 2025 workshops\参考代码` 路径。

**导入结果：** [GitHub Actions 已成功执行](https://github.com/FCYCY444/CVPR_2025_workshops/actions/runs/46352737420)。11 个源码项目全部成功提交，7 个项目仅保存链接。导入时省略了一个超过 20 MiB 的编译目标文件，具体路径和各项目上游提交 SHA 见 [导入报告](./import-reports/fresh-cvpr2025-workshops-import.md)。

## 索引与核验

- [机器可读项目清单 projects.csv](./projects.csv)
- [源码导入目标清单](./.github/fresh-cvpr2025-workshops-import.tsv)
- [源码导入报告](./import-reports/fresh-cvpr2025-workshops-import.md)
- [待核实的补充论文与项目](./unverified-sources.md)
