[Workbook home](README.md)

# Glossary

**Accession number:** the permanent ID of a database record, such as `PZ360985`.

**Algorithm:** a step-by-step method that a computer follows.

**Alignment:** two or more sequences lined up so that matching positions sit above each other.

**Amplicon:** the piece of DNA copied by PCR, between and including the two primers.

**Annealing:** the step in PCR where primers stick to the template.

**Annotation:** notes added to a sequence saying what is where.

**Assembly:** joining many short sequencing reads into one long sequence.

**Begomovirus:** a group of plant viruses with small circular DNA genomes, spread by whiteflies. ACMV is one.

**Bit score:** a score for an alignment that can be compared between searches. Higher is better.

**BLAST:** Basic Local Alignment Search Tool. It finds sequences similar to yours in a database.

**blastn / blastp / blastx / tblastn / tblastx:** the BLAST programs. They differ in whether query and database are nucleotide or protein, and whether translation is used.

**Boolean operator:** `AND`, `OR` or `NOT`, used to combine search terms.

**CDS (coding sequence):** the stretch of a gene that is read to make a protein.

**Codon:** three bases that stand for one amino acid.

**Complement:** the opposite strand of DNA. `complement(…)` in a location means a feature is on that strand.

**Conserved region:** a stretch of sequence that is the same in all the sequences compared.

**Consensus:** the "majority vote" sequence of an alignment.

**core_nt:** NCBI's default nucleotide database for BLAST.

**Degenerate primer:** a mix of primers that differ at a few positions, written with IUPAC codes.

**DNA-A:** the piece of a cassava begomovirus genome that carries the genes for copying and for the coat protein.

**E value (Expect value):** the number of hits as good as this one you would expect by chance. Smaller is better.

**Ensembl:** a genome database with gene models, mainly for animals, plants and other eukaryotes.

**Entrez:** NCBI's system for searching its connected databases.

**Entrez Query:** a field-tag search typed into BLAST's **Entrez Query** box to limit a search.

**FASTA:** a simple sequence format: one `>` header line, then the sequence.

**FASTQ:** a format for raw sequencing reads: a name, the bases, and one quality symbol for each base.

**Feature:** one annotated item in a GenBank record, with a key, a location and qualifiers.

**Field tag:** a label such as `[Organism]` that tells NCBI which part of the record to search.

**Filter:** a click-to-use limit on search results.

**Forward primer:** the primer that sticks at the start of the target on the plus strand.

**Gap:** a place in an alignment where one sequence has a base that the other lacks.

**GC%:** the share of bases in a sequence that are G or C.

**Gene:** a stretch of DNA that carries the instructions for a product, usually a protein.

**GenBank:** NCBI's archive of all publicly submitted sequences. Also a record format.

**Hairpin:** a strand that folds back and pairs with itself.

**Header line:** the first line of a FASTA sequence. It starts with `>`, then the identifier and a description.

**Hit:** a database sequence that BLAST reports as similar to your query.

**Homolog:** a sequence related to another through shared ancestry, such as a gene in two species or two strains.

**Isolate:** one particular sample of an organism, named by the person who collected it.

**IUPAC code:** one letter for an ambiguous base, such as `R` for A or G.

**Local alignment:** an alignment of the best matching stretches only, not of whole sequences.

**Megablast:** the BLAST setting for finding very similar nucleotide sequences. It is fast.

**MSA (multiple sequence alignment):** an alignment of three or more sequences.

**Multi-FASTA:** a FASTA file that holds more than one sequence. Each `>` header line starts a new sequence.

**Nanopore:** a sequencing technology that reads DNA as it passes through a tiny pore.

**Nucleotide:** one DNA or RNA building block (A, C, G, T or U).

**Organism:** the species or group a sequence comes from.

**Percent identity (Per. Ident):** the share of aligned positions where both sequences have the same letter.

**Plain text:** a file that holds only letters and symbols, with no formatting. FASTA and GenBank files are plain text.

**Primer:** a short single-stranded DNA piece that starts copying in PCR.

**Primer dimer:** two primers sticking to each other instead of to the template.

**Primer-BLAST:** NCBI's tool that designs primers (with Primer3) and checks their specificity (with BLAST).

**Qualifier:** a detail line under a feature in a GenBank record, starting with `/`.

**Query:** the sequence you give to BLAST.

**Query cover:** the share of your query that is part of an alignment.

**RefSeq:** NCBI's checked set of reference sequences.

**Reverse primer:** the primer that sticks at the far end of the target, on the opposite strand.

**RID (Request ID):** the ticket number for a BLAST job. It lets you retrieve results for about 24 hours.

**Segment:** one of the separate pieces of a genome that has more than one piece.

**Specificity:** whether primers copy only the intended target.

**Strain:** a named variant within a species.

**Subject:** a database sequence that your query is compared to.

**Taxonomy ID (taxid):** a number that identifies an organism group in NCBI Taxonomy, such as `10817` for *Begomovirus manihotis*.

**Tm (melting temperature):** the temperature at which half of the primers are stuck to the template.

**UniProt:** a protein database with information on function.

**Universal primer:** a primer pair designed in conserved regions so it works on all the sequences in a group.

**Version:** the number after the dot in an accession, such as `.1`. It changes if the sequence is changed.

**Word size:** the length of the exact-match "words" BLAST starts from.

---

[← Workbook home](README.md)
