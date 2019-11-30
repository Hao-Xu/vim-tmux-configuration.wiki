Welcome to the vim-tmux-configuration wiki!

Configuration
-------------

1. Download:

```bash
git clone https://github.com/Hao-Xu/vim-tmux-configuration.git
cp vim-tmux-configuration/.vimrc ~/
cp vim-tmux-configuration/.tmux.conf ~/
```


2. Set up vim:

Set up [Vundle] and [pathogen]:

```bash
git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/vundle
mkdir -p ~/.vim/autoload ~/.vim/bundle && \
curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```

```vim
:PluginInstall
```

3. Configure YouCompleteMe:

```bash
cd ~/.vim/bundle/YouCompleteMe
git submodule update --init --recursive
sudo apt install build-essential cmake python-dev
python install.py
```

4. Install Ctags:

```bash
sudo apt install ctags
Ctags -R
```

Profiling
-------------

1. Coverage tool: gcov

Need to add options -fprofile-arcs and -ftest-coverage to compile the program. Then run the executable file, and generate one .gcov file.

```bash
gcc -fprofile-arcs -ftest-coverage main.c -o main.x
./main.x
vim main.c.gcov
```

2. Profiling tool: gprof

Need to add option -pg to compile the program.

```bash
gcc -pg main.c -o main.x
./main.x
gprof main.x gmon.out > profile-data.txt
```

3. Profiling tool: valgrind

```bash
valgrind --tool=callgrind ./main.x
kcachegrind callgrind.out.* 
```

4. Trace tool: uftrace and Flame Graphs

```bash
sudo apt install uftrace
gcc -pg main.c 
uftrace record a.out
uftrace dump --chrome > uftrace-dump-chrome.json
```

Open chrome, and enter 'chrome://tracing', then load uftrace-dump-chrome.json.

To generate flame graphs, change directory to FlameGraph

```bash
cp -rf /pathto/uftrace.data ./
uftrace dump --flame-graph | ./flamegraph.pl > uftrace.svg
```
Open uftrace.svg in web browser.

 


