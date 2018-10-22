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