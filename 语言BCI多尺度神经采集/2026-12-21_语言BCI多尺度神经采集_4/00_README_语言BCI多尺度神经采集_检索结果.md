# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`("hybrid" OR "simultaneous" OR "multiscale" OR "multi-scale") AND ("ECoG" OR electrocorticography OR "local field potential") AND ("single-unit" OR "single neuron" OR "intracortical") AND (speech OR language OR brain-computer interface)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：relevance
- 年份范围：不限 – 不限
- 执行时间：2026-12-21 23:25 CST
- 命中：4 篇（含 DOI 4 篇；有开放获取版本 3 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | A Comb-Shaped Flexible Microelectrode Array for Simultaneous Multi-Scale Cortical Recording. | Zhang S, Shan J, Lv S et al. | Micromachines | 2026 | 0 | [10.3390/mi17030301](https://doi.org/10.3390/mi17030301) | europepmc+pubmed+openalex |
| 2 | Decoding Speech With Integrated Hybrid Signals Recorded From the Human Ventral Motor Cortex. | Kenji Ibayashi, Naoto Kunii, Takeshi Matsuo et al. | Front Neurosci | 2018 | - | [10.3389/fnins.2018.00221](https://doi.org/10.3389/fnins.2018.00221) | pubmed |
| 3 | Figure 1. Closed-loop architecture of an intention-decoding Brain–Computer Interface. | Benu Kesar | Figshare | 2026 | 0 | [10.6084/m9.figshare.34821801](https://doi.org/10.6084/m9.figshare.34821801) | openalex |
| 4 | Figure 1. Closed-loop architecture of an Intention-decoding Brain–Computer Interface.Figure 2:Integrative Multiscale Fr… | Benu Kesar | Zenodo (CERN European Organization for… | 2026 | 0 | [10.5281/zenodo.23729078](https://doi.org/10.5281/zenodo.23729078) | openalex |

## 三、下一步：取全文

1. 看 `manifest.json` 的 `oa` 字段：`true` 表示存在开放获取版本，可直接下载。
2. 中文文献、以及只有订阅才能获取的英文文献，改用 `nature-downloader` skill 走机构授权（会复用你已登录的浏览器）。
3. 下载好的 PDF 放进本目录的 `PDFs/`，并把文件名回填到 `manifest.json` 的 `file` 字段。

## 四、随附数据文件

| 文件 | 用途 |
|------|------|
| `results.csv` | Excel / Numbers 打开，人工筛选、标星 |
| `results.ris` | 导入 Zotero / EndNote / NoteExpress |
| `results.bib` | 供 LaTeX / Obsidian 引用 |
| `results.json` | 含摘要的结构化数据，供后续程序化处理 |
| `manifest.json` | 本批次台账（来源、OA 状态、下载状态） |
