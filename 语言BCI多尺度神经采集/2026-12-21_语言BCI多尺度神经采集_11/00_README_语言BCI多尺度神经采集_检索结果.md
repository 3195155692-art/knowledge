# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`(microelectrode OR "high-density") AND (ECoG OR electrocorticography) AND human AND (speech OR language OR decoding)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：cited
- 年份范围：2015 – 不限
- 执行时间：2026-12-21 23:27 CST
- 命中：13 篇（含 DOI 13 篇；有开放获取版本 9 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | Real-time decoding of question-and-answer speech dialogue using human cortical activity. | David A Moses, Matthew K Leonard, Joseph G Makin et al. | Nat Commun | 2019 | 283 | [10.1038/s41467-019-10994-4](https://doi.org/10.1038/s41467-019-10994-4) | pubmed+openalex |
| 2 | Individual finger control of a modular prosthetic limb using high-density electrocorticography in a human subject | Guy Hotson, David P. McMullen, Matthew S. Fifer et al. | Journal of Neural Engineering | 2016 | 240 | [10.1088/1741-2560/13/2/026017](https://doi.org/10.1088/1741-2560/13/2/026017) | openalex |
| 3 | Intonational speech prosody encoding in the human auditory cortex | Claire Tang, Liberty S. Hamilton, Edward F. Chang | Science | 2017 | 167 | [10.1126/science.aam8577](https://doi.org/10.1126/science.aam8577) | openalex |
| 4 | High-resolution neural recordings improve the accuracy of speech decoding. | Suseendrakumar Duraivel, Shervin Rahimpour, Chia-Han Chiang… | Nat Commun | 2023 | 107 | [10.1038/s41467-023-42555-1](https://doi.org/10.1038/s41467-023-42555-1) | pubmed+openalex |
| 5 | Spatial resolution dependence on spectral frequency in human speech cortex electrocorticography | Leah Muller, Liberty S. Hamilton, Erik Edwards et al. | Journal of Neural Engineering | 2016 | 79 | [10.1088/1741-2560/13/5/056013](https://doi.org/10.1088/1741-2560/13/5/056013) | openalex |
| 6 | Novel intraoperative online functional mapping of somatosensory finger representations for targeted stimulating electro… | David P. McMullen, Tessy M. Thomas, Matthew S. Fifer et al. | Journal of neurosurgery | 2021 | 22 | [10.3171/2020.9.jns202675](https://doi.org/10.3171/2020.9.jns202675) | openalex |
| 7 | First-in-human experience performing high-resolution cortical mapping using a novel microelectrode array containing 102… | Peter E. Konrad, Kate Gelman, Jesse D. Lawrence et al. | Journal of Neural Engineering | 2025 | 21 | [10.1088/1741-2552/adaeed](https://doi.org/10.1088/1741-2552/adaeed) | openalex |
| 8 | Mapping cortical activations underlying covert and overt language production using high-density diffuse optical tomogra… | Mariel L. Schroeder, Arefeh Sherafati, Rachel L. Ulbrich et… | NeuroImage | 2023 | 21 | [10.1016/j.neuroimage.2023.120190](https://doi.org/10.1016/j.neuroimage.2023.120190) | openalex |
| 9 | Thin-film, high-density micro-electrocorticographic decoding of a human cortical gyrus | Leah Muller, Sarah H. Felix, Kedar G. Shah et al. | Annual International Conference of the… | 2016 | 20 | [10.1109/embc.2016.7591001](https://doi.org/10.1109/embc.2016.7591001) | openalex |
| 10 | Chronically Stable, High-Resolution Micro-Electrocorticographic Brain-Computer Interfaces for Real-Time Motor Decoding. | Erda Zhou, Xiner Wang, Jizhi Liang et al. | Adv Sci (Weinh) | 2025 | - | [10.1002/advs.202506663](https://doi.org/10.1002/advs.202506663) | pubmed |
| 11 | Inner Speech Decoding: A Comprehensive Review. | Maram Fahaad Almufareh, Sumaira Kausar, Mamoona Humayun et… | Wiley Interdiscip Rev Cogn Sci | 2025 | - | [10.1002/wcs.70016](https://doi.org/10.1002/wcs.70016) | pubmed |
| 12 | The Potential for a Speech Brain-Computer Interface Using Chronic Electrocorticography. | Qinwan Rabbani, Griffin Milsap, Nathan E Crone | Neurotherapeutics | 2019 | - | [10.1007/s13311-018-00692-2](https://doi.org/10.1007/s13311-018-00692-2) | pubmed |
| 13 | Decoding spoken phonemes from sensorimotor cortex with high-density ECoG grids. | N F Ramsey, E Salari, E J Aarnoutse et al. | Neuroimage | 2018 | - | [10.1016/j.neuroimage.2017.10.011](https://doi.org/10.1016/j.neuroimage.2017.10.011) | pubmed |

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
