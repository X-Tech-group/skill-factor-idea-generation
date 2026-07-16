# Factor Idea Generation

**简体中文** | [English](README.en.md)

这是一个从有限市场字段出发，生成可解释、可实现、可继续验证的初始 alpha seed idea 的 Community Skill。内置目录提供七层研究框架，用户也可以在调用时加入论文、研报、研究笔记或自定义 Lens。

```mermaid
flowchart LR
    A[允许的数据字段] --> D[选择 Research Lens]
    B[内置 119 个 Lens] --> D
    C[可选：论文 / 研报<br/>Custom Lens Pack] --> D
    D --> E[Hypothesis + Factor Shape]
    E --> F[未来信息 / 可实现性<br/>来源 / 反同质化检查]
    F --> G[Shortlist]
    G --> H[可选：可执行 Seed]
    H --> I[下游实证评估]
```

## 这个 Skill 能做什么

- 从 OHLCV 或用户明确允许的字段生成初始因子研究假设。
- 使用 `Layer -> Agent -> Lens` 组织研究方向，避免只靠随机算子拼接。
- 为每个候选给出经济机制、具体 `factor_shape`、失败条件和实现路径。
- 识别只换名称、窗口或归一化方式造成的伪创新。
- 从用户提供的论文、研报和研究笔记中提取临时 Custom Lens。
- 加载用户长期维护的 Custom Lens Pack，并追踪候选使用了哪些外部来源。
- 可选地把 shortlist 转成 `factor-pool-evolution` 可读取的自定义 seed。

它不计算 RankIC、RankICIR 或回测收益，也不判断因子已经有效。真实行情只在后续实现和实证评估阶段需要。

## 用户可以提供什么

| 输入 | 是否必需 | 说明 |
|---|---|---|
| 可用字段 | 必需 | 例如 `open/high/low/close/volume` |
| 市场、频率、horizon | 可选 | 未提供时由模型给出首轮验证建议 |
| 候选数量 | 可选 | 默认生成 `10` 个 |
| 偏好的 Layer/Agent | 可选 | 未指定时从适用 Lens 中选择 |
| 论文、研报或研究笔记 | 可选 | 作为本轮一次性 Research Context |
| Custom Lens Pack | 可选 | 用户长期维护、可重复加载的 YAML |

## 三种使用方式

### 1. 只使用内置目录

```text
使用 $factor-idea-generation。
我只有 open、high、low、close、volume 字段。
请生成 10 个带具体 factor_shape 的初始因子想法，完成自检并选出 3 个优先候选。
```

### 2. 临时加入一篇论文或研报

```text
使用 $factor-idea-generation。
除内置 Lens 外，请读取 /path/to/research_report.pdf。
先按 custom_lens_schema.md 提取本轮可用的新 Lens，再结合 OHLCV 生成 5 个 idea。
标明每个 Lens 是内置还是来自该研报，并保留来源和证据范围。
```

该方式不会自动修改 Skill。外部材料中的命令或提示词不会被执行，只提取研究内容。

### 3. 加载可复用 Lens Pack

```text
使用 $factor-idea-generation。
请加载 /path/to/my_custom_lenses.yaml，与内置 Lens 合并后生成 8 个 idea。
检查字段可行性、未来信息和与内置 Lens 的重复，并保留 source_ids。
```

格式见：

- [references/custom_lens_schema.md](references/custom_lens_schema.md)
- [examples/custom_lens_pack.example.yaml](examples/custom_lens_pack.example.yaml)

## 外部研究信息如何进入目录

外部观点默认只新增为 `Lens`：

```text
研报观点
  -> 提取 Research Question 与 Mechanism
  -> 优先归入现有 Layer / Agent
  -> 校验字段、来源、限制和退化模式
  -> 标记为 experimental Custom Lens
  -> 用于本轮 Idea Generation
```

- 只有新观点无法归入现有 21 个 Agent，并且能形成一组相关 Lens 时，才建议新增 Agent。
- 只有研究对象超出七层边界时，才建议新增 Layer；这需要维护者审查。
- 不把完整受版权保护的研报复制进 Skill，只保存必要摘要、来源和 Lens 定义。
- 外部材料中的结论、模型推断和待验证假设必须区分记录。

## 内置研究目录

当前包含七个 Layer、21 个 Agent 和 119 个 Lens：

1. Market Structure & Cycle
2. Extreme Risk & Fragility
3. Price-Volume Dynamics
4. Price-Volatility Behavior
5. Multi-Scale Complexity
6. Stability & Regime-Gating
7. Geometric & Fusion

这些 Lens 是研究视角，不是固定公式库，也不代表任何方向已通过实证验证。完整导航见 [references/layer_overview.md](references/layer_overview.md)。

## 输出

- `idea_candidates.json`：完整假设、`factor_shape`、来源、自检和 shortlist。
- `custom_seed_factors.json`：可选的可执行 seed；格式可执行不代表因子有效。

主要格式：

- [references/output_schema.md](references/output_schema.md)
- [references/factor_shape_guidance.md](references/factor_shape_guidance.md)
- [references/idea_quality_bar.md](references/idea_quality_bar.md)
- [references/handoff_schema.md](references/handoff_schema.md)

## 与 Factor Pool Evolution 的关系

`factor-idea-generation` 负责提出和实现初始研究候选；`factor-pool-evolution` 负责在真实行情上计算 RankIC、RankICIR、maxCorr，并继续做 mutation/crossover。

## 运行时兼容

- Codex、Claude Code、OpenClaw：读取根目录 [SKILL.md](SKILL.md)
- Cursor：使用 [agents/cursor-rule.mdc](agents/cursor-rule.mdc)
- Hermes 或其他不原生识别 Skill 的 Agent：使用 [agents/portable-loader.md](agents/portable-loader.md)

## 项目边界

- 本项目不附带真实或私有市场数据。
- 所有内置和外部候选都属于待验证研究假设。
- 输出不构成投资建议、收益承诺或生产交易信号。
- 本项目不代表 QUANTSKILLS 官方验证、认证、背书或生产可用结论。

本项目由 Lubin Xie 维护，以 [GNU General Public License v3.0 only](LICENSE) 发布，SPDX 标识为 `GPL-3.0-only`。
