Aquí va tot el resum, si no explico alguna cosa bé pregunta please:

   1) Clustering: a partir del teu Excel, vaig fer un clustering de la base de dades prèvia de Metazoa (97%) per una banda, i de les seqs problema per l'altre (99%). Hi havia 2 sets de seqs problemàtiques, així que vam separar en Metahunt01 i Metahunt02.

   2) Alineament: aleshores vaig alinear els resultats dels clustering MAFFT i les bases de dades, vaig provar a fer servir l'algoritme guai per rRNA (QINSI?), però em deia que nanai; al final vaig fer servir "auto".

   3) Trimming: Gblocks primer petava (símbols IUPAC), després tornava alineaments de 0 posicions... Vam provar trimal, que tb petava (primer pels símbols IUPAC, després per que sí...) fins que vaig trobar paràmetres que no el feien petar:

   ./trimal -in Fasta_MAFFT.fas -out Fasta_MAFFT_trimal.fas -gt 0.3 -st 0.001

   4) Arbres: FastTreeMP i RAxML, amb GTR + Gamma (i +I al RAxML). Els arbres del FastTree van trigar menys de 24 hores (impressionant, tot i qu eno fa bootstraps si no aLRT), els del RAxML han trigat 43.5 dies amb 5 processadors (però hi ha 100 bootstraps):

   ./FastTreeMP -gtr -gamma -nt 03_Metahunt02_MAFFT.fas > 03_Metahunt02_MAFFT.out

   ./raxmlHPC -f a -x 12345 -N 100 -T 5 -p 12345 -m GTRGAMMAI -s Fasta_MAFFT_trimal.fas -n Fasta_MAFFT_trimal_RAxML.out

   Espero que s'entengui!

   Jordi

He agafat el fitxer de ~100 metazous guais (i uns pocs holozous, 38 fílums/grups en total) que vam fer servir per la classificació filogenètica del MetaMarks. Cal tenir en compte que potser aquest fitxer no és representatiu de la diversitat de metazous. L'he BLASTejat contra si mateix (output.xlsx). Aleshores per cada fílum he buscat 1) el hit del mateix fílum (però un sp diferent) amb el % de similitud més baix i 2) el hit d'un fílum diferent amb el % més alt (SelfBLAST_threshold.xlsx).

   Amb poques excepcions, per tots els fílums tens seqs d'altres fílums amb % de similitud més alt que la pitjor seq del propi fílum (indicats amb un quadre vermell); el qual és dolent, pq vol dir que no hi ha un valor per discriminar falsos positius (seqs que realment no pertanyen al fílum però les assignes erròniament al fílum) i falsos negatius (seqs que realment pertanyen al fílum però que rebutges). 

   Els grups amb més "heterogeneïtat" interna (BLASTs amb si mateixos amb baixa % similitud) son briozous, esponges heactinél·ldes i platihelmints, els més "homogenis" (BLASTs amb si mateixos amb alt % similitud) son hemicordats, priapúlids i ctenòfors. Els grups més "divergents" dels altres fílums (BLASTs amb altres fílums amb baixa % similitud) son nemertodermàtids, demosponges i kinorincs, els més "similars" altres fílums (BLASTs amb altres fílums amb alt % similitud) son artròpodes, nemertins i annèlids. 

   Alguns valors llindar:

   82,44% (el valor més baix dins d'un fílum)-> Aquest et minimitza els falsos negatius a través de tots els grups, però maximitza els falsos positius.

   97,89% (el valor més alt entre diferent fílums) -> Aquest et minimitza els falsos positius a través de tots els grups, però maximitza els falsos negatius.

   89,86% (la mitja dels valors més baixos dins de fílum) -> Per la meitat (ponderada) dels grups, minimitza els falsos negatius.

   92,26% (la mitja dels valors més altes entre diferents fílums) -> Per la meitat (ponderada) dels grups, minimitza els falsos positius.

   Així que la resposta al valor llindar adient és 42.

   Fora bromes, no se que dir-te. Si per exemple agafem 90%, sembla que és el compromís entre els valor mitjos i el valor amb el que per més o menys la meitat dels grups minimitzem falsos negatius i falsos negatius. 85% no descarta seqs bones però deixa passar molta merda, i 95% al revés. 

   Pensant en que farem servir un arbre per classificar les que no es puguin classificar per BLAST, potser podem ser estrictes primer i fem servir 95%? Amb aquest llindar, dels grups grans només anèl·lids, nemertins i artròpodes deixarien col·lar algun fals positiu... a menys que de les 36,000 t'exclogui el 90% de les seqs, no podem fer un arbre per 30,000 seqs ;-P

   Podem probar 95% (i/o 90%, i/o 85%) a veure quina quantitat de seqs "col·locades" vs "no-col·locades" dona. Que en penses?

Mister, aquí va la DB after round 1. T'ho envio en excel, veuràs que hi ha la DB original, el seu summary, metahunt01 que son les noves incorporacions que han pogut ser anotades de manera automàtica, i dos pestanyes més. La primera es de seqs que no han pogut ser anotades i la segona de seqs que tot i poder ser anotades la comparació per BLAS s'ha fet amb menys del 50% de la seq.Aquest segon grup no és molt gran i és un xic arbitrari, però t'estalvia molts gripaus. Amb aquests dos packs de seqs sóon amb els que caldria fer arbres. Pensa que dins el primer, els no anotats hi ha moltes coses que clarament no són metazous. Les pots descartar tu mateix, o si prefereixes ho puc fer jo. Fes també una ullada a les anotades aviam que n'opines. Quan tinguis seleccionades les seqs que podem repescar començaré amb la segona ronda.

 Buenas! 
   Ja he vist pel Facebook que estàs a Seattle, així que no t'estressis en contestar. Petita actualització amb preguntes:

   -Sobre les seqs de referència de metazous (les de la primera pestanya de l'Excel que em vas pasar ue havia "curat" el David): si ordeno les seqs per tamany, trobo forces que son més grans que el que espero pel 18S (1800-2000 bp). Si vaig al GenBank a mirar que son, son seqs d'aquelles a on trobes 18S +28S + ITS "todo en uno"... en teoria el meu script havia de filtrar aquests seqs i quedar-se només amb el 18S (i si tenia un tamany mínim, crec que eren 400 bp). Però just aquestes no estan anotades, i per tant l'script ha pensat que tot era 18S. M'imagino que de cara al MetaMarks no passa res, però de cara a SILVA creus que pot ser problemàtic?

	-Clustering del Metahunt: he fet per separat el clustering de les seqs de referència de metazous (diguem-li MetazoaDB), Metahunt1 i Metahunt2.

                                	Original	Cluster 99% Cluster 97%
	MetazoaDB    	19364       	19277            	10226
	Metahunt1        	4318        	1938                	1277
	Metahunt2         	1768        	973                    	812

	Així que sembla que le MetazoaDB no es redueix significativament si no és amb un clustering del 97%, mentre que les seqs "problema" amb un 99% ja baixen força (i per les "problema" no hi ha massa diferència entre 99% i 97%). Pregunta, com veus fer alinear les seqs "problema" clusteritzades al 99% amb les seqs de la MetazoaDB al 97% per fer l'assignació filogenètica?

	Patums



 1) Clustering: a partir del teu Excel, vaig fer un clustering de la base de dades prèvia de Metazoa (97%) per una banda, i de les seqs problema per l'altre (99%). Hi havia 2 sets de seqs problemàtiques, així que vam separar en Metahunt01 i Metahunt02.

   2) Alineament: aleshores vaig alinear els resultats dels clustering MAFFT i les bases de dades, vaig provar a fer servir l'algoritme guai per rRNA (QINSI?), però em deia que nanai; al final vaig fer servir "auto".

   3) Trimming: Gblocks primer petava (símbols IUPAC), després tornava alineaments de 0 posicions... Vam provar trimal, que tb petava (primer pels símbols IUPAC, després per que sí...) fins que vaig trobar paràmetres que no el feien petar:

   ./trimal -in Fasta_MAFFT.fas -out Fasta_MAFFT_trimal.fas -gt 0.3 -st 0.001

   4) Arbres: FastTreeMP i RAxML, amb GTR + Gamma (i +I al RAxML). Els arbres del FastTree van trigar menys de 24 hores (impressionant, tot i qu eno fa bootstraps si no aLRT), els del RAxML han trigat 43.5 dies amb 5 processadors (però hi ha 100 bootstraps):

   ./FastTreeMP -gtr -gamma -nt 03_Metahunt02_MAFFT.fas > 03_Metahunt02_MAFFT.out

   ./raxmlHPC -f a -x 12345 -N 100 -T 5 -p 12345 -m GTRGAMMAI -s Fasta_MAFFT_trimal.fas -n Fasta_MAFFT_trimal_RAxML.out