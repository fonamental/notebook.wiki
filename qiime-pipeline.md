# Pipelines

Pipelines and workflows to develope different bioinfomatic anlysisis taks.

#PROCESSING FASTQ files without metazoans

# 1) Join paired ends

multiple_join_paired_ends.py -i /delCampo18S/ -o /delCampo18Sjoin/

# 2) Quality filtering

multiple_split_libraries_fastq.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/ -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/ --demultiplexing_method sampleid_by_file --include_input_dir_path --remove_filepath_in_name

# 3) Filter sequences smaller then 280bp

awk '!/^>/ { next } { getline seq } length(seq) >= 280 { print $0 "\n" seq }' /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs.fna > /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280.fna

# 4) Chimera check (vsearch)

vsearch --threads 4 --uchime_ref /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280.fna --chimeras /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_chime.fasta --nonchimeras /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_nochime.fasta --uchimeout /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_chime.txt --db /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/rep_set/rep_set_all/99/99_otus.fasta

# 4) Pick OTUs (uclust)

pick_otus.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_nochime.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/ 

# 5) Pick representative sequences

pick_rep_set.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_otus.txt -f /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/seqs280_nochime.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_rep_set.fasta

# 6) Assign taxonomy

assign_taxonomy.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_rep_set.fasta -t /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/taxonomy/taxonomy_all/99/raw_taxonomy.txt -r /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/rep_set/rep_set_all/99/99_otus.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/

# 7) Make OTU table

make_otu_table.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_otus.txt -t /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_rep_set_tax_assignments.txt -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table.biom

# 8) Filter tripletons per sample

python /Users/fonamental/Downloads/filter_observations_by_sample.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table.biom -n 3 -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip.biom

# 9) Clean previous table for 0

filter_otus_from_otu_table.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip.biom -n 1 -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero.biom

# 10) Filter by taxa -n taxa to exclude

filter_taxa_from_otu_table.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -n Metazoa,Embryophyta

# 11) Convert .biom OTU table to .txt

biom convert -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.txt --to-tsv --header-key taxonomy

# 12) Filter fasta files based on OTU table

filter_fasta.py -f /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_rep_set.fasta -b /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_rep_set_nometaplants.fasta

# 13) Align sequences

align_seqs.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/seqs280_nochime_rep_set_nometaplants.fasta -t /Users/fonamental/Desktop/Databases/SILVA123_QIIME_release/core_alignment/core_alignment_SILVA123.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/pynast_alignment/

# 14) Filter alignment

filter_alignment.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/pynast_alignment/seqs280_nochime_rep_set_nometaplants_aligned.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/pynast_alignment/ -s

# 15) Make tree

make_phylogeny.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/pynast_alignment/seqs280_nochime_rep_set_nometaplants_aligned_pfiltered.fasta -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/rep_phylo.tre

# 16) Summaryze taxa through plots

summarize_taxa_through_plots.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/taxa_summary/ -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -p /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/parameters.txt

# 17) Make OTU heatmap

make_otu_heatmap.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants_heatmap.pdf -t /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/rep_phylo.tre --absolute_abundance -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -c Condition 

# 18) Make OTU network

make_otu_network.py -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/network

# 19) Summarize OTU table

biom summarize-table -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants_summary.txt

# 20) Alpha rarefaction, rarefy OTU table based on the number of observations per sample that will provide the subsampling value (after -d)

single_rarefaction.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.even8198.biom -d 8198

# 21) Jackknifed Beta diversity

jackknifed_beta_diversity.py -i /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/otu_table_notrip_nozero_nometaplants.biom -t /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/rep_phylo.tre -m /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/map.txt -o /Users/fonamental/Desktop/EukaryomeData/delCampo18Sjoin/copepods/picked_otus/jacknifed_beta -e 8198 --master_tree full
