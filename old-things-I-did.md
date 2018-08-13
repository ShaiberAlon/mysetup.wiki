Need to install:
Install anvio from the code base
For now only using on the cluster so not installed on my Mac:
samtools
bowtie

download pre-computed indexes for centrifuge - http://merenlab.org/2016/06/18/


Installed:
iterm2
R
Rstudio
in Rstudio: install.packages(c('vegan', 'ggplot2', 'gplots', 'gtools', 'reshape', 'optparse', 'pheatmap', 'RColorBrewer', 'compute.es'))
Dropbox
copied .vimrc from github

installed NCBI+
myRast
sudo pip install oligotyping



installing anvi dependencies
Prodigal
hmmer
GSL - encountered problems!! when installing gsl-devel py27-gsl
CENTRIFUGE

illumina-utils



—— .bash_profile ——
source ~/.bashrc

# I added this for MacPorts (to my understanding it was supposed to be added automatically, but it wasn't)
# for more information, visit https://guide.macports.org/chunked/installing.shell.html
export PATH="/opt/local/bin:/opt/local/sbin:$PATH"

'alias anvio="source /Applications/Anvio.app/Contents/Resources/Scripts/activate.sh"'

—— .bashrc ——
alias mbl="ssh ashaiber@evol5.mbl.edu"

export PATH=$PATH:/opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/

# CENTRIFUGE - updating path to also point to centrifuge
export CENTRIFUGE_BASE="/usr/local/centrifuge/"
export PATH=$PATH:$CENTRIFUGE_BASE/centrifuge