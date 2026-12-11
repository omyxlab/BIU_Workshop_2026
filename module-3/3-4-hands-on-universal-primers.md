← [Module 3 overview](README.md) · [Workbook home](../README.md)

# 3.4 Hands-on: designing primers across strains with Primer Digital's Universal Primer Design tool

*Hands-on.*

The tool on this page is titled **Universal PCR (uPCR): Consensus Primer Design**. You paste several sequences. It lines them up (a **multiple sequence alignment**), finds the stretches that are the same in all of them, and designs primers there. No login is needed.

1. Go to `https://primerdigital.com/tools/upcr.html`.

    ![Figure 49: The uPCR page](../images/screenshots/PRIMER_11_upcr_home.png)

    **You should see:** a page headed **Universal PCR (uPCR) — Consensus Primer Design** with a **Read Instructions** button at the top right. A boxed note explains: the tool "performs a multiple sequence alignment, derives a per-column conservation profile, and designs universal primers anchored on conserved regions", and "every primer's 3′-end is guaranteed conserved across all sequences". Below are an **Upload FASTA** button, four tabs (**Input Sequences**, **Alignment & Conservation**, **Universal Primers**, **Primer Pairs**), a box with grey example text starting `>var1`, and three buttons: **Design Universal Primers**, **Load Example** and **Clear All**. The page follows your browser's light or dark setting, so yours may look different from the figure.

    The page says it needs "plain FASTA or multi-FASTA, ≥2 DNA sequences".

2. Click inside the large text box under the **Input Sequences** tab.
3. Open `acmv_six.fasta` in Notepad, press `Ctrl+A` then `Ctrl+C`, and paste (`Ctrl+V`) into the box.

    ![Figure 50: Six DNA-A sequences pasted in](../images/screenshots/PRIMER_12_upcr_input_loaded.png)

    **You should see:** the first sequence starting `>PZ360985.1 Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence`. The first tab now reads **Input Sequences 6 : 16761 nt (45.4%CG)**. That means 6 sequences, 16,761 bases in total, 45.4% G and C.

    **Check the tab label.** If the first number is not `6`, a sequence was lost or two were joined. Check that each one has its own `>` header on its own line. You can also use **Upload FASTA** to load your `acmv_six.fasta` file. We tested this, and it loads the sequences in the same way.

4. Scroll down to **Universal Primer Options**.

    ![Figure 51: The Universal Primer Options](../images/screenshots/PRIMER_13_upcr_options.png)

    **You should see:** the options below, all at their default values.

| Option | Default | What it controls |
|---|---|---|
| **Length range (nt)** | `18`–`22` | the size of each primer |
| **Tm range (°C)** | `58`–`62` | allowed melting temperature |
| **Product size (bp)** | `100`–`500` | allowed amplicon size |
| **Conserved 3′-window (nt)** | `12` | the last 12 bases at the 3′ end of each primer must be identical in every input sequence. This is the minimum guarantee for every primer the tool reports. |
| **Min. linguistic complexity (%)** | `70` | rejects repetitive primers such as `AAAAAAAA` |
| **Max. pair Tm difference (°C)** | `3` | how far apart a pair's Tm values may be |
| **Gap open penalty** / **Gap extend penalty** | `-10` / `-1` | alignment settings for gaps |
| **Max forward sets to report** | `50` | how many forward primer sets to show |
| **Allow degenerate 5′-end** | off | when on, variable columns become IUPAC letters at the primer's 5′ end, and the 3′ end stays fully conserved |
| **Report overlapping primers** | off | when off, only the best primer in each region is kept |
| **Auto-correct sequence orientation (reverse-complement) before alignment** | on | flips any sequence that was entered backwards |

> **Note the difference from Primer-BLAST.** We asked Primer-BLAST for 400–800 bp. This tool's default is `100`–`500`. So the two tools will not give the same sized products. Leave the defaults for now.

5. Click **Design Universal Primers**.

    ![Figure 52: The Primer Pairs tab, which opens after the run](../images/screenshots/PRIMER_16_upcr_primer_pairs.png)

    **You should see:** the page jumps by itself to the **Primer Pairs** tab. It lists each forward primer followed by reverse primers that can pair with it. The columns are **PrimerID**, **Sequence(5′-3′)**, **Length(nt)**, **Tm(°C)**, **CG(%)**, **LC(%)**, **RY(%)**, **Product(bp)** and a second **Tm(°C)**.

**How to read the Primer Pairs tab.**

- The first block starts with `F_330-348` (`ttatgtcgaagcgaccagg`, 19 nt, Tm 61.1). The lines below it are reverse primers that fit with it.
- `F_330-348` with `R_547-568` gives a product of `236-239` bp. With `R_783-804` it gives `472-475` bp. With `R_811-832` it gives `500-503` bp.
- **PrimerID names:** `F_330-348` means a forward primer covering alignment columns 330 to 348. These are columns of the *alignment*, not positions in `PZ360985.1`. The alignment is 2,825 columns long and the record is 2,784 bases, because gaps were inserted. So you **cannot** compare these numbers with Primer-BLAST's `2054`–`2073`.
- **Product as a range** (such as `236-239`) happens because the sequences differ slightly in length between the two primers. A pair is kept when its range reaches into your **Product size** window, so a product can lie just outside it.
- **The two Tm columns.** The first **Tm(°C)** is the primer's melting temperature, worked out on the majority-base sequence. The last **Tm(°C)**, with values such as `87.3`, is far higher than a primer Tm of 58–62 °C because it is the melting temperature of the whole product (the amplicon). According to the tool's own help it is not an annealing temperature to set on your thermal cycler. Use the first Tm column for the primers.

6. Click the **Alignment & Conservation** tab.

    ![Figure 53: The Alignment & Conservation tab](../images/screenshots/PRIMER_14_upcr_alignment_conservation.png)

    **You should see:** a text report headed `=== Universal primer design on MSA ===`. It lists **Sequences** `6`, **Alignment length** `2825`, **Conserved columns** `1987 (70.3%)`, **Conserved blocks** `456`, **Longest block (nt)** `61`, **Forward candidates** `12`, **Reverse candidates** `11`, **Forward primer sets** `11` and **Universal pairs** `20`. Under that is a list of **Conserved blocks** with **Start**, **End**, **Length** and **Consensus** columns, for example `27  29  3  GGT`.

    **Why this matters:** 70.3% of columns are conserved, which sounds high. But they are spread over 456 short blocks. On average a block is only about 4 bases long (1,987 ÷ 456). The longest is 61. A primer needs about 18 to 22 bases, with a conserved 3′ end. So only some blocks can hold a primer. That is why the tool found 20 pairs and not hundreds. Here you see the trade-off from 3.3 at work. The six sequences include distant relatives at about 78% identity.

7. Click the **Universal Primers** tab.

    ![Figure 54: The Universal Primers tab](../images/screenshots/PRIMER_15_upcr_universal_primers.png)

    **You should see:** a table of forward (`F_`) and reverse (`R_`) primers, with the columns **PrimerID**, **Sequence(5′-3′)**, **Length(nt)**, **Tm(°C)**, **CG(%)**, **LC(%)**, **RY(%)**, **3′-conserved** and **Degenerate**. Every row reads `yes` under **3′-conserved** and `no` under **Degenerate**. Above the table are **Copy** and **Download TSV** buttons.

    **LC(%)** is the linguistic complexity score: how varied the primer's letters are. **RY(%)** (called YR% in the tool's help) measures purine–pyrimidine complexity: how well the primer mixes the purines (A, G) with the pyrimidines (C, T). For both columns, higher is better. **Degenerate** reads `no` throughout because **Allow degenerate 5′-end** was off. To see degenerate primers, tick it and run again. We did not run it with the box ticked, so your list will look different.

8. Click the **Primer Pairs** tab again, and look at Figure 52.

**Choosing a pair.**

- Look for a forward and a reverse primer whose Tm values are within 3 °C, and with a product size that suits a gel.
- For example, `F_330-348` (Tm 61.1) with `R_783-804` (Tm 61.8) gives a `472-475` bp product. The primers differ by 0.7 °C.
- The tool designs from the sequences you give it. It has **no** database or BLAST step, and its own help says to check candidate primers by in silico PCR against your real templates before you order them. Primer-BLAST is the tool that does that.

## Troubleshooting: Module 3 (uPCR)

| Problem | Likely cause | Fix |
|---|---|---|
| The tab does not read `6 : …` | A sequence was lost or two were merged | Check each sequence has its own `>` header on its own line. |
| You get no pairs, or very few | The sequences are too different, or the settings are too strict | The output box says that no universal primer pairs were found in the requested product-size window. Remove the most distant sequence, widen **Product size** or the **Tm range**, lower the **Conserved 3′-window**, or tick **Allow degenerate 5′-end**. |
| The results look odd | Mixed segments, or partial and complete sequences | Check all sequences are DNA-A, complete, and of similar length. |
| You pasted from the GenBank view and got errors | The GenBank text has numbers and spaces | Use the FASTA view or a FASTA download (see 1.2.7). |
| The page asks for at least two sequences | Only one sequence was pasted | Paste at least two. |

---

← Previous: [3.3 Concept bridge: why conserved-region, universal and degenerate primers matter](3-3-concept-bridge.md) · Next: [3.5 Wrap-up: comparing the two tools](3-5-wrap-up.md) →
