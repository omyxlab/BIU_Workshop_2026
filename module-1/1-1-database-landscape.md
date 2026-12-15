← [Module 1 overview](README.md) · [Workbook home](../README.md)

# 1.1 The database landscape

https://youtu.be/K-vq8HqgaOg

## Words to know first

- **Database:** an organised collection of information that you can search.
- **Record:** one entry in a database, for example one sequence with its description.
- **Nucleotide sequence:** a string of the letters A, C, G and T (and U in RNA). These are the building blocks of DNA and RNA.
- **Protein sequence:** a string of amino-acid letters, such as `MWDPLV…`.
- **Accession number:** the permanent ID of a record, for example `PZ360985`. A **version** is added after a dot, for example `PZ360985.1`. If the sequence is ever corrected, the version becomes `.2`.
- **Annotation:** notes added to a sequence that say what is where, such as "a gene starts here".

## Which database for which job?

| | **NCBI** (GenBank, RefSeq, Entrez) | **Ensembl** | **UniProt** |
|---|---|---|---|
| **Run by** | National Center for Biotechnology Information, USA | EMBL-EBI and the Wellcome Sanger Institute | The UniProt Consortium |
| **What it holds** | **GenBank:** every public sequence that researchers have submitted. It is an archive, so it can hold duplicates and errors. **RefSeq:** a smaller, checked set of reference sequences. **Entrez:** the search system that connects NCBI's databases (Nucleotide, Protein, Gene, Taxonomy, PubMed and more). | Annotated genomes: genes, transcripts, variants, and comparisons between species. Its focus is eukaryotes such as animals, plants and fungi. | Protein sequences with information on function, structure and domains. **Swiss-Prot** entries are checked by experts. **TrEMBL** entries are computer-generated. |
| **Use it when** | You have a sequence (for example a virus from a field sample) and want to find, compare or download similar ones. | You want a gene in its genome setting, such as where it sits on a chromosome and what its neighbours are. | You want to know what a protein does. |
| **Take care** | Anyone can submit to GenBank, so quality varies. Use RefSeq when you need a trusted reference. | It is not the place to look for plant-virus sequences. | It holds proteins, not whole genomes. |

![Diagram 2: Where the main sequence and protein databases fit](../images/diagrams/C02_database_landscape.png)

**Quick guide:**

- "I sequenced a virus and want to find its relatives." → **NCBI GenBank**
- "I need the one trusted reference genome." → **NCBI RefSeq** (accessions often start with `NC_`)
- "I want to see a rice gene on its chromosome." → **Ensembl**
- "What does this protein do?" → **UniProt**

In this lesson and the next two we use **NCBI**, because it holds the virus sequences we need.

---

Next: [1.2 Hands-on: searching NCBI step by step](1-2-hands-on-ncbi-search.md) →
