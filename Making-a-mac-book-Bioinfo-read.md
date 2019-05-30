Whre to install binarires in a Unix / Linux system. I will install them in my Macs at /usr/local/bin
/bin (and /sbin) were intended for programs that needed to be on a small / partition before the larger /usr, etc. partitions were mounted. These days, it mostly serves as a standard location for key programs like /bin/sh, although the original intent may still be relevant for e.g. installations on small embedded devices.
/sbin, as distinct from /bin, is for system management programs (not normally used by ordinary users) needed before /usr is mounted.
/usr/bin is for distribution-managed normal user programs.
There is a /usr/sbin with the same relationship to /usr/bin as /sbin has to /bin.
/usr/local/bin is for normal user programs not managed by the distribution package manager, e.g. locally compiled packages. You should not install them into /usr/bin because future distribution upgrades may modify or delete them without warning.
/usr/local/sbin, as you can probably guess at this point, is to /usr/local/bin as /usr/sbin to /usr/bin.
In addition, there is also /opt which is for monolithic non-distribution packages, although before they were properly integrated various distributions put Gnome and KDE there. Generally you should reserve it for large, poorly behaved third party packages such as Oracle.




Homebrew
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

export PATH="$(brew --prefix coreutils)/libexec/gnubin:/usr/local/bin:$PATH"

Install the GNU Command Line Tools
Marking Chris Miller's answer as correct, although I used pieces of many answers, including some from Twitter. We ended up installing Xcode then homebrew (+ coreutils, wget...) and Anaconda for Python.
We also used the link provided by RAM https://www.topbug.net/blog/2013/04/14/install-and-use-gnu-command-line-tools-in-mac-os-x/

IMac (after El Capitan, needs a clean install)

MacPorts
trimAL
readAL
MacQiime
usearch
FastTree
mafft
R
RStudio
Blast
Blobtools
FastQC

MacBook (after clean install of El Capitan)



R
RStudio
MacQiime
install.packages('randomForest')
install.packages('ape')
install.packages('vegan')
install.packages('optparse')
install.packages('gtools')
install.packages('klaR')
install.packages('RColorBrewer')
install.packages("biom")
source("http://bioconductor.org/biocLite.R")
biocLite("metagenomeSeq")
biocLite("DESeq2")
Blast
Cytoscape
trimAl
FastTree
MacPorts (not sure)
Homebrew
Biopython (not sure)
Bioperl
FastQC
raxmlHPC-AVX-v8


Need to install in MacBook

Papara
BlobTools
PEAR
