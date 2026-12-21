# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`("Neuropixels" OR "high-density silicon probe") AND human AND cortex AND (single unit OR local field potential OR laminar)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：relevance
- 年份范围：2019 – 不限
- 执行时间：2026-12-21 23:25 CST
- 命中：13 篇（含 DOI 13 篇；有开放获取版本 10 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | Short- and long-term modulation of rat prefrontal cortical activity following single doses of psilocybin. | Ross J Purple, Rahul Gupta, Christopher W Thomas et al. | Mol Psychiatry | 2025 | - | [10.1038/s41380-025-03182-y](https://doi.org/10.1038/s41380-025-03182-y) | pubmed |
| 2 | Neural Activity Dynamics in Primate Cortex Across Consciousness Levels: Insights from High-Density Neuropixel Recording | Majid Khalili‐Ardali, Abhilash Dwarakanath, Maxime Roustan… | bioRxiv (Cold Spring Harbor Laboratory) | 2025 | 1 | [10.1101/2025.10.09.681481](https://doi.org/10.1101/2025.10.09.681481) | openalex |
| 3 | Large-scale single-neuron speech sound encoding across the depth of human cortex. | Matthew K Leonard, Laura Gwilliams, Kristin K Sellers et al. | Nature | 2024 | 247 | [10.1038/s41586-023-06839-2](https://doi.org/10.1038/s41586-023-06839-2) | pubmed+openalex |
| 4 | Human intraoperative Neuropixels recordings, LF band (Paulk et al. 2022, DANDI 000397) | Angelique Christine Paulk, Yoav Kfir, Arjun R. Khanna et al. | UC San Diego | 2026 | 0 | [10.82901/nemar.nm000370](https://doi.org/10.82901/nemar.nm000370) | openalex |
| 5 | Large-scale neural recordings with single neuron resolution using Neuropixels probes in human cortex. | Angelique C Paulk, Yoav Kfir, Arjun R Khanna et al. | Nat Neurosci | 2022 | - | [10.1038/s41593-021-00997-0](https://doi.org/10.1038/s41593-021-00997-0) | pubmed |
| 6 | Identifying and Mapping Human Neocortical Laminar Ensemble Dynamics During Arousal, Task Engagement, and Visual Percept… | William Muñoz, Richard Hardstone, Domokos Meszéna et al. | Stereotactic and Functional Neurosurgery | 2026 | 0 | [10.1159/sfn/aeuag019.262](https://doi.org/10.1159/sfn/aeuag019.262) | openalex |
| 7 | High-Density Multi-Depth Human Recordings Using 45 mm Long Neuropixels Probes. | Daril E Brown, Elizaveta Okorokova, Carrina Iacobacci et al. | ArXiv | 2026 | 3 | [10.48550/arxiv.2601.09912](https://doi.org/10.48550/arxiv.2601.09912) | pubmed+openalex |
| 8 | Author response: Uncovering circuit mechanisms of current sinks and sources with biophysical simulations of primary vis… | Atle E. Rimehaug, Alexander J Stasik, Espen Hagen et al. | eLife | 2023 | 0 | [10.7554/elife.87169.sa2](https://doi.org/10.7554/elife.87169.sa2) | openalex |
| 9 | Aging reshapes odor-evoked dynamics in central olfactory circuits. | Ian F Chapman, Kevin A Bolding | bioRxiv | 2026 | - | [10.64898/2026.09.30.755620](https://doi.org/10.64898/2026.09.30.755620) | pubmed |
| 10 | Editor's evaluation: Uncovering circuit mechanisms of current sinks and sources with biophysical simulations of primary… | Tirin Moore | eLife | 2023 | 0 | [10.7554/elife.87169.sa0](https://doi.org/10.7554/elife.87169.sa0) | openalex |
| 11 | Decision letter: Uncovering circuit mechanisms of current sinks and sources with biophysical simulations of primary vis… |  | eLife | 2023 | 0 | [10.7554/elife.87169.sa1](https://doi.org/10.7554/elife.87169.sa1) | openalex |
| 12 | Triple-N Dataset: Non-human Primate Neural Responses to Natural Scenes | Yipeng Li, Jia Yang, Wei Jin et al. | Journal of Vision | 2025 | 1 | [10.1167/jov.25.9.2859](https://doi.org/10.1167/jov.25.9.2859) | openalex |
| 13 | Single-cell electrophysiological properties of peritumoral neurons in the awake human brain | Brian Hsueh, Young Joon Kim, Brian F. Coughlin et al. | Neuro-Oncology | 2026 | 0 | [10.1093/neuonc/noag189.164](https://doi.org/10.1093/neuonc/noag189.164) | openalex |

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
