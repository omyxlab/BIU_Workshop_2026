← [Module 2 overview](README.md) · [Workbook home](../README.md)

# 2.2 BLAST theory in plain language

https://www.youtube.com/watch?v=CvBUVDN9q4s

## What BLAST does

**BLAST** stands for **Basic Local Alignment Search Tool**. You give it one sequence, called the **query**. It searches a big database and returns the sequences most like yours. Each returned sequence is a **hit**. The database sequence is called the **subject**.

## Local alignment

An **alignment** lines two sequences up so you can see where they match. A **local alignment** looks for the best matching *stretches*, and does not force the whole of both sequences to match. It is like looking for the same paragraph in two books. The books do not have to be the same from cover to cover.

## How BLAST finds a match (three lines)

1. It cuts your query into short pieces called **words**. In megablast, the first search method we use, each word is 28 letters long.
2. It looks for exact matches to those words in the database.
3. It extends each match left and right while the score stays high, then works out how likely that match is to be a coincidence.

![Diagram 8: How BLAST finds a match: words, extension, score](../images/diagrams/C08_blast_how_it_works.png)

## The numbers BLAST gives you

| Term | Plain meaning | Good sign | Watch out for |
|---|---|---|---|
| **Bit score** (shown as **Max Score** in the table) | a score for how good the alignment is. It is scaled so scores from different searches can be compared. Each extra bit halves the chance of a random match. | higher is better | do not compare across different programs |
| **Total Score** | the bit scores of all separate matching stretches against the same subject, added together | equals **Max Score** when there is one stretch | when it is larger than **Max Score**, there is more than one aligned stretch |
| **Query Cover** | the percentage of *your query* that is part of the alignment | `100%` means all your query matched | a short, perfect match can have high identity but low cover |
| **E value** (Expect value) | how many hits this good you would expect by chance in a database this size | **smaller is better**; `0.0` means effectively zero | only hits at or below the **Expect threshold** (`0.05` by default) are listed |
| **Per. Ident** (percent identity) | of the aligned positions, the percentage where both sequences have the same letter | higher means closer relatives | it ignores how much of your query was aligned. Always read it with **Query Cover**. |

![Diagram 9: Query cover and percent identity are different measures](../images/diagrams/C09_query_cover_vs_identity.png)

## One worked example, from this lesson's own search

This is hit 2 from the first search (you will find it in Figure 24):

- **Description:** `Begomovirus manihotis isolate NG-002 segment DNA-A, complete sequence`, accession `MN809986.1`
- **Max Score** `4737`, **Query Cover** `100%`, **E value** `0.0`, **Per. Ident** `97.48%`

How to read it, one number at a time:

1. **`E value 0.0`:** a match this good by chance would essentially never happen. It is a real match.
2. **`Query Cover 100%`:** the hit lines up with (almost) all of your 2,784-base query.
3. **`Per. Ident 97.48%`:** 2,707 of the 2,777 aligned positions are identical (2,707 ÷ 2,777 = 97.48%). About 2.5 in every 100 letters differ.
4. **Verdict:** a very close relative. It is the same species, and its identity is above the 94% line that scientists use for strains (see the rule of thumb below), so it is probably the same strain. That is what we hoped to find.

For comparison, the hits in Figure 32 have about 78% identity and 88% cover. Those are much more distant relatives.

> **Rule of thumb, not a law.** For a long DNA query, a very small E value together with high cover and high identity points to a real relative. The exact cut-offs depend on the question. For begomoviruses, the current ICTV species guidelines (Brown and colleagues, 2015) use pairwise identity across the whole genome (the DNA-A) of **91%** to separate different *species*, and **94%** to separate different *strains*. BLAST measures identity over the aligned positions only, so treat its number as a guide and not as the official figure.

## Which BLAST program?

The programs are named for the kind of query and the kind of database they use. "Translated" means the DNA is read in all six possible reading frames (three on each strand) and turned into protein.

| Program | Your query | The database | Use it when | ACMV example |
|---|---|---|---|---|
| **blastn** | nucleotide | nucleotide | comparing DNA with DNA: finding strains and relatives | the whole DNA-A (`PZ360985.1`) against core_nt: this lesson's first search |
| **blastp** | protein | protein | comparing proteins | the AV1 coat-protein sequence against known proteins |
| **blastx** | nucleotide, translated into protein | protein | you have DNA of unknown function and want to know what protein it encodes | an unknown piece of virus DNA against known proteins |
| **tblastn** | protein | nucleotide, translated into protein | you have a protein and want to find where it is encoded in unannotated DNA | the Rep protein against a pile of unannotated viral sequences |
| **tblastx** | nucleotide, translated | nucleotide, translated | comparing two DNA sequences at protein level. Slow, so rarely used. | distant relatives |

![Diagram 10: Choosing the right BLAST program](../images/diagrams/C10_blast_program_chooser.png)

Within **blastn**, there are three ways to run the search ("optimize for"). You will meet them in 2.3 and 2.4.

| Setting | Best for |
|---|---|
| **Highly similar sequences (megablast)** | the same or very close species. Fast. |
| **More dissimilar sequences (discontiguous megablast)** | more distant relatives |
| **Somewhat similar sequences (blastn)** | related species |

---

← Previous: [2.1 Recap questions](2-1-recap-questions.md) · Next: [2.3 Hands-on: running BLAST](2-3-hands-on-running-blast.md) →
