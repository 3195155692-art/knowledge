# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`("Broca" OR "inferior frontal") AND speech AND ("electrocorticography" OR intracranial OR "electrical stimulation") AND (planning OR sequencing OR production OR connectivity)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：cited
- 年份范围：2010 – 不限
- 执行时间：2026-12-21 23:27 CST
- 命中：4 篇（含 DOI 4 篇；有开放获取版本 2 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | A Neurosurgical Functional Dissection of the Middle Precentral Gyrus during Speech Production | Alexander B. Silva, Jessie R. Liu, Lingyun Zhao et al. | Journal of Neuroscience | 2022 | 122 | [10.1523/jneurosci.1614-22.2022](https://doi.org/10.1523/jneurosci.1614-22.2022) | openalex |
| 2 | The anatomo-functional connectivity of word repetition: insights provided by awake brain tumor surgery | Sylvie Moritz‐Gasser, Hugues Duffau | Frontiers in Human Neuroscience | 2013 | 73 | [10.3389/fnhum.2013.00405](https://doi.org/10.3389/fnhum.2013.00405) | openalex |
| 3 | A speech planning network for interactive language use. | Gregg A Castellucci, Christopher K Kovach, Matthew A Howard… | Nature | 2022 | - | [10.1038/s41586-021-04270-z](https://doi.org/10.1038/s41586-021-04270-z) | pubmed |
| 4 | Chronic ambulatory electrocorticography from human speech cortex. | Vikram R Rao, Matthew K Leonard, Jonathan K Kleen et al. | Neuroimage | 2017 | - | [10.1016/j.neuroimage.2017.04.008](https://doi.org/10.1016/j.neuroimage.2017.04.008) | pubmed |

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
