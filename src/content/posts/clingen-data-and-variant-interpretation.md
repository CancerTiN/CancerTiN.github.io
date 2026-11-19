---
title: ClinGen 有哪些数据，拿到变异后怎么用
description: 从公开评审记录出发，梳理 ClinGen 的数据来源、下载和 API，再看胚系小变异、拷贝数与结构变异、肿瘤变异和药物基因组学各自怎样查证据。
pubDate: 2026-11-19
tags: [生物信息学, ClinGen, 变异解读]
---

在 ClinGen 的检索框选 `Gene Symbol`，输入 `BRCA1`，打开基因页的 `Gene-Disease Validity` 一节。这里有两条结论为「Definitive」的评审，一条对应常染色体显性遗传的 BRCA1 相关癌症易感性（`MONDO:0700268`），另一条对应常染色体隐性遗传的范可尼贫血 S 型（`MONDO:0054748`）。同一基因页还列出剂量敏感性、变异致病性和临床可干预性。要给一个 BRCA1 变异找证据，先定下这次要评估的疾病和遗传方式，再往下查具体变异。[BRCA1 基因页](https://search.clinicalgenome.org/kb/genes/HGNC%3A1100) · [癌症易感性评审](https://search.clinicalgenome.org/CCID:008364) · [范可尼贫血 S 型评审](https://search.clinicalgenome.org/CCID:004281)

不同变异要带上不同的查询条件。小变异要确认转录本和等位变异，缺失或重复要确认参考组装、区间和拷贝数方向，肿瘤变异还要带上癌种。查一条记录时，我会从网页读原始报告。批量注释时，再找收录这类记录的文件或 API。

## ClinGen 的数据从哪里取

ClinGen 是组织专家评审、制定规范和发布结果的项目。它的检索网站可以从基因、疾病或区间浏览评审，Downloads & APIs 则从数据产品出发，把摘要、下载和接口放在一起。网页上的综合摘要适合先查哪些基因和疾病已经做过评审。追溯某条证据时，要继续打开对应的报告或数据产品。[Downloads & APIs](https://search.clinicalgenome.org/kb/downloads) · [ClinGen 联盟综述](https://pmc.ncbi.nlm.nih.gov/articles/PMC11984750/#T2)

- **基因–疾病有效性**（Gene–Disease Validity）回答某个基因与某种疾病的关联有多强。网站 CSV 是实时生成的摘要，带有 HGNC 基因 ID、MONDO 疾病 ID、遗传方式、结论、评审日期和报告链接。需要批量查阅详细证据或历史版本时，可以从 Genegraph 取 JSON 或 RDF。[摘要 CSV](https://search.clinicalgenome.org/kb/gene-validity/download) · [Genegraph](https://genegraph.clinicalgenome.org/)
- **剂量敏感性**（Dosage Sensitivity）评估基因或区域的拷贝数减少和增加，分别对应单倍剂量不足（HI）与三倍剂量敏感性（TS）。网站提供实时摘要 CSV。FTP 目录可通过 HTTPS 下载，里面有 GRCh37 和 GRCh38 各自的基因和区域 TSV、用于查看区间的 BED，以及每日归档。Recurrent CNV 的 BED 和供 ChAS 使用的 AED 按版本发布，也标出片段重复和断点区间。[FTP 目录](https://ftp.clinicalgenome.org/) · [文件说明](https://ftp.clinicalgenome.org/README)
- **变异致病性**（Variant Pathogenicity）记录 ClinGen 变异评审专家组在指定疾病背景下对具体变异的结论。Evidence Repository（ERepo）提供结论、应用的证据条款和证据摘要，有 CSV、TSV 和查询 API。专家组也把评审结果提交给 NCBI 的 ClinVar。[ERepo API](https://erepo.clinicalgenome.org/docs/cg-erepo/) · [ClinGen 与 ClinVar](https://www.clinicalgenome.org/about/clingen-clinvar-partnership/)
- **临床可干预性**（Clinical Actionability）评估特定遗传风险下的干预措施和预期结局。成人和儿童报告分别发布。可以读完整报告，从 TSV 取评分，或通过 API 取嵌套或扁平的 JSON。[临床可干预性评审](https://clinicalgenome.org/curation-activities/clinical-actionability/) · [数据和 API](https://search.clinicalgenome.org/kb/downloads)
- **肿瘤体细胞变异**需要把分子改变放到具体癌种中评估。ClinGen 的体细胞肿瘤工作组在 CIViC 整理诊断、预后和治疗预测证据。CIViC 同时接收其他贡献者的评审，提供数据文件和 GraphQL API。[ClinGen 体细胞评审](https://www.clinicalgenome.org/curation-activities/somatic/) · [CIViC 数据发布](https://docs.civicdb.org/en/latest/using/data_releases.html) · [GraphQL API](https://docs.civicdb.org/en/latest/api.html)
- **药物基因组学**（PGx）关注遗传差异如何影响药物反应。ClinGen 的基因页展示来自 ClinPGx 的知识，包括 CPIC 的基因–药物资料。查原始注释、批量数据和用药指南时，直接访问 ClinPGx 和 CPIC。[CYP2C19 基因页](https://search.clinicalgenome.org/kb/genes/CYP2C19) · [ClinGen 与 ClinPGx](https://www.clinicalgenome.org/about/clingen-clinpgx-partnership/) · [ClinPGx API](https://api.clinpgx.org/) · [CPIC 指南](https://cpicpgx.org/guidelines/)

还有几项数据服务在查证时很有用。Allele Registry 用标准标识（例如小变异的 CAID）关联同一等位变异的不同表示。CSpec Registry 提供专家组如何应用 ACMG／AMP 证据条款的细则。Linked Data Hub 汇集外部资源的链接和部分注释。三者分别回答「是不是同一个变异」「该用哪套规则」「相关信息分布在哪里」。[ClinGen 工具目录](https://clinicalgenome.org/tools/) · [Allele Registry API](https://reg.clinicalgenome.org/docs/cg-car/) · [CSpec Registry](https://cspec.clinicalgenome.org/cspec/ui/svi/srvc)

多个入口也可能展示同一份评审。ClinVar 收录多方提交的变异结论，GenCC 汇集各机构的基因–疾病评审，其中都能找到 ClinGen 的贡献。ClinVar‑GKM 则把 NCBI 的 ClinVar 发布数据转换成便于计算的格式。合并查询结果时，我会保留原始评审机构和记录 ID，把同一评审的各处链接挂在同一条记录下。[GenCC 介绍](https://clinicalgenome.org/tools/) · [ClinVar‑GKM](https://dataexchange.clinicalgenome.org/clinvar-gkm/)

## 胚系小变异，先匹配疾病和等位变异

以 TP53 的公开记录为例，查询输入是 `NM_000546.6:c.524G>T`（`p.Arg175Leu`），要评估的是它与李–佛美尼综合征的关系。参考转录本的 `.6` 也属于输入。先用这条 HGVS 在 Allele Registry 找到 `CA000252`，它同时列出了 GRCh38 上的表达 `NC_000017.11:g.7675088C>A`。再查 ClinGen 的 TP53 基因–疾病评审，确认疾病是 `MONDO:0018875`，遗传方式是常染色体显性。接下来用 CAID、疾病和遗传方式匹配变异评审。[在 Allele Registry 以 HGVS 查询](https://reg.clinicalgenome.org/allele?hgvs=NM_000546.6%3Ac.524G%3ET) · [TP53 基因–疾病评审](https://search.clinicalgenome.org/CCID:006419)

在 ERepo 的高级搜索里按 `CAID` 查 `CA000252`，进入报告后核对 `Condition` 和 `Inheritance Mode`。匹配的 TP53 专家组报告给出「可能致病」结论。往下看 `Met criteria codes`，可以找到 `PP3_Moderate`，并读到专家组为什么将计算预测证据评为中等强度。想复核这一步，就打开报告当时采用的 TP53 v2.0 细则。最后在 ClinVar 的同一疾病记录下找到专家组提交 `SCV005201130.1`，它指回同一份 ERepo 评审。工作记录里可以给这个结论保留两个入口，连同评审日期和规则版本一起引用。[ERepo 检索入口](https://erepo.clinicalgenome.org/) · [ERepo 报告](https://erepo.clinicalgenome.org/evrepo/ui/classification/6aa7e5db-edd6-4608-a046-e82aa9ea21df) · [ClinVar 疾病记录](https://www.ncbi.nlm.nih.gov/clinvar/RCV000810785/) · [TP53 v2.0 细则](https://cspec.genome.network/cspec/ui/svi/doc/GN009?version=2.0)

如果用同样的条件查不到匹配的专家评审，我会记下查过的入口和条件，再按适用的专家组细则或 ClinGen 序列变异建议补查证据。比如，遇到一个提前终止的变异，要先确认功能缺失是否为该疾病的致病机制，再核对受影响的转录本和预期后果，判断 PVS1 条款是否适用。另行评估时，记录这次实际采用的规则版本。[ClinGen 判读指南](https://www.clinicalgenome.org/tools/clingen-variant-classification-guidance) · [ClinGen PVS1 规范](https://pmc.ncbi.nlm.nih.gov/articles/PMC6185798/)

## 拷贝数和结构变异，先看方向与受影响范围

拷贝数变异要先核对参考组装、区间和拷贝数方向。这里用 ClinGen 公布的 17p12 复发区域作查询输入，假设要查一段完整覆盖 `chr17:14194598-15519638` 的 GRCh38 重复。在 ClinGen 检索框选 `Region (GRCh38)`，用这个区间定位 `ISCA-37436`。做批量注释时，取 GRCh38 的 Gene 和 Region 两张 TSV，分别查基因和区域的重叠记录。[17p12 区域评审](https://search.clinicalgenome.org/kb/gene-dosage/region/ISCA-37436) · [GRCh38 基因表](https://ftp.clinicalgenome.org/ClinGen_gene_curation_list_GRCh38.tsv) · [GRCh38 区域表](https://ftp.clinicalgenome.org/ClinGen_region_curation_list_GRCh38.tsv)

对这个重复，我先读区域报告的 TS。`ISCA-37436` 的 TS 为 `3`，报告讨论的是该区域的重复与 Charcot–Marie–Tooth 病 1A 型的关联。区间里的 PMP22 也有独立的基因评审。它在 2012 年给出的 TS 为 `0`，注释把读者指向复发区域的报告。由于这里的示例完整覆盖了已确立三倍剂量敏感性的区域，我会把区域 ID、拷贝数方向和完整覆盖的依据记下来，引用到拷贝增加评分表的 `2A` 项。该项计 `1` 分。整项变异的评估还要纳入人群频率、遗传情况及其他适用证据。如果查的是缺失，就回到区域报告读 HI，并换用拷贝缺失评分表。[PMP22 基因评审](https://search.clinicalgenome.org/kb/gene-dosage/HGNC%3A9118) · [拷贝增加评分表](https://cnvcalc.clinicalgenome.org/cnvcalc/cnv-gain) · [拷贝缺失评分表](https://cnvcalc.clinicalgenome.org/cnvcalc/cnv-loss)

如果变异落在单个基因内部，我会先标出受影响的转录本和外显子，再结合阅读框和片段结构，判断是否可能造成功能缺失。遇到倒位、易位或复杂重排，则从两侧断点和新连接处找可能被打断的基因或受影响的调控区域。被打断的基因可以回到基因–疾病评审查致病机制，能够确认的缺失和重复成分再查剂量证据。断点只能定位到一个范围时，把范围和它会影响的匹配判断一起记下来。[基因内缺失和重复的 PVS1 规则](https://pmc.ncbi.nlm.nih.gov/articles/PMC6185798/) · [ACMG 胚系结构变异声明](https://pubmed.ncbi.nlm.nih.gov/36507974/)

重复扩增和线粒体变异也有各自的查询条件。看到 FMR1 的 CGG 扩增，先看报告上的重复次数，再用 ClinGen 的 FMR1 评审核对 CGG 扩增与脆性 X 综合征的关系。判读这次检出的等位基因，要回到该位点的扩增分级标准。对线粒体 DNA 变异，可以用带参考序列版本的写法查专家组记录。例如 `NC_012920.1:m.3243A>G` 在 ClinVar 可找到提交 `SCV006557556.1`。引用其中的变异分类后，还要带上检测组织、异质性比例和表型，按 mtDNA 细则评估这次发现与表型的关系。[FMR1 基因–疾病评审](https://search.clinicalgenome.org/CCID:004870) · [ACMG 重复扩增声明](https://pmc.ncbi.nlm.nih.gov/articles/PMC13271160/) · [ClinVar 线粒体变异记录](https://www.ncbi.nlm.nih.gov/clinvar/variation/9589/) · [ClinGen mtDNA 判读细则](https://cspec.clinicalgenome.org/cspec/ui/svi/doc/GN015)

## 肿瘤变异和药物基因组学，给查询加上使用场景

假设要查 `BRAF V600E` 在晚期结直肠癌中的预后证据。在 CIViC 搜索 `BRAF V600E`，先打开它的分子谱 `MP12`，再看 `Assertions` 里的疾病和证据类型。`AID20` 对应晚期结直肠癌和不良预后，可以从它下面的 `EID103` 打开支持证据并找到原始文献。工作记录里保留 `MP12`、`AID20` 和用到的 EID，同时写明癌种和所查的预后问题。[BRAF V600E 分子谱](https://civicdb.org/links/molecular_profiles/12) · [结直肠癌预后断言](https://civicdb.org/links/assertions/20) · [支持证据 EID103](https://civicdb.org/links/evidence/103)

同一个分子谱下还有 `AID7`，评估的是黑色素瘤对达拉非尼联合曲美替尼的疗效预测。查治疗预测时，治疗方案也是匹配条件。查到融合时，再核对证据对融合伙伴、方向和外显子连接的要求。[黑色素瘤疗效预测断言](https://civicdb.org/links/assertions/7) · [CIViC 融合评审](https://docs.civicdb.org/en/latest/curating/fusions.html)

查 CYP2D6 时，先确认星号等位基因和双单倍型，也就是两条染色体上的等位基因组合。以 CPIC 补充材料里的 `(*1/*4)3N` 为例，已知总拷贝数为三，还缺一项信息，即哪条等位基因被重复。先用 PharmVar 核对星号等位基因的定义，再到 CPIC 的双单倍型与表型对照表查两种可能。`*1x2/*4` 的活性评分是 `2`，预测为正常代谢型。`*1/*4x2` 的评分是 `1`，预测为中间代谢型。只知道总拷贝数时，我会在记录里保留这两种可能，写明需要确认被重复的等位基因。双单倍型确定后，再查具体药物的指南。[PharmVar CYP2D6](https://www.pharmvar.org/gene/cyp2d6) · [CPIC CYP2D6 资料](https://cpicpgx.org/gene/CYP2D6/) · [CPIC 三拷贝示例](https://files.cpicpgx.org/data/guideline/publication/ondansetron/2026/41979467-supplement.pdf#page=7)

## 查可干预性时，确认适用人群

回到开头的 BRCA1。如果接下来问的是某个遗传风险有哪些干预经过评估，就从 BRCA1 基因页的 `Clinical Actionability` 进入，找到 `Hereditary Breast and Ovarian Cancer`。这两份报告使用的疾病 ID 是 `MONDO:0011450`。成人继发发现报告给出「Definitive Actionability」，可以打开「结局与干预」条目读评分。儿科评审停在早期筛查，给出的理由是可干预性证据不足。引用时，我会把使用场景、成人或儿科、报告版本和实际能取到的证据保留在同一条记录里。[BRCA1 成人报告](https://actionability.clinicalgenome.org/ac/ui/Adult/ui/stg2SummaryRpt/AC133) · [BRCA1 儿科报告](https://actionability.clinicalgenome.org/ac/ui/Pediatric/ui/stg2SummaryRpt/AC133)

## 留下一份能复查的证据记录

记录的目标是让下一位读者能把这次查询重走一遍。例如 TP53 这条可以记成「`CA000252`，李–佛美尼综合征，常染色体显性，精确变异匹配。引用 TP53 专家组 2024 年 9 月 6 日的可能致病结论，规范 v2.0，ClinVar 提交 `SCV005201130.1`。」对区间重叠、癌种匹配或代谢表型，也应记下这次匹配所依据的条件。

| 记录什么 | 以后用来查什么 |
| --- | --- |
| 原始输入和标准化表示 | 参考组装、转录本版本、HGVS、区间或断点等，便于核对输入的身份。 |
| 疾病、遗传方式或使用场景 | 便于看出这条证据针对的是哪种疾病、癌种、药物或干预人群。 |
| 匹配依据和原始报告 | 记下精确变异匹配、覆盖关系或基因机制线索，保留评审机构、记录 ID、报告与规则版本。 |
| 引用的数据和证据缺口 | 对批量数据记下来源 URL、快照日期和 SHA‑256，写明还有什么信息会影响判断。 |

FTP 的文件能说明为什么值得记日期。此次查阅时，我把根目录的 GRCh38 基因 TSV 与 2026 年 11 月 17 日的归档逐行比较。两份文件的唯一区别是文件头日期，根目录文件写的是 11 月 18 日。这也让它们有了不同的 SHA‑256。文件头的日期标识这次快照，表里的 `Date Last Evaluated` 记录单条评审的上次评估日期。需要复现旧结果时，保存实际用过的文件能保留这两层信息。[11 月 17 日归档文件](https://ftp.clinicalgenome.org/archive/20261117/ClinGen_gene_curation_list_GRCh38.tsv) · [根目录下载地址](https://ftp.clinicalgenome.org/ClinGen_gene_curation_list_GRCh38.tsv)

---

文中记录均来自公开评审、官方文档与下载文件，查阅于 2026 年 11 月 19 日。
