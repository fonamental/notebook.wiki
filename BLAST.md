### Build a BLAST DB

```
makeblastdb -in 8.37_scaffolds.final.fasta -dbtype nucl -out diplo37
```

### BLAST Taxonomy Annotation (Silva, PR2, Genabank) 
#### If you set outfmt to any option <=4 set both -num_descriptions and -num_alignments to 1, If you set outfmt to any option >4 set -max_target_seqs to 1

```
blastn -task megablast -num_threads 4 -outfmt "6 qseqid qlen length bitscore qcovs evalue pident sseqid" -db DBNAME -max_target_seqs 1 -query QUERY.fasta -out QUERY.out
```
```
blastn -task megablast -num_threads 4 -outfmt "4 qseqid qlen length bitscore qcovs evalue pident sseqid" -db DBNAME -num_descriptions 1 -num_alignments 1 -query QUERY.fasta -out QUERY.out
```

### BLAST short reads recruitment

```
blastn -task megablast -num_threads 4 -outfmt "6 qseqid qlen length bitscore qcovs evalue pident sseqid slen sseq" -db tara.v9.full.otu -perc_identity 97 -query Colp-33_SSU.fasta -out Colp-33_SSU.out
```

### BLAST netagenomes reads recruitment

```
blastn -num_threads 4 -outfmt "6 qseqid qlen qseq length bitscore evalue qcovs pident sseqid" -db diplosags -max_target_seqs 1 -max_hsps 1 -perc_identity 80 -qcov_hsp_perc 80 -query CAM_PROJ_GOS.asm.fa -out GOS8080asm.out
```

### TaxSAGs

```
blastn -task megablast -num_threads 8 -outfmt "6 qseqid sseqid pident length qcovs mismatch qstart qend sstart send evalue bitscore sacc stitle sscinames scomnames sblastnames sskingdoms" -db /scratch/NCBI_NT/nt -max_target_seqs 1 -query contigs.masked_repeatmasker_trnascan_min1kb.fna -out malabis.out
```


Preparar database

makeblastdb -in BioMarKs_V4.fasta -dbtype nucl -out BioMarKs_V4_Blast 

names indexing: –parse_seqids (just in case we want to use blastdbcmd)


Buscar  a la base de dades de BioMarKs:

Excel mode:

blastn -task megablast -evalue 1e-150 -num_threads 4 -db BioMarKs_V4_Blast -perc_identity 99 -max_target_seqs 10000 -outfmt 6 -query ctenophora.fasta -out ctenophora99.out

blastn -task megablast -evalue 1e-100 -num_threads 4 -outfmt "6 qseqid qlen qseq sseqid evalue lenght pident" -db APIrefDB -num_alignments 1 -perc_identity 70 -query ~/Desktop/noreefs/PRJNA216954.fasta -out PRJNA216954.out

Fasta mode:

blastn -task megablast -evalue 1e-150 -num_threads 4 -db BioMarKs_V4_Blast -num_descriptions 1000 -num_alignments 1000 -perc_identity 97 -query porifera.fasta -out eccrinalesv4.out

Buscar a GenBank (local)

Excel mode:

blastn -task megablast -num_threads 4 -db /Users/RamonM/Desktop/GenBank_March12/GenBank_Blast -outfmt 6 -perc_identity 97 -query MAST-Xg.fasta -out MAST-Xg_GBex97.out


-query MAST-Xg.fasta

-out MAST-Xg_Blastv6.out

-db BLAST_BioMarKs_V4/BioMarKs_V4_Blast

-perc_identity 95

-outfmt 6 [sense res= output blast; =6 output llegible en excel, per a identificar úniques]

-best_hit_score_edge 0.4 [cal identificar com funciona]

-max_target_seqs 10000



Per quedar úniques d'una llista en excel:

Data/Advanced Filter/Unique Records Only

Run blastn -help then look for the field called outfmt


*** Formatting options
 -outfmt <String>
   alignment view options:
     0 = pairwise,
     1 = query-anchored showing identities,
     2 = query-anchored no identities,
     3 = flat query-anchored, show identities,
     4 = flat query-anchored, no identities,
     5 = XML Blast output,
     6 = tabular,
     7 = tabular with comment lines,
     8 = Text ASN.1,
     9 = Binary ASN.1,
    10 = Comma-separated values,
    11 = BLAST archive format (ASN.1) 

   Options 6, 7, and 10 can be additionally configured to produce
   a custom format specified by space delimited format specifiers.
   The supported format specifiers are:
           qseqid means Query Seq-id
           qgi means Query GI
             qacc means Query accesion
          qaccver means Query accesion.version
             qlen means Query sequence length
           sseqid means Subject Seq-id
        sallseqid means All subject Seq-id(s), separated by a ';'
              sgi means Subject GI
           sallgi means All subject GIs
             sacc means Subject accession
          saccver means Subject accession.version
          sallacc means All subject accessions
             slen means Subject sequence length
           qstart means Start of alignment in query
             qend means End of alignment in query
           sstart means Start of alignment in subject
             send means End of alignment in subject
             qseq means Aligned part of query sequence
             sseq means Aligned part of subject sequence
           evalue means Expect value
         bitscore means Bit score
            score means Raw score
           length means Alignment length
           pident means Percentage of identical matches
           nident means Number of identical matches
         mismatch means Number of mismatches
         positive means Number of positive-scoring matches
          gapopen means Number of gap openings
             gaps means Total number of gaps
             ppos means Percentage of positive-scoring matches
           frames means Query and subject frames separated by a '/'
           qframe means Query frame
           sframe means Subject frame
             btop means Blast traceback operations (BTOP)
          staxids means Subject Taxonomy ID(s), separated by a ';'
        sscinames means Subject Scientific Name(s), separated by a ';'
        scomnames means Subject Common Name(s), separated by a ';'
       sblastnames means Subject Blast Name(s), separated by a ';'
                (in alphabetical order)
       sskingdoms means Subject Super Kingdom(s), separated by a ';'
                (in alphabetical order) 
           stitle means Subject Title
       salltitles means All Subject Title(s), separated by a '<>'
          sstrand means Subject Strand
            qcovs means Query Coverage Per Subject
          qcovhsp means Query Coverage Per HSP

To clarify "by space delimited format specifiers", it means write it as-outfmt "6 qacc sacc qseq sseq..."




Estratègia BLAST:

#Previs: compte que només ens quedem amb les primeres 10 entrades (Max target sequences)

Per recuperar línies concretes dins d'un fitxer de text (el que obtenim a partir del BLAST).

# Terminal: A partir d'un fitxer descarregat del Blast (Hit table (text)) recuperem la primera entrada de cada blast de seqüència i mostrem només la columna amb el nombre d'accés per poder fer la cerca després del nom associat.

grep '^gi' nomdelfitxer.txt | cut -f8 -d '|' | awk '{if ((FNR % 10 == 0+1)){print $0} }' > nomdelfitxer.txt

# Web: Amb el fitxer d'accession number anem a BATCH ENTREZ per la descàrrega de ls descriptors. Utilitzem el fitxer obtingut per carregar els  codis d'accés als quals ha de fer la cerca.

www.ncbi.nlm.nih.gov/sites/batchentrez

# Web: Descarregar els desciptors de les seqüències amb format fasta

# Terminal: Per llegir el fitxer

more sequence-1.fasta

# Terminal: Per quedar-nos amb només la línia del descriptor.

grep '^>' sequence-1.fasta




blastn -task blastn -query xaf -db /scratch/hii-894-aa/DBS_nr/env_nt -out nt_xaf_0 -outfmt 6 -evalue 10 -max_target_seqs 1 -num_threads 8

## Fragment recruiting

Based on what Rush et al dit at the Sorcerer II paper (add reference here)


blastn -dust "20 64 1" -lcase_masking -num_threads 2 -evalue 1e-4 -outfmt "6 qseqid qlen qseq length bitscore qcovs evalue pident sseqid" -db diplosags -perc_identity 80 -qcov_hsp_perc 100 -query CAM_PROJ_GOS.reads.fa -out GOS80100reads.out
