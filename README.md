# post-gwas-target-validation

Fine-mapping, colocalization, and cis-Mendelian randomization for drug-target validation, applied to public GWAS
summary statistics.

This is a learning repository. The workflow is built with an AI coding agent (Claude Code), and every step is checked
by the author. Agent-assisted commits carry a `Co-Authored-By` line. Agent errors and their fixes are recorded in
[`docs/LEARNING_LOG.md`](docs/LEARNING_LOG.md).

**Status:** planning. No stage has been run yet.

## Validation

No stage is complete until it passes at least one check, and that check is added as a test:

- **Simulation:** recover causal variants planted in a trait simulated on reference genotypes.
- **Positive control:** reproduce a published result.
- **Reference implementation:** match an established tool on the same input.

## Stages

| # | Stage | Tools | Check |
|---|---|---|---|
| 0 | Data and provenance | — | Every dataset recorded in `data/SOURCES.md` |
| 1 | Summary-statistics harmonization and QC | R | Agreement with `TwoSampleMR::harmonise_data` |
| 2 | Locus definition and LD | PLINK2, 1000 Genomes | SuSiE-RSS LD consistency diagnostic |
| 3 | Fine-mapping | susieR, FINEMAP | Credible-set coverage in simulation; *PCSK9* rs11591147 |
| 4 | Colocalization (GWAS vs. eQTL/pQTL) | coloc | Known colocalizing pair; sensitivity to prior |
| 5 | cis-Mendelian randomization | MendelianRandomization, TwoSampleMR | *PCSK9*, *HMGCR* (LDL → CAD); *IL6R* rs2228145 |
| 6 | Robustness to confounding | — | Residual population stratification; LD-panel ancestry mismatch |
| 7 | Agent skills | — | One documented skill per stage, tested against the reference pipeline |
| 8 | Case study | — | Immune-mediated disease target, to be chosen |

## Scope

- Established methods only; no new methods.
- Results are exercises, not claims about any drug target.
- Most public GWAS are of European ancestry. Results are limited accordingly.

## Layout

```
R/        analysis functions
skills/   agent skills, one per stage
tests/    testthat checks
data/     not committed; see data/README.md
docs/     learning log
```

## Requirements

- R ≥ 4.3: `susieR`, `coloc`, `TwoSampleMR`, `ieugwasr`, `MendelianRandomization`, `testthat`
- PLINK2
- OpenGWAS API access (optional): set `OPENGWAS_JWT` in `~/.Renviron`

## License

MIT
