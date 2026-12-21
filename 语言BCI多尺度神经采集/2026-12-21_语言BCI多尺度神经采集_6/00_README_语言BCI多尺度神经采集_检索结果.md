# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`(speech OR language) AND (decoding OR neuroprosthesis) AND (review OR "state of the art") AND (electrocorticography OR intracortical OR brain-computer interface)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：cited
- 年份范围：2020 – 不限
- 执行时间：2026-12-21 23:26 CST
- 命中：5 篇（含 DOI 5 篇；有开放获取版本 3 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | A high-performance speech neuroprosthesis. | Willett FR, Kunz EM, Fan C et al. | Nature | 2023 | 983 | [10.1038/s41586-023-06377-x](https://doi.org/10.1038/s41586-023-06377-x) | europepmc+pubmed+openalex |
| 2 | The current state of electrocorticography-based brain-computer interfaces. | Kai J Miller, Dora Hermes, Nathan P Staff | Neurosurg Focus | 2020 | 144 | [10.3171/2020.4.focus20185](https://doi.org/10.3171/2020.4.focus20185) | pubmed+openalex |
| 3 | Brain2Char: a deep architecture for decoding text from brain recordings | Pengfei Sun, Gopala Krishna Anumanchipalli, Edward F. Chang | Journal of Neural Engineering | 2020 | 87 | [10.1088/1741-2552/abc742](https://doi.org/10.1088/1741-2552/abc742) | openalex |
| 4 | The speech neuroprosthesis. | Alexander B Silva, Kaylo T Littlejohn, Jessie R Liu et al. | Nat Rev Neurosci | 2024 | - | [10.1038/s41583-024-00819-9](https://doi.org/10.1038/s41583-024-00819-9) | pubmed |
| 5 | Brain-Computer Interface: Applications to Speech Decoding and Synthesis to Augment Communication. | Shiyu Luo, Qinwan Rabbani, Nathan E Crone | Neurotherapeutics | 2022 | - | [10.1007/s13311-022-01190-2](https://doi.org/10.1007/s13311-022-01190-2) | pubmed |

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
