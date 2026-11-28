# Spatial Omics Notebooks

**从已注释的细胞数据，到可以自己逐格运行的空间分析。**

一个面向 CODEX、IMC、CosMx、Xenium 等细胞级数据的 Codex skill。它沿用 SCIMAP 教程的组织方式，让计算步骤留在简短的代码格里，把数据口径、参数选择和结果解读写进中文 Markdown。分析工具和空间尺度按数据与研究问题选择。

[查看 Skill](spatial-omics-notebooks/SKILL.md) · [查看分组比较指南](spatial-omics-notebooks/references/group-comparisons.md)

## Notebook 的样子

| Notebook | 内容 |
| --- | --- |
| **数据总览** | 交代输入位置、数据结构和可用内核。核对样本、ROI、坐标、注释和表达层。有真实分割时，用项目配色画细胞类型图册。 |
| **专题分析** | 按问题选择最近距离、邻接、共现、细胞类型邻域、表达邻域或模式搜索。可先用一个 ROI 试跑，再处理全量。 |
| **分组比较** | 复用已保存的空间指标，按患者或其他独立样本比较，报告效应量、多重校正及敏感性分析。 |

以最近距离为例：

> **代码讲解 · 按 ROI 汇总肿瘤到巨噬细胞的最近距离**
>
> 输入表 `distances` 每行是一颗肿瘤细胞，包含它到同一 ROI 内最近巨噬细胞的距离，单位为 µm。用中位数概括各 ROI。

```python
median_by_roi = (
    distances.groupby("roi_key", observed=True)["nearest_macrophage_um"]
    .median()
    .rename("median_distance_um")
)
display(median_by_roi)
```

> **结果解读**
>
> 中位数越小，表示这个 ROI 的肿瘤细胞整体离最近的巨噬细胞更近。结合巨噬细胞数量一起看。没有目标细胞时，输入距离记为缺失，汇总会保留该状态。

## 安装

仓库为私有，安装需要 GitHub 读取权限。已配置 GitHub 凭据时，可以在 Codex 里输入：

~~~
用 $skill-installer 安装 SII-HeroZhang/spatial-omics-notebooks 仓库中
spatial-omics-notebooks 目录里的 skill。
~~~

也可以直接在终端运行安装脚本：

```bash
spatial_notebook_codex_dir="${CODEX_HOME:-$HOME/.codex}"
python3 "$spatial_notebook_codex_dir/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo SII-HeroZhang/spatial-omics-notebooks \
  --path spatial-omics-notebooks \
  --method git
```

## 调用示例

**从一批新数据开始**

> 用 `$spatial-omics-notebooks` 分析这批已注释的 Xenium 数据。先做数据总览和各 ROI 的细胞类型图，再单独写一个邻域分析 notebook。我想从上往下一格一格运行。

**对已有空间指标做分组比较**

> 用 `$spatial-omics-notebooks` 写一个独立的 High–Low 比较 notebook。读取已保存的空间结果，按患者检验，展示逐患者分布、效应量和校正结果。

## 仓库结构

```text
spatial-omics-notebooks/
├── README.md
└── spatial-omics-notebooks/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── group-comparisons.md
```
