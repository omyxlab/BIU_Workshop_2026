← [Module 2 overview](README.md) · [Workbook home](../README.md)

# 2.4 Refining searches

*Hands-on.*

The first search found very close relatives, mostly the same species. In the next lesson we need sequences that *differ*, because primers that work across strains must be designed from sequences that vary. So we refine the search.

## Algorithm parameters (look back at Figure 22)

| Setting | What it does | When to change it |
|---|---|---|
| **Max target sequences** (`100`) | how many hits BLAST reports | raise it for more hits, lower it for a shorter list. The drop-down offers fixed choices, from 10 up to 20,000. |
| **Expect threshold** (`0.05`) | the weakest E value BLAST will report | lower it to see only strong hits, raise it to see weaker ones |
| **Word size** (`28`) | the length of the exact-match "words" BLAST starts from | a **smaller** word size finds more distant matches but runs slower |
| **Match/Mismatch Scores** (`1,-2`) | the reward for a match and the penalty for a mismatch | rarely. With these values a perfect 2,784-base match scores 2,784, which is what Figure 26 shows. |
| **Gap Costs** | the penalty for opening and extending a gap | rarely |
| **Low complexity regions** (filter) | hides repetitive stretches, so they do not cause false hits | leave on |
| **Short queries** | adjusts settings automatically for very short queries | useful when you BLAST a primer on Day 3 |

Now see what changes when you switch the program. Under **Program Selection**, choose **Somewhat similar sequences (blastn)**, then open **Algorithm parameters** again.

![Figure 28: Algorithm parameters after switching to blastn](../images/screenshots/BLAST_04b_blastn_parameters.png)

**You should see:** **Word size** now reads `11` (it was `28`), **Match/Mismatch Scores** read `2,-3` (they were `1,-2`), and **Gap Costs** read `Existence: 5 Extension: 2` (they were `Linear`). **Max target sequences** (`100`) and **Expect threshold** (`0.05`) are unchanged.

**Why this matters:** a shorter word size lets BLAST start from shorter exact matches, so it can find more distant relatives. That is why blastn finds relatives that megablast misses.

## Three ways to restrict a search

1. **Choose the database.** Under **Database**, use the radio buttons (**Standard databases (nr etc.):**, **rRNA/ITS databases**, **Genomic + transcript databases**, **Betacoronavirus**, **Experimental databases**) and the drop-down list below them.
2. **Use the Organism box.** Start typing an organism name, for example `Begomovirus manihotis`. A list of suggestions drops down. Click the one you want, then click **Add Organism**. Tick **exclude** to leave an organism *out*. Type at a normal pace, because the list needs a moment to appear. **Do not press `Enter` in this box.** In our preparation, that reset the whole form.

    ![Figure 29: The Organism box with its suggestion list](../images/screenshots/BLAST_10b_organism_suggestions.png)

    **You should see:** a list of suggestions under the **Organism** box. The first is `Begomovirus manihotis (taxid:10817)`. The others are related taxa with similar names.

3. **Use the Entrez Query box.** This takes the same field-tag search you used on Day 1. We use it below because it lets us name the virus exactly, and it works like the searches you typed on Day 1.

## Second search: more distant relatives of ACMV

25. Click **Home** in the top bar of the results page.
26. Click the **Nucleotide BLAST** tile.
27. Click inside the **Enter accession number(s), gi(s), or FASTA sequence(s)** box.
28. Type `PZ360985.1`.

    BLAST also accepts an accession number instead of a pasted sequence.

29. Click inside the **Entrez Query** box.
30. Type `"East African cassava mosaic virus"[Organism]` (type the quotation marks too).
31. Under **Program Selection**, select **Somewhat similar sequences (blastn)**.

    ![Figure 30: The refined search form](../images/screenshots/BLAST_10_refined_form.png)

    **You should see:** `PZ360985.1` in the query box and a **Job Title** that BLAST filled in for you (`PZ360985:Begomovirus manihotis isolate NRCRI_2022_R141A…`).

    ![Figure 31: The lower part of the refined search form](../images/screenshots/BLAST_10c_refined_form_lower.png)

    **You should see (lower part of the form):** `"East African cassava mosaic virus"[Organism]` in the **Entrez Query** box, **Somewhat similar sequences (blastn)** selected, and next to **BLAST** the words "Search database core_nt using Blastn (Optimize for somewhat similar sequences)".

    **Why this matters:** two changes work together. **blastn** is more willing than **megablast** to align distant sequences. The Entrez Query limits the search to a related virus, so the hits are a different species rather than 100 copies of ACMV.

32. Click the blue **BLAST** button.
33. Wait for the results to load.

    ![Figure 32: Results limited to East African cassava mosaic virus](../images/screenshots/BLAST_11_refined_results.png)

    **You should see:** a blue banner reading "Your search is limited to records include: entrez query: "East African cassava mosaic virus"[Organism]". The table lists `East African cassava mosaic virus` DNA-A records. The first is `MT821901.1` with **Max Score** `2076`, **Query Cover** `88%` and **Per. Ident** `79.28%`. Others, such as `JN053435.1`, are at about `78%` and `88%`.

    **How to read it:** about 78 to 79% identity over 88% of the query is much more distant than the 97% of the first search. These are other species and strains in the same virus family group. They are exactly what we want for Day 3.

## Handling many hits

- **Do not take the first five blindly.** Near-identical hits add nothing. Choose hits from different countries, hosts or strains.
- **Check each pick.** Look at **Query Cover**, **Per. Ident** and **Acc. Len** (`2799` for these hits) to be sure they are complete DNA-A sequences of similar size to yours.
- **The Filter Results box** at the top right lets you limit hits by **Organism**, **Percent Identity**, **E value** or **Query Coverage**, then click **Filter**. **Reset** clears it. Try it on the second search: type `78.2` in the first **Percent Identity** box and `100` in the second, then click **Filter**.

    ![Figure 33: Filter Results with a Percent Identity range typed in](../images/screenshots/BLAST_11b_filter_entered.png)

    **You should see:** the two numbers in the **Percent Identity** boxes, ready to filter.

    ![Figure 34: The filtered results](../images/screenshots/BLAST_11c_filter_applied.png)

    **You should see:** a banner "Your results are filtered to match records with percent identity between 78.2 and 100", with a **Reset** button, and `6 sequences selected`. The six hits are `MT821901.1`, `MT821897.1`, `JN053435.1`, `JN053452.1`, `MT821898.1` and `LC832863.1`. Click **Reset** to bring the full list back.

- **The Show box** (default `100`) controls how many rows you see on screen.

---

← Previous: [2.3 Hands-on: running BLAST](2-3-hands-on-running-blast.md) · Next: [2.5 Homework: download 3–5 related sequences for Day 3](2-5-homework.md) →
