## Setting up vim
```
# install latest version of vim:

git clone https://github.com/vim/vim.git

cd vim/

./configure --with-features=huge --enable-multibyte --enable-python3interp=yes --with-python3-config-dir=/usr/local/Cellar/python3/3.7.0/Frameworks/Python.framework/Versions/3.7/lib/python3.7/config-3.7m-darwin/ --enable-cscope --enable-rubyinterp

make

sudo make install
```


## Installing conda

I installed this outside of the anvi'o VE.
I installed it using the installer from https://conda.io/miniconda.html.

I then set up bioconda: https://bioconda.github.io/

## Installing bowtie2
https://anaconda.org/bioconda/bowtie2
`conda install -c bioconda bowtie2`

## Installing idba_ud

https://anaconda.org/bioconda/idba
```
conda install -c bioconda idba
```

## megahit
https://bioconda.github.io/recipes/megahit/README.html
`conda install megahit`

## Illumina Utils
I cloned the repo from github.
Inside the anvio VE, I installed the requirments via:
```
pip install -r requirements.txt
```

Add relevant things to the paths:

```
echo 'export PYTHONPATH=$PYTHONPATH:~/github/illumina-utils' >> ~/virtual-envs/anvio-master/bin/activate
echo 'export PATH=$PATH:~/github/illumina-utils/scripts' >> ~/virtual-envs/anvio-master/bin/activate
echo 'cd ~/github/illumina-utils && git pull && cd -' >> ~/virtual-envs/anvio-master/bin/activate
```

## Metaspades

http://cab.spbu.ru/files/release3.12.0/manual.html#sec2

```
cd ~/MyLibraries/
curl http://cab.spbu.ru/files/release3.12.0/SPAdes-3.12.0-Darwin.tar.gz -o SPAdes-3.12.0-Darwin.tar.gz
tar -zxf SPAdes-3.12.0-Darwin.tar.gz
cd SPAdes-3.12.0-Darwin/bin/

echo 'export PATH=$PATH:~/MyLibraries/SPAdes-3.12.0-Darwin/bin' >> ~/virtual-envs/anvio-master/bin/activate
```

## samtools
https://bioconda.github.io/recipes/samtools/README.html
```
conda install samtools
```

## krakenuniq
https://github.com/fbreitwieser/krakenuniq#faq

```
cd ~/github
git clone https://github.com/fbreitwieser/krakenuniq.git
cd krakenuniq
./install_krakenuniq.sh -j -c g++-8 ~/MyLibraries/krakenuniq
echo 'export PATH=$PATH:~/MyLibraries/krakenuniq' >> ~/virtual-envs/anvio-master/bin/activate
```

## centrifuge

https://bioconda.github.io/recipes/centrifuge/README.html

## triaml
https://bioconda.github.io/recipes/trimal/README.html

## iqtree
https://anaconda.org/bioconda/iqtree
```
conda install -c bioconda iqtree
```

## famsa
http://merenlab.org/2016/06/18/installing-third-party-software/#famsa

```
wget https://github.com/refresh-bio/FAMSA/releases/download/v1.2.1/famsa-1.2.1-osx -O famsa
chmod +x famsa
sudo mv famsa /usr/local/bin/famsa
```