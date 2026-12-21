# 语言BCI多尺度神经采集：检索结果

## 一、检索设定

- 检索词：`("Ojemann" OR "Fried") AND human AND temporal cortex AND (language OR naming OR speech) AND (neuron OR single-unit)`
- 数据源：PubMed、Europe PMC、OpenAlex、Semantic Scholar
- 排序：cited
- 年份范围：不限 – 不限
- 执行时间：2026-12-21 23:27 CST
- 命中：14 篇（含 DOI 14 篇；有开放获取版本 1 篇）

## 二、结果清单

| # | 题目 | 作者 | 期刊 | 年份 | 被引 | DOI | 来源 |
|---|------|------|------|------|------|-----|------|
| 1 | Editorial: Brain Oscillations in Human Communication | Johanna Maria Rimmele, Joachim Groß, Sophie Molholm et al. | Frontiers in Human Neuroscience | 2018 | 20 | [10.3389/fnhum.2018.00039](https://doi.org/10.3389/fnhum.2018.00039) | openalex |
| 2 | Cognitive mapping through electrophysiology | George A. Ojemann | Epilepsia | 2010 | 11 | [10.1111/j.1528-1167.2009.02453.x](https://doi.org/10.1111/j.1528-1167.2009.02453.x) | openalex |
| 3 | Auditory Brain Development in Children With Hearing Loss – Part One | Jace Wolfe, Joanna T. Smith | The Hearing Journal | 2016 | 4 | [10.1097/01.hj.0000503459.97846.5d](https://doi.org/10.1097/01.hj.0000503459.97846.5d) | openalex |
| 4 | The neuronal representation of information in the human brain | Edmund T. Rolls | Brain | 2015 | 4 | [10.1093/brain/awv242](https://doi.org/10.1093/brain/awv242) | openalex |
| 5 | fMRI and Normal Speech Production | Linda Shuster | Perspectives on Neurophysiology and Neu… | 2003 | 3 | [10.1044/nnsld13.3.16](https://doi.org/10.1044/nnsld13.3.16) | openalex |
| 6 | Human temporal cortical single neuron activity during working memory maintenance. | Leona Zamora, David Corina, George Ojemann | Neuropsychologia | 2016 | - | [10.1016/j.neuropsychologia.2016.04.004](https://doi.org/10.1016/j.neuropsychologia.2016.04.004) | pubmed |
| 7 | Epileptiform Activity and Discontinuities in Language Acquisition | Merlin L. Taylor | Perspectives on Neurophysiology and Neu… | 2006 | 0 | [10.1044/nnsld16.1.4](https://doi.org/10.1044/nnsld16.1.4) | openalex |
| 8 | Neuronal activity in human right lateral temporal cortex related to visuospatial memory and perception. | M D Holmes, G A Ojemann, E Lettich | Brain Res | 1996 | - | [10.1016/0006-8993(95)01351-2](https://doi.org/10.1016/0006-8993(95)01351-2) | pubmed |
| 9 | Cerebral lateralization of neuronal activity during naming, reading and line-matching. | T H Schwartz, G A Ojemann, M M Haglund et al. | Brain Res Cogn Brain Res | 1996 | - | [10.1016/s0926-6410(96)00062-6](https://doi.org/10.1016/s0926-6410(96)00062-6) | pubmed |
| 10 | Neuronal activity in human lateral temporal cortex during serial retrieval from short-term memory. | M M Haglund, G A Ojemann, T W Schwartz et al. | J Neurosci | 1994 | - | [10.1523/jneurosci.14-03-01507.1994](https://doi.org/10.1523/jneurosci.14-03-01507.1994) | pubmed |
| 11 | Neuronal activity related to faces and matching in human right nondominant temporal cortex. | J G Ojemann, G A Ojemann, E Lettich | Brain | 1992 | - | [10.1093/brain/115.1.1](https://doi.org/10.1093/brain/115.1.1) | pubmed |
| 12 | Neuronal activity in the human lateral temporal lobe. I. Responses to speech. | O Creutzfeldt, G Ojemann, E Lettich | Exp Brain Res | 1989 | - | [10.1007/bf00249600](https://doi.org/10.1007/bf00249600) | pubmed |
| 13 | Neuronal activity in the human lateral temporal lobe. II. Responses to the subjects own voice. | O Creutzfeldt, G Ojemann, E Lettich | Exp Brain Res | 1989 | - | [10.1007/bf00249601](https://doi.org/10.1007/bf00249601) | pubmed |
| 14 | Neuronal activity in human lateral temporal cortex related to short-term verbal memory, naming and reading. | G A Ojemann, O Creutzfeldt, E Lettich et al. | Brain | 1988 | - | [10.1093/brain/111.6.1383](https://doi.org/10.1093/brain/111.6.1383) | pubmed |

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
