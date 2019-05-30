arb's new squences code

name: BL925.13 (clone name)
full_name: env.part.BL000925.13 / env.compl.BL00925.13
aligned: JC_030206
date: 030206
phylum: Bicosoecida
description: Blanes_sequence

Write a field in all listed sequences:

-Choose the Write to fields of listed tab
	-Here we gonna change:
		aligned: JC_030206
		date: 030206
		phylum: Bicosoecida
- For the archives downloaded from GenBanck database if you want to change the db_name at the fgo??? archive you must change at th GB archive the "apartat" organism, using a text editor (revisar)
-Quicksave changes

Manual alignment (revisar)

-Choose the alignment tab
-Mark the species that you want to align
	-Choose the Edit tab
		-Choose Integrated Alignments:
			Align: 	Marked Species
			Align: 	Species by name
				Autoalignmet by PT_server: SSU_rRNA.arb	
-Quicksave changes

Put new sequences into arb (revisar)

-Open arb
-Select corresponding tree
-Choose species tab
	-Select Unmark all species
-Choose File tab
	-Choose Import sequences and files
		Select corresponding file
		Autodetect
		OK
Align!!!!

Put and quit marked sequences from the tree

-Choose Tree tab
	-Choose Add species to existing tree
		-Choose Quick add marked (Parsimony)
			Select corresponding tree to add
			Select corresponding filter 

Fer servir arb, repàs:
1er Cridar arb
2on Triar database EUK-ARB
3er picodiv.arb

UN cop a larbre 

imput
imput seq. and files

***Good alignments in ARB with new sequences:
- align with http://www.arb-silva.de/aligner/ (your sequneces will get aligned with the latest pt-server of ARBdatabase)
- use ARB as output file 
- in ARB you merge the "output-file" with your "ARBdatabase"
