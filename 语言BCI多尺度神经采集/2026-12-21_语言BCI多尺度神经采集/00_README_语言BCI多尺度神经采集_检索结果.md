# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`(high-density OR flexible OR microelectrode array) AND (human OR clinical) AND (ECoG OR electrocorticography OR intracranial) AND (speech OR language OR brain-computer interface)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：relevance
- 年份范围：不限 – 不限
- 执行时间：2026-12-21 23:25 CST
- 命中：13 篇（含 DOI 12 篇；有开放获取版本 7 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | Chronically Stable, High-Resolution Micro-Electrocorticographic Brain-Computer Interfaces for Real-Time Motor Decoding. | Erda Zhou, Xiner Wang, Jizhi Liang et al. | Adv Sci (Weinh) | 2025 | - | [10.1002/advs.202506663](https://doi.org/10.1002/advs.202506663) | pubmed |
| 2 | Flexible Surface Electrodes for Electrocorticography in Neurological Diseases and Brain‐Computer Interface Applications | Duo Xu, Juyeong Hong, Kyungtai Park et al. | Small | 2026 | 5 | [10.1002/smll.202514286](https://doi.org/10.1002/smll.202514286) | openalex |
| 3 | Ultra high-density, 4096-channel intraoperative neurophysiological brain mapping for functional localization of the hum… | Skular AF, Tostaeva G, Ho E et al. | Journal of neural engineering | 2026 | 0 | [10.1088/1741-2552/aea70f](https://doi.org/10.1088/1741-2552/aea70f) | europepmc |
| 4 | The Potential for a Speech Brain-Computer Interface Using Chronic Electrocorticography. | Qinwan Rabbani, Griffin Milsap, Nathan E Crone | Neurotherapeutics | 2019 | - | [10.1007/s13311-018-00692-2](https://doi.org/10.1007/s13311-018-00692-2) | pubmed |
| 5 | Data from: A guidewire-driven deployable high density epidural ECoG array for brain computer interface | Tao ZOU, Na Xiao, Ruihong Weng et al. | DRYAD | 2026 | 0 | [10.5061/dryad.v6wwpzhc3](https://doi.org/10.5061/dryad.v6wwpzhc3) | openalex |
| 6 | Development of a direct-ink-write bioelectronic fabrication platform enabling high-fidelity cortical recordings from hu… | Averbeck SR, Garg R, Wang Z et al. |  | 2026 | 0 | [10.64898/2026.12.08.772393](https://doi.org/10.64898/2026.12.08.772393) | europepmc |
| 7 | Minimally invasive implantation of scalable high-density cortical microelectrode arrays for multimodal neural decoding… | Mark Hettick, Elton Ho, Adam J. Poole et al. | Nature Biomedical Engineering | 2025 | 65 | [10.1038/s41551-025-01501-w](https://doi.org/10.1038/s41551-025-01501-w) | openalex |
| 8 | Spatial resolution dependence on spectral frequency in human speech cortex electrocorticography | Leah Muller, Liberty S. Hamilton, Erik Edwards et al. | Journal of Neural Engineering | 2016 | 79 | [10.1088/1741-2560/13/5/056013](https://doi.org/10.1088/1741-2560/13/5/056013) | openalex |
| 9 | Clinically-Applicable High-BPS Motor Imagery Decoding Enabled by High-Density μECoG Brain-Computer Interfaces | Erda Zhou, Zuyong Fang, Haowen Zhao et al. | IEEE International Conference on Micro… | 2026 | 0 | [10.1109/mems64181.2026.11419347](https://doi.org/10.1109/mems64181.2026.11419347) | openalex |
| 10 | Toward robust, reproducible, and widely accessible intracranial speech brain-computer interfaces: a comprehensive narra… | Dongyi He, Wai Ting Siok, Nizhuan Wang | Artificial Intelligence Review | 2026 | 4 | [10.1007/s10462-026-11728-x](https://doi.org/10.1007/s10462-026-11728-x) | openalex |
| 11 | The Layer 7 Cortical Interface: A Scalable and Minimally Invasive Brain–Computer Interface Platform | Mark Hettick, Elton Ho, Adam J. Poole et al. | bioRxiv (Cold Spring Harbor Laboratory) | 2022 | 49 | [10.1101/2022.01.02.474656](https://doi.org/10.1101/2022.01.02.474656) | openalex |
| 12 | Brain‒Computer Interfaces: Technologies, Applications, and Challenges in the Clinical Domain | Guangrui Yang, HAO Zihan, LIU Qi et al. | 工程科学与技术 | 2026 | 0 | - | openalex |
| 13 | Decoding sign language finger flexions from high-density electrocorticography using graph-optimized block term tensor r… | Axel Faes, Eva Calvo Merino, Mariana Pedroso Branco et al. | Journal of Neural Engineering | 2025 | 1 | [10.1088/1741-2552/adcd9e](https://doi.org/10.1088/1741-2552/adcd9e) | openalex |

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
