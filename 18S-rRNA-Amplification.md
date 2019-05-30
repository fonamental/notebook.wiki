18S rRNA Amplification Protocol V4 region

The 18S protocol detailed here is designed to amplify eukaryotes broadly with a focus on microbial eukaryotic lineages. The primers are based on those of Stoeck, et al 2010 and designed to be used with the Illumina platform. In order to run 18S libraries on the MISeq and HiSeq please make sure you read the supplementary methods of Caporaso et al. 2012 ISME J very carefully – the sequencing center will need to make your sample more complex by adding 5-10% PhiX to your run. 

Caporaso JG, Lauber CL, Walters WA, Berg-Lyons D, Huntley J, Fierer N, Owens SM, Betley J, Fraser L, Bauer M, Gormley N, Gilbert JA, Smith G, Knight R. 2012. Ultra-high-throughput microbial community analysis on the Illumina HiSeq and MiSeq platforms. ISME J.
Stoeck T, Bass D, Nebel M, et al. (2010) Multiple marker parallel tag environmental DNA sequencing reveals a highly complex eukaryotic community in marine anoxic water. Molecular Ecology 19, 21-31.

Amplification primers

The primer sequences in this protocol are always listed in the 5’ -> 3’ orientation. This is the orientation that should be used for ordering. See primer tips and getting started for information on ordering, concentration, and resuspension.  

Primer constructs designed by Laura Wegener Parfrey and Thierry Heger: 

Illumina_TAReuk454FWD1  PCR Primer Sequence – Forward primer
----------------------------------------------------------------------------------------------------------------------------

Field number (space-delimited), description:
5' Illumina adapter
Forward primer pad
Forward primer linker
Forward primer (TAReuk454FWD1)

AATGATACGGCGACCACCGAGATCTACAC TATCGCCGTT AC CCAGCASCYGCGGTAATTCC

Illumina_TAReukREV3  PCR primer sequence – Reverse primer, barcoded
Each sequence contains different barcode
----------------------------------------------------------------------------------------------------------------------------

Reverse complement of 3' Illumina adapter
Golay barcode
Reverse primer pad
Reverse primer linker
Reverse primer (TAReukREV3)

CAAGCAGAAGACGGCATACGAGAT XXXXXXXXXXXX AGTCAGTCAG GC ACTTTCGTTCTTGATYRA
  
PCR Conditions for Illumina_TAReuk454FWD1/ Illumina_ TAReukREV3:

Complete reagent recipe (master mix) for 1X PCR reaction 


PCR Grade H2O (note A)
7.4 µL
Phusion High-Fidelity PCR Master Mix (note B)
10.0 µL
DMSO (note C)
Forward primer (10µM) 
0.6 µL
0.5 µL
Reverse primer (10µM)
0.5 µL
Template DNA (5 ng/µl)
1.0 µL
Total reaction volume
20.0 µL

Notes:

PCR grade water was purchased from MoBio Laboratories (MoBio Labs: Item#17000-11)
Phusion High-Fidelity PCR Master Mix with HF Buffer (Thermo Fisher: F-531L or F-531S)
Final primer concentration of mastermix: 0.2 µM 

Thermocycler Conditions Note: Thermocycler conditions optimized for 96 well cyclers. 

Initial denaturation step at 98 °C for 30 s
9 cycles of:
98 °C for 10 s
53 °C for 30 s
72 °C for 30 s 
19 cycles of:
98 °C for 10 s
48 °C for 30 s 
72 °C for 30 s 
72 °C, final extension for or 5 min (5 to 10 mins)
Hold at 6 °C

Protocol:

Amplify samples in duplicate, meaning each sample will be amplified with 2 replicate 25 µL PCR reactions.  These are generally done in 2 separate replicate plates (for 96 well thermocyclers).

Combine duplicate PCR reactions into one plate so that all 2 replicate reactions of the same sample are pooled together. Combination will result in a total of 20 µL of amplicon for each reaction. Do NOT combine reactions of different samples at this point.

Run amplicons (with duplicates pooled) on an agarose gel. Expected band size for TAReuk454FWD1/ TAReukREV3 is roughly 500 bp.  

Quantify amplicons with Qubit (see manufacturers protocol; Catalog no. Q32866) 

Combine equimolar amounts of amplicons into a single, sterile tube.  Generally 240 nmoles of DNA per sample are pooled.  However, higher amounts can be used if the final pool will be gel isolated or when working with low biomass samples. 

Clean Amplicon pool using QIAquick PCR Purification Kit # 28104 according to the manufacturer’s instructions. If working with more than 96 samples, the pool may need to be split evenly for cleaning and then recombined. 

Optional: if spurious bands were present on gel (in step 3), ½ of the final pool can be run on a gel and then gel extracted to select only the target bands. 

Measure concentration and 260/280 of final pool that has been cleaned. For best results the 260/280 should be between 1.8-2.0. 

Evaluate the quality with the Bioanalyzer and send the trace data to the sequencing center. Alternatively, it can be done by the the sequencing center (UCLA charges 120$)

Send an aliquot for sequencing along with sequencing primers listed below. 

IMPORTANT:  Sequencing requires use of 18S sequencing primers, constructs below. 

Euk_illumina_read1_seq_primer: Read 1 Sequencing Primer
----------------------------------------------------------------------------------------------------------------------------
Field description (space-delimited):
1. Forward primer pad
2. Forward primer linker
3. Forward primer

TATCGCCGTT AC CCAGCASCYGCGGTAATTCC

Euk_illumina_read2_seq_primer: Read 2 Sequencing Primer
----------------------------------------------------------------------------------------------------------------------------
Field description (space-delimited):
1. Reverse primer pad
2. Reverse primer linker
3. Reverse primer

AGTCAGTCAG GC ACTTTCGTTCTTGATYRA

Euk_illumina_index_seq_primer: Index Sequencing Primer
----------------------------------------------------------------------------------------------------------------------------
Field description (space-delimited):
1. Reverse complement of reverse primer 
2. Reverse complement of reverse primer linker
3. Reverse complement of reverse primer pad

TYRATCAAGAACGAAAGT CG CTGACTGACT

Primer ordering and resuspension: tips and getting started
Resuspension of primers is a critical step and must be done with Ultra pure water under sterile conditions. It is recommended that resuspension be done in a hood.
Stock plates are generally 100 µM and are aliquoted and diluted to 10 µM for use. 
When making stock plates it is a good idea to make multiple replicate plates so that there are back up plates of primers. 
The primer sequences in this protocol are always listed in the 5’ -> 3’ orientation. This is the orientation that should be used for ordering.  
We use the standard desalting cleanup option. 
The mammal blocking primer for 18S amplification is formatted for ordering through IDT DNA only.  
If you are using a robot the volume in the plates should be 30 µL per well or greater.  15µL per well is the absolute minimum.  

Ordering barcoded primers

Contact IDT or your primer provider to get a quote prior to ordering.  
Barcoded primers are ordered in 96 well plates at the 100 nmole scale. 
Make sure to select the option of receive the same amount per well of each primer (do not get full yield). This is generally the 8 nmole/well option. 
Select the rows option for load scheme: [Rows [A01,A02,A03]]
If you will be archiving plates of primers for later use consider selecting the option for replicate plates. 


18S rRNA Amplification Protocol V9 region

The 18S protocol detailed here is designed to amplify eukaryotes broadly with a focus on microbial eukaryotic lineages. The primers are based on those of Amaral-Zettler et al 2009 and designed to be used with the Illumina platform.  As with the 16S EMP Illumina protocol, in order to run 18S libraries on the MISeq and HiSeq please make sure you read the supplementary methods of Caporaso et al 2012 ISME very carefully – you will need to make your sample more complex by adding 30-50% PhiX to your run. The outlines of the protocol are the same as the 16S protocol, but different primers, PCR conditions, and sequencing primers are used.  In addition, we have designed a blocking primer that reduces the amplification of vertebrate host DNA to be used on host-associated samples, especially those that have a low eukaryotic biomass.  Blocking primer strategy is based on Vestheim et al 2008.  Throughout concentrations are listed in µM (micromolar).

Amaral-Zettler, LA, EA McCliment, HW Ducklow, SM Huse. 2009. A method for studying protistan diversity using massively parallel sequencing of V9 hypervariable regions of small-subunit ribosomal RNA genes. PLoS ONE 4:e6372.
Caporaso JG, Lauber CL, Walters WA, Berg-Lyons D, Huntley J, Fierer N, Owens SM, Betley J, Fraser L, Bauer M, Gormley N, Gilbert JA, Smith G, Knight R. 2012. Ultra-high-throughput microbial community analysis on the Illumina HiSeq and MiSeq platforms. ISME J.
Vestheim, H, SN Jarman. 2008. Blocking primers to enhance PCR amplification of rare sequences in mixed samples - a case study on prey DNA in Antarctic krill stomachs. Frontiers in zoology 5:12.


Amplification primers
The primer sequences in this protocol are always listed in the 5’ -> 3’ orientation. This is the orientation that should be used for ordering.   See primer tips and getting started for information on ordering, concentration, and resuspension.  **Add link to primer tips**

Primer constructs designed by Laura Wegener Parfrey: **Link to euk Illumina primer sheet**

Illumina_Euk_1391f  PCR Primer Sequence – Forward primer
---------------------------------------------------------------------------------------

Field number (space-delimited), description:
1. 5' Illumina adapter
2. Forward primer pad
3. Forward primer linker
4. Forward primer (1391f)

AATGATACGGCGACCACCGAGATCTACAC TATCGCCGTT CG GTACACACCGCCCGTC


Illumina_EukBr  PCR primer sequence – Reverse primer, barcoded
Each sequence contains different barcode
------------------------------------------------------------------------------------------------

1. Reverse complement of 3' Illumina adapter
2. Golay barcode
3. Reverse primer pad
4. Reverse primer linker
5. Reverse primer (EukBr)

CAAGCAGAAGACGGCATACGAGAT XXXXXXXXXXXX AGTCAGTCAG CA TGATCCTTCTGCAGGTTCACCTAC


Mammal_block_I-short_1391f  Mammal Blocking Primer Sequence
---------------------------------------------------------------------------------------------------

GCCCGTCGCTACTACCGATTGG/ideoxyI//ideoxyI//ideoxyI//ideoxyI//ideoxyI/TTAGTGAGGCCCT/3SpC3/

Mammal blocking primer is to be used when there is a high probability of picking up host genomic DNA.   The C3 spacer (/3SpC3/) is a chemical modification that prevents extension during the PCR.  Please note that the use of blocking primer reduces the number of host sequences detected but does not completely eliminate them.  Thus remaining host sequences should also be filtered out during the analysis phase.  We have found blocking primers to be particularly useful for host-associated samples with a low biomass of eukaryotic DNA.  Note: sequence is formatted for ordering from IDT DNA. 


PCR Conditions for Illumina_Euk_1391f / Illumina_EukBr  (WITHOUT mammal blocking primer):

Complete reagent recipe (master mix) for 1X PCR reaction 


PCR Grade H2O (note a)
13.0 µL
5 Primer Hot MM (note b)
10.0 µL
Forward primer (10µM) 
0.5 µL
Reverse primer (10µM)
0.5 µL
Template DNA
1.0 µL
Total reaction volume
25.0 µL

Notes:
PCR grade water was purchased from MoBio Laboratories (MoBio Labs: Item#17000-11)
Five Prime Hot Master Mix (5 prime: Item# 2200410)
Final primer concentration of mastermix: 0.2 µM 

Thermocycler Conditions (WITHOUT mammal blocking primer)
Note: Thermocycler conditions optimized for 96 well cyclers. 
94°C 3 minutes
94°C 45 seconds
57°C 60 seconds
72°C 90 seconds
Repeat steps 2-4 35 times
72°C 10 minutes
4°C HOLD


PCR Conditions for Illumina_Euk_1391f / Illumina_EukBr  (WITH mammal blocking primer):

Complete reagent recipe (master mix) for 1X PCR reaction 


PCR Grade H2O (note a)
9.0 µL
5 Primer Hot MM (note b)
10.0 µL
Forward primer (10µM) 
0.5 µL
Reverse primer (10µM)
Blocking Primer (10µM)
0.5 µL
4.0 µL
Template DNA
1.0 µL
Total reaction volume
25.0 µL

Notes:
PCR grade water was purchased from MoBio Laboratories (MoBio Labs: Item#17000-11)
Five Prime Hot Master Mix (5 prime: Item# 2200410)
Final forward and reverse primer concentration in mastermix: 0.2 µM 
Final concentration of blocking primer in mastermix: 1.6 µM 

Thermocycler Conditions (WITH mammal blocking primer)
Note: Thermocycler conditions optimized for 96 well cyclers. 
94°C 3 minutes
94°C 45 seconds
65°C 15 seconds
57°C 30 seconds 
72°C 90 seconds
Repeat steps 2-5 35 times
72°C 10 minutes
4°C HOLD


Protocol:

1. Amplify samples in triplicate, meaning each sample will be amplified with 3 replicate 25 µL PCR reactions.  These are generally done in 3 separate replicate plates (for 96 well thermocyclers).

2. Combine triplicate PCR reactions into one plate so that all 3 replicate reactions of the same sample are pooled together. Combination will result in a total of 75 µL of amplicon for each reaction. Do NOT combine reactions of different samples at this point.

3. Run amplicons (with triplicates pooled) on an agarose gel. Expected band size for 1391f/Eukbr is roughly 200 bp.  

4. Quantify amplicons with Picogreen (see manufacturers protocol; Invitrogen Item #P11496). 

5. Combine equimolar amounts of amplicons into a single, sterile tube.  Generally 240 nmoles of DNA per sample are pooled.  However, higher amounts can be used if the final pool will be gel isolated or when working with low biomass samples. 

6. Clean Amplicon pool using MoBio UltraClean PCR Clean-Up Kit #12500 according to the manufacturer’s instructions. If working with more than 96 samples, the pool may need to be split evenly for cleaning and then recombined.  

Optional: if spurious bands were present on gel (in step 3), ½ of the final pool can be run on a gel and then gel extracted to select only the target bands. 

7. Measure concentration and 260/280 of final pool that has been cleaned.  For best results the 260/280 should be between 1.8-2.0. 

8. Send an aliquot for sequencing along with sequencing primers listed below. IMPORTANT:  Sequencing requires use of 18S sequencing primers, constructs below. 

Euk_illumina_read1_seq_primer : Read 1 Sequencing Primer
-------------------------
Field description (space-delimited):
1. Forward primer pad
2. Forward primer linker
3. Forward primer

TATCGCCGTT CG GTACACACCGCCCGTC

Euk_illumina_read2_seq_primer: Read 2 Sequencing Primer
-------------------------
Field description (space-delimited):
1. Reverse primer pad
2. Reverse primer linker
3. Reverse primer

AGTCAGTCAG CA TGATCCTTCTGCAGGTTCACCTAC

Euk_illumina_index_seq_primer: Index Sequencing Primer
----------------------
Field description (space-delimited):
1. Reverse complement of reverse primer 
2. Reverse complement of reverse primer linker
3. Reverse complement of reverse primer pad

GTAGGTGAACCTGCAGAAGGATCA TG CTGACTGACT

Primer ordering and resuspension: tips and getting started
Resuspension of primers is a critical step and must be done with Ultra pure water under sterile conditions. It is recommended that resuspension be done in a hood.
Stock plates are generally 100 µM and are aliquoted and diluted to 10 µM for use. 
When making stock plates it is a good idea to make multiple replicate plates so that there are back up plates of primers. 
The primer sequences in this protocol are always listed in the 5’ -> 3’ orientation. This is the orientation that should be used for ordering.  
We use the standard desalting cleanup option. 
The mammal blocking primer for 18S amplification is formatted for ordering through IDT DNA only.  
If you are using a robot the volume in the plates should be 30 µL per well or greater.  15µL per well is the absolute minimum.  
Ordering barcoded primers
Contact IDT or your primer provider to get a quote prior to ordering.  
Barcoded primers are ordered in 96 well plates at the 100 nmole scale. 
Make sure to select the option of receive the same amount per well of each primer (do not get full yield). This is generally the 8 nmole/well option. 
Select the rows option for load scheme: [Rows [A01,A02,A03]]
If you will be archiving plates of primers for later use consider selecting the option for replicate plates.  





