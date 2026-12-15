← [Module 2 overview](README.md) · [Workbook home](../README.md)

# 2.3 Hands-on: running BLAST

*Hands-on.*

https://www.youtube.com/watch?v=ePBacTSJzP4

**Goal:** run blastn with your Day 1 sequence and read what comes back.

1. Open your browser and go to `https://blast.ncbi.nlm.nih.gov/`.

    ![Figure 18: The BLAST home page](../images/screenshots/BLAST_01_home.png)

    **You should see:** the heading **Basic Local Alignment Search Tool** and, under **Web BLAST**, four tiles: **Nucleotide BLAST**, **blastx**, **tblastn** and **Protein BLAST**. The top bar has the links **Home**, **Recent Results**, **Saved Strategies** and **Help**.

2. Click the **Nucleotide BLAST** tile.

    ![Figure 19: The empty Standard Nucleotide BLAST form](../images/screenshots/BLAST_02_blastn_form_empty.png)

    **You should see:** the heading **Standard Nucleotide BLAST** and a row of tabs: **blastn** (highlighted blue), **blastp**, **blastx**, **tblastn** and **tblastx**.

**Where to look on the form:**

- **Top box, Enter Query Sequence:** where you paste your sequence. Beside it is **Query subrange** (leave it empty) and below it a **Job Title** box.
- **Middle box, Choose Search Set:** **Database** (radio buttons, then a drop-down list), **Limit by**, **Organism**, **Exclude**, **Limit to** and **Entrez Query**.
- **Next box, Program Selection:** the **Optimize for** choices.
- **Bottom:** the blue **BLAST** button and a blue **Algorithm parameters** bar.

3. Check that the **blastn** tab is highlighted blue. You want nucleotide against nucleotide.
4. Open your FASTA file in Notepad (right-click the file, choose **Open with**, then **Notepad**). The first character must be `>`. Section 1.3.1 shows what it should look like.

5. Press `Ctrl+A` to select everything, then `Ctrl+C` to copy. Make sure the `>` header line is included.
6. Click inside the large box labelled **Enter accession number(s), gi(s), or FASTA sequence(s)**.
7. Press `Ctrl+V` to paste.
8. Click inside the **Job Title** box.
9. Press `Ctrl+A` to select the text in it.
10. Type `ACMV DNA-A Nigeria R141A`.

    **Why step 9 matters:** when you paste a FASTA, BLAST fills the **Job Title** from the header line by itself. If you type without selecting first, your words are inserted in the middle of that text and you get a muddle.

11. Check that **Standard databases (nr etc.):** is selected under **Database**.
12. Check that the drop-down list under it reads **Core nucleotide database (core_nt)**.
13. Leave the **Organism** box empty for this first search.
14. Check that **Highly similar sequences (megablast)** is selected under **Program Selection**.

    ![Figure 20: The form filled in](../images/screenshots/BLAST_03_form_filled.png)

    **You should see:** the first lines of your FASTA in the query box (`>PZ360985.1 Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence`, then `TAATATTACCGGTTGGCCCC…`) and the **Job Title** `ACMV DNA-A Nigeria R141A`.

    ![Figure 21: The lower part of the filled-in form](../images/screenshots/BLAST_03b_form_filled_lower.png)

    **You should see (lower part of the form):** **Standard databases (nr etc.)** with `core_nt`, an empty **Organism** box, **Highly similar sequences (megablast)** selected, and next to the **BLAST** button the words "Search database core_nt using Megablast (Optimize for highly similar sequences)". The **Algorithm parameters** bar below is still closed.

    **Why this matters:** for a first look at the closest relatives, no organism limit and the **megablast** setting are the right start. We will add a limit in 2.4.

15. Click the blue **Algorithm parameters** bar at the bottom of the form, just to look.

    ![Figure 22: The Algorithm parameters panel](../images/screenshots/BLAST_04_algorithm_parameters.png)

    **You should see:** three groups. **General Parameters:** **Max target sequences** `100`, **Short queries** (ticked), **Expect threshold** `0.05`, **Word size** `28`, **Max matches in a query range** `0`. **Scoring Parameters:** **Match/Mismatch Scores** `1,-2` and **Gap Costs** `Linear`. **Filters and Masking:** **Low complexity regions** (ticked) and **Mask for lookup table only** (ticked). A **Restore default search parameters** button sits at the top right.

    **Do not change anything yet.** We come back to these settings in 2.4.

16. Click the blue **BLAST** button.

    ![Figure 23: The Format Request page while BLAST runs](../images/screenshots/BLAST_05_searching.png)

    **You should see:** a plain page headed **Format Request** showing your **Job Title**, a **Request ID**, **Status** `Searching` and **Time since submission**. A line says the page will update itself until the search is done.

    **Why this matters:** the **Request ID** (RID, for example `HRCVUR2D014`) is the ticket for your results. BLAST keeps results for about 24 hours only. Write the RID down.

17. Wait. Do not close the page. It reloads on its own.

    ![Figure 24: The Descriptions tab of the results](../images/screenshots/BLAST_06_results_descriptions.png)

    **You should see:** a results page with a summary block at the top left (**Job Title**, **RID**, **Program** `BLASTN`, **Database** `core_nt`, **Query Length** `2784`), a **Filter Results** box at the top right, four tabs (**Descriptions**, **Graphic Summary**, **Alignments**, **Taxonomy**), and a table headed **Sequences producing significant alignments**. Beside the RID, the words **Search expires on…** tell you when the results will vanish.

**Reading the Descriptions table.** The columns are **Description**, **Scientific Name**, **Max Score**, **Total Score**, **Query Cover**, **E value**, **Per. Ident**, **Acc. Len** and **Accession**.

18. Look at the first row.

    It is `PZ360985.1`, your own query: **Per. Ident** `100.00%`, **Query Cover** `100%`, **E value** `0.0`, **Max Score** `5142`. Your sequence is in the database, so it matches itself perfectly. If your own sequence is unpublished, it will not hit itself.

19. Look at the second row.

    It is `MN809986.1` (isolate NG-002, Nigeria): **Max Score** `4737`, **Per. Ident** `97.48%`. This is a close relative.

20. Look at the third row (`PZ349374.1`).

    Its **Total Score** (`4847`) is bigger than its **Max Score** (`4732`). That means the hit has more than one matching stretch. Its **Per. Ident** is `98.09%`, yet it sits below row 2. **The rows are ranked by score and not by percent identity.**

21. Look at the **select all** tick box and the words `100 sequences selected` above the table.

    Every hit is ticked by default. You will use this tick box in 2.5.

Next, look at the picture of where the hits sit on your query.

22. Click the **Graphic Summary** tab.

    ![Figure 25: The Graphic Summary tab](../images/screenshots/BLAST_07_graphic_summary.png)

    **You should see:** a colour key called **Alignment Scores** (black below 40, blue 40–50, green 50–80, pink 80–200, red 200 or more), then the title "Distribution of the top 104 Blast Hits on 100 subject sequences". Below is a ruler marked `1`, `550`, `1100`, `1650`, `2200` and `2750`, with many horizontal red bars under it.

    **How to read it:** the ruler is your query. Each bar is one hit, placed under the part of the query it matches. Red means a strong match. Bars that run the whole length mean the hit matches your whole sequence. Short bars would mean a partial match.

23. Click the **Alignments** tab.

    ![Figure 26: Pairwise alignment of hit 1, your own sequence](../images/screenshots/BLAST_08_alignment_top_hit.png)

    **You should see:** a drop-down list **Alignment view** set to `Pairwise`, a **CDS feature** tick box and **Restore defaults**. Below is hit 1, titled `Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence`, with `Sequence ID: PZ360985.1`. A small table reads **Score** `5142 bits(2784)`, **Expect** `0.0`, **Identities** `2784/2784(100%)`, **Gaps** `0/2784(0%)` and **Strand** `Plus/Plus`.

**How to read a pairwise alignment:**

- `Query` is your sequence. `Sbjct` is the database sequence (the subject). The numbers at each end are positions.
- The vertical bars `|` between the two lines mark a base that matches. A gap in the bars marks a **mismatch**. A dash `-` in a sequence line marks a **gap**, a place where one sequence has a base the other lacks.
- **Strand `Plus/Plus`** means both sequences are read in the same direction.
- The lower-case `c` letters near the start of the `Query` line are bases that BLAST masked as repetitive (low-complexity) sequence. This is the **Low complexity regions** filter you saw in Figure 22.

![Diagram 11: How to read a pairwise alignment](../images/diagrams/C11_reading_pairwise_alignment.png)

Now look at a hit that is not identical.

24. Click **Next** at the top right of the first alignment box, until you reach hit 2 (`MN809986.1`).

    ![Figure 27: Pairwise alignment of hit 2, isolate NG-002](../images/screenshots/BLAST_09_alignment_97pct.png)

    **You should see:** `Begomovirus manihotis isolate NG-002 segment DNA-A, complete sequence`, `Sequence ID: MN809986.1`, **Score** `4737 bits(2565)`, **Expect** `0.0`, **Identities** `2707/2777(97%)`, **Gaps** `3/2777(0%)`, **Strand** `Plus/Plus`. Now some places in the `|` row are empty. Those are the mismatches.

    **Check:** 2,777 − 2,707 = 70 positions differ, and 3 of those are gaps. The table shows `97.48%` and the alignment box rounds the same number to `97%`.

    **Notice:** the alignment starts at query base `8`, not `1`. The first 7 bases of your query are not in the alignment. Query Cover still rounds to `100%` (2,777 of 2,784). This is probably because the two records start at slightly different points on the circular genome.

**Judging a hit: five quick questions**

1. Is **Query Cover** high? 2. Is **Per. Ident** high? 3. Is the **E value** tiny? 4. Is the **Scientific Name** the organism you expect? 5. Does the alignment cover the part of the sequence you care about?

The **Taxonomy** tab, **Distance tree of results** and **MSA viewer** links are also on the results page. We do not use them in this lesson.

https://www.youtube.com/watch?v=HNBfLgTJhWU

## Troubleshooting: Module 2

| Problem | Likely cause | Fix |
|---|---|---|
| The **Job Title** looks scrambled after you type | Typing inserted text into the auto-filled title | Click in the box, press `Ctrl+A`, then type. |
| The whole form resets | You pressed `Enter` inside the **Organism** box | Do not press `Enter` there. Use **Add Organism**, or use the **Entrez Query** box. |
| BLAST says **No significant similarity found**, or the hits make no sense | Wrong program, an incomplete paste, or an **Organism** or **Entrez Query** limit that leaves out your virus | Check the **blastn** tab is selected for DNA. Re-copy the whole FASTA including the `>` line. Remove any organism limit and try again. |
| You cannot find your results later | Results are kept for about 24 hours | Download what you need the same day. Note your RID. Re-run if it has expired. |
| All the hits are almost identical, from the same species | **megablast** is tuned for very close matches | Choose **Somewhat similar sequences (blastn)** and limit the organism (see 2.4). |

---

← Previous: [2.2 BLAST theory in plain language](2-2-blast-theory.md) · Next: [2.4 Refining searches](2-4-refining-searches.md) →
