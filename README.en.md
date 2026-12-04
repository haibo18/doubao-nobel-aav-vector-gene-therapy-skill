# AAV vectors and in vivo gene replacement therapy: rAAV capsids, gene delivery and one-shot treatments for inherited disease

- Date: 2026-12-05 00:09 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

The core idea of gene replacement therapy is that when a disease-causing gene carries a loss-of-function mutation, a functional normal gene copy is delivered into the target tissue so that cells resume expressing the corresponding protein. The adeno-associated virus (AAV) is one of the main vector platforms for current in vivo gene therapy. A recombinant AAV (rAAV) packages the therapeutic gene inside a capsid; after entering target cells, the vector genome persists mainly as an episome in the nucleus and generally does not integrate into the host genome, allowing long-term expression in slowly dividing tissues after a single dose.

The field started with rare monogenic inherited diseases, and several milestone clinical and regulatory events have accumulated:

- **Inherited retinal disease (RPE65-deficient Leber congenital amaurosis, LCA2)**: molecular biologist Jean Bennett and ophthalmic surgeon Albert Maguire, a married couple, carried out early work at the Scheie Eye Institute of the University of Pennsylvania, restoring sight first in a canine model. In 2005, physician-scientist Katherine A. High of the Children's Hospital of Philadelphia (CHOP) invited Bennett and Maguire to collaborate on a human trial; High brought clinical gene therapy, regulatory filing and high-quality viral vector production/characterization, and the three jointly designed the pivotal trial and developed and validated a novel clinical endpoint. A 2008 New England Journal of Medicine report described the first human trial (NCT00516477): three patients had an acceptable local and systemic adverse-event profile, with modest improvement in retinal function. The resulting therapy, Luxturna (voretigene neparvovec-rzyl, an AAV2 vector carrying RPE65 cDNA), was approved by the US FDA in December 2017, the first viral gene therapy approved in the United States for an inherited disease.
- **Spinal muscular atrophy (SMA)**: Zolgensma (onasemnogene abeparvovec, a scAAV9 vector carrying the SMN1 transgene) showed long-term survival and motor-development improvement in the START trial (NCT02122952); it was approved by the FDA in May 2019 as the first systemically delivered AAV gene therapy, and received EU approval in 2020.
- **Earlier approvals**: Glybera (alipogene tiparvovec, AAV1, lipoprotein lipase deficiency) was approved by the European Medicines Agency (EMA) in 2012, among the first approved AAV gene therapies; it was later withdrawn because of very low patient demand and high cost.
- **Capsid engineering**: the James M. Wilson group at the University of Pennsylvania identified, isolated and developed viral vectors over decades, characterizing new capsids in a primate-derived AAV family, such as AAV8 for efficient transduction of liver, muscle and photoreceptors, and AAV9, which crosses endothelial and blood-brain barriers to target the heart and central nervous system.

In public recognition, Jean Bennett, Katherine A. High and Albert Maguire received the **2026 Breakthrough Prize in Life Sciences** for developing the first FDA-approved gene replacement therapy for an inherited disease. This is a Breakthrough Prize, not a Nobel Prize; this repository does not infer any future award outcome from it.

## Proposition

This topic is recorded as an open conjecture and makes no claim of a completed proof:

> Under an appropriate capsid and dosing regimen, can AAV-mediated in vivo gene replacement durably and stably restore functional expression of a defective gene in the target tissue, and can the safety and efficacy observed in a few rare monogenic diseases be generalized to broader indications and patient populations?

Sub-questions include: how capsid tissue tropism determines target-cell transduction efficiency; how episomal vector genomes persist and express across tissues; how host immunity (pre-existing antibodies, neutralizing antibodies, cellular immunity) limits efficacy and re-dosing; and how the dose-toxicity relationship and scalable manufacturing safeguard safety.

## Expected Contribution

If the platform's safety, efficacy and accessibility are further validated, possible contributions include:

- A single-dose, long-term relief path for monogenic diseases that previously lacked effective treatment;
- A reusable capsid and formulation platform for gene delivery to retina, nervous system, muscle and liver;
- Maturation of supporting processes such as scalable viral-vector production, quality characterization and clinical-endpoint design;
- A delivery basis for downstream routes such as in vivo gene editing and immune-modulatory gene therapy.

## Limits and Risks

- **Evidence scope**: current clinical success is concentrated in a small number of rare monogenic diseases; long-term expression and long-term safety still require longer follow-up, and evidence for extension to common or polygenic diseases is insufficient.
- **Immunity and re-dosing**: pre-existing AAV neutralizing antibodies can block transduction; immune responses after treatment also restrict re-dosing; high doses have been associated with hepatic toxicity and systemic inflammation, and the mechanisms are not fully elucidated.
- **Manufacturing and access**: scalable capsid production, purity and batch consistency, cost and pricing remain industrialization bottlenecks.
- **Genomic integration**: rAAV generally does not integrate, but low-level insertional mutagenesis and integration near chromatin still require ongoing monitoring; it cannot be described as absolutely safe.
- **Boundary distinctions**: optogenetics (2026 Nobel Prize in Physiology or Medicine) uses related viral delivery of light-sensitive proteins but is not part of this topic; mRNA vaccines (2023 laureates), microRNA regulation (2024 laureates) and CAR-T cell therapy (already catalogued in this repository) are out of scope to avoid duplication.

## References

- Breakthrough Prize, 2026 Life Sciences laureates: Bennett, High, Maguire (RPE65 gene replacement for LCA2): https://breakthroughprize.org/laureates-2026/8
- Children's Hospital of Philadelphia: CHOP/Penn team awarded Breakthrough Prize for inherited-blindness gene therapy: https://www.chop.edu/news/childrens-hospital-philadelphia-penn-medicine-team-awarded-breakthrough-prize-developing-gene
- Bainbridge et al., "Safety and Efficacy of Gene Transfer for Leber's Congenital Amaurosis", New England Journal of Medicine (NCT00516477): https://www.nejm.org/doi/pdf/10.1056/NEJMoa0802315?articleTools=true
- Communications Biology, "Between hope and reality: treatment of genetic diseases through nucleic acid-based drugs" (scAAV9-SMN, START trial, Zolgensma 2019): https://www.nature.com/articles/s42003-024-06121-9
- Signal Transduction and Targeted Therapy, "Viral vector platforms within the gene therapy landscape" (Glybera 2012, Luxturna 2017, Zolgensma): https://www.nature.com/articles/s41392-021-00487-6.pdf
- Molecular Therapy, "Current Clinical Applications of In Vivo Gene Therapy with AAVs" (rAAV non-integrating profile): https://www.cell.com/molecular-therapy-family/molecular-therapy/pdf/S1525-0016(20)30664-X.pdf
- University of Pennsylvania Perelman School of Medicine, James M. Wilson faculty profile (AAV8/AAV9 capsids, blood-brain barrier targeting): https://www.med.upenn.edu/apps/faculty/index.php/g363/p9746
- Chemical & Engineering News, "The redemption of James Wilson, gene therapy pioneer" (high-dose AAV toxicity, START trial): https://cen.acs.org/articles/97/i36/The-redemption-of-James-Wilson-gene-therapy-pioneer.html

## Repository Structure

- `README.md`: Chinese summary (this file's counterpart)
- `README.en.md`: English summary, aligned section by section with the Chinese version
- `Topic.lean`: Lean 4 open-proposition stub (`namespace NobelDaily`; `sorry` marks an open goal)
- `lakefile.toml`: Lake configuration; default target and library name `NobelDaily`
- `lean-toolchain`: Lean toolchain version `leanprover/lean4:v4.37.0-rc1`
- `.gitignore`: ignores build artifacts and manifest files
- `CHANGELOG.md`: version history (bilingual)

## Honesty Boundary

- This repository lists the direction as a frontier Nobel candidate topic based on public research visibility, clinical impact and existing awards (such as the Breakthrough Prize). This is **not a prediction of an award** and does not represent any original scientific conclusion.
- The cloud runtime has no Lean toolchain or Mathlib cache; passing `lake build` is **not guaranteed**. The `sorry` in `Topic.lean` does not mean the proof is complete.
- No account credentials, tokens or passwords are written into this repository.

## License

Apache-2.0 License. See the license statement at the repository root. This repository serves topic research and formalization records and does not constitute medical advice.
