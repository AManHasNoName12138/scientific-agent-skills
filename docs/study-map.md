# 科研技能知识图谱

这个仓库收录了 177 项科研技能。可以从一个研究问题出发，找到对应的技能说明，再沿图谱查看读者指南、参考资料、实现或测试。

```mermaid
flowchart LR
    R["Scientific Agent Skills"]
    R --> A["仓库、规范与测试"]
    R --> B["研究设计与证据检索"]
    R --> C["数据访问与计算基础"]
    R --> D["统计与机器学习"]
    R --> E["生命科学与临床证据"]
    R --> F["影像、光谱与信号"]
    R --> G["物理、材料与工程"]
    R --> H["可视化与科研传播"]
    A --> A1["插件清单 · 测试入口"]
    B --> B1["文献检索 · 证据评价"]
    C --> C1["公共数据 · 版本与存储"]
    D --> D1["统计功效 · 时间序列"]
    E --> E1["单细胞数据 · 临床证据"]
    F --> F1["医学影像 · 生理信号"]
    G --> G1["天文单位 · 电池仿真"]
    H --> H1["科研图表 · 引文管理"]
```

## 按问题跳读

| 想了解的问题 | 在仓库中从哪里读起 |
| --- | --- |
| 天文坐标和物理单位该怎样核对？ | 从研究者需要提供哪些观测信息读起，再追到带单位量的运算与换算。[Astropy 读者指南](skill-guides/astropy.md) · [单位参考](../skills/astropy/references/units.md) |
| 怎么判断电池仿真的输出是否可信？ | 对照脚本里的模型比较、测试中的参考曲线及其来源。[仿真脚本](../skills/pybamm/scripts/simulate_battery.py) · [测试](../tests/pybamm/test_scripts.py) · [参考数据出处](../tests/pybamm/fixtures/reference-provenance.json) |
| 怎样判断图中相邻类别的颜色能否区分？ | 从配色指南进入检查脚本，查看亮度顺序和对比度分别衡量什么。[配色指南](../skills/scientific-visualization/references/color_palettes.md) · [检查脚本](../skills/scientific-visualization/scripts/palette_audit.py) |
| 为什么各项技能的测试要分开运行？ | 仓库规范解释同名模块可能造成的干扰，测试入口展示各套件如何在独立进程中运行。[仓库规范](../AGENTS.md) · [测试入口](../tests/run_all.py) |

## 打开交互图谱

在装有 Understand Anything 的 Codex 中打开本仓库的 `study-notes` 分支，在仓库根目录输入 `$understand-dashboard`。仪表盘可以搜索技能名、查看连线和源码，并沿 8 步导读探索仓库。[完整图谱 JSON](../.ua/knowledge-graph.json) · [Understand Anything 使用说明](https://github.com/Egonex-AI/Understand-Anything/blob/b232f356446295e4eaa05b9b285e08ce5cd5e8a0/README.md)

## 覆盖范围

图谱以仓库版本 `2.72.0` 为底本，收录 1,109 个源文件，形成 1,627 个节点和 3,402 条关系。166 项技能有可独立查找的入口与指南，其中 61 项进一步展开到参考资料、实现、样例或测试。另有 11 项以分子与蛋白质研究、遗传学实验方法、实验设施与记录、公共卫生监测四个主题概述。[分析基准提交](https://github.com/AManHasNoName12138/scientific-agent-skills/commit/4c84072e38c381581b8217a314211d24cc20a4d3)

图中的 8 个主题按学习问题划分。`contains` 表示归属，`documents` 表示文档引用或说明，`imports` 和 `calls` 分别表示源码中的导入和调用。`tested_by` 从实现指向测试，`validates` 从检查项指向受检对象。[扫描清单](../.ua/intermediate/scan-result.json) · [逐文件导读](../.ua/code-lessons.json)
