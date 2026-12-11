← [Module 1 overview](README.md) · [Workbook home](../README.md)

# 1.3 File formats: what is inside the files you download

*Reading. No new clicks.*

In 1.2.7 you downloaded a GenBank file and a FASTA file. This section shows what is inside them, so you can check your own files and fix problems quickly. The examples are real: they come from the record `PZ360985.1`.

**Three ideas first.**

- **A sequence file is plain text.** It holds letters and a few symbols and nothing else. Open it in **Notepad**. Do not open it in Word and save it there. Word adds hidden formatting that sequence tools cannot read.
- **The ending of a file name** (`.fasta`, `.gb`, `.txt`) is only a label. What matters is what is inside.
- **Different tools want different formats.** BLAST and the uPCR tool want FASTA. GenBank is for reading and keeping.

## 1.3.1 FASTA

A FASTA file is the simplest sequence format. Each sequence has **one header line**, then **the sequence**.

Here are the first lines of the FASTA file for `PZ360985.1`. The real file continues for about 40 lines.

```
>PZ360985.1 Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence
TAATATTACCGGTTGGCCCCGCCCCCCCTTTAAACGTGGTCCCCGCGCACTACTTATGTCGGCCAATCAT
GCGGTAGCGTTAAAGGTTATTTATTAGTGGTGGACCACTATATACTTACAGACGAAGTTGTTGCCAGTGC
GCAATGTGGGATCCACTGGTGAATGAGTTTCCAGACTCGGTGCATGGGCTTAGGTGTATGCTTGCAATTA
```

![Diagram 6: The parts of a FASTA file](../images/diagrams/C06_fasta_anatomy.png)

| Part | What it is | Rules |
|---|---|---|
| **Header line** | the first line. It starts with `>`. | One header per sequence. The `>` must be the very first character on the line. |
| **Identifier** | the first word after `>`. Here it is `PZ360985.1`. | Tools and results use it to name the sequence. Keep the accession **with its version**. No spaces inside it. |
| **Description** | the rest of the header line. | Free text. It is only for people. |
| **Sequence lines** | the letters below the header | Letters only: no numbers, no spaces. Capital or lower case both work. The line length does not matter. NCBI breaks lines at 70 letters. |

**A multi-FASTA file** holds many sequences in one file. Each new `>` header line starts a new sequence. The files you will make for the next lessons, `acmv_homologs.fasta` and `acmv_six.fasta`, are multi-FASTA files. The dots below stand for lines left out. They are not in a real file.

```
>PZ360985.1 Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A, complete sequence
TAATATTACCGGTTGGCCCCGCCCCCCCTTTAAACGTGGTCCCCGCGCACTACTTATGTCGGCCAATCAT
... (the rest of the first sequence) ...
>MN809986.1 Begomovirus manihotis isolate NG-002 segment DNA-A, complete sequence
... (the sequence of MN809986.1) ...
```

**Protein FASTA.** Proteins use the same layout, with amino-acid letters. This is the AV2 protein from the `/translation` you read in 1.2.5. The header is one we wrote ourselves, so it is not an official NCBI header.

```
>YFZ32197.1 pre-coat protein (AV2 of PZ360985.1)
MWDPLVNEFPDSVHGLRCMLAIKYLQALEDTYEPSTLGHDLVRDLVSVIRARNYVEATRR
YHHFHARLQGSSKAELRQPIQEPCYCPHCPRHKSKTGLDEQAHVQKAHDVQDV
```

**Letters other than A, C, G and T.** A sequence may contain `N` (any base) or other letters such as `R` (A or G). They are the IUPAC codes in 3.3.

## 1.3.2 GenBank (the full record)

A GenBank file is the record you read on screen in 1.2.4 to 1.2.6, saved as text. Below are the first and last parts of the real file. Lines marked with dots are left out to keep it short.

```
LOCUS       PZ360985                2784 bp    DNA     linear   VRL 29-JUL-2026
DEFINITION  Begomovirus manihotis isolate NRCRI_2022_R141A segment DNA A,
            complete sequence.
ACCESSION   PZ360985
VERSION     PZ360985.1
KEYWORDS    .
SOURCE      Begomovirus manihotis
  ORGANISM  Begomovirus manihotis
            Viruses; Floreoviria; Shotokuvirae; Cressdnaviricota;
            Repensiviricetes; Geplafuvirales; Geminiviridae; Begomovirus.
REFERENCE   1  (bases 1 to 2784)
  AUTHORS   Nkere,C., Mohammed,I.U., Onile-Ere,O.A., Pita,J. and Eni,A.O.
  TITLE     Diversity of begomoviruses infecting cassava in Nigeria
  JOURNAL   Unpublished
REFERENCE   2  (bases 1 to 2784)
            ... (Reference 2 and the COMMENT are left out here) ...
FEATURES             Location/Qualifiers
     source          1..2784
                     /organism="Begomovirus manihotis"
                     /mol_type="genomic DNA"
                     /isolate="NRCRI_2022_R141A"
                     /host="Manihot esculenta"
                     /db_xref="taxon:10817"
                     /segment="DNA A"
                     /geo_loc_name="Nigeria: Edo"
                     /lat_lon="6.4079 N 6.3606 E"
                     /collection_date="2022"
                     /collected_by="Chukwuemeka Nkere"
     gene            144..485
                     /gene="AV2"
     CDS             144..485
                     /gene="AV2"
                     /codon_start=1
                     /product="pre-coat protein"
                     /protein_id="YFZ32197.1"
                     /translation="MWDPLVNEFPDSVHGLRCMLAIKYLQALEDTYEPSTLGHDLVRD
                     LVSVIRARNYVEATRRYHHFHARLQGSSKAELRQPIQEPCYCPHCPRHKSKTGLDEQA
                     HVQKAHDVQDV"
     ...         ... (the other five genes follow, each as a gene and a CDS) ...
ORIGIN      
        1 taatattacc ggttggcccc gccccccctt taaacgtggt ccccgcgcac tacttatgtc
       61 ggccaatcat gcggtagcgt taaaggttat ttattagtgg tggaccacta tatacttaca
      121 gacgaagttg ttgccagtgc gcaatgtggg atccactggt gaatgagttt ccagactcgg
        ...
//
```

![Diagram 7: The sections of a GenBank file](../images/diagrams/C07_genbank_anatomy.png)

How to read the file:

- **Each section starts with a capital-letter heading at the left margin**: `LOCUS`, `DEFINITION`, `ACCESSION`, `VERSION`, `SOURCE`, `REFERENCE`, `COMMENT`, `FEATURES`, `ORIGIN`. Details are in the table in 1.2.4.
- **Indented lines belong to the heading above them.** Under `FEATURES`, each feature has a key, a location and qualifiers (1.2.5).
- **`ORIGIN` holds the sequence.** Each line starts with the position of its first base (`1`, `61`, `121`…), then six groups of ten letters, so a line holds 60 bases. The letters are lower case.
- **`//` on a line of its own marks the end of the record.** A file with several records has one `//` after each.

## 1.3.3 FASTA or GenBank: which one do I use?

| | **FASTA** | **GenBank** |
|---|---|---|
| **What it holds** | a header line and the sequence | the full record: description, source, references, features, sequence |
| **Size for `PZ360985.1`** | about 3 KB | about 9 KB |
| **Paste it into BLAST** | yes | no (give BLAST the accession or the FASTA) |
| **Paste it into the uPCR tool** | yes | no. It gives errors. |
| **Best for** | feeding tools | reading, and keeping the map of genes |
| **Keep it?** | yes | yes. Keep both for every sequence you use. |

## 1.3.4 Other formats you will meet

| Format | What it looks like | Where you meet it |
|---|---|---|
| **FASTQ** | four lines per read: a name starting with `@`, the bases, a `+` line, and one quality symbol per base | the raw reads from a sequencer. The `PZ360985.1` record says its DNA was read on a Nanopore machine and assembled with a program called Flye. The machine's raw output is FASTQ. |
| **CSV and TSV tables** | rows of values separated by commas (CSV) or tabs (TSV) | BLAST's **Hit Table (CSV)** and **Descriptions Table (CSV)**, and the uPCR **Download TSV** button. Open them in Excel. |
| **Aligned FASTA** | FASTA where gaps are written as `-`, so every sequence has the same length | BLAST's **FASTA (aligned sequences)** download |
| **XML and ASN.1** | structured text made for computer programs | BLAST's **XML** and **ASN.1** downloads. You do not read these by hand. |

A FASTQ read looks like this. The read is invented, to show the layout.

```
@read_001 invented example
TAATATTACCGGTTGGCCCC
+
IIIIIIIIIIHHHHHGGGGG
```

The fourth line has one symbol for each base. It says how sure the machine was. `I` means very sure, and `H` and `G` are slightly less sure.

## 1.3.5 Check your file before you use it

- [ ] It opens in Notepad as plain text, not as a Word page.
- [ ] A FASTA file starts with `>` as its very first character.
- [ ] There is one `>` line for each sequence.
- [ ] The sequence lines have letters only. A number or space at the start of a line means you copied from the GenBank `ORIGIN` by mistake.
- [ ] There are no blank lines in the middle of a sequence.
- [ ] The identifier keeps its version, such as `PZ360985.1`.
- [ ] The file name has no spaces.

**Check yourself (answers below).**

1. What is the first character of a FASTA file? 2. How can you tell where one sequence ends and the next begins in a multi-FASTA file? 3. Why can you not paste a GenBank file into the uPCR tool?

*Answers: 1. `>`. 2. The next `>` header line starts a new sequence. 3. A GenBank file holds headings, numbers and spaces, and the tool expects FASTA.*

---

← Previous: [1.2 Hands-on: searching NCBI step by step](1-2-hands-on-ncbi-search.md) · Next: [1.4 Homework: pick and download a sequence for the next lesson](1-4-homework.md) →
