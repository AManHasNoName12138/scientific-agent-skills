# Scientific Agent Skills 新成员指南

## 项目概览

Scientific Agent Skills 是一个包含 177 项科研技能的 Agent Plugins 包。第一次使用时，先按研究问题找技能，读它的适用条件，再核对脚本或示例的输出。第一次贡献时，从同名技能目录和测试目录入手。[技能目录](skills.md) · [贡献指南](../CONTRIBUTING.md)

当前集合版本是 `2.72.0`。技能说明以 Markdown 编写，配套工具主要使用 Python，部分流程使用 Shell。JSON、YAML 和 TOML 用于清单、工作流与配置。仓库开发工具要求 Python 3.13 或更高版本，使用 uv 管理依赖、pytest 运行测试、GitHub Actions 执行持续集成。单项技能的运行环境见其说明。[插件清单](../plugin.json) · [开发环境](../pyproject.toml)

## 按研究问题选择入口

知识图谱把材料分为八个主题，其中 166 项技能可以按名称查找，另外 11 项以主题概述收录。在安装了 Understand Anything 的 Codex 中，可以从仓库根目录输入 `$understand-dashboard` 打开交互图谱。[图谱导览](study-map.md)

| 图谱主题 | 从什么问题开始 | 推荐入口 |
| --- | --- | --- |
| 仓库、规范与测试 | 宿主怎样发现技能，维护者怎样验证它？ | [仓库约定](../AGENTS.md) |
| 研究设计与证据检索 | 哪些比较需要随机化，哪些差异适合用区组控制？ | [实验设计读者指南](skill-guides/experimental-design.md) |
| 数据访问与计算基础 | 怎样从计算产物追溯所用的数据版本？ | [DataLad](../skills/datalad/SKILL.md) |
| 统计与机器学习 | 给定效应量和检验设计，研究需要多少样本？ | [统计功效](../skills/statistical-power/SKILL.md) |
| 生命科学与临床证据 | 单细胞测量矩阵里的行、列怎样与细胞和特征注释对齐？ | [AnnData](../skills/anndata/SKILL.md) |
| 影像、光谱与信号 | 读取 DICOM 像素前，需要核对哪些元数据？ | [pydicom](../skills/pydicom/SKILL.md) |
| 物理、材料与工程 | 比较两份星表时，参考系和观测时间如何影响坐标？ | [Astropy 读者指南](skill-guides/astropy.md) |
| 可视化与科研传播 | 一幅图怎样传达数值差异、不确定度和类别？ | [科学可视化](../skills/scientific-visualization/SKILL.md) |

## 理解一项技能

- **研究者读指南，宿主读技能入口。** `docs/skill-guides/` 解释研究者需要准备什么、输出该怎样解读。`skills/<名称>/SKILL.md` 开头的 YAML 声明技能名和用途，正文说明适用条件与用法。[读者指南索引](skill-guides/README.md) · [目录规范](../AGENTS.md)
- **集合和单项技能各有版本号。** 根目录的 `plugin.json` 和 `pyproject.toml` 共同记录集合版本。修改单项技能时，按仓库约定更新其文档中的 `metadata.version`。[插件清单](../plugin.json) · [版本约定](../AGENTS.md#updating-a-skill)
- **图谱的连线可以追到证据。** `documents` 表示文档引用或说明，`imports` 表示源码导入。沿 `tested_by` 从实现走到测试，可查看断言使用的输入和允许误差。[关系说明](study-map.md#覆盖范围)

## 跟着图谱走一遍

1. 在首页找到所用宿主的安装方式，再到清单核对包名 `scientific-agent-skills` 和版本。[首页](../README.md) · [插件清单](../plugin.json)
2. 在目录定位 Astropy，打开读者指南，确认星表匹配前要知道哪些坐标和时间信息。[技能目录](skills.md) · [Astropy 指南](skill-guides/astropy.md)
3. 从 Astropy 入口进入单位参考，比较“给数值附上单位”和“把已有物理量换算成另一单位”这两个操作。[Astropy 技能说明](../skills/astropy/SKILL.md) · [单位与物理量](../skills/astropy/references/units.md)
4. 看 Polars 如何让样本编号保留前导零，再读统计功效说明，找出估算样本量还需要哪些效应量与检验假设。[Polars](../skills/polars/SKILL.md) · [统计功效](../skills/statistical-power/SKILL.md)
5. 找到电池仿真脚本里比较电压曲线的部分，再看测试接受多大的偏差。参考曲线的来源记录标明它是数值模拟结果。[仿真脚本](../skills/pybamm/scripts/simulate_battery.py) · [测试套件](../tests/pybamm/test_scripts.py) · [参考曲线出处](../tests/pybamm/fixtures/reference-provenance.json)
6. 在仓库根目录运行配色检查，查看 `palette.colors` 中每种颜色相对白底的对比度。黑色为 `21.0`，灰色为 `4.478`。普通文本的阈值是 `4.5`，因此灰色被标记为 `review`。[可视化指南](../skills/scientific-visualization/SKILL.md) · [配色检查脚本](../skills/scientific-visualization/scripts/palette_audit.py)

   ```sh
   python3 -B skills/scientific-visualization/scripts/palette_audit.py \
     --color '#000000' --color '#777777' --background '#FFFFFF' --role normal-text
   ```

7. 按仓库目录约定定位一次改动。技能入口和可选的 `references/`、`scripts/`、`assets/` 随技能分发。对应的测试与样例数据放在仓库根目录的 `tests/<技能名>/`。[目录布局](../AGENTS.md#layout)
8. 从测试入口读到 CI 配置。不同技能可能各有一个 `_common.py`，在独立进程中运行各套件，可以避免载入其他技能的同名模块。工作流列出了共享契约检查及单项套件的运行方式。[测试入口](../tests/run_all.py) · [测试工作流](../.github/workflows/skill-tests.yml)

## 关键文件地图

| 什么时候打开 | 文件与作用 |
| --- | --- |
| 修改仓库维护工具或技能依赖时 | 依赖清单列出各套件所需的包和可选解释器，仓库级检查核对插件清单、集合版本及脚本的测试覆盖。[依赖清单](../tests/skill-requirements.toml) · [仓库级检查](../tests/_meta/test_repo_contract.py) |
| 需要为分析方法选择评价标准时 | 按待测对象、预期用途和监管场景选择框架，并记录选择依据。[框架选择参考](../skills/analytical-method-validation/references/framework-selection.md) |
| 需要重建数据处理过程时 | 从 DataLad 运行记录追查输入、产物及依赖的数据集。[数据溯源参考](../skills/datalad/references/provenance.md) |
| 核对统计假设或生物数据维度时 | 统计功效参考解释效应量如何选取。AnnData 参考说明矩阵两条轴如何对应观测与变量注释。[效应量参考](../skills/statistical-power/references/effect_sizes.md) · [AnnData 数据结构](../skills/anndata/references/data_structure.md) |
| 核对影像编码或物理模型的测量约定时 | DICOM 传输语法决定像素数据的解码方式。电池基准记录则列出求解器和网格设置。[DICOM 传输语法](../skills/pydicom/references/transfer_syntaxes.md) · [电池基准记录](../tests/pybamm/fixtures/reference-provenance.json) |
| 按期刊要求导出图表时 | 出版方配置保存了带日期的要求快照。用它规划导出尺寸和格式，投稿前再核对目标刊物现行的要求。[出版方配置](../skills/scientific-visualization/assets/publisher_profiles.json) |

## 三处值得细读的复杂文件

以下文件在图谱中的复杂度均为 `complex`。阅读时可以各带一个具体问题。

- **为什么本次报告沿用了以前的扫描结果？** 集合扫描器先检查报告缓存是否仍适用，再按技能内容指纹决定复用或重扫。阅读报告时留意结果是否复用，以及上次实际扫描的时间。[集合扫描器](../scan_skills.py)
- **一阶近似与蒙特卡洛估计为什么会有差异？** 先核对测量模型的输入分布和变量间的相关性，再比较两种方法得出的不确定度。非线性模型尤其值得这样交叉检查。[不确定度传播脚本](../skills/uncertainty-and-units/scripts/propagate_uncertainty.py)
- **预测测试究竟验证了什么？** TimesFM 的脚本测试用受控输入检查系统预检、CSV 时间轴和分位数输出约定。阅读这些断言时要区分接口行为与真实数据上的预测准确度。[TimesFM 脚本测试](../tests/timesfm-forecasting/test_scripts.py)
