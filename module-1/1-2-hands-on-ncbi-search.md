← [Module 1 overview](README.md) · [Workbook home](../README.md)

# 1.2 Hands-on: searching NCBI step by step

https://www.youtube.com/watch?v=N6hfJaeZhcY

**Goal:** find the ACMV DNA-A record `PZ360985.1`, read it, and download it.

> **A note on names.** NCBI now files African cassava mosaic virus under the species name **Begomovirus manihotis** (taxonomy ID `10817`) following a txonomy update by ICTV. A search for "African cassava mosaic virus" returns records under both names. You will see both in this lesson. This is normal.

> **A note on numbers.** Databases grow daily. Your result counts may be a little different from the ones in this manual.

## Terminology to know for this part

- **Field tag:** a label in square brackets, such as `[Organism]`, that tells NCBI which part of the record to search.
- **Boolean operators:** the words `AND`, `OR` and `NOT` that join search terms. Always type them in capitals.
- **Filter:** a click-to-use limit in the left column that narrows the results.
- **FASTA:** the simplest sequence format. One header line starting with `>`, then the sequence.
- **GenBank format:** the full record, with descriptions, annotations and sequence.
- **DNA-A:** one of the two circular DNA pieces ("segments") of many cassava begomoviruses. DNA-A carries the genes for copying the virus and for the coat protein.

## 1.2.1 Open NCBI and choose the database

1. Open your web browser and go to `https://www.ncbi.nlm.nih.gov/`.

    ![Figure 1: The NCBI home page](../images/screenshots/NCBI_01_home.png)

    **You should see:** a grey search bar at the top with a drop-down list reading **All Databases**, an empty search box and a blue **Search** button.

2. Click the drop-down list that reads **All Databases**, to the left of the search box.
3. Select **Nucleotide**.
4. Click inside the search box.
5. Type `African cassava mosaic virus`.

    ![Figure 2: Nucleotide chosen and the search phrase typed](../images/screenshots/NCBI_02_database_and_term.png)

    **You should see:** the drop-down list now reads **Nucleotide**, and `African cassava mosaic virus` is in the search box. (This figure shows the result of steps 2 to 5.)

    **Why this matters:** **All Databases** searches everything and mixes papers, genes, proteins and more. **Nucleotide** limits the search to DNA and RNA sequence records, which is what we need.

6. Click **Search**.

    ![Figure 3: Results for the plain search](../images/screenshots/NCBI_03_first_results.png)

    **You should see:** `Items: 1 to 20 of 2334` above a list of records. A box headed **Begomovirus manihotis** (taxonomy ID `10817`) sits at the top of the results.

**Where to look on the results page:**

- **Left column:** the filters. The headings are **Species**, **Molecule types**, **Source databases**, **Sequence Type**, **Sequence length**, **Release date** and **Revision date**.
- **Top right:** **Results by taxon** lists the virus names found. You will see **Begomovirus manihotis**, **East African cassava mosaic virus** and **South African cassava mosaic virus**. A plain search catches several related viruses.
- **Right, further down:** the **Search details** box shows how NCBI rewrote your search: `"Begomovirus manihotis"[Organism] OR African cassava mosaic virus[All Fields]`.

**Why this matters:** NCBI quietly replaced your words with the current species name and searched "all fields" for the rest. That is why a plain search is so broad. 2,334 items include DNA-A, DNA-B, partial genes and more.

**How to read one result:** each entry shows a title, the length and shape (for example `2,783 bp circular DNA`, where **bp** means base pairs), the **Accession** number, links to **Protein** and **Taxonomy**, and links to open it as **GenBank**, **FASTA** or **Graphics**.

## 1.2.2 Field tags and Boolean operators

A **field tag** tells NCBI to look in one part of the record only. A **Boolean operator** joins ideas.

| Field tag | Searches in… | Example |
|---|---|---|
| `[Organism]` | the organism name | `African cassava mosaic virus[Organism]` |
| `[Title]` | the record's title line | `DNA-A[Title]` |
| `[All Fields]` | everywhere (the default) | `cassava[All Fields]` |
| `[Accession]` | the accession number | `PZ360985.1[Accession]` |
| `[SLEN]` | sequence length (NCBI adds this when you use the length filter) | `"2700"[SLEN] : "2900"[SLEN]` |

| Operator | Meaning | Example |
|---|---|---|
| `AND` | both conditions must be true | `African cassava mosaic virus[Organism] AND DNA-A[Title]` |
| `OR` | either condition can be true | `DNA-A[Title] OR DNA-B[Title]` |
| `NOT` | leave out records with this term | `African cassava mosaic virus[Organism] NOT partial[Title]` |
| `( )` | group parts together | `African cassava mosaic virus[Organism] AND (DNA-A[Title] OR DNA-B[Title])` |
| `" "` | match an exact phrase | `"complete sequence"[Title]` |

Now narrow the search to complete DNA-A records.

7. Click inside the search box.
8. Press `Ctrl+A` to select the old text.
9. Type `African cassava mosaic virus[Organism] AND DNA-A[Title] AND complete sequence[Title]`.

    ![Figure 4: The refined query typed with field tags](../images/screenshots/NCBI_04_refined_query_typed.png)

    **You should see:** the new query in the search box. The results below are still the old ones (`2334`) because you have not pressed **Search** yet.

10. Click **Search**.

    ![Figure 5: Refined results](../images/screenshots/NCBI_05_refined_results.png)

    **You should see:** `Items: 1 to 20 of 124`. The first record is `Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence`, accession `PZ360985.1`, 2,784 bp. In the **Search details** box (right side), NCBI shows `"Begomovirus manihotis"[Organism] AND DNA-A[Title] AND complete sequence[Title]`.

    **Why this matters:** look at **Search details** after every search. It shows you what NCBI actually searched for, which is how you catch surprises.

**Practice: NOT.** Add ` NOT partial[Title]` to the end of your refined query and click **Search**.

![Figure 6: The refined query with NOT partial added](../images/screenshots/NCBI_05b_not_results.png)

**You should see:** `Items: 124`, the same as before. None of the 124 records has the word "partial" in its title, so `NOT` had nothing to remove. `NOT` only removes records that match the term.

**Practice: OR.** Change `DNA-A[Title]` to `(DNA-A[Title] OR DNA-B[Title])` and click **Search**.

![Figure 7: The refined query with DNA-A OR DNA-B](../images/screenshots/NCBI_05c_or_results.png)

**You should see:** `Items: 276`. There are more results than before because DNA-B records now count. In **Search details**, NCBI shows `"Begomovirus manihotis"[Organism] AND (DNA-A[Title] OR DNA-B[Title]) AND complete sequence[Title]`.

**Why this matters:** `AND` and `NOT` make a search narrower. `OR` makes it wider. The brackets decide what `OR` joins.

Change the query back to the refined query from step 9 and click **Search** before you go on.

## 1.2.3 The left-hand filters

Filters narrow a search with clicks instead of typing.

| Filter group | What it does | When to use it |
|---|---|---|
| **Species** | keeps one broad group, such as **Viruses**, **Plants** or **Fungi** | when a name matches several kinds of organism |
| **Molecule types** | keeps one kind of molecule, such as `genomic DNA/RNA` or `mRNA` | when you need DNA and not messenger RNA, or the reverse |
| **Source databases** | **INSDC (GenBank)** or **RefSeq** | click **RefSeq** to keep only the checked reference records |
| **Sequence Type** | **Nucleotide** or **EST** | rarely needed in this lesson |
| **Sequence length** | keeps records within a length range | to drop short, partial records |
| **Release date**, **Revision date** | keeps records first released or last changed in a date range | to find only new records |

In Figure 3, the **Source databases** group lists **INSDC (GenBank)** and **RefSeq**. In Figure 5, **RefSeq** is gone from the list. None of the 124 records are RefSeq records, and NCBI lists a filter choice only when some records match it.

**A side trip: keep only RefSeq records.** Search again for plain `African cassava mosaic virus` in **Nucleotide** (as in Figure 3), then click **RefSeq** under **Source databases** in the left column.

![Figure 8: The plain search with the RefSeq filter applied](../images/screenshots/NCBI_03b_refseq_filter.png)

**You should see:** a tick beside **RefSeq (11)**, `Items: 11`, and the line **Filters activated: RefSeq.** with a **Clear all** link. **INSDC (GenBank)** now shows `(0)`, because none of these 11 records is a plain GenBank submission. **Why this matters:** RefSeq is the small, checked set. Use this filter when you need a trusted reference sequence. Click **Clear all**, then run the refined query from step 9 again so you are back at 124 items.

Now filter by length. A complete ACMV DNA-A is about 2.7 to 2.8 thousand bases, so we keep records between 2,700 and 2,900.

11. In the left column, find **Sequence length** and click **Custom range...** under it.

    ![Figure 9: The Custom range pop-up](../images/screenshots/NCBI_06_length_filter_open.png)

    **You should see:** a small pop-up headed **Custom range** with two empty boxes separated by the word "to", and the buttons **Apply** and **Clear**.

12. Click the first box.
13. Type `2700`.
14. Click the second box.
15. Type `2900`.

    ![Figure 10: The range filled in before applying](../images/screenshots/NCBI_07_length_filter_filled.png)

    **You should see:** `2700` in the first box and `2900` in the second box. Nothing has been applied yet.

16. Click **Apply**.

    ![Figure 11: Length filter applied](../images/screenshots/NCBI_08_filter_applied.png)

    **You should see:** `Items: 1 to 20 of 123`. A line under it reads **Filters activated: Sequence length from 2700 to 2900.** In the left column, a tick appears next to **From 2700 to 2900 (123)**, with a **clear** link beside the heading. The **Search details** box now ends with `AND ("2700"[SLEN] : "2900"[SLEN])`.

    **Why this matters:** the filter went from 124 to 123 records. It removed one record outside your length range. Filters change the **Search details** box too, so you can always see exactly what was applied.

## 1.2.4 Open a record and read its sections

https://www.youtube.com/watch?v=nj8eN4CujBk

17. Click the title of the first result, **Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence**.

    ![Figure 12: The top of record PZ360985.1](../images/screenshots/NCBI_09_record_top.png)

    **You should see:** the record title, then `GenBank: PZ360985.1`, then a plain-text report that starts with the word `LOCUS`. At top right, under **Analyze this sequence**, you will see **Run BLAST**, **Pick Primers**, **Highlight Sequence Features** and **Find in this Sequence**.

> **Shortcuts for later:** **Run BLAST** (Day 2) and **Pick Primers** (Day 3) sit right on the record page. They are meant to send this record to BLAST and to Primer-BLAST with its accession already filled in. If the box on the next page is empty, type the accession yourself.

**What each section of this record says:**

| Section | What it is | In this record |
|---|---|---|
| **LOCUS** | a one-line summary: name, length, molecule type, shape, division, date | `PZ360985  2784 bp  DNA  linear  VRL  29-JUL-2026`. `VRL` means viral. The date is when the record was last changed. |
| **DEFINITION** | a plain-language title | `Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence.` |
| **ACCESSION** | the permanent ID | `PZ360985` |
| **VERSION** | the accession plus the version number | `PZ360985.1`. Always quote the version in reports. |
| **KEYWORDS** | optional search words | just a full stop `.`, which means none were given |
| **SOURCE / ORGANISM** | which organism the sequence came from, and its classification | `Begomovirus manihotis`, with its lineage from `Viruses` down to `Begomovirus`. The organism name is a link to the **Taxonomy** page. |
| **REFERENCE** | who produced and submitted the sequence | Reference 1 is an unpublished study, "Diversity of begomoviruses infecting cassava in Nigeria". Reference 2 is the **Direct Submission** from the Central and West African Virus Epidemiology (WAVE) group at the National Root Crop Research Institute (NRCRI), Umudike, Nigeria. |
| **COMMENT** | extra notes from the submitter | `Assembly Method :: Flye v. 2.9.6` and `Sequencing Technology :: Nanopore`. This tells you how the sequence was produced. |
| **FEATURES** | a table of annotations: what is where | see 1.2.5 |
| **ORIGIN** | the sequence itself | see 1.2.6 |

**A puzzle to notice:** the **LOCUS** line says `linear`, but many ACMV records in your search results say `circular DNA`. The virus's DNA-A is really a small circle. The record is written as a line starting at base 1 because a text file has to start somewhere. Different submitters tick different boxes.

## 1.2.5 Reading the FEATURES section

The **FEATURES** section is the map of the record. It says what the interesting parts of the sequence are and where they are. Read this section slowly. Later in the workshop you will use this map to choose where primers can go.

18. Scroll down the record until you see the heading **FEATURES**.

    ![Figure 13: The FEATURES section of PZ360985.1](../images/screenshots/NCBI_10_record_features.png)

    **You should see:** a heading **FEATURES** with the words `Location/Qualifiers` beside it, then a block starting with `source` and `1..2784`, followed by pairs of entries named `gene` and `CDS`. Each entry has indented lines that start with a `/`.

### How to read one feature

Every feature has three parts:

1. **The key:** the type of feature, such as `gene` or `CDS`. It is the first word.
2. **The location:** where it is on the sequence, such as `144..485`. It sits on the same line as the key.
3. **The qualifiers:** extra details. Each is on its own line and **starts with a slash**, in the form `/name="value"`.

Here is one real feature from this record, labelled:

```
     CDS             144..485                 <- KEY, then LOCATION
                     /gene="AV2"              <- qualifiers: each starts with /
                     /codon_start=1
                     /product="pre-coat protein"
                     /protein_id="YFZ32197.1"
                     /translation="MWDPLVNEFPDSVHGLRCMLAIKYLQALEDTYEPSTLGHDLVRD..."
```

### How to read a location

A location tells you three things: **which bases**, **which strand**, and therefore **how long**.

| Notation | Meaning | Where you see it |
|---|---|---|
| `1..2784` | from base 1 to base 2784, both included. This is the whole record. | the `source` feature in this record |
| `144..485` | bases 144 to 485, on the strand as written in ORIGIN (the "plus" strand), read left to right | the `AV2` gene and CDS in this record |
| `complement(1077..1481)` | the same kind of range, but the feature is on the **opposite strand**. The numbers still count along the plus strand shown in ORIGIN. The gene is read backwards, from base 1481 down to base 1077. | the `AC3` gene and CDS in this record |
| `join(1..50,120..300)` | **not in this record.** A feature made of separate pieces that are joined, such as the exons of a gene. | other records |
| `<1..206` or `206..>` | **not in this record.** The `<` or `>` means the feature continues past the end of the sequence that was recorded (a partial feature). | other records |
| `123` | **not in this record.** A single base. | other records |
| `102.110` | **not in this record.** One base somewhere between positions 102 and 110. | other records |
| `123^124` | **not in this record.** A point between two neighbouring bases. | other records |

![Diagram 3: Two strands, and what complement(...) means in a location](../images/diagrams/C03_strands_and_complement.png)

**Worked example: how long is the AV2 protein?**

1. The location is `144..485`.
2. Length = end − start + 1 = 485 − 144 + 1 = **342 bases**.
3. Three bases make one **codon**, and each codon stands for one amino acid. 342 ÷ 3 = **114 codons**.
4. The last codon is the **stop** codon, which makes no amino acid. 114 − 1 = **113 amino acids**.
5. Check: count the letters in the `/translation` of AV2. There are 113.

If the number of bases is not a multiple of 3, check the location again.

### The feature types in this record: `source`, `gene`, `CDS`

**`source`** appears once in every record. It covers the whole sequence (`1..2784`) and describes where the sequence came from.

| Qualifier | What it means | Value in this record |
|---|---|---|
| `/organism` | the organism's scientific name | `"Begomovirus manihotis"` |
| `/mol_type` | the kind of molecule | `"genomic DNA"` |
| `/isolate` | the name of this particular sample | `"NRCRI_2022_R141A"` |
| `/host` | the plant or animal it was found in | `"Manihot esculenta"` (cassava) |
| `/db_xref` | a cross-reference to another database | `"taxon:10817"`, the taxonomy ID. It is a link. |
| `/segment` | which piece of a multi-piece genome | `"DNA A"` |
| `/geo_loc_name` | where the sample was collected | `"Nigeria: Edo"` |
| `/lat_lon` | latitude and longitude | given in the record |
| `/collection_date` | the year or date of collection | `"2022"` |
| `/collected_by` | who collected the sample | given in the record |

**`gene` and `CDS`: what is the difference?**

- **`gene`** marks the stretch of DNA that is a gene. It gives it a name (`/gene="AV2"`) and a location. It is the "where".
- **`CDS`** stands for **coding sequence**. It marks the exact stretch that the cell reads, three letters at a time, to make a protein. It carries the protein details: `/codon_start`, `/product`, `/protein_id` and `/translation`. It is the "what protein".

In this virus, each `gene` and its `CDS` have the **same location**, because small viral genes have no non-coding gaps inside them. In many other organisms they differ. A `gene` can cover the whole stretch including introns and untranslated ends, while the `CDS` is made only of the joined coding pieces, shown as `join(…)`.

![Diagram 4: From gene to CDS to protein, with codons, in this virus and in a gene with introns](../images/diagrams/C04_gene_cds_protein.png)

| CDS qualifier | What it means |
|---|---|
| `/gene` | the gene's name, linking the CDS to its `gene` feature |
| `/codon_start` | where reading starts. It is `1`, `2` or `3`. Here it is `1`, so reading starts at the first base of the location. |
| `/product` | the name of the protein |
| `/protein_id` | the accession number of the protein's own record. Look it up in the **Protein** database. |
| `/translation` | the protein's amino-acid sequence, in one-letter codes. `M` (methionine) is the usual first letter. |
| `/note` | free text from the submitter. It sits on `gene` features here: `CP`, `Ren`, `trAP`, `Rep`. |

**The six genes of this DNA-A**

The table below is built from Figures 13 and 14. Length in amino acids (aa) is calculated with the method above.

| Gene | Location | Strand | Length (bases) | Protein (aa) | `/product` | `/protein_id` | `/note` |
|---|---|---|---|---|---|---|---|
| AV2 | `144..485` | plus | 342 | 113 | pre-coat protein | `YFZ32197.1` | none |
| AV1 | `304..1080` | plus | 777 | 258 | coat protein | `YFZ32198.1` | `CP` |
| AC3 | `complement(1077..1481)` | minus | 405 | 134 | replication enhancer protein | `YFZ32199.1` | `Ren` |
| AC2 | `complement(1222..1629)` | minus | 408 | 135 | transcriptional activator protein | `YFZ32200.1` | `trAP` |
| AC1 | `complement(1538..2614)` | minus | 1077 | 358 | replication associated protein | `YFZ32201.1` | `Rep` |
| AC4 | `complement(2158..2580)` | minus | 423 | 140 | C4 protein | `YFZ32202.1` | none |

![Diagram 5: Map of the ACMV DNA-A circle and its six genes](../images/diagrams/C05_acmv_genome_map.png)

> **How the gene names work.** `AV` genes are on the plus strand, the "virion-sense" strand. `AC` genes are on the opposite, "complementary-sense" strand. That is why every `AC` gene has `complement(...)` in its location. Genes sit on both strands of the same small circle.

> **Overlapping genes are normal in viruses.** AV2 (`144..485`) and AV1 (`304..1080`) overlap by 182 bases (bases 304 to 485). A small genome packs its genes tightly.

**What is not in this record.** The record has no feature for the virus's origin of replication, or for promoters. Features only exist if the submitter added them. The sequence does start with `taatattac`, a nine-letter stretch that is conserved in the replication origin of begomoviruses. The record does not mark it. So absence of a feature does not mean absence of the thing.

### Other common feature types (not in this record)

You will meet these in other records. **None of them are in `PZ360985.1`.**

| Feature key | Plain description | In this record? |
|---|---|---|
| `mRNA` | the messenger RNA copied from a gene, ready to be read | **not in this record** |
| `exon` | a piece of a gene that is kept in the final mRNA | **not in this record** |
| `intron` | a piece inside a gene that is cut out before the mRNA is read | **not in this record** |
| `5'UTR` / `3'UTR` | the untranslated stretches at the start (5') and end (3') of an mRNA | **not in this record** |
| `rRNA` / `tRNA` | genes for ribosomal RNA and transfer RNA, which are working RNA molecules and not proteins | **not in this record** |
| `promoter` / `regulatory` | where a gene is switched on. `regulatory` is a broader key that uses a `/regulatory_class` qualifier to say what kind. | **not in this record** |
| `rep_origin` | an origin of replication, the spot where copying of the DNA starts | **not in this record** |
| `repeat_region` | a stretch made of repeated sequence | **not in this record** |
| `misc_feature` | "something of interest" that has no better key | **not in this record** |
| `stem_loop` | a hairpin: a strand that folds back and pairs with itself | **not in this record** |
| `mat_peptide` / `sig_peptide` | the mature (final) protein piece after cutting, and the short signal piece that sends a protein to the right place | **not in this record** |
| `variation` | a place where a related strain differs | **not in this record** |

**Check yourself (answers below).**

1. Which feature tells you the host plant? 2. On which strand is AC1? 3. How many bases long is the coat protein's CDS?

*Answers: 1. `source`, in the `/host` qualifier. 2. The minus strand, because its location is `complement(1538..2614)`. 3. 777 bases (304..1080).*

## 1.2.6 ORIGIN: the sequence itself

19. Scroll down to the very end of the record, past the last `CDS`.

    ![Figure 14: The end of the record and the ORIGIN section](../images/screenshots/NCBI_11_record_origin.png)

    **You should see:** the last `CDS` entries, then the heading **ORIGIN**, then lines of lower-case letters in groups of ten. A number at the left of each line gives the position of the first base on that line (`1`, `61`, `121`…).

Each line holds 60 bases. The letters are lower-case only because of how GenBank prints the sequence.

## 1.2.7 Download the record as a GenBank file and a FASTA file

- **GenBank file:** the whole record, with annotations. Keep it for the FEATURES map.
- **FASTA file:** only the header and the sequence. This is what BLAST and other tools want.

[Section 1.3](1-3-file-formats.md) shows what is inside each file.

20. Scroll back to the top of the record page.
21. Click **Send to:** at the top right of the record text.
22. Under the first group of options, select **Complete Record**.
23. Under **Choose Destination**, select **File**.
24. In the **Format** box, choose **GenBank**.

    ![Figure 15: The Send to menu set to GenBank](../images/screenshots/NCBI_12_send_to_file_genbank.png)

    **You should see:** a pop-up with **Complete Record** and **File** selected, the words `Download 1 item.`, **Format** reading `GenBank`, a **Show GI** box that is not ticked, and a **Create File** button.

25. Click **Create File**.

    **You should see:** a file arrives in your computer's **Downloads** folder. The browser chooses the name (often `sequence.gb`). You will rename it in step 30. To find it, open the browser's download list (press `Ctrl+J` in Chrome) or look in **Downloads**.

26. Click **Send to:** again.
27. Check that **Complete Record** and **File** are still selected.
28. In the **Format** box, choose **FASTA**.

    ![Figure 16: The Send to menu set to FASTA](../images/screenshots/NCBI_13_send_to_file_fasta.png)

    **You should see:** the same pop-up with **Format** now reading `FASTA`.

29. Click **Create File**.

    **You should see:** a second file in your **Downloads** folder (often `sequence.fasta`). To check it, right-click the file, choose **Open with**, then **Notepad**. The very first character should be `>`. Section 1.3.1 shows what to expect.

30. Move both files into your `BIU_Day1` folder and rename them `PZ360985.1.gb` and `PZ360985.1.fasta`.

You can also see the FASTA on screen without downloading anything.

31. Click the **FASTA** link under the record title.

    ![Figure 17: The FASTA view of the record](../images/screenshots/NCBI_14_fasta_view.png)

    **You should see:** the heading **FASTA** at top left and a first line that starts with `>PZ360985.1 Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence`. Below it are lines of capital letters. To go back, click the **GenBank** link under the title.

**Why this matters:** the first word after `>` is the accession number. BLAST in the next lesson will take this whole FASTA text, header line included.

## Troubleshooting: Module 1

| Problem | Likely cause | Fix |
|---|---|---|
| The search returns far too many results, with unrelated items | The database box still says **All Databases**, or you searched without field tags | Set the drop-down to **Nucleotide**. Add `[Organism]` and `[Title]` tags. Check **Search details**. |
| Your counts do not match the manual | The databases grow every day | This is normal. Compare the first few records instead. |
| You typed `and` and it behaved oddly | Operators must be in capitals | Type `AND`, `OR`, `NOT`. |
| The length filter seems to do nothing | The numbers were not applied | Type digits only (no commas or letters), then click **Apply**. Look for the **Filters activated** line. |
| You clicked **Create File** and cannot find the file | It went to your browser's download folder | Open the browser's download list (`Ctrl+J` in Chrome). Check your **Downloads** folder. |
| NCBI shows a picture check before the results | NCBI asks visitors to prove they are people | Complete the check. Your search then carries on. |
| A downloaded file looks wrong, or a tool will not accept it | It was opened and saved in Word, or it is the wrong format | See [section 1.3](1-3-file-formats.md). Download it again and open it in Notepad. |

---

← Previous: [1.1 The database landscape](1-1-database-landscape.md) · Next: [1.3 File formats: what is inside the files you download](1-3-file-formats.md) →
