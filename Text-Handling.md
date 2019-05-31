## Extract
### Extract apis and chomerids and unasigned alveolates
```
cat taraV9.full.otu.tab | grep -e Apicomplexa -e Chrompodellids -e 'Eukaryota;Alveolata$' > taraV9.ARL.otu.tab
```
### Extract the first column from a text file
```
cut -f 1 file.txt > filefirstcolumnt.txt
```
### Extract multiple sequences from a fasta file with a list of numbers in header for the field “marker id”
```
grep -A 1 -wFf <( sed -E 's/^/>/' taraV9.ARL.otu.list.txt ) taraV9.full.otu.fasta > taraV9.ARL.otu.fasta
```
### Extract multiple sequences from a fasta file using a keyword in header for the field
```
awk '/^>/ { p = ($0 ~ /keyword/)} p' in.fasta > out.fasta
```
### Extract headers from a fasta file
```
grep "^>" in.fasta > out.txt
```
### Extract rows in a big table based on a list file containing the specific names in linux
```
grep -wFf list.txt taraV9.full.otu.tab > out.txt
```
### Extract the first line line from a text file
```
head -n 1 file.txt > firstline.txt
```
### Replace . for _
```
sed 's/\./_/g' Selected_seqs.fas > Selected_seqs_und.fas
```
### Replace
```
sed -i 's/Eukariota/Eukaryota/g' /path/to/file (Linux verison)
```
```
sed -i "" 's/Eukariota/Eukaryota/g' /path/to/file (Mac version)
```
### Delete everything between two characters (;) including the chracters themselves
```
sed 's/;[^;]*;//' all.otusnosize.fasta > all.otusnosizenosize.fasta
```

### Count rows containing certain a certain word or string
```
grep -c "word" /file
```
``` 
grep -c "string" /file
```
### Count number of columns
#### Lowest column count
```
awk '{print NF}' file | sort -nu | tail -n 1
```
#### Highest column count
```
awk '{print NF}' file | sort -nu | head -n 1
```

### Compare two files and get the lines present only only in file 2
```
comm -13 <(sort -u file1.txt) <(sort -u file2.txt) > onlyfile2.txt
```
### Compare two files and get the lines present only only in file 1
```
comm -23 <(sort -u file1.txt) <(sort -u file2.txt) > onlyfile1.txt
```
### Compare two files and get the lines common to both files
```
comm -12 <(sort -u file1.txt) <(sort -u file2.txt) > commonfile1file2.txt
```
### Print lines in a file and the number thes exact same line appears in the file (useful to detect duplicates)
```
sort <file> | uniq -c
```
```
sort FILE | uniq -cd #prints only the duplicates, and the values,  in Linux doesnt work in mac
```
### Clean fasta headers to contain the GenBank accession number only.
```
sed 's/gi\|[0-9]*\|gb\|//' NAMEgb.fasta | sed 's/\..*//' > NAME.fasta
```
### Keep only seqeunces belw certain treshhold, in this case 1200bp
```
awk '!/^>/ { next } { getline seq } length(seq) >= 1200 { print $0 "\n" seq }' pr2_gb203_version_4.3.fasta_sorted_taxo.fasta > pr2_gb203_version_4.3.fasta_sorted_taxo_1200bp.fasta

```

#----- fins aquí funciona ------
```
cat ARLcol.txt /Users/fonamental/Desktop/silvAPIBlastDB/ARLcol.txt | sort | uniq -u > unicARL.txt
```
```
cat taraV9.full.otu.tab | grep -e Labyrinthulea -e Stramenopiles_XX > taralaby.otu.tab
```

#count number of columns
```
cat tarasorted.out| grep -e ^# | awk '{print NF}' FS='\t'
```


#sort by column 337 excluding header
```
(head -n 1 tarasorted.out && tail -n +2 tarasorted.out | sort -k336,336 -t $'\t') > sorted.out
```

### TextWrangler

#### esborra tot abans de caràcter "_" (o el que vulguis en últim terme)

^[^_]*_ 

#### serverix per substituir qualsevol caràcter o sèrie de caràcters limitats per un context

(.*) 

Al command line

```
# concatenate files across direcotires
```
find . -name *.txt -print0 | xargs -0 cat > out.txt
```
# Transforma arxiu fasta a un arxiu d’una sola linia
```
python convert_one_line.py Cvelia.V1.gene.na.fasta Cvelia.V1.gene.na.oneline.fasta
```
#checkejar que tot ha anat bé

```
[delcampo@colosse2 Chromera_genome]$ vi Cvelia.V1.gene.na.oneline.fasta 
```
#contar en nombre de seqs a online (fem servir l’inici de fasta header per a fer-ho)
```
[delcampo@colosse2 Chromera_genome]$ grep -c '>' Cvelia.V1.gene.na.oneline.fasta 
29277
```
#contar en nombre de seqs al fasta original per comparar
```
[delcampo@colosse2 Chromera_genome]$ grep -c '>' Cvelia.V1.gene.na.fasta 
```
#concatenate different files in one single file
```
cat *.txt >> merged.txt
```
#split file (N=number of lines per files)
```
split -l N NAME.txt
```
#count lines of a file
```
wc -l < file.txt
```
