#on the go notes
cat HI.2223.001.N704---S504.CHL10_R1.fastq HI.2223.002.N704---S504.CHL10_R1.fastq > HI.2223.001_and_002.N704---S504.CHL10_R1.fastq

java -jar /usr/local/bin/Trimmomatic-0.32/trimmomatic-0.32.jar PE -threads 4 -phred33 -trimlog log HI.2223.001_and_002.N704---S504.CHL10_R1.fastq HI.2223.001_and_002.N704---S504.CHL10_R2.fastq HI.2223.001_and_002.N704---S504.CHL10_R1.trimmed_paired.fastq HI.2223.001_and_002.N704---S504.CHL10_R1.trimmed_unpaired.fastq HI.2223.001_and_002.N704---S504.CHL10_R2.trimmed_paired.fastq HI.2223.001_and_002.N704---S504.CHL10_R2.trimmed_unpaired.fastq ILLUMINACLIP:/Users/foOST18ntal/Downloads/Trimmomatic-0.32/adapters/NexteraPE-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:100 HEADCROP:20

pear -f HI.2223.001_and_002.N704---S504.CHL10_R1.trimmed_paired.fastq -r HI.2223.001_and_002.N704---S504.CHL10_R2.trimmed_paired.fastq -j 6 -o CHL10_trimmed_paired_merged

sickle pe -f CHL10_trimmed_paired_merged.unassembled.forward.fastq -r CHL10_trimmed_paired_merged.unassembled.reverse.fastq -t sanger -o CHL10_trimmed_pairs_merged.fastq.unassembled.forward_sickle.fastq -p CHL10_trimmed_pairs_merged.fastq.unassembled.reverse_sickle.fastq -s CHL10_trimmed_pairs_merged.fastq.unassembled.singles_sickle.fastq

#Add raxml!!!! (totes les opciosn, contrained included i EPA i normal i bootstrap)


# recursively delete all files of a specific extension in the current directory

find . -name 'RAxML_randomTree.*.RUN.*' -delete

# to check the files first

find . -name 'RAxML_randomTree.*.RUN.*' -print
