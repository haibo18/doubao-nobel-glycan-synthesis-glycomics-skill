# Glycan (carbohydrate) synthesis chemistry and glycomics: automated solid-phase assembly, chemoenzymatic synthesis and glycan arrays

- Date: 2026-12-07 01:10 (Asia/Shanghai)
- Field: Chemistry (carbohydrate chemistry / chemical biology)
- Status: Open — formal statement, NOT proved

## Background

Nucleic acids, proteins and glycans are the three major classes of biological polymers. Compared with the other two, glycans are structurally the most complex: monosaccharides form highly branched chains through different linkage positions and alpha/beta anomeric configurations, with many constitutional isomers, and they usually occur on cell surfaces or extracellularly as glycoconjugates such as glycoproteins, glycolipids and proteoglycans. Glycans mediate cell recognition, adhesion, pathogen binding, immune responses and tumor-antigen presentation; however, limited by available synthesis and analytical methods, their structural information has long been a bottleneck in glycobiology.

Milestones in the public literature include:

- Plante, Palmacci and Seeberger (2001), Science 291, 1523-1527: a repurposed peptide solid-phase synthesizer was used in cycles of glycosylation and deprotection with glycosyl-phosphate building blocks, achieving the first automated solid-phase synthesis of oligosaccharides; branched oligosaccharide antigens such as a hexasaccharide and a dodecasaccharide were assembled within hours.
- Hahm et al. (2016), Nature Communications 7:12482: automated glycan assembly (AGA) was extended to oligosaccharides containing multiple cis-glycosidic linkages.
- In 2017, the Seeberger group reported in Chemical Communications a 50-mer polymannoside assembled through a 102-step automated synthesis, among the longest glycan sequences assembled from monosaccharide building blocks by automation at the time.
- On the chemoenzymatic side, the group of Chi-Huey Wong developed programmable one-pot and chemoenzymatic strategies that combine glycosyltransferases and other enzymes with chemical building blocks to synthesize oligosaccharides and glycoproteins, and promoted glycan arrays for high-throughput decoding of glycan-protein and glycan-virus/cell recognition.
- Around 2002, four groups reported well-defined glycan microarray platforms: the Feizi group neoglycolipid array (Imperial College London), the Mrksich group monosaccharide chip (University of Chicago), the Wang group polysaccharide and glycoconjugate array (Columbia University), and the Wong group synthetic-oligosaccharide array in microtiter plates (Scripps Research). Glycan arrays have since become high-throughput tools for profiling lectin, antibody, virus and cell binding specificity.

Recognition records: Wong received the 2014 Wolf Prize in Chemistry, the 2021 Robert A. Welch Award in Chemistry and the 2012 Arthur C. Cope Award of the American Chemical Society, and was elected to the US National Academy of Sciences in 2002. Seeberger is at the Max Planck Institute of Colloids and Interfaces and serves as Vice President of the German Research Foundation (DFG). As of this repository, the field of automated glycan synthesis, chemoenzymatic synthesis and glycan arrays has not yet been awarded a Nobel Prize in Chemistry.

## Proposition

Core open problem: can a generalizable design rule be given for a target glycan structure (glycan type, linkage position, alpha/beta configuration, branching), deciding whether it suits automated solid-phase assembly, chemoenzymatic assembly, or a combination, and predicting how it will be recognized by a specific lectin, antibody or pathogen?

Plain statement: given a target oligosaccharide or glycoconjugate, is there a reusable rule that selects building blocks, protecting-group strategy and enzyme/catalyst route to obtain a structurally uniform glycan with controlled yield and stereoselectivity, without having to re-discover the whole workflow for each new glycan type?

Formal target (matching the open stub in Topic.lean): let candidateStatement denote the existence of a general rule mapping glycan structure to an accessible synthetic route and a predicted biological recognition profile. At present only partial methods for specific building blocks and glycan types, array binding data and case-by-case synthesis workflows exist; a complete, cross-system extrapolable quantitative rule has not been established, so the proposition is marked as an open goal.

## Expected Contribution

- Theoretical: connect glycan stereochemistry and branching with glycan-mediated molecular recognition, moving glycomics from structural description toward predictable functional interpretation.
- Applied: provide a synthetic basis for structurally uniform glycan-antigen vaccines (anti-tumor, anti-infective), glycoengineered antibodies, glycoenzyme inhibitors and diagnostic glycan arrays; any candidate drug or vaccine still requires independent clinical validation.
- Methodological: combine automated assembly, chemoenzymatic routes and glycan-array data with computational glycomics, molecular modeling and high-throughput screening to narrow the gap between known glycan types and accessible, recognizable glycans.

## Limits and Risks

- Evidence strength: stereoselectivity and branching efficiency in glycan synthesis depend strongly on building blocks, protecting groups and reaction conditions; automated solid-phase routes still face difficulties in separating deletion byproducts (n-1 sequences) for long chains and complex cis/branched linkages, and case results cannot be extrapolated to a universal synthesis law.
- Open problems: stereocontrol of glycosylation, availability of rare-sugar building blocks, substrate generality of enzymes, and the in-vivo contribution of glycan-recognition events within the complex cell-glycocalyx environment are not fully closed; in-vitro array binding must not be stated directly as an in-vivo immune or pathogenic conclusion.
- Translational links: glycan-antigen vaccines and glycoengineered antibodies sit at different R and D stages; this repository does not present any product or process as a validated conclusion. Application scenarios are directional only.

## References

1. Plante, O. J., Palmacci, E. R. & Seeberger, P. H. (2001), Automated solid-phase synthesis of oligosaccharides, Science 291, 1523-1527 (full PDF): https://www.science.org/cms/asset/09e5ca4d-d314-4196-a7ad-ec08a80fda85/pap.pdf
2. DFG faculty profile: Peter H. Seeberger (affiliation, 2001 Science milestone and continuous-flow synthesis): https://www.dfg.de/dfg_profil/gremien/praesidium/mitglieder_praesidiums/seeberger/index.html
3. Hahm, H. S. et al. (2016), Automated assembly of oligosaccharides containing multiple cis-glycosidic linkages, Nature Communications 7:12482: https://www.nature.com/articles/ncomms12482
4. Pushing the limits of automated glycan assembly: synthesis of a 50mer polymannoside, Chemical Communications (2017): https://pubs.rsc.org/cc/article/53/65/9085/555784/Pushing-the-limits-of-automated-glycan-assembly
5. Scripps Research faculty profile: Chi-Huey Wong (research focus and awards): https://www.scripps.edu/faculty/wong/
6. Scripps Research news: Chi-Huey Wong receives the 2021 Robert A. Welch Award in Chemistry: https://www.scripps.edu/news-events/news/20210914-wong-receives-robert-welch-award-chemistry/
7. Synthetic Carbohydrate Chemistry and Translational Medicine, review (including the 2002 history of the four glycan-array groups), PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC8312278/
8. Glycan Microarrays as Chemical Tools for Identifying Glycan Recognition by Immune Proteins, Frontiers in Chemistry (2019): https://www.frontiersin.org/journals/chemistry/articles/10.3389/fchem.2019.00833/full

## Repository Structure

- README.md: this Chinese summary.
- README.en.md: English summary, aligned section by section with the Chinese.
- Topic.lean: Lean 4 open-proposition stub under namespace NobelDaily.
- lakefile.toml: Lake project configuration; defaultTargets and lean_lib are named NobelDaily.
- lean-toolchain: pinned Lean 4 toolchain version.
- .gitignore: ignores build artifacts and manifest files.
- CHANGELOG.md: version changelog (bilingual).

## Production and Application Scenarios (directional)

- Synthetic routes: oligosaccharides may be assembled by automated solid-phase cycles of glycosylation and deprotection, or extended in solution or on solid support by chemoenzymatic routes using glycosyltransferases and glycosidases; building-block activation, orthogonal protecting-group strategy and purification conditions must be optimized experimentally.
- Applications: structurally uniform glycan antigens and glycoconjugates for vaccine and antibody development, glycan-array diagnostics and binding profiling, and glycoenzyme-inhibitor screening; this does not represent an approved or clinically validated therapy or product.

## Honesty Boundary

- The promising-award framing is a topic selection based on public research visibility, influence and existing milestones; it is not an award prediction and does not claim original research output from this repository.
- The cloud runtime has no Lean toolchain and no Mathlib cache; lake build is not guaranteed to pass. The sorry in Topic.lean marks an open goal and does not represent a completed proof.
- This repository does not store or commit any credentials, tokens or passwords.

## License

Apache-2.0. See the license statement in the repository; literature and third-party materials remain the copyright of their respective authors.
