Building reference trees

1. Collect all relevant sequences in fasta format in a plain text file (NAME.fasta)


2.USearch Clustering

usearch -sortbylength NAME.fas -output NAME.sorted.fas -minseqlength 64

usearch -cluster_smallmem NAME.sorted.fas -id 0.97 -centroids NAME.clustered.fas -uc NAME.clusters.uc

31. Align these sequences using online MAFFT 

mafft --auto NAME.clustered.fas > NAME.clustered.fas

3.2 SINA alignment

./sina -i /Users/fonamental/Documents/Feina/Llibreta\ de\ laboratori/ARL/ARL21/ARL21.fasta -o ARLaligned.fasta --ptdb /Users/fonamental/Downloads/SSURef_NR99_115_SILVA_20_07_13_opt.arb

4. Check your alignment using AliView

5. Remove hypervariable using trimal 

Will remove all columns with gaps in more than 70% of the sequences or with a similarity score lower than 0.001, unless this removes more than 70% of the columns in the original alignment, we want to conserve at least 30% of them.

trimal -in NAME.pir -out NAME.out.pir -gt 0.3 -st 0.001 -cons 30

6. Check again the file with Seaview

7. Build the tree using RaxML

raxmlHPC-PTHREADS-AVX -m GTRCATI -T 4 -c 25 -e 0.1 -p 31415 -d -f d -# 1000 -n ARL -s ARL.phy 

-d 		començar amb random starting tree en lloc de MP
	-f d		algoritme per defecte de raxml
	-m 		model evolutiu aa
	-#		núm d'anàlisis paral·leles a partir d'starting trees
	-s		input
	-n		output
	-T		núm threads

8. Calculate bootstrap. Type:

raxmlHPC-MPI-SSE3 -m GTRCATI -c 25 -e 0.1 -b 1714 -p 31415 -d -f d -# 1000 -n taiwan -s euktaiwan04gb.phy

9. Make consensus tree from the bootstrap analysis using RaXML

1. Open terminal and go the program folder

2. Copy file with sequences (phylip format) to the same folder

3. Type:

./raxmlHPC-PTHREADS-SSE3
 -T 2 -f b -m GTRCATI -s NAME.phy -z RAxML_bootstrap.opisthoclas -t RAxML_bestTree.NAME01 -n outfile

Short read assignment

1. Clean your reference alignment using clean_fasta.py , which is in primer prospector.  Basically just need to convert U to T and remove line breaks and spaces within sequence I think.

Sending back

your untrimmed alignment cleaned for Qiime with and without tree names (I needed this for raxml)
Your aligned seqs, failures and log from Pynast. 
Your aligned seqs merged with the ref seq alignment (just with cat) and then filtered. You could convert to phylip and use this as your EPA input alignment.

Clean your imputs

clean_fasta.py


[REQUIRED]
-f, --fasta_seqs
Target fasta file(s) to filter. Separate multiple files with a colon.
[OPTIONAL]
-o, --output_dir
Output directory for filtered fasta file(s). [default: .]
-g, --gap_chars
Filter gap characters ”.” and “-” [default: True]
-s, --space_chars
Filter space characters. [default: True]
-u, --convert_uracil
Convert Uracil “U” characters to “T”. [default: True]
-c, --cap_seqs
Capitalize filtered sequences [default: True]


query
clean_fasta.py -f OST1611.out.fasta

alignment
clean_fasta.py -f OST1611.out.fasta -g


2. Align HTS short reads based on your reference alignment

align_seqs.py -i HTSreads.fas -t refSeqs_filtered.fas

3. Merge your short read alignment and your reference alignment

cat HTSreads_aligned.fasta refSeqs_filtered.fas > HTSreads_refSeqs.pir

4. Filter your alignment, a simialr process as triming it.

filter_alignment.py -i HTSreads_refSeqs.pir -g 0.99 -s -e 0.0001

-g, --allowed_gap_frac
Gap filter threshold, filters positions which are gaps in > allowed_gap_frac of the sequences [default: 0.999999]

-s, --suppress_lane_mask_filter
Suppress lane mask filtering [default: False]

-e, --entropy_threshold
Percent threshold for removing base positions with the highest entropy, expressed as a fraction between 0 and 1. For example, if 0.10 were specified, the top 10% most entropic base positions would be filtered. If this value is used, any lane mask supplied will be ignored. Entropy filtering occurs after gap filtering. [default: None]


5. Assing your short reads against your reference tree using RaxML-EPA

raxmlHPC-PTHREADS-AVX -f v -G 0.2 -m GTRCATI  -n EPARUN -s epatest.pir.fas -t epatest.tre -T 4

6. Open your tree using FigTree. Color the seqeunces you would like to discard. Save the tree as nexus.

7. Discard selected sequences from original fasta

perl FigTree2seq_remove_1.pl apicotot_color.tre apicotot_ARL22_pfiltered.fasta


"-f n": compute the log likelihood score of all trees contained in a tree file provided by
                      "-z" under GAMMA or GAMMA+P-Invar

raxmlHPC-PTHREADS-SSE3 -T 2 -f b -m GTRCATI -s ARL1004.phy -z RAxML_bootstrap.ARL -t RAxML_bestTree.ARL -n outfile


Calcular el bestTree a partir d’altres arbres

Primer cal ajuntar tots els arbres generats en un sol arxiu en format newick, un arbre per linia (els arbres que farem servir provinent de rx ja son newick)

cat *RUN.* > merged.tree

-llavors ja podem tirar de Rax

raxmlHPC-PTHREADS-SSE3 -T 4 -f n -m GTRGAMMAI  -s weirdmarks02.phy -z tree.tre -n weirdo
