← [Module 3 overview](README.md) · [Workbook home](../README.md)

# 3.3 Concept bridge: why conserved-region, universal and degenerate primers matter

**The problem.** The pair we designed matches `PZ360985.1` exactly. On other isolates of the *same* species it still worked, with one mismatch. But a virus changes all the time. A new strain, or a different species, may have changed bases exactly where your primer binds. Then the test fails, and you get a **false negative**: the virus is there and the test says it is not.

**How far apart are these viruses?** Figure 32 shows East African cassava mosaic virus at about 78 to 79% identity to our ACMV. That is about one base in five different. Primers designed on ACMV alone are likely to fail on them.

**The fix: design where the sequences agree.**

- **Conserved region:** a stretch where all your sequences have the same bases.
- **Consensus sequence:** the "majority vote" sequence built from an alignment.
- **Universal primer:** a primer pair designed in conserved regions so that it works on every sequence in a group, such as every strain you tested.
- **Degenerate primer:** a mix of primers that differ at a few positions, so that it covers the variable spots. It is written with ambiguity letters, the **IUPAC codes**.

| Code | Means |
|---|---|
| `R` | A or G |
| `Y` | C or T |
| `S` | G or C |
| `W` | A or T |
| `K` | G or T |
| `M` | A or C |
| `N` | any base |

**A toy example (invented, not ACMV).** Three short sequences, aligned. The `*` marks columns where all three agree.

```
seq1   ATGCCTGACAATTGGACCGTA
seq2   ATGCCTGACGATTGGACCGTA
seq3   ATGCCTGATAATTGGACAGTA
       ********* ******* ***
```

Column 10 has `A`, `G`, `A`. Column 18 has `C`, `C`, `A`. A primer placed over column 10 would need a degenerate letter there. A primer placed in columns 11 to 17 needs none.

![Diagram 15: Primers on conserved and variable regions, and why universal primers help](../images/diagrams/C15_conserved_regions_universal_primers.png)

**Alignment quality drives primer quality.**

- A poor alignment makes regions look conserved when they are not, and the reverse.
- Mixing sequences that do not belong together (for example, a DNA-A and a DNA-B, or a partial and a complete sequence) gives misleading results.
- Check that your sequences are the **same segment**, in the **same orientation**, and of **similar length**. Drop odd ones out.
- The more different your sequences are, the fewer long conserved stretches remain, and the harder it is to find primers.

**A second route in Primer-BLAST.** Primer-BLAST has a second tab, **Primers common for a group of sequences** (Figure 37). It is built for this job. You can look at it now. Click the tab and enter the six accessions, one per line.

![Figure 48: The group tab with the six accessions entered](../images/screenshots/PRIMER_01b_group_tab_six_accessions.png)

**You should see:** the second tab highlighted in blue, the heading **Enter accessions, FASTA sequences or a Gene ID**, and your six accessions in the box: `PZ360985.1`, `MN809986.1`, `MT821901.1`, `MT821897.1`, `JN053435.1` and `JN053452.1`. We do not run it in this lesson. We use the uPCR tool in 3.4, because it shows you the conserved regions it picks.

---

← Previous: [3.2 Hands-on: NCBI Primer-BLAST for one target](3-2-hands-on-primer-blast.md) · Next: [3.4 Hands-on: designing primers across strains with Primer Digital's Universal Primer Design tool](3-4-hands-on-universal-primers.md) →
