# Database Search and Annotation

## Project Objective
To search a public protein database using a query sequence and interpret the resulting protein matches using BLASTP.

## Query Sequence Details
- Protein: DNA recombination/repair protein RecA
- Organism: Escherichia coli K-12 MG1655
- Accession ID: NP_417179.1
- Sequence length: 353 amino acids

## Database and Search Parameters
- Database: NCBI Non-redundant Protein Database (nr)
- Tool: NCBI BLAST
- Algorithm: BLASTP
- Query type: Protein sequence

## Results
The BLASTP search identified multiple significant protein matches.

The top matches showed:
- Up to 100% sequence identity
- 100% query coverage
- E-value of 0.0

These results indicate strong similarity between the query protein and the identified sequences.

## Biological Interpretation
RecA is involved in bacterial DNA repair and homologous recombination. It also participates in the bacterial SOS response to DNA damage.

The high sequence similarity of the identified proteins supports their relationship to RecA and recombination-related functions.

## Project Files
1. query.fasta – Original query protein sequence.
2. blast_results.csv – Downloaded BLAST hit table.
3. blast_results.txt – BLAST search output.
4. search_parameters.txt – Recorded search settings.
5. annotation_table.csv – Annotation of selected BLAST hits.
6. biological_interpretation.txt – Biological interpretation of results.

## Conclusion
The project demonstrates how public protein databases can be searched using BLASTP and how sequence similarity results can be interpreted biologically.