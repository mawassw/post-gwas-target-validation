# post-gwas-target-validation

**A learning repository.** I am a statistical geneticist. My research is on population stratification, mixed models,
and the conditions under which standard genetic analyses give wrong answers that still look right. Fine-mapping,
colocalization, and cis-Mendelian randomization are methods I am learning here, not methods I have published with.

I am building this workflow with an AI coding agent (Claude Code) and checking each step myself. Commits the agent
contributed to carry a `Co-Authored-By` line. [`docs/LEARNING_LOG.md`](docs/LEARNING_LOG.md) records what I learned at
each step, including every place the agent got something wrong and how I caught it.

> **Status:** planning. Nothing below has been run yet. Each stage is marked when it is done and validated.

## Why these methods

A GWAS finds a region of the genome associated with a disease. That region usually holds many correlated variants and
several genes, so on its own it says neither which variant is causal nor which gene to drug. Three steps narrow it
down:

1. **Fine-mapping** asks which variants in the region could be causal. It uses the correlation (linkage
   disequilibrium, LD) among variants to turn one association peak into a short list of candidates with probabilities
   attached.
2. **Colocalization** asks whether the disease signal and a signal for a gene's expression or protein level come from
   the same variant. If they do, that gene becomes the candidate. If they come from different variants that happen to
   sit near each other, it does not.
3. **cis-Mendelian randomization** uses variants in and near a gene (its *cis* region) that change the gene's
   expression or protein level as natural experiments. If people who inherit a lower-expressing version of the gene
   also have lower disease risk, then a drug that lowers the protein should do the same. The size of that effect is an
   estimate of what modulating the target would do.

## The rule for every stage: check against a known answer

Each stage is validated before the next one starts, in one of three ways:

- **Simulation with a planted truth.** Simulate a trait on real reference genotypes with causal variants I choose,
  then check that the method recovers them. For example, credible sets should contain the true variant at their stated
  rate.
- **A published positive control.** Rerun an analysis whose answer is established and compare.
- **An independent implementation.** Compare my step to an established tool's result on the same input.

A stage is not done until its check passes and is written up as a test that runs on every commit.

## Plan

### Stage 0 — Data and provenance
Public summary statistics only. Every file is recorded in `data/SOURCES.md` with its URL, genome build, ancestry,
sample size, and download date. Raw data are not committed.

### Stage 1 — Summary-statistics harmonization and QC
Align two GWAS to the same effect allele. Resolve strand-ambiguous (A/T, C/G) variants, check genome builds, and flag
variants whose allele frequency disagrees between studies.
*Check:* agreement with `TwoSampleMR::harmonise_data` on the same inputs.

### Stage 2 — Locus definition and LD
Extract a region and compute LD from a public reference panel (1000 Genomes) with PLINK2.
*Check:* the SuSiE-RSS consistency diagnostic. An LD panel that does not match the GWAS sample, through a different
ancestry or allele coding errors, makes fine-mapping confidently wrong. I want to detect that before trusting a result.

### Stage 3 — Fine-mapping (SuSiE-RSS; FINEMAP for comparison)
*Check:* (a) planted-truth simulations, where credible sets must cover the true variant at their stated rate; (b) a
locus with a known functional variant, such as *PCSK9* R46L (rs11591147).

### Stage 4 — Colocalization (`coloc`, single-variant and SuSiE-based)
Disease GWAS against expression (eQTL) and protein (pQTL) data.
*Check:* a known colocalizing pair, plus how the conclusion changes with the prior probability of a shared variant.
That prior is a judgment call and can change the answer.

### Stage 5 — cis-Mendelian randomization
Instruments from a target's cis region. Correlated instruments are handled with an LD matrix rather than pruned away.
Results are reported with sensitivity analyses (weighted median, MR-Egger).
*Positive controls:* *PCSK9* and *HMGCR* (LDL cholesterol → coronary artery disease), whose drugs are known to lower
risk; and *IL6R* (Asp358Ala, rs2228145), the classic genetic test of IL-6 signaling as an inflammation target.
*Check:* direction and approximate size agree with the published genetic estimates and with drug trials.

### Stage 6 — Where my own expertise applies: confounding
Check how the stages above fail under residual population stratification in the exposure or outcome GWAS, and under
a mismatch between the ancestry of the LD panel and that of the GWAS sample. This is the part of the workflow I can
check from my own research rather than from the literature.

### Stage 7 — Packaging each stage as an AI-agent skill
Each stage becomes a documented skill in `skills/`: written instructions an AI agent follows to perform one task. Each
skill states its inputs and outputs, has validation checks built in, and is tested against the established pipeline.
A human reviews the output before any result is used.

### Stage 8 — An immunology case study
After the positive controls pass, apply the workflow to a target in an immune-mediated disease, such as the IL-23
pathway in inflammatory bowel disease or psoriasis. Target to be chosen.

## What this repository is not

- Not a new method. These are established tools, applied and checked as I learn them.
- Not a claim about any drug target. Results from public summary statistics are learning exercises.
- Limited by its data. Most large public GWAS are of European-ancestry samples, so the conclusions are limited to
  those samples. Stage 6 measures what happens when that limit is ignored.

## Layout

```
R/             analysis functions
skills/        one documented agent skill per stage
tests/         testthat checks, run on every commit
data/          not committed; see data/README.md and data/SOURCES.md
docs/          LEARNING_LOG.md
```

## Requirements

R ≥ 4.3 with `susieR`, `coloc`, `TwoSampleMR`, `ieugwasr`, `MendelianRandomization`, `testthat`; PLINK2. OpenGWAS API
access needs a personal token in the environment variable `OPENGWAS_JWT` (set it in `~/.Renviron`, never in the repo).
Analyses that use downloaded files do not need a token.

## License

MIT. See [LICENSE](LICENSE).
