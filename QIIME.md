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

