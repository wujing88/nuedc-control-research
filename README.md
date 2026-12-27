# 全国大学生电子设计竞赛（TI 杯）控制类开源方案研究

把控制类赛题的开源方案收集齐、把每条链接核实准、把复刻路线排清楚。

本项目是一份可复用的备赛资料：覆盖 6 道控制类题目，核验了 36 个 GitHub 与立创开源项目，给出每题的技术路线对比、可行性打分、BOM 估算和 4 周训练计划。

## 结论速览

| 顺序 | 题目 | 为什么排这里 | 资料完整度 |
|---|---|---|---|
| 1 | 2024H 自动行驶小车 | MSPM0 平台起步，调试难度最低，4 套可对照工程 | 4/5 |
| 2 | 2015B 风力摆 | 球摆类首选，结构与电路齐全，发挥部分可冲满 | 5/5 |
| 3 | 2023E 运动目标控制与自动追踪 | 两个国一开源可对照，含代码、BOM、原理图 | 5/5 |
| 4 | 2025E 简易自行瞄准装置 | 作为第 4 周综合验收，机械件已开源 | 3/5 |
| 5 | 2017B 滚球控制系统 | 经典板球，高配版与低预算版两条路线 | 4/5 |
| 6 | 2015J 小球滚动控制 | 一维球杆，只适合单轴 PID 热身 | 1/5 |

## 内容结构

```
docs/
  01_总索引.md            题目、方案、来源、本地文件、状态的完整索引
  02_复刻操作手册.md       5 道题各 6 个阶段：拆题、选型、搭建、移植、联调、风险
  03_链接与License核实.md  36 个仓库的 star、License、最近提交、在线状态
data/
  projects_manifest.json  18 个开源项目的机器可读清单
  projects_manifest.csv   同上，表格版
  项目总表.xlsx            含奖项、硬件、算法、复现难度
```

## 怎么用

1. 先读 `docs/01_总索引.md`，按题目定位方案和上游仓库。
2. 再读 `docs/02_复刻操作手册.md`，按阶段推进，每阶段都有验收点。
3. 采购前看 `data/项目总表.xlsx`，里面按题目列了主控、传感器、执行器和难度。
4. 引用或二次分发上游项目前，先查 `docs/03_链接与License核实.md` 里的协议。

## 核验方法与时间

- 核验时间：2026 年 12 月。
- 方法：GitHub API 与仓库页面交叉核对 star、License、默认分支、最近提交，立创页面在登录态下人工确认。
- 结论会随时间变化。上游删库、改协议、归档都在本次核验中出现过，使用前请再确认一次。

## 边界说明

- 本仓库只收录研究文档、索引和元数据，**不包含**第三方源码、赛题 PDF、演示视频和硬件工程文件。
- 上游项目版权归各自作者，使用时请遵守其 License。没有声明 License 的仓库默认保留所有权利，只可作学习参考。
- 赛题原文版权归全国大学生电子设计竞赛组委会。
- 文中价格为估算区间，随采购渠道波动。

## 许可

本仓库文档采用 [CC BY 4.0](LICENSE) 许可，引用请注明出处。

## English

A research index for the control track of the National Undergraduate Electronic Design Contest (TI Cup).

It covers six problems (2015B wind pendulum, 2017B ball balancing, 2023E moving-target tracking, 2024H autonomous car, 2025E laser aiming, 2015J ball-on-beam), verifies 36 open-source repositories for availability and license, ranks the reproducible options, and lays out a four-week plan for a three-person team.

The repository contains documentation and metadata only. Third-party source code, problem statements, design reports, and demo videos are not redistributed. Upstream projects remain under their own licenses, listed in [NOTICE.md](NOTICE.md).
