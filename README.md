# 聚糖（碳水化合物）合成化学与糖组学：自动化固相组装、化学酶法合成与糖芯片

- 日期 / date: 2026-12-07 01:10 (Asia/Shanghai)
- 学科 / field: 化学（Chemistry）— 碳水化合物化学 / 化学生物学
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

核酸、蛋白质与聚糖是三类主要生物聚合物。与前两类相比，聚糖的结构最为复杂：单糖通过不同连接位点与 α/β 异头构型形成高分支链，同分异构体众多，且常以糖蛋白、糖脂、蛋白聚糖等糖缀合物形式锚定在细胞表面或分泌到胞外。聚糖介导细胞识别、黏附、病原体结合、免疫应答与肿瘤抗原呈递等过程；但其结构信息受合成与解析手段限制，长期是糖生物学的瓶颈。

公开研究脉络的里程碑包括：

- Plante, Palmacci 与 Seeberger（2001），Science 291, 1523–1527：将改造后的多肽固相合成机用于糖基磷酸酯砌块的循环糖基化与脱保护，首次实现寡糖的自动化固相合成（automated solid-phase oligosaccharide synthesis），在数小时内构建六糖、十二糖等支链寡糖抗原。
- Hahm 等（2016），Nature Communications 7:12482：自动化糖组装（AGA）扩展到含多个顺式糖苷键的寡糖链。
- 2017 年，Seeberger 团队在 Chemical Communications 报道经 102 步自动合成得到长达 50 个甘露糖单元的聚甘露糖链，是当时由单糖砌块自动组装出的最长合成聚糖序列之一。
- 化学酶法方向：Chi-Huey Wong（翁启惠）团队发展可编程一锅法与化学酶法策略，由糖基转移酶等酶与化学砌块组合合成寡糖与糖蛋白，并推动糖芯片（glycan array）用于高通量解析糖–蛋白、糖–病毒/细胞识别。
- 2002 年前后，四个研究组分别报告了结构明确的糖微阵列平台：Feizi 组的新糖脂阵列（帝国理工学院）、Mrksich 组的单糖芯片（芝加哥大学）、Wang 组的多糖与糖偶联物阵列（哥伦比亚大学），以及 Wong 组在微孔板中合成寡糖阵列（斯克里普斯研究所）。此后糖芯片成为研究凝集素、抗体、病毒与细胞结合特异性的高通量工具。

认可记录：Wong 获 2014 年沃尔夫化学奖（Wolf Prize in Chemistry）、2021 年罗伯特·韦尔施化学奖（Robert A. Welch Award in Chemistry）与 2012 年美国化学会 Arthur C. Cope 奖，2002 年当选美国国家科学院院士；Seeberger 任职于马普胶体与界面研究所（Max Planck Institute of Colloids and Interfaces），并任德国研究联合会（DFG）副主席。截至本仓库建立，聚糖自动化合成、化学酶法合成与糖芯片这一方向尚未获得诺贝尔化学奖。

## 待解命题

核心开放问题：能否对目标聚糖的结构（糖型、连接位点、α/β 构型、分支）给出一套可推广的合成设计规则，判断其是否适合自动化固相组装、化学酶法组装或二者组合，并预测其被特定凝集素、抗体或病原体识别的结合模式？

朴素表述：给定一条目标寡糖或糖缀合物，是否存在一套可复用的规则，选择砌块、保护基策略与酶/催化剂路线，以可控收率与立体选择性得到结构均一的聚糖，而不必对每个新糖型重新摸索全流程？

形式化目标（对应 Topic.lean 中的开放命题 stub）：将“存在一套由聚糖结构到可及合成路线与生物识别预测的通用规则”记为 candidateStatement；当前仅有针对特定砌块与糖型的局部方法、阵列结合数据与个案合成流程，完整、可跨体系外推的定量规则尚未建立，故命题以 open goal 标记。

## 预期贡献

- 理论层面：连接聚糖的立体化学、分支结构与糖介导的分子识别规律，推动糖组学（glycomics）由结构描述走向可预测的功能解析。
- 应用层面：为结构均一的糖抗原疫苗（抗肿瘤、抗感染）、糖工程化抗体、糖酶抑制剂与诊断用糖芯片提供合成基础；具体候选药物与疫苗仍须独立临床验证。
- 方法层面：自动化组装、化学酶法与糖芯片数据可与计算糖组学、分子模拟和高通量筛选结合，缩小“已知糖型”与“可获得、可识别聚糖”之间的差距。

## 局限与风险

- 证据强度：聚糖合成的立体选择性与支链效率高度依赖砌块、保护基与反应条件；自动化固相路线在长链与复杂顺式/支链糖苷键上仍受副产物（n−1 缺失序列）分离困难等限制，个案结果不能外推为普适合成定律。
- 仍未解决：糖基化的立体控制、稀有糖型砌块可得性、酶的底物普适性，以及糖–识别事件在体内复杂糖萼环境中的真实贡献尚未完全闭合；不得把体外阵列结合结果直接表述为体内免疫或致病结论。
- 转化关联：糖抗原疫苗、糖工程抗体等方向处于不同研发阶段，本仓库不把任何产品或工艺作为已验证结论；应用场景仅为方向性说明。

## 关键资料 References

1. Plante, O. J., Palmacci, E. R. & Seeberger, P. H. (2001), Automated solid-phase synthesis of oligosaccharides, Science 291, 1523–1527（全文 PDF）: https://www.science.org/cms/asset/09e5ca4d-d314-4196-a7ad-ec08a80fda85/pap.pdf
2. DFG 教授主页：Peter H. Seeberger（机构、2001 Science 里程碑与连续流合成）: https://www.dfg.de/dfg_profil/gremien/praesidium/mitglieder_praesidiums/seeberger/index.html
3. Hahm, H. S. et al. (2016), Automated assembly of oligosaccharides containing multiple cis-glycosidic linkages, Nature Communications 7:12482: https://www.nature.com/articles/ncomms12482
4. Pushing the limits of automated glycan assembly: synthesis of a 50mer polymannoside, Chemical Communications (2017): https://pubs.rsc.org/cc/article/53/65/9085/555784/Pushing-the-limits-of-automated-glycan-assembly
5. Scripps Research 教授主页：Chi-Huey Wong（研究方向与获奖记录）: https://www.scripps.edu/faculty/wong/
6. Scripps Research 新闻：Chi-Huey Wong 获 2021 年 Robert A. Welch Award in Chemistry: https://www.scripps.edu/news-events/news/20210914-wong-receives-robert-welch-award-chemistry/
7. Synthetic Carbohydrate Chemistry and Translational Medicine, 综述（含 2002 年四组糖芯片历史）, PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC8312278/
8. Glycan Microarrays as Chemical Tools for Identifying Glycan Recognition by Immune Proteins, Frontiers in Chemistry (2019): https://www.frontiersin.org/journals/chemistry/articles/10.3389/fchem.2019.00833/full

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文摘要。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定 Lean 4 工具链版本。
- .gitignore：忽略构建产物与清单文件。
- CHANGELOG.md：版本变更记录（中英双语）。

## 生产与应用场景说明（方向性）

- 合成路线：寡糖可由固相自动循环糖基化/脱保护组装，或以糖基转移酶、糖苷酶等酶催化的化学酶法路线在溶液或固相上延伸；砌块活化方式、保护基正交策略与分离纯化条件须以实验优化为准。
- 应用方向：结构均一的糖抗原与糖缀合物用于疫苗与抗体研发、糖芯片诊断与结合谱解析、糖酶抑制剂筛选；不代表已获批或已临床验证的疗法或产品。

## 诚实边界

- “有望获奖”是基于公开研究热度、影响力与既有里程碑的选题判断，不构成获奖预测，也不代表本仓库提出了原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 标记开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 许可 / License

Apache-2.0。详见仓库内许可声明；文献与第三方资料版权归原作者所有。
