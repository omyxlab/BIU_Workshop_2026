← [Module 2 overview](README.md) · [Workbook home](../README.md)

# 2.5 Homework: download 3–5 related sequences for Day 3

Day 3's primer design needs several related sequences. In our worked example we use **six** in total: your Day 1 sequence plus five related ones.

| Accession | What it is | Why it is in the set | Where it comes from |
|---|---|---|---|
| `PZ360985.1` | ACMV DNA-A, isolate NRCRI_2022_R141A, Nigeria | the query | Day 1 |
| `MN809986.1` | *Begomovirus manihotis* isolate NG-002, Nigeria (97% identity) | a close strain | hit 2 of the first search (Figure 24) |
| `MT821901.1` | East African cassava mosaic virus, isolate W-Lu-ZM15-E | a distant relative | second search (Figure 32) |
| `MT821897.1` | East African cassava mosaic virus, isolate Ls-Ru-ZM02-E | a distant relative | second search |
| `JN053435.1` | East African cassava mosaic virus-Uganda2 Severe, isolate B4J15 | a distant relative | second search |
| `JN053452.1` | East African cassava mosaic virus-Uganda2 Severe, isolate K2J3 | a distant relative | second search |

**Download the four distant relatives from the second search:**

34. On the second results page, click the **select all** tick box so the tick disappears.

    This untick removes all 100 default ticks in one go.

35. Tick the box beside `MT821901.1`.
36. Tick the box beside `MT821897.1`.
37. Tick the box beside `JN053435.1`.
38. Tick the box beside `JN053452.1`.
39. Click **Download** above the table.

    ![Figure 35: Four hits ticked and the Download menu open](../images/screenshots/BLAST_12_select_homologs_download.png)

    **You should see:** `select all` unticked, the words `4 sequences selected`, four ticked rows, and a menu with: **FASTA (completesequence)**, **FASTA (aligned sequences)**, **GenBank (completesequence)**, **Hit Table (text)**, **Hit Table (CSV)**, **Text**, **Descriptions Table (CSV)**, **XML** and **ASN.1**. (The menu on the screenshot prints "completesequence" with no space.)

40. Click **FASTA (completesequence)**.

    **You should see:** your browser downloads one file containing all four sequences. Open it in Notepad. It should have four lines that start with `>`, one for each sequence (see 1.3.1).

41. Move the file into your `BIU_Day2` folder and rename it `acmv_homologs.fasta`.

**Download the fifth sequence, `MN809986.1`.** It was hit 2 of your first search, so the quickest way is from that results page. BLAST keeps results for about 24 hours.

42. Open your first results page. Use **Recent Results** in the top bar, or your RID.
43. Click the **select all** tick box so all the ticks disappear, then tick only the box beside `MN809986.1`.
44. Click **Download** above the table.

    ![Figure 36: Only MN809986.1 ticked and the Download menu open](../images/screenshots/BLAST_12b_mn809986_download_menu.png)

    **You should see:** `1 sequences selected` and a tick beside the second row, `Begomovirus manihotis isolate NG-002 segment DNA-A, complete sequence` (`MN809986.1`), with the same **Download** menu as before.

45. Click **FASTA (completesequence)**, then move the file into your `BIU_Day2` folder and rename it `MN809986.1.fasta`.

**If the first results have expired:** go to NCBI **Nucleotide**, type `MN809986.1` in the search box, open the record, and use **Send to:** → **File** → **FASTA** → **Create File** exactly as in 1.2.7.

**Before you leave:**

- Download your files today. The results page expires in about 24 hours.
- Put all six sequences into one file called `acmv_six.fasta`. Open each FASTA in Notepad, copy it, and paste it below the previous one. Every sequence must keep its own `>` header line. The result should look like the multi-FASTA example in 1.3.1, with six `>` lines.
- **If you chose your own sequence (Option B):** BLAST it, then pick 3–5 homologs in the same way. You need at least two sequences for Day 3's tool.

---

← Previous: [2.4 Refining searches](2-4-refining-searches.md) · Next: [3.1 Primer design fundamentals](../module-3/3-1-primer-design-fundamentals.md) →
