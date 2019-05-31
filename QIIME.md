#HTES analysis using QIIME

#OTU table basic manipulation pipeline

# 1) Convert .txt OTU table (including taxonomy) to .biom OTU table

biom convert -i NAME.txt -o NAME.biom --to-hdf5 --table-type="OTU table" --process-obs-metadata taxonomy

# 2) Filter OTU table (to keep values bigger than 1, or 1) If you have values below 1 (I mean 0) you’ll have problems plotting your data. Discard all OTUs that are observed fewer than 2 (-n 2) times (i.e., singletons)

filter_otus_from_otu_table.py -i NAME.biom -o NAME_semiclean.biom -n 1

# 3) Filter OTU table to remove samples with no OTUs after the previous step, we can filte also the mapping file.

filter_samples_from_otu_table.py -i NAME_semiclean.biom -o NAME_clean.biom --mapping_fp NAME_map.txt --output_mapping_fp NAME_map_clean.txt -n 1

# 4) Summarize an OTU table by a single column in the mapping file

collapse_samples.py -b NAME_clean.biom -m NAME_map_clean.txt --collapse_fields treatment --output_biom_fp NAME_treatment.biom --output_mapping_fp NAME_map_treatment.txt

# 5) Summarize by taxa and treatment

summarize_taxa.py -L 1,2,3,4,5,6,7 -i NAME_treatment.biom -o tax_mapping_treatment/ -a

# 6) Convert .biom OTU table to .txt OTU table

biom convert -i NAME_treatment.biom -o NAME_treatment.txt --to-tsv --header-key taxonomy


#PROCESSING FASTQ files without metazoans

# 1) Join paired ends

multiple_join_paired_ends.py -i /delCampo18S/ -o /delCampo18Sjoin/

# 2) Quality filtering

multiple_split_libraries_fastq.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/ -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/ --demultiplexing_method sampleid_by_file --include_input_dir_path --remove_filepath_in_name

# 3) Filter sequences smaller then 280bp

awk '!/^>/ { next } { getline seq } length(seq) >= 280 { print $0 "\n" seq }' /Users/fonamental/Desktop/EukaryomeData/EukaryomeData/delCampo18Sjoin/copepods/seqs.fna > /Users/fonamental/Desktop/EukaryomeData/EukaryomeData/delCampo18Sjoin/copepods/seqs280.fna

# 4) Chimera check (vsearch)

vsearch --threads 4 --uchime_ref /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280.fna --chimeras /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_chime.fasta --nonchimeras /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_nochime.fasta --uchimeout /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_chime.txt --db /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/rep_set/rep_set_all/99/99_otus.fasta

# 4) Pick OTUs using swarm

pick_otus.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_nochime.fasta -m swarm -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/ 

# 5) Pick representative sequences

pick_rep_set.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_otus.txt -f /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_nochime.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_rep_set.fasta

# 6) Assign taxonomy

assign_taxonomy.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_rep_set.fasta -t /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/taxonomy/taxonomy_all/99/raw_taxonomy.txt -r /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/rep_set/rep_set_all/99/99_otus.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/

# 7) Make OTU table

make_otu_table.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_otus.txt -t /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_rep_set_tax_assignments.txt -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table.biom

# 8) Filter tripletons per sample

python /Users/fonamental/Downloads/filter_observations_by_sample.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table.biom -n 3 -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip.biom

# 9) Clean previous table for 0

filter_otus_from_otu_table.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip.biom -n 1 -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero.biom

# 10) Filter by taxa -n taxa to exclude

filter_taxa_from_otu_table.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -n Metazoa,Embryophyta

# 11) Convert .biom OTU table to .txt

biom convert -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.txt --to-tsv --header-key taxonomy

# 12) Filter fasta files based on OTU table

filter_fasta.py -f /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_rep_set.fasta -b /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_rep_set_nometaplants.fasta

# 13) Align sequences

align_seqs.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/seqs280_nochime_rep_set_nometaplants.fasta -t /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/core_alignment/core_alignment_SILVA123.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/pynast_alignment/

# 14) Filter alignment

filter_alignment.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/pynast_alignment/seqs280_nochime_rep_set_nometaplants_aligned.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/pynast_alignment/ -s

# 15) Make tree

make_phylogeny.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/pynast_alignment/seqs280_nochime_rep_set_nometaplants_aligned_pfiltered.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/rep_phylo.tre

# 16) Summaryze taxa through plots

summarize_taxa_through_plots.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/taxa_summary/ -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -p /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/parameters.txt

# 17) Make OTU heatmap

make_otu_heatmap.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants_heatmap.pdf -t /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/rep_phylo.tre --absolute_abundance -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -c Condition 

# 18) Make OTU network

make_otu_network.py -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/network

# 19) Summarize OTU table

biom summarize-table -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants_summary.txt

# 20) Alpha rarefaction, rarefy OTU table based on the number of observations per sample that will provide the subsampling value (after -d)

single_rarefaction.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.even8198.biom -d 8198

# 21) Jackknifed Beta diversity

jackknifed_beta_diversity.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/otu_table_notrip_nozero_nometaplants.biom -t /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/rep_phylo.tre -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_swarms/jacknifed_beta -e 8198 --master_tree full



1) Beginning renaming and file preparation

NOTE: all fastq files must be compressed with gzip

For fastq named as:

P10B_S65_L001_R1_001.fastq.gz
P10B_S65_L001_R2_001.fastq.gz

Follwing oneliner puts R1 and R2 files within the same folder. 
IMPORTANT: select characters that define sample name.
In the case above this is "L001" (Anything can be used)
OBS: if there is no expression, one needs to be added to the files.
OBS2: check that all samples names are different after sample-name extraction
```
for i in $(awk -F"_L001" '{print $1}' <(ls *.fastq.gz) | sort | uniq); do mkdir $i; mkdir $i/Raw; mv $i*.fastq.gz $i/Raw/.; done
```
For each sample, there is now a folder containing both R1 & R2

2) ERROR CORRECTION WITH BAYES HAMMER
```
for i in $(ls -d *); do cd $i; python2 `which spades.py` -t 8 --only-error-correction -1 Raw/*_R1_* -2  Raw/*_R2_* -o $i.corrected ;cd ..; done
```
3) Merging pair with pear
```
for i in $(ls -d *); do cd $i; pear -j 24 -n 200  -o $i  -f $i.corrected/corrected/*_R1.* -r $i.corrected/corrected/*_R2.* ;cd ..; done
```

Quality filter, length check (minlength=100bp), convert to FASTA
```
for i in $(ls -d *); do cd $i; $vsearch ---fastq_filter *assembled.fastq --fastq_maxee 0.5 --fastq_minlen 100 --fastaout $i.longname.fna ;cd ..; done
```

1) Join paired ends (QIIME)
```
multiple_join_paired_ends.py -i delCampo18S/ -o delCampo18Sjoin/
```
2) Quality filtering (QIIME)
```
multiple_split_libraries_fastq.py -i delCampo18Sjoin/ -o delCampo18Sjoin/ --demultiplexing_method sampleid_by_file --include_input_dir_path --remove_filepath_in_name
```
3) Filter sequences smaller then 280bp (awk)
```
awk '!/^>/ { next } { getline seq } length(seq) >= 280 { print $0 "\n" seq }' delCampo18Sjoin/seqs.fna > delCampo18Sjoin/seqs280.fna
```

#testing from here


# 4) Dereplication (vsearch)
```
vsearch --threads 8 --derep_full delCampo18Sjoin/seqs280.fna  --output delCampo18Sjoin/seqs280_derep.fna --log=log --sizeout --minuniquesize 2 2>derep_log.txt
```

# 5) Clustering (vsearch)
```
vsearch --threads 8 -cluster_fast delCampo18Sjoin/seqs280_derep.fna -id 0.97 --sizein --sizeout --relabel OTU_ --centroids delCampo18Sjoin/repseqs.fna 2> cluster_log.txt
```

# 6) Chimera check (vsearch)

```
vsearch --threads 8 --uchime_ref delCampo18Sjoin/repseqs.fna  --nonchimeras delCampo18Sjoin/repseqs_nochime.fna --uchimeout delCampo18Sjoin/repseqs_chime.txt --sizein --xsize --chimeras delCampo18Sjoin/repseqs_chime.fna --borderline repseqs_border.fna --db /Users/fonamental/Desktop/Databases/Silva/Silva_128/SILVA_128_QIIME_release/rep_set/rep_set_all/97/97_otus.fasta  2> chimera_log.txt
```

# 7) Get .uc file (vsearch)

```
vsearch --threads 8 -usearch_global delCampo18Sjoin/seqs280.fna -db delCampo18Sjoin/repseqs_nochime.fna -strand plus -id 0.97 -uc delCampo18Sjoin/otu_list.uc --xsize 2> usearch_global_log.txt
```
```
vsearch --threads 8 -usearch_global delCampo18Sjoin/seqs280.fna -db delCampo18Sjoin/repseqs_nochime.fna -strand plus -id 0.97 --biomout delCampo18Sjoin/otu_list.biom 2> usearch_global_log_biom.txt
```
# 8) Get .biom file (biom)
```
biom from-uc -i delCampo18Sjoin/otu_list.uc -o delCampo18Sjoin/otu_table.biom --rep-set-fp delCampo18Sjoin/repseqs_nochime.fna
```

# 9) Assign taxonomy (QIIME)

```
assign_taxonomy.py -i delCampo18Sjoin/repseqs_nochime.fna -t /Users/fonamental/Desktop/Databases/Silva/SILVA_128_QIIME_release/taxonomy/taxonomy_all/99/raw_taxonomy.txt -r /Users/fonamental/Desktop/Databases/Silva/SILVA_128_QIIME_release/rep_set/rep_set_all/99/99_otus.fasta -o delCampo18Sjoin/
```

# 10) Add taxonomy to OTU table (biom)

```
biom add-metadata -i delCampo18Sjoin/otu_table.biom -o delCampo18Sjoin/otu_table_tax.biom --observation-metadata-fp delCampo18Sjoin/repseqs_nochime_tax_assignments.txt --observation-header ID,taxonomy --sc-separated taxonomy
```







# 8) Filter tripletons per sample
```
python /Users/fonamental/Google\ Drive/Recerca/Bioinformatics/Scripts/Python/filter_observations_by_sample.py -i delCampo18Sjoin/repseqs_nochime.biom -n 3 -o delCampo18Sjoin/repseqs_nochime_notrip.biom
```
# 9) Clean previous table for 0
```
filter_otus_from_otu_table.py -i delCampo18Sjoin/repseqs_nochime_notrip.biom -n 1 -o delCampo18Sjoin/picked_otus/repseqs_nochime_notrip_nozero.biom
```


#If something is not here go to ---> http://qiime.org/scripts/

#Keep all sequences that are listed as observations in a biom file.

filter_fasta.py -f NAME.fasta -o biom_filtered_NAME.fasta -b NAME.biom

#Keep all sequences from as fasta file that are listed in a text file.

filter_fasta.py -f inseqs.fasta -o list_filtered_seqs.fasta -s seqs_to_keep.txt

#sort_otu_table.py

sort_otu_table.py -i NAME.biom -o tempfrac_sorted_NAME.biom -m NAME_map.txt -s tempfrac

#Split in a single OTU table into one OTU table per value in a specified field of the mapping file

split_otu_table.py -i NAME.biom -m NAME_Map.txt -f Treatment -o per_study_otu_tables

#Check OTU table

print_biom_table_summary.py -i NAME.biom

per_library_stats.py -i NAME.biom

#Summarize taxa and store results in a new table or appended to an existing mapping file absolute numbers

summarize_taxa.py -i NAME.biom -o tax_mapping/ -m NAME_Map.txt -a

summarize_taxa.py -i NAME_treatment.biom -o tax_mapping/ -a

#Cattegory mapping

summarize_taxa_through_plots.py -i NAME.biom -o wf_taxa_summary -m NAME_map.txt

summarize_taxa_through_plots.py -i NAME.biom -o wf_taxa_summary -m NAME_map.txt -c tempfracox

#Shared OTUs

shared_phylotypes.py -i opisthotus.biom -o shared_opisthotus.txt

#Make OTU Heatmap

make_otu_heatmap_html.py -i NAME.biom -o OTU_Heatmap/

#Make OTU Network

make_otu_network.py -m NAME_map.txt -i NAME.biom -o OTU_Network

#Phylogeny

#Alignment with MUSCLE

align_seqs.py -i NAME.fas -m muscle -o muscle_alignment/

Filter Alignment

filter_alignment.py -i muscle_alignment/seqs_rep_set_aligned.fasta -m lanemask_in_1s_and_0s -o filtered_alignment/

Construct Phylogeny

make_phylogeny.py -i muscle_alignment/NAME_aligned.fasta


Diversity analysis

Compute Alpha Diversity within the Samples and Generate Rarefaction Curves

Create arxiu de parametres a analitzar

echo "alpha_diversity:metrics shannon,PD_whole_tree,chao1,observed_species" > alpha_params.txt

Analisi en si

alpha_rarefaction.py -i NAME.biom -m NAME_map.txt -o wf_arare/ -p alpha_params.txt -t NAME.tre

Compute Beta Diversity and Generate Beta Diversity Plots

beta_diversity_through_plots.py -i NAME.biom -m NAME_map.txt -o wf_bdiv_even146/ -t NAME.tre -e 1

To run the workflow, type the following command, which defines the input OTU table “-i” and tree file “-t” (from pick_de_novo_otus.py), the user-defined mapping file “-m”, the output directory “-o”, and the number of sequences per sample (sequencing depth) as 146

Makes TopiaryExplorer project file

make_tep.py -i NAME.biom -m NAME_Map.txt -t rep_set.tre -o topiary/

Output:

The result of this script is written to a .tep file and a .jnlp file, both with the name supplied by -o, --output_dir

[OPTIONAL]

-p, --prefs_file_fp

Path to prefs file

-w, --web_flag

Web codebase jnlp flag [default: False]

-u, --url

Url path for the tep file. Note: when passing this flag, it will overwrite the supplied OTU table, Mapping and Tree files.

----------------

#Need to be tested:

make_distance_histograms.py -d unweighted_unifrac_dm.txt -m biomarks_map.txt --fields template -o example1

make_distance_boxplots.py -d unweighted_unifrac_dm.txt -m biomarks_map.txt --fields samplingsite -o example2

jackknifed_beta_diversity.py -i metamarks.biom -t metamarks.tre -m biomarks_map.txt -o wf_jack -e 110

