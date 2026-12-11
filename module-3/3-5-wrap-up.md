← [Module 3 overview](README.md) · [Workbook home](../README.md)

# 3.5 Wrap-up: comparing the two tools

*Discussion.*

| | **NCBI Primer-BLAST** | **Primer Digital uPCR** |
|---|---|---|
| **Input** | one template (an accession) | several sequences (multi-FASTA) |
| **How it designs** | Primer3 on one sequence | finds conserved blocks in an alignment, then designs there |
| **Specificity check** | yes, against a database you choose | none. It has no database step. |
| **Product size used in this lesson** | 400–800 (we set it) | 100–500 (default) |
| **Result in this lesson** | 10 pairs. Pair 1: forward `GGAAGAACACGGGAAGGGAG`, reverse `GCGCCTTTTGAGCCTTTTCA`, 707 bp. | 20 universal pairs from 6 sequences, 70.3% conserved columns, e.g. `F_330-348` with `R_783-804`, 472–475 bp |
| **Best for** | one known target, with a check against a database | one assay for many strains or species |
| **Watch out for** | database and organism defaults. It checks only what you tell it to. | the quality of your alignment and which sequences you include |

**Questions for the discussion.**

1. Pair 1 from Primer-BLAST amplifies many *Begomovirus manihotis* isolates, each with one mismatch. Would it work on East African cassava mosaic virus? How could you find out?
2. If you needed one test that detects **every** cassava mosaic begomovirus, which tool would you start with? What if you needed a test for **only** ACMV?
3. Could you test a uPCR primer pair in Primer-BLAST? (Yes: it has boxes for **Use my own forward primer** and **Use my own reverse primer** on the form. See Figure 37.)

**Before you order or use primers.** Always include a positive control (a sample you know has the virus) and a negative control (water). Computer design is a starting point, and the bench decides.

## Further resources

- On the Primer-BLAST page: the links **Publication** and **Tips for finding specific primers** (top of Figure 37).
- On the Primer-BLAST results page: the **help on specific primers** link in the warning (Figure 44).
- On the BLAST results page: **How to read this report?** and **BLAST Help Videos** (Figure 24).
- On the NCBI home page: **Learn**, for help documents, classes and tutorials (Figure 1).
- On the uPCR page: the **Read Instructions** button (Figure 49).
- For the 91% and 94% identity figures: Brown JK, Zerbini FM, Navas-Castillo J, and others (2015). Revision of Begomovirus taxonomy based on pairwise sequence comparisons. *Archives of Virology* 160:1593–1619.

---

← Previous: [3.4 Hands-on: designing primers across strains with Primer Digital's Universal Primer Design tool](3-4-hands-on-universal-primers.md) · Next: [Glossary](../glossary.md) →
