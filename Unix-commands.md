UNIX Introduction

This session concerns UNIX, which is a common operating system. By operating system, we mean the suite of programs which make the computer work. UNIX is the operating system at the core by all current generation Macintosh Computers.
The Macintosh operating system, called OS X, has a very elegant a graphical user interface (GUI) between the user and UNIX. However, knowledge of UNIX is required for operations which aren't covered by a graphical program. 

The UNIX operating system

The UNIX operating system is made up of three parts; the kernel, the shell and the programs.

The kernel

The kernel of UNIX is the hub of the operating system: it allocates time and memory to programs and handles the filestore and communications in response to system calls. 
As an illustration of the way that the shell and the kernel work together, suppose a user types rm myfile (which has the effect of removing the file myfile). The shell searches the filestore for the file containing the program rm, and then requests the kernel, through system calls, to execute the program rm on myfile. When the process rm myfile has finished running, the shell then returns the UNIX prompt $ to the user, indicating that it is waiting for further commands. 

The shell

The shell acts as an interface between the user and the kernel. When a user logs in, the login program checks the username and password, and then starts another program called the shell. The shell is a command line interpreter (CLI). It interprets the commands the user types in and arranges for them to be carried out. The commands are themselves programs: when they terminate, the shell gives the user another prompt ($ on our systems). 
The adept user can customize his/her own shell, and users can use different shells on the same machine. The default on Mac Unix systems is bash shell by default. 
The bash shell has certain features to help the user inputting commands.
Filename Completion - By typing part of the name of a command, filename or directory and pressing the [Tab] key, the bash shell will complete the rest of the name automatically. If the shell finds more than one name beginning with those letters you have typed, it will beep, prompting you to type a few more letters before pressing the tab key again. 
History - The shell keeps a list of the commands you have typed in. If you need to repeat a command, use the up and down arrow keys to scroll up and down the list or type history for a list of previous commands. 

Files and processes

Everything in UNIX is either a file or a process. 
A process is an executing program identified by a unique PID (process identifier). 
A file is a collection of data. They are created by users using text editors, running compilers etc. 
Examples of files: 
a document (report, essay etc.) 
the text of a program written in some high-level programming language 
instructions comprehensible directly to the machine and incomprehensible to a casual user, for example, a collection of binary digits (an executable or binary file); 
a directory, containing information about its contents, which may be a mixture of other directories (subdirectories) and ordinary files. 

The Directory Structure

All the files are grouped together in the directory structure. The file-system is arranged in a hierarchical structure, like an inverted tree. The top of the hierarchy is traditionally called root. 

In the diagram above, we see that the directory physics contains the subdirectory foobar and a file proj.txt.

Starting an Terminal session 
To start an Terminal session, launch the Terminal application. It is found in the Utility folder in the Applications folder. (You can drag the Terminal application to your Dock to make it easy to find in the future.) When you launch the Terminal application a window will appear with a Unix prompt, waiting for you to start entering commands.



cd : change directory 
Change to data:
cd data
Change to your home directory:
cd 
Change to one directory higher (e.g. if you’re in /home/greg/data/ change to /home/greg/):
cd ..

mv: move/rename file or directory 
Rename old_filename to new_filename:
mv old_filename new_filename

cp: copy a file 
Copy my_file.txt to my_file.txt.backup:
cp my_file.txt my_file.txt.backup

Compress a directory to a tgz file 
Compress the my_data/ directory into a single file:
tar -czf my_data.tgz my_data/

Uncompress a tgz file into the current directory 
Expand the my_data.tgz file:
tar -xzf my_data.tgz

Working with files 
Print the first 10 lines of my_file.txt to screen:
head -n 10 my_file.txt

Print the last 10 lines of my_file.txt to screen:
tail -n 10 my_file.txt

Print all of the my_file.txt to screen:
cat my_file.txt

Open my_file.txt for editing with the pico text editor 
pico my_file.txt

View the file interactively in read-only mode. The stop viewing the file hit q:
less my_file.txt

Ensuring that long jobs keep running despite loss of network connection 
When you start a job via ssh on AWS, that job will stay running only as long as your network connection is active. So, if you lose your network connection (e.g., if you need to close your laptop) you job will stop running. This can also happen accidentally, so it’s a good idea to follow these steps for all long jobs.
To get around these issues you can use the screen command. These steps illustrate basic usage of screen. 

To start a screen session to safely run commands:
screen 
You’ll need to hit enter. Then enter your commands, and you can safely close the terminal window, disconnect from the network, close your computer, etc. When you come back you’ll need to log into the instance again. You can then type:
screen -r 
and you’ll see that the command is still running (or may have completed).






Tutorial 1.-

ls
list files and directories
ls -a
list all files and directories
mkdir
make a directory
cd directory
change to named directory
cd
change to home-directory
cd ~
change to home-directory
cd ..
change to parent directory
pwd
display the path of the current directory

ls does not, in fact, cause all the files in your home directory to be listed, but only those ones whose name does not begin with a dot (.) Files beginning with a dot (.) are known as hidden files and usually contain important program configuration information. They are hidden because you should not change them unless you are very familiar with UNIX!!! 
To list all files in your home directory including those whose names begin with a dot, type 
$ ls –a

ls is an example of a command which can take options: -a is an example of an option. The options change the behavior of the command. There are online manual pages that tell you which options a particular command can take, and how each option modifies the behavior of the command.

To make a subdirectory called unixstuff in your current working directory type 
$ mkdir unixstuff 
To see the directory you have just created, type 
$ ls 


$ cd . 
NOTE: there is a space between cd and the dot
means stay where you are. 
This may not seem very useful at first, but using (.) as the name of the current directory will save a lot of typing, as we shall see later in the tutorial. 
 
(..) means the parent of the current directory, so typing 
$ cd .. 
will take you one directory up the hierarchy (back to your home directory). Try it now. 

Note: typing cd with no argument always returns you to your home directory. This is very useful if you are lost in the file system. 


crtl a va al principi del que he escrit
ctrl e va al final del que he escrit
ctrl d esborra a sobre d’on tinc el cursor



Tutorial 2.- COPY, REMOVE, MOVE…

cp file1 file2
copy file1 and call it file2
mv file1 file2
move or rename file1 to file2
rm file
remove a file
rmdir directory
remove a directory
cat file
display a file
more file
display a file a page at a time
head file
display the first few lines of a file
tail file
display the last few lines of a file
grep 'keyword' file
search a file for keywords
wc file
count number of lines/words/characters in file



2.1 Copiar de mi máquina a una remota

abrir una pestaña en la terminal para estar en mi máquina y arrastrar el arxivo que quiero copiar después de scp
Ir a la terminal remota, con pwd obtengo el camino hasta la carpeta donde quiero copiar y hago un ctrl copy del camino.
-Para un file:

$ scp ORIGEN/file DESTINO

-Para una carpeta:

$ scp –r ORIGEN/carpeta/ DESTINO


Ex: $ scp /Users/Vanessa/Desktop/science.txt vanessa@ironbabe:/home/vanessa/UNIX_TUTORIAL

Copiar de una remota a mi máquina

Ponerme en mi máquina, cd al DIRECTORIO donde quiero que me lo copie.  
$ scp ORIGEN/file .
	$ scp –r ORIGEN/CARPETA/ .

El . vol dir “aquí”


Ex: $ scp vanessa@ironbabe:/home/vanessa/UNIX_TUTORIAL/science.txt .
 


2.2 Copiar:

$ cp file1 file2


2.3 Mover:

-It can also be used to rename a file, by moving the file to the same directory, but giving it a different name.

$ mv file1 file2

- Per moure entre directoris:

a) primer posar-nos dintre el directori on tenim l’arxiu
b) El destí será CARPETA_DESTÍ/
$ mv file1 directory/ 

Ex: $ mv science.bak backups/

2.3 Eliminar:

-File:
$ rm file1

-Directory:
$ rmdir directory/

UNIX will not let you remove a non-empty directory!


2.4 Opcions de pantalla, visionat…:

$ clear 
This will clear all text and leave you with the $ prompt at the top of the window. 

$ cat file 
The command cat can be used to display the contents of a file on the screen. 

$ less file 
The command less writes the contents of a file onto the screen a page at a time.
Press the [space-bar] if you want to see another page, type [q] if you want to quit reading. As you can see, less is used in preference to cat for long files.

$ head file 
The head command writes the first ten lines of a file to the screen.
$ head -5 file 
writes the first 5 lines of a file to the screen.

$ tail file 
The tail command writes the last ten lines of a file to the screen.
$ tail -15 file 
writes the last 15 lines of a file to the screen.

2.5 Buscar continguts dintre un fitxer:

$ grep searches files for specified words or patterns. 

Case sensitive!!!! To ignore upper/lower case distinctions, use the -i option

a) Paraula:
Ex: $ grep -i science science.txt
Busca la paraula Science i science dintre del fitxer sience.txt
Si la paraula també pot ser un comandament també posar entre ‘paraula’ (ex: history, clear, less…)

b) ‘Frase o patró’:
Ex: $ grep -i ‘spining top’ science.txt

Some of the other options of grep are: 
-v display those lines that do NOT match 
-n precede each matching line with the line number 
-c print only the total count of matched lines 

You can use more than one option at a time

$ grep -ivc science science.txt


$ wc To do a word count on a file 
$ wc -w file
To find out how many lines the file has, type 
$ wc -l file



Tutorial 3.- REDIRECT. PIPES.

command > file
redirect standard output to a file
command >> file
append standard output to a file 
command < file
redirect standard input from a file
command1 | command2
pipe the output of command1 to the input of command2
cat file1 file2 > file0
concatenate file1 and file2 to file0
sort
sort data
who
list users currently logged in
lpr -Pprinter filename
print a text or PDF file to named printer



In UNIX, we can redirect both the input and the output of commands.

3.1 Redirecting the output.

In UNIX, we can redirect both the input and the output of commands.

We use the > symbol to redirect the output of a command.

We use the cat command to join (concatenate) file1 and file2 into a new file3. 

$ cat file1 file2 > file3

To read the contents of the new file, type 
$ cat file3

3.2 Redirecting the input.

We use the < symbol to redirect the input of a command.

The command sort alphabetically or numerically sorts a list. 

$ sort 
Then type in the names of some vegetables. Press [Return] after each one. 
carrot
beetroot
artichoke
^D (control d to stop)
The output will be 
artichoke
beetroot 
carrot 


3.3 Pipes

To see who is on the system with you, type 
$ who 

One method to get a sorted list of names is to type, 
$ who > names.txt
$ sort < names.txt 
This is a bit slow and you have to remember to remove the temporary file called names when you have finished. What you really want to do is connect the output of the who command directly to the input of the sort command. This is exactly what pipes do. The symbol for a pipe is the vertical bar | 

For example, typing 

$ who | sort 
will give the same result as above, but quicker and cleaner. 

To find out how many users are logged on, type 
$ who | wc -l 


Ex:
$ cat list1 list2 | grep p | sort | lpr -P Physics262

Prints all lines of list1 and list2 containing the letter 'p', sort the result, and print to the printer Physics262.


Tutorial 4.- 

*
match any number of characters
?
match one character
man command
read the online manual page for a command
whatis command
brief description of a command
apropos keyword 
match commands with keyword in their man pages
 


4.1 The characters * and ?

The character * is called a wildcard, and will match against none or more character(s) in a file (or directory) name. For example, 

$ ls list*
This will list all files in the current directory starting with list.... 

$ ls *list
This will list all files in the current directory ending with ....list

The character ? will match exactly one character.
So ls ?ouse will match files like house and mouse, but not grouse. 


4.2 Naming files and directories

Characters with special meanings such as / * & % $ ,  and spaces should be avoided. 
Use only alphanumeric characters, that is, letters and numbers, together with _ (underscore) and . (dot).

File names conventionally start with a lower-case letter, and may end with a dot followed by a group of letters indicating the contents of the file (ex:.txt).

Beware: some applications give the same name to all the output files they generate. Should you forget to use that option, you are advised to rename the compiled file immediately, otherwise the next such file will overwrite it and it will be lost!!!!


4.3 Getting help

There are on-line manuals which gives information about most commands. The manual pages tell you which options a particular command can take, and how each option modifies the behavior of the command. 

$ man command 
read the manual page for a particular command. 

For example, to find out more about the wc (word count) command, type 
$ man wc 

Alternatively,

$ whatis command
gives a one-line description of the command, but omits any information about options etc. 

When you are not sure of the exact name of a command, 
$ apropos keyword 
will give you the commands with keyword in their manual page header. 


Tutorial 5.- 
ps
list current processes
kill 26152
kill process number 26152


A process is an executing program identified by a unique PID (process identifier). To see information about your processes, with their associated PID and status, type 

$ ps 

A process may be in the foreground, in the background, or be suspended. In general the shell does not return the UNIX prompt until the current process has finished executing. 
Some processes take a long time to run and hold up the terminal. Backgrounding a long process has the effect that the UNIX prompt is returned immediately, and other tasks can be carried out while the original process continues executing. 


Processes can be killed by finding their process numbers (PIDs) and using kill PID_number

Ex:
$ sleep 100 &
$ ps
PID 	TT 	S 	TIME 	COMMAND
20077 	pts/5 	S 	0:05 	sleep 100
21563 	pts/5 	T 	0:00 	netscape
21873 	pts/5 	S 	0:25 	nedit 

To kill off the process sleep 100, type 
$ kill 20077 
and then type ps again to see if it has been removed from the list. 

If a process refuses to be killed, use the -9 option, i.e. type 

$ kill -9 20077 

Note: It is not possible to kill off other users' processes !!!


Tutorial 6.- Other useful Unix commands

df
The df command reports on the space left on the file system. For example, to find out how much space is left on your computer, type 
$ df . 
du
The du command outputs the the amount disk space used by each subdirectory. This is useful if you need to free some space on your disk and you want to find out which directory is taking up the most space. In your home-directory, type 
$ du 
This is likely to be a very long list if you have many nested directories. You can control how the depth of the listing with the -d switch. To see one directory deep type 
$ du -d 1 
zip
This compresses a file or set of files and reduces the amount of disk space they take. For example, type 
$ ls -l science.txt 
and note the size of the file. Then to compress science.txt, type 
$ zip science science.txt 
This will compress the file and place it in a file called science.txt.zip 
To see the change in size, type ls -l again. 
To uncompress the file, use the unzip command. 
$ unzip science.txt.zip 
You can compress several files into one zip file by using wild cards. You can also zip entire directories. This can be very useful when you need to collect files to another user. Using the zip command is identical to compressing files by selecting Compress from the File menu in the Finder. 
file
file classifies the named files according to the type of data they contain, for example ascii (text), pictures, compressed data, etc.. To report on all files in your home directory, type 
$ file * 
history
The C shell keeps an ordered list of all the commands that you have entered. Each command is given a number according to the order it was entered.
$ history (show command history list)

#la copia d’arxius des d’un servidor remot no es pot fer des del mateix servidor remot, s’ha de fer en local des del teu ordi

ssh -i 2014data.pem students@data.programmingforbiology.org

scp -r -i  /Users/Toga/Desktop/rollup/Personal/Serial_Project_Starter/sentiment/sentiment.pem ubuntu@ec2-xx-xx-xx-xx.compute-x.amazonaws.com:~/sentiment /Users/Toga/Desktop/sentimentlocal

scp -r -i /Applications/XAMPP/htdocs/keypairfile.pem uploads/* ec2-user@publicdns:/var/www/html/uploads





321down vote
To copy a file from B to A while logged into B:
scp /path/to/file username@a:/path/to/destination
To copy a file from B to A while logged into A:
scp username@b:/path/to/file /path/to/destination


## Unix commands

|Command|Meaning|
|-|-|
|?|match one character|
|*|match any number of characters|
|^C|kill the job running in the foreground|
|^Z|suspend the job running in the foreground|
|apropos keyword |match commands with keyword in their man pages|
|bg|background the suspended job|
|cat|concatenate files (also print files to the terminal|
|cat file|display a file|
|cat file1 file2 > file0|concatenate file1 and file2 to file0|
|cd|change to home-directory|
|cd ..|change to parent directory|
|cd ~|change to home-directory|
|cd directory|change to named directory|
|chmod [options] file|change access rights for named file|
|chmod|change permissions|
|clear|clear screen|
|command &|run command in background|
|command < file|redirect standard input from a file|
|command > file|redirect standard output to a file|
|command >> file|append standard output to a file|
|command1 | command2|pipe the output of command1 to the input of command2|
|cp|copy files|
|cp file1 file2|copy file1 and call it file2|
|cut file|cut some columns|
|df|reports on the space left on the file system|
|du|outputs the the amount disk space used by each subdirectory|
|emacs/vim/nano|useful text editors|
|fg %1|foreground job number 1|
|file|classifies the named files according to the type of data they contain|
|grep|search text for a pattern|
|grep 'keyword' file|search a file for keywords|
|grep 'string' file|prints all the lines in a file that contain the string|
|head -n  file|Show the first n lines of a file.|
|head file|display the first few lines of a file|Linux Filesystem Hierarchy
history|ordered list of all the commands that you have entered|
|history !!|recall last command|/ : root
jobs|list current jobs|/bin: or /usr/bin: files needed by Linux (binaries)
kill|kill a process|/boot: files needed for booting. Contains the kernel.
kill %1|kill job number 1|/etc: configuration files for Linux.
kill 26152|kill process number 26152|/dev: devices available (e.g. DVD)
less file|display a file a page at a time|/home: contain user homes
less filename|"Browse through a file: q=quit| / search."|/lib: shared libraries
less/cat|see what’s inside a file|/usr: user applications
ls|list files and directories|/var: variable data
ls -a|list all files and directories|/tmp: temporary files
ls -la|list access rights for all files|/lost+found:files related to crashes
man|documentation about a command (also ‘program’ –h)|/opt: software and add-on packages (you may install software here)
man command|read the online manual page for a command|
|mkdir|make a directory|
|mv|move or rename files|
|mv file1 file2|move or rename file1 to file2|
|nano filename|Edit the file with an interactive text editor|
|ps|list current processes|
|pwd|display the path of the current directory|
|rm file|remove a file|
|rmdir directory|remove a directory|
|sort|sort data|
|ssh|remote connection to a machine|
|sudo|request root access for a task (not always available)|
|tail -n filename|Show the last n lines of a file.|
|tail file|display the last few lines of a file|
|top|see running processes|
|unzip|uncompresses a file|
|vi filename|Edit the file with a very powerful interactive text editor|
|wc file|count number of lines/words/characters in file|
|whatis command|brief description of a command|
|who|list users currently logged in|
|zip|compresses a file|
|"screen -S ""name of screen"""|Open screen (to run process on remote location while disconnecting the laptop)|
|CTRL+A+D (after using screen command)|Detach screen: in this order!|
|"screen -r ""name of screen"""|Re-attach screen|

BLAST massiu colosse

#Run N parallel blasts (the max numer is 200)

```
[delcampo@colosse2 Chromera_genome]$ python paralel_blast.py Cvelia.V1.gene.na.oneline.fasta 150
```
-----------

#donar permissos d’escriptur a i lectura a una carpeta
```
chmod 777 folder
```
#Aqui hi ha les DB de nucleotides  blast a colosse
```
/scratch/hii-894-aa/DBS_nr/nt
```
#Aqui hi ha les DB de proteines  blast a colosse
```
/scratch/hii-894-aa/DBS_nr/
```
#Aqui hi ha les DB de metagenomes  blast a colosse
```
/scratch/hii-894-aa/DBS_nr/env_nt
```

#Conectar a l'sftp
```
[delcampo@colosse2 ~]$ sftp javier@bigdaddy.zoology.ubc.ca
```
#Upload file through sftp
```
sftp> put Cvelia.V1.gene.na.fasta
```
#Baixar quelcom per sftp
```
sftp javier@bigdaddy.zoology.ubc.ca
sftp> get ARL.phy
sftp> exit
```
#Pujar quelcom per sftp
```
sftp delcampo@colosse.clumeq.ca
```

```
sftp> put RAxML*
```
                                                                                              ```                             
sftp> exit
```
#Moduls disponibles a Colosse
```
module avail
```
#cridar moduls com per exemple openmpi
```
module load mpi/openmpi/1.6.4_gcc
```
#Editar script de llançament
```
vi submit_mpi.sh 
```
#Executar script de llançament
```
msub submit_mpi.sh 
```
#Consultar estat del treball llençat
```
qstat
```
#Consultar estat de tots els treballs llençats
```
qstat -all
```
#Consultar treballs per executar per l'usuari delcampo
```
showq -u delcampo
```
#Consultar treballs per executar per tothom
```
showq
```
#Cancel·lar un procés (cal indicar el número del procés "JOBISD"
```
canceljob "JOBID"
```
#biocluster

1)  (creas el tunel en la red del centro)
```
ssh -N -f -L 2222:biocluster:22 jdelcampo@triton.cmima.csic.es   #(te preguntara algo seguramente y pones "yes", solo la 1era vez)
```
2) (entras en el biocluster)
```
ssh jdelcampo@localhost -p 2222            #  (te preguntara algo seguramente y pones "yes", solo la 1era vez)
```
password: jdelcampo13

#copiar a bicluster
```
scp -P 2222 -r /Users/fonamental/Desktop/CHL1.zip jdelcampo@localhost:/home/jdelcampo/data/minorisags
```
#copiar de biocluster
```
scp -P 2222 -r jdelcampo@localhost:/scratch/jdelcampo/SAGs/malasag/Malasezzia /Users/fonamental/Desktop/Databases
```
#Entrat al meu imac
```
ssh -N -f -L 2222:161.111.137.229:22 jdelcampo@triton.cmima.csic.es

ssh fonamental@localhost -p 2222
```
#decompress a .tar file and send the decompressed files to another directory
```
tar -xf delCampo18S_1.tar -C newdelCampo18S/
```
#decompress a .zip file and sent the fles to another directory
```
unzip delCampo18S_2.zip -d newdelCampo18S/
```
#recname multiple files, in this case erasing the hyphens
```
for file in *-*; do
  mv $file "${file//-/}"
done
```
#recname multiple files, in this substituting hyphens by o
```
for file in *-*; do mv $file "${file//-/o}"; done
```

Option 1: Modificar la Path

#Determinar quines paths tenim definides

echo $PATH

#Obrir l’arxiu etc/paths fent servir l’editor pico

sudo pico /etc/paths

#Introduïr la path fins al programa (pex):

/Users/fonamental/usearch


Option 2 How to make a Path to be able to execute a program from any folder

PATH=$PATH:/Users/Massana/Desktop/Quotidianitats/Molecular/RAxML-7.0.4
export PATH

Renaming the binary file

It can be tedious to type a hard-to-remember long name like usearch6.0.98_i86linux32. I recommend renaming the binary file to usearch. Under Linux and OSX, you can do this by using the mv command or by creating a symbolic link using the ln command. For example:

ln -s usearch6.0.98_i86linux32 usearch

Using a symbolic link has the advantage that the original name is preserved and will be shown by the ls -l command, e.g:

ls -l usearch

lrwxr-xr-x 1 robert admin 26 2012-07-19 08:55 usearch -> usearch6.0.98_i86linux32

Execute permissions
Under Linux and OSX you must ensure that you have read and execute permissions for the binary file. If needed, use the chmod command to set the execute bit, e.g.:
chmod +x /usr/bin/usearch6.0.98_i86linux32

PATH=$PATH:/Users/fonamental/macqiime export PATH
