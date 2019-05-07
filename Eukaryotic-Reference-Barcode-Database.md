# Eukaryotic Reference Barcode Database

Last Edited: Dec 05, 2018 8:46 AM
Tags: Community,Research

# EukRef - PR2 integrations

- Full integration of EukRef into PR2.- Drafting a PR2 project on future including different markers, adding more metadata, etc.- The end of March having a first draft on the project.- Prepare a Google Doc document to share.- Creation of a slack channel fro PR2.

# EukRef Pipeline Improvements

Roscoff 2018Substitute

usearch

for

vsearch

if possibleChange

the the 97

% hardcoded clustering option for a 100% clustering.Step 2: Reference al the time to PR2, maybe get rid of the Genbank option.Step 6 A and B: Merge. Find the way to automatically get the .gb files using Entrez utilities maybe?Step 9:

[eukref_treeparse.py](http://eukref_treeparse.py/)

and

[eukref_filterfasta.py](http://eukref_filterfasta.py/)

should be the same scriptInput: -t RAxML_bestTree.clade_annotated.tre-m metadata.txt ??? (do we really need it?)-i current_DB.clustered.fastaOutput:current_DB.cleaned.fastaExplain better the annotations partTransfer the header from metadata_ref to the expanded one----Add BOLD to the list of

databses

Add Foram BArcodingBarcelona 2016Flag those sequences automatically imported by PUMPeR and Sativa from those manually annotated.Rhizaria - David Bass (Ask fro presentation)Amoebozoans - Matt Brown- Dan Lahr is interested in Working on Tubulinea Matt is working on

Cantosea

? a group described by Cavalier-Smith.Dinos - Albert: Gymnodiniales- Lu: Tamarense group.- Metazoans - Konstantina.

Platyelmitha

, find external

advise

to curate the taxonomy.Phaeophytes (macroalgae) +

Xantophytes

+ other

ochrophyta

, related to- Sam: Forced phylogeny. Nextgen data.- Flagging species.Orphans - Aaron - Apusomonads. Some of the sequences

are misidentifies

or get short.- Seeded alignment.- In the future: Archyromonads + Breviates.Chlorophytes - ThaisCiliates - Lucia- Litostomatea.COFFEE BREAKDeadline end of March (outs sent for review to the facilitator plus the two coordinators)Google GroupsWebsiteServer AWS killed on TuesdayAFTER WORKSHOPModify the pipelines according to the last implementations of the scripts.Update classification guidelines, provide examples, even images.Update the building your refDB guidelines.Implementation of

Papara

to the

HTES

and upload pipeline to the website.Clean git hub repository.Case study.Whitepaper. Communicate, automatic e-mails.Share the annotations with Silva (figure it out how to).Data hosting - PRESENT TIME FTP in our site.NEEDSEasy access to the software, easy access to the folders. Guidelines, commands as highly

define

as possible, minimum knowledge.

# Database improvement

Add outgroup IDs to the tsv files

Add more groups to github

Others

Survey EukRef

Write Stamatakis and Alexey Pumper Sativa after deciding if this is the right approax or IDtaxa is better.

EukRef thing with MIch and Parfrey (Raphael Morard).

Mitochondrial 16S rDNA Database for environmental studies.

What will be the single copy gene with a better phylogenetic resolution to compare with 18S?