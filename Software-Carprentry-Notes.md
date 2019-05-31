#DAY1

#Bash commands

#current directory
$ pwd

#bring you directly to the home directory
$ cd #and nothing else

#takes you back to the previous directory you were before
$ cd -

#brings you to any subdirectory within the home directory
$ cd ~/Desktop/

#list files and folders
$ ls -F #idicates the type of element / - directorys nothing - file @ - symbolic link
$ ls -F -a #it will show also the iden giles
ls -l #provides also info about the size like ownership size dat etc.

ls *th*.pdb #list files contining "th" in the name


mkdir thesis #create directory

cat file.txt #to have alook at a document in the shell
less file.txt #to have alook at a multipage document in the shell
mores file.txt #to have alook at a multipage document in the shell

rm file #remove file

rmdir directory #remove directory that are empty

rm -r directory #remove directory and all its contents


man command #opens the manual for the corresponfing command

mv thesis/bib.txt . #moves tht file to the current directory
mv thesis/draft.txt thesis/bib.txt #renames drat.txt to bib.txt
#the last argument at mv is always destination, you can move more than one file
mv file1.txt file2.txt thesis/ #will move both file into theisi
mv *.txt theis/ #will move all the files in the current directoy to thesisi
mv quotes/c*.txt . #will move all the files staring by c and ending by .txt into the current directory

cp chapter2.txt chapter3.txt #copies file1 and crates a copy, with the name of file 2
cp chapter2.txt chapter3.txt quotes/ #copies the two files inside the indicated directory


touch #creates an empty file or updates the creation file of an existing file

#displays theree values 
numberofline numberofwords numberofcharacter filename

wc file.txt
wc -l methane.pdb #number of lines and filenmels
 
wc -l *.pdb > lenghts.txt #will create an output file for the reuslt or copy over an exixsitng file if it already exists 
wc -l *.pdb >> lenghts.txt #will append the results to an existing file 

sort lenghts.txt #sorts alphabetically
sort -n lenghts.txt #sort numerically

head -1 sorted.txt  #print out first line
head -2 sorted.txt  #print out firt two lines
tail -1 sorted.txt #print las line
tail -2 sorted.txt #print last two lines


wc -l *.pdb | sort -n | head -1 #we can pipe multiple commands

#loops

dhcp-128-189-223-29:creatures fonamental$ for filename in *.dat
> do
> ls $filename
> done
basilisk.dat
unicorn.dat

dhcp-128-189-223-29:creatures fonamental$ for f in *.dat
> do
> ls -l $f
> done
-rw-r--r--@ 1 fonamental  staff  1838 Nov 17  2015 basilisk.dat
-rw-r--r--@ 1 fonamental  staff  1833 Nov 17  2015 unicorn.dat

dhcp-128-189-223-29:creatures fonamental$ for f in * #creat a list
> do #do something to all the elements of the list
> echo $f #show the element of the list
> ls -l $f  #xecute something in the meber of the list
> done #execute
basilisk.dat
-rw-r--r--@ 1 fonamental  staff  1838 Nov 17  2015 basilisk.dat
unicorn.dat
-rw-r--r--@ 1 fonamental  staff  1833 Nov 17  2015 unicorn.dat

dhcp-128-189-223-29:creatures fonamental$ for f in *.dat; do mv $f original-$f; done #this is an alterntive way to write down a loop

#loop to create a file incuding all the files contenxts prependend by their names
for f in *.pdb; 
do 
echo $f|>> allmolecules.txt; 
cat $f>> allmolecules.txt
done

#bash script example middle.sh
head -15 filename.xtx | tail -5 #call the script bash middle.sh,  execute alwasys on filenme.txt
head -15 $1 | tail -5 #call the script bash middle.sh afilename.txt,  execute on the first provided argument
head -15 $2 | tail -5 #call the script bash middle.sh afilename.txt,  execute on the second provided argument
head -15 $@ | tail -5 #call the script bash middle.sh afilename.txt afilename.txt,  execute on the all acailable argumentprovided argument

#made a file executable
chmod u+x middle.sh # now the script can be called using ./middle.sh if you 

#another bash script (list all the names of the provided arguemnts)
for f in $@
do
echo $f
done

dhcp-128-189-223-29:molecules fonamental$ bash loop.sh methane.pdb cubane.pdb
methane.pdb
cubane.pdb

#.bashrc functions executed everytime you open bash (the terminal)

#find the string not an dpint the lines were  you can find this word
grep not haiku.txt

search for the word specifically
grep -w Today haiku.txt

gre -i -w Today haiku.txt #case insensitive

grep -i -w -v today haiku.txt #all lines without the word tody
grep -i -w -v today *.txt


grep ATOM *.pdb|wc -l #pipiing grep


find . -name "*.txt" #find all files maching the .txt extension in the actual directory
find .. -name "*.txt" #find all files maching the .txt extension in the parent directory
find .. -name "*.txt"|wc -l

#create a list 
echo $(find . -name "*.txt")

#you can use  now it within a loop
dhcp-128-189-223-29:writing fonamental$ for f in $(find . -name "*.txt")
> do
> wc -l $f
> done
      70 ./data/one.txt
     300 ./data/two.txt
      11 ./haiku.txt
      
  #combine grep with the list, find the word elegant
  dhcp-128-189-223-29:writing fonamental$ grep elegant $(find . -name "*.txt")
./data/two.txt:anything more elegant than their dresses. I dare say the lace upon Mrs.

# Using sed to find patter ans substiute (s) Invisible, case insensititive [iI] for "supervisible" and do it if in a line you fin the workd twice (g) so greedy piped to afile
cat wellsInvisibleMan.txt | sed 's/[iI]visible/supervisible/g' > wellsSupervisibleMan.txt

#remove all puntuation
dhcp-128-189-223-29:data-shell fonamental$ cat wellsInvisibleMan.txt | tr -d "[:punct:]" > wellsInvisibleManNopunt.txt

#check the time a process takes (time + process)

time cat wellsInvisibleMan.txt | tr -d "[:punct:]" > wellsInvisibleManNopunt.txt

#all uppercase to lowercase
dhcp-128-189-223-29:data-shell fonamental$ time cat wellsInvisibleMan.txt | tr -ds '[:upper:]' '[:lower:]' > wellsInvisibleLower.txt

#uniq

cat wellsInvisibleList.txt | sort | uniq -c > wellInvisiblewords.txt

#most common

cat wellsInvisibleList.txt | sort -gr > wellInvisiblefreq.txt

#word per line space subs by newline
dhcp-128-189-223-29:data-shell fonamental$ cat wellsInvisibleLower.txt | sed 's//\'$'\n /g' > wellsInvisibleList.txt
