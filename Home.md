Welcome to the test wiki!

```blastp -query OE_Trans_protein.fa -db OE_Trans_protein.fa -out OE_blastp.tsv -evalue 1e-5 -outfmt 6 ```

```./MCScanX ../../ncbi-blast+/OE
Reading BLAST file and pre-processing
Generating BLAST list
1092149 matches imported (5238787 discarded)
276 pairwise comparisons
24339 alignments generated
Pairwise collinear blocks written to ../../ncbi-blast+/OE.collinearity [114.045 seconds elapsed]
Tandem pairs written to ../../ncbi-blast+/OE.tandem
Writing multiple syntenic blocks to HTML files
OE1.html
OE10.html
OE11.html
OE12.html
OE13.html
OE14.html
OE15.html
OE16.html
OE17.html
OE18.html
OE19.html
OE2.html
OE20.html
OE21.html
OE22.html
OE23.html
OE3.html
OE4.html
OE5.html
OE6.html
OE7.html
OE8.html
OE9.html
Done! [13.660 seconds elapsed]
```
```java circle_plotter -g ../../../ncbi-blast+/OE.gff -s ../../../ncbi-blast+/OE.collinearity -c circle_OE.ctl -o ../../../ncbi-blast+/circle.png```

Download the Genome from;

( I name it CS_PSU) John sequence: https://www.ncbi.nlm.nih.gov/genome/14087?genome_assembly_id=48335 

( I name it CS_AAC) Kagale sequence: https://www.ncbi.nlm.nih.gov/genome/14087?genome_assembly_id=58789

```/staton/software/ncbi-blast-2.7.1+/bin/makeblastdb -in CS_PSU_protein.faa -input_type fasta -dbtype prot -parse_seqids```

```/staton/software/ncbi-blast-2.7.1+/bin/makeblastdb -in CS_AAC_protein.faa -input_type fasta -dbtype prot -parse_seqids```

### MCScanx

blast_AAC_VS_AAC.tsv

```/staton/software/ncbi-blast-2.7.1+/bin/blastp -query CS_AAC_protein.faa -db CS_AAC_protein.faa -out blast_AAC_VS_AAC.tsv -evalue 1e-5 -outfmt 6 ```

blast_AAC_VS_PSU.tsv

```/staton/software/ncbi-blast-2.7.1+/bin/blastp -query CS_AAC_protein.faa -db CS_PSU_protein.faa -out blast_AAC_VS_PSU.tsv -evalue 1e-5 -outfmt 6 ```

blast_PSU_VS_PSU.tsv

```/staton/software/ncbi-blast-2.7.1+/bin/blastp -query CS_PSU_protein.faa -db CS_PSU_protein.faa -out blast_PSU_VS_PSU.tsv -evalue 1e-5 -outfmt 6 ```

blast_PSU_VS_AAC.tsv

``` /staton/software/ncbi-blast-2.7.1+/bin/blastp -query CS_PSU_protein.faa -db CS_AAC_protein.faa -out blast_PSU_VS_AAC.tsv -evalue 1e-5 -outfmt 6 ```

### Concatenate the .gff and .tsv files

```cat blast_AAC_VS_AAC_protein.tsv blast_AAC_VS_PSU_protein.tsv blast_PSU_VS_PSU_protein.tsv blast_PSU_VS_AAC_protein.tsv > mcscanX_in_AACvPSU.blast```

```cat CS_PSU.gff CS_AAC.gff > mcscanX_in.gff```

### Run the MCScanX

You need to be in the ```/staton/software/MCScanX/``` dir to run the MCScanx

```./MCScanX /staton/projects/aelshaar/ComparativeGenomics/Camelina/MCscanX/mcscanX_in_FPvMG```

make sure that it generate two file ```.collinearity``` and ```.html```
