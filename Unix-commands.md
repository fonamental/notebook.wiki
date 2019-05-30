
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