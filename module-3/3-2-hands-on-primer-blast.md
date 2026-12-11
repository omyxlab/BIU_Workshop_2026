← [Module 3 overview](README.md) · [Workbook home](../README.md)

# 3.2 Hands-on: NCBI Primer-BLAST for one target

*Hands-on.*

**Primer-BLAST** designs primers with a program called **Primer3** and then checks them against a database with **BLAST** to see whether they are specific.

**Goal:** design primers for ACMV DNA-A `PZ360985.1`, product size between 400 and 800 bases, and check whether they are specific.

1. Go to `https://www.ncbi.nlm.nih.gov/tools/primer-blast`.

    ![Figure 37: The empty Primer-BLAST form](../images/screenshots/PRIMER_01_form_empty.png)

    **You should see:** the heading **Primer-BLAST** with the line "Finding primers specific to your PCR template (using Primer3 and BLAST)". Two tabs read **Primers for target on one template** (active, blue) and **Primers common for a group of sequences**. Below are **PCR Template**, **Primer Parameters** and further sections.

**Where to look on the form:**

- **PCR Template:** the large box for your accession or sequence.
- **Primer Parameters:** **PCR product size** (**Min** `70`, **Max** `1000`), **# of primers to return** (`10`), and **Primer melting temperatures (Tm)** (**Min** `57.0`, **Opt** `60.0`, **Max** `63.0`, **Max Tm difference** `3`).
- **Further down:** **Primer Pair Specificity Checking Parameters**.

2. Click inside the box labelled **Enter accession, gi, or FASTA sequence**.
3. Type `PZ360985.1`.
4. Select the number in the **Min** box under **PCR product size** and type `400`.
5. Select the number in the **Max** box under **PCR product size** and type `800`.

    ![Figure 38: Template and product size entered](../images/screenshots/PRIMER_02_template_and_product_size.png)

    **You should see:** `PZ360985.1` in the template box, and `400` and `800` in the **PCR product size** boxes. Both numbers have a **yellow** background. A note on the page says "Parameter values that differ from the default are highlighted in yellow".

    **Why this matters:** yellow highlighting is a handy check. Anything yellow is something you changed.

6. Scroll down to **Primer Pair Specificity Checking Parameters**.

    ![Figure 39: The specificity defaults that must be changed for a virus](../images/screenshots/PRIMER_03_specificity_defaults.png)

    **You should see:** the **Database** box reads `Refseq mRNA` and the **Organism** box reads `Homo sapien (taxid:9606)`. **These two defaults are wrong for a virus.** This is the most common beginner mistake with viral DNA.

    **Why this matters:** Primer-BLAST checks your primers against the database and organism chosen here. These defaults point at human messenger RNA, so the check would look in the wrong place for a plant virus. If you leave them, the results page still returns primers and even says they are specific. That is only because nothing in human messenger RNA resembles a plant virus. It also prints a warning that the template organism (*Begomovirus manihotis*) is not the organism used for the specificity check (*Homo sapiens*). Take that warning as your cue to go back and change the settings.

7. Click the **Database** drop-down list.
8. Select **core_nt**.
9. Click inside the **Organism** box.
10. Press `Ctrl+A` to select the text.
11. Type `Begomovirus manihotis`.

    ![Figure 40: Database changed and an organism suggestion offered](../images/screenshots/PRIMER_04_organism_suggestion.png)

    **You should see:** **Database** now reads `core_nt` with a yellow background. Under the **Organism** box, a small pop-up offers `Begomovirus manihotis (taxid:10817)`.

12. Click the suggestion `Begomovirus manihotis (taxid:10817)` in the pop-up.

    ![Figure 41: Specificity settings complete](../images/screenshots/PRIMER_05_specificity_set.png)

    **You should see:** **Database** `core_nt` and **Organism** `Begomovirus manihotis (taxid:10817)`, both yellow. Below are the **Get Primers** button and an **Advanced parameters** bar.

    **Leave the rest as it is.** The **Primer specificity stringency** settings say a primer must have at least 2 mismatches to an unintended target, with at least 2 of them in the last 5 bases at the 3′ end. Targets with 6 or more mismatches are ignored. **Max target amplicon size** is `4000`.

13. Click **Get Primers**.

    ![Figure 42: The job has been submitted](../images/screenshots/PRIMER_06_job_submitted.png)

    **You should see:** a plain page that says "Making primers specific to your PCR template." with **Status** `Submitted`, a **Check** link and the current time.

14. Wait about half a minute.

    ![Figure 43: The job is running](../images/screenshots/PRIMER_07_job_running.png)

    **You should see:** **Status** `Running`, **Time since submission** (here `22 sec`), **Check** and **Cancel** links, and a **Progress Message** line. The page reloads itself about every 20 seconds, so you can simply wait. Click **Check** if you want to reload sooner.

15. Read the results page when it loads.

    ![Figure 44: Primer-BLAST results with the graphical view](../images/screenshots/PRIMER_08_results_graphical.png)

    **You should see:** at the top, **Input PCR template** (`PZ360985.1 Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence`) and **Range** `1 - 2784`. A line named **Specificity of primers** carries a warning. A blue bar called **Graphical view of primer pairs** shows the 2,784-base template with the genes **AV1**, **AV2**, **AC1**, **AC2**, **AC3** and **AC4**, and ten blue arrow pairs labelled **Primer 1** to **Primer 10**. Under a bar called **Detailed primer reports** is a **Download primer pairs** button and the start of **Primer pair 1**.

**How to read this page:**

- **The graphic** shows where each primer pair sits on the genome. Each pair is two arrows joined by a line. The line is the amplicon. Notice which genes each pair spans, using the map you read in 1.2.5.
- **The warning** reads: "Primers may **not** be specific to the input PCR template as targets were found in selected database: Core nucleotide BLAST database (Organism limited to Begomovirus manihotis)". We explain it below.

16. Scroll down to **Primer pair 1**.

    ![Figure 45: Details of primer pair 1](../images/screenshots/PRIMER_09_primer_pair_details.png)

    **You should see:** a table with the columns **Sequence (5′->3′)**, **Template strand**, **Length**, **Start**, **Stop**, **Tm**, **GC%**, **Self complementarity** and **Self 3′ complementarity**.

| | Sequence (5′→3′) | Strand | Length | Start | Stop | Tm | GC% | Self compl. | Self 3′ compl. |
|---|---|---|---|---|---|---|---|---|---|
| **Forward** | `GGAAGAACACGGGAAGGGAG` | Plus | 20 | 2054 | 2073 | 60.04 | 60.00 | 2.00 | 0.00 |
| **Reverse** | `GCGCCTTTTGAGCCTTTTCA` | Minus | 20 | 2760 | 2741 | 59.97 | 50.00 | 4.00 | 1.00 |

**Product length: 707 bases.** Check: 2,760 − 2,054 + 1 = 707.

**Checking pair 1 against the checklist:**

- Length 20 and Tm about 60 °C, within 0.1 °C of each other. ✓
- GC% 60 and 50. ✓
- Product size 707, inside the 400–800 range we asked for. ✓
- Self-complementarity scores are low. ✓ (The lower, the better.)

**Why does the reverse primer have Start 2760 and Stop 2741?** It sticks to the minus strand, so it reads backwards along the numbering, just as `complement(1077..1481)` did in the record.

## Checking specificity

Below the primer table, **Primer pair 1** lists where the pair would bind.

- **Products on intended targets** shows your own template. Each dot (`.`) means "this base matches the primer". A letter means a mismatch.
- **Products on potentially unintended templates** lists *other* sequences where this pair could also bind.

17. Scroll down to **Products on potentially unintended templates**.

    ![Figure 46: Other isolates that this pair would also amplify](../images/screenshots/PRIMER_10_unintended_templates.png)

    **You should see:** a list of other records, each with a tick box. The list includes `MN809985.1` (NG-001), `MH251338.1` (ON-16), `KJ887753.1`, `EU685325.1` and `PX289778.1`. Each shows `product length = 705`. In every one, the forward primer line reads `.........T..........`, which is one mismatch, and the reverse primer line is all dots.

**What this means.**

- Many other *Begomovirus manihotis* isolates also amplify, with a 705-base product (two bases shorter than 707) and one mismatch in the forward primer.
- That one mismatch sits in the middle of the primer, ten bases in from the 5′ end and far from the 3′ end. Mismatches near the 3′ end block copying. Mismatches in the middle are often tolerated.
- **Is this a problem? Here it is not.** The warning appears because the target is a whole *species*, with many near-identical members. For a **broad detection** assay that picks up ACMV isolates in general, it is a plus.
- **A caution.** We told Primer-BLAST to look only inside *Begomovirus manihotis*. It did **not** check other viruses, such as East African cassava mosaic virus. To test that, run Primer-BLAST again and put the other virus, for example East African cassava mosaic virus, in the **Organism** box. You can enter primers you already have (see below).
- **If you need primers for one strain only,** tighten the specificity settings and choose a more variable region of the genome.

**Checking a pair you already have.** Primer-BLAST can also check primers that you designed elsewhere, for example with the uPCR tool in 3.4. Put the template in the template box, then paste your primers into the two boxes in **Primer Parameters**.

![Figure 47: Primer-BLAST with your own primers pasted in](../images/screenshots/PRIMER_02b_own_primers.png)

**You should see:** `PZ360985.1` in the template box, `GGAAGAACACGGGAAGGGAG` in the box **Use my own forward primer (5'->3' on plus strand)**, `GCGCCTTTTGAGCCTTTTCA` in **Use my own reverse primer (5'->3' on minus strand)**, and the **PCR product size** boxes `400` and `800` in yellow. Then set **Database** and **Organism** as in steps 7 to 12, and click **Get Primers**. Primer-BLAST then checks your pair and does not design a new one. Write the reverse primer 5′→3′, exactly as you would order it.

## Troubleshooting: Module 3 (Primer-BLAST)

| Problem | Likely cause | Fix |
|---|---|---|
| The specificity check seems to look in the wrong place | **Database** is still `Refseq mRNA` and **Organism** still `Homo sapien` | Set **Database** to `core_nt` and **Organism** to `Begomovirus manihotis (taxid:10817)`. |
| "Primers may not be specific" warning | Many close relatives also amplify | Expected for a species-wide target. Read the unintended templates and decide. |
| No primer pairs, or fewer than 10 | Constraints too tight | Widen **PCR product size** or the **Tm** range, then run again. Primer-BLAST then prints **No primers were found** with a Primer3 explanation of why candidates were rejected, such as a Tm that was too low or a GC content that failed. |
| A message says the template is shorter than the product size | **PCR product size** is bigger than your template | Lower the **Min** and **Max** product size so they fit inside the template (here 2,784 bases). |
| The job takes a long time | The database search is large | Wait. Click **Check**. Do not submit the same job again. |

---

← Previous: [3.1 Primer design fundamentals](3-1-primer-design-fundamentals.md) · Next: [3.3 Concept bridge: why conserved-region, universal and degenerate primers matter](3-3-concept-bridge.md) →
