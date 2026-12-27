# WIM Data Analysis | 动态称重数据分析

<div align="center"><img alt="Python 3" src="https://img.shields.io/badge/Python-3-286396"> <img alt="Charts Matplotlib" src="https://img.shields.io/badge/Charts-Matplotlib-704c92"> <img alt="License Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-357851"></div>

[运行](#运行) / [结果说明](#结果说明) / [许可](#许可)

## 项目简介 | Project Overview

本项目基于某大桥 2024 年 3 月份的 WIM（Weigh-In-Motion，动态称重）数据，使用 Python 对车辆通行情况进行统计分析和可视化展示。

分析内容包括：总体车型占比、各车道车型分布、不同方向车流量对比、各车道车辆总重统计、单日小时车流变化，以及工作日与双休日车流规律对比。

This project analyzes WIM (Weigh-In-Motion) traffic data collected from a bridge in March 2024. Python is used to process the dataset, generate statistical summaries, and visualize traffic patterns.

The analysis includes overall vehicle type distribution, lane-level vehicle composition, directional traffic comparison, vehicle weight statistics by lane, hourly traffic flow for a selected full day, and optional weekday/weekend traffic pattern analysis.

---

## 数据说明 | Dataset Description

原始数据文件为：

```text
WIMData.csv
```

仓库未附原始数据。请自行准备有权使用的 CSV 文件，把它放在 [分析脚本](wim_analysis_materials.py) 旁边，或在运行时指定路径。表头至少需要以下四列。

| 列名 | 内容 | 示例 |
| --- | --- | --- |
| `PassTime` | 通过时间，精确到秒 | `2024-03-05 08:15:00` |
| `Lane` | 整数车道号 | `2` |
| `TotalWeight` | 可转换为数值的车辆总重 | `1500` |
| `VehicleType` | 参与统计的车型代码为 A 至 G | `A` |

## 运行

在仓库根目录运行以下命令。日期参数可以省略。

```bash
python -m pip install matplotlib
python wim_analysis_materials.py WIMData.csv 2024-03-05
```

如需自动检测文件编码或生成 Word 报告，可分别安装 `chardet` 和 `python-docx`，再运行脚本。未安装 `chardet` 时，脚本按 UTF-8 读取。

### 用示例核对结果

没有原始数据时，可以用 [sample.csv](examples/sample.csv) 中的 4 条虚构记录试跑。脚本会覆盖 `output/` 中的同名文件，已有结果请先备份。

```bash
python wim_analysis_materials.py examples/sample.csv 2024-03-05
```

示例文件很小，看到文件大小警告后程序会继续运行。打开 `output/summary.txt`，可以核对以下结果。

- 4 条记录中有 1 条车型为 `I`，统计时跳过。其余 3 辆车中，A 型有 2 辆，B 型有 1 辆。
- 1 至 3 号车道共 2 辆，4 至 6 号车道共 1 辆。2 号车道的平均总重为 `(1500 + 2500) / 2 = 2000`。
- 日期参数只影响单日逐小时统计。3 月 5 日 8 点这一小时有 2 辆车，其余小时均为 0。3 月 9 日的 A 型车仍计入总体和分车道统计。

## 结果说明

- `output/summary.txt` 保存统计摘要。方向对比将 1 至 3 号车道归为一组，4 至 6 号归为另一组。
- `output/figs/` 保存 PNG 图片。若未传入日期，脚本优先查找 2024 年 3 月 5 日至 28 日中第一个覆盖全部 24 个小时的日期，找不到时选用数据中覆盖小时数最多的一天。
- 安装 `python-docx` 后可生成 `output/report.docx`。报告会收录图片目录中的所有 PNG 文件，切换数据集前建议先移走上次的结果。

工作日和周末曲线展示各小时的累计车流量，未按天数折算。若要比较典型单日流量，还需分别除以两组实际覆盖的天数。

提交问题时，请附上最小匿名样例、运行命令和预期统计结果，避免提交原始通行记录。

## 许可

本项目采用 [Apache License 2.0](LICENSE)。
