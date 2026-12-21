# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`(speech OR language) AND ("awake craniotomy" OR intraoperative) AND ("single neuron" OR microelectrode OR "single-unit" OR Neuropixels) AND (mapping OR recording OR decoding)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：relevance
- 年份范围：2010 – 不限
- 执行时间：2026-12-21 23:26 CST
- 命中：3 篇（含 DOI 3 篇；有开放获取版本 1 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | Experience and safety of intraoperative Neuropixels: a case series of 56 patients. | Chung JE, Xu D, Greicius QR et al. | Journal of neurosurgery | 2026 | 6 | [10.3171/2025.4.jns241162](https://doi.org/10.3171/2025.4.jns241162) | europepmc |
| 2 | Auditory Single-Unit Responses in the STN Provide Sensorimotor Context for Speech: WSSFN 2025 Interim Meeting. Abstract… | Alan Bush, Yanming Zhu, Latané Bullock et al. | NeuroTarget | 2025 | 0 | [10.47924/neurotarget2025497](https://doi.org/10.47924/neurotarget2025497) | openalex |
| 3 | Cognitive mapping through electrophysiology | George A. Ojemann | Epilepsia | 2010 | 11 | [10.1111/j.1528-1167.2009.02453.x](https://doi.org/10.1111/j.1528-1167.2009.02453.x) | openalex |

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
