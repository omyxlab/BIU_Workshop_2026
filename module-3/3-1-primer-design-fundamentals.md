← [Module 3 overview](README.md) · [Workbook home](../README.md)

# 3.1 Primer design fundamentals

## Words to know

- **Primer:** a short, single-stranded piece of DNA, usually 18 to 25 bases long. It sticks to the template and gives the DNA polymerase a place to start copying.
- **Forward and reverse primers:** a pair. The forward primer sticks to the lower strand and copies the upper one. The reverse primer sticks to the opposite strand. Together they mark the two ends of the piece to copy.
- **Amplicon (PCR product):** the piece of DNA between and including the two primers. Its size is the **amplicon size** or **product size**.
- **Tm (melting temperature):** the temperature at which half of the primers are stuck to the template. It tells you what annealing temperature to use. The two primers of a pair should have close Tm values.
- **GC%:** the share of the primer's bases that are G or C. G and C stick together more strongly than A and T.
- **3′ end:** the end of the primer where copying begins. A mismatch here hurts most.
- **Specificity:** whether the primers copy *only* what you want. A specific primer pair gives one product from the right template.
- **Primer dimer:** two primers sticking to each other (or one primer to itself), instead of to the template.
- **Hairpin:** a primer that folds back on itself and sticks to its own other end.
- **Annealing:** the step where primers stick to the template.

![Diagram 12: One PCR cycle: melt, anneal, extend](../images/diagrams/C12_pcr_cycle_primers.png)

![Diagram 13: A forward and a reverse primer mark the two ends of the amplicon](../images/diagrams/C13_primer_pair_amplicon.png)

## A "good primer" checklist

These are rules of thumb. Different sources give slightly different numbers.

| Check | Aim for | Why |
|---|---|---|
| **Length** | 18–24 bases | long enough to be specific, short enough to stick well |
| **Tm** | about 57–63 °C, both primers within 3 °C of each other | both stick at the same temperature |
| **GC%** | 40–60% | too low sticks weakly, too high sticks to the wrong places |
| **3′ end** | ends in one or two G or C. No long run of one base. | a firm start for copying, without false starts |
| **Self-complementarity** | as low as possible | stops dimers and hairpins |
| **Amplicon size** | suits your gel or assay. For a plain gel, a few hundred bases is easy to see. | too long amplifies poorly, too short is hard to tell from dimers |
| **Specificity** | one product, from the right template only | a primer pair that also copies other things gives confusing results |

![Diagram 14: Common primer problems: dimers, hairpins and a 3′ mismatch](../images/diagrams/C14_primer_problems.png)

---

← Previous: [2.5 Homework: download 3–5 related sequences for Day 3](../module-2/2-5-homework.md) · Next: [3.2 Hands-on: NCBI Primer-BLAST for one target](3-2-hands-on-primer-blast.md) →
