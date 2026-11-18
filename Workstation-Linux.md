# Google Chrome
```
### Fedora 35
$ sudo dnf install fedora-workstation-repositories
$ sudo dnf config-manager --set-enabled google-chrome
$ sudo dnf install google-chrome-stable

### apt
$ wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
$ sudo dpkg -i google-chrome-stable_current_amd64.deb

```

# open-ssh

**Install**

```
$ sudo apt-get update
$ sudo apt-get install openssh-server net-tools
```

**star**

```
$ sudo service ssh start
```

**projeto**
- www.openssh.com


# Git

```
### rpm 
sudo yum search git
sudo yum install git

### apt
sudo apt-get update
sudo apt-get install git
```

# Variáveis Ambiente

```bash
$cat << 'EOF' >> ~/.bashrc
######################
### github
######################
export DEVELOPER=$HOME/Developer
export GITHUB=$DEVELOPER/github
export LEARNING=$GITHUB/learning
EOF

$source ~/.bashrc
```


# Pastas
```
mkdir $DEVELOPER
mkdir $GITHUB
mkdir $LEARNING
```

# Projetos Github

## learning

- https://github.com/marcuswlima/learning     

```
cd $GITHUB
git clone https://github.com/marcuswlima/learning.git
cd $LEARNING
git config user.name "marcuswlima"
git config user.email "marcuswlima@gmail.com"
git config core.editor "vim --nofork"
git remote set-url origin https://github.com/marcuswlima/learning.git

```

## learning.wiki

- https://github.com/marcuswlima/learning/wiki

```
cd $GITHUB
git clone clone https://github.com/marcuswlima/learning.wiki.git
cd learning.wiki
git config user.name "marcuswlima"
git config user.email "marcuswlima@gmail.com"
git config core.editor "vim --nofork"
git remote set-url origin https://github.com/marcuswlima/learning.wiki.git
```

# Configuration for github
```
ssh-keygen -t ed25519 -C "marcuswlima@gmail.com"
```

# vim

**Yum**
```
S sudo yum install vim-enhanced
```

**Restore ./vimrc**

```
$ cd ~/Developer/github/learning/vim
$ ./restore-vimrc

alias vi='vim' >> ~/.bashrc  #Eliminar /usr/bin/vi
```

**pathogen.vim (plugin manager)**

Site
- https://github.com/tpope/vim-pathogen


Install 

```
$ mkdir -p ~/.vim/autoload ~/.vim/bundle
$ curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```

Content to `~/.vimrc`
```
execute pathogen#infect()
syntax on
filetype plugin indent on
```

**The NERDTree (plugin)**  
Site
- https://github.com/preservim/nerdtree

Install 

```
$ cd ~/.vim/bundle
$ git clone https://github.com/preservim/nerdtree.git 
```

Activig
```
:NERDTree
```

# vpnc

**Install**

```
$ sudo apt-get update
$ sudo apt-get install vpnc
```

**Acessing TJPA**

| IPSec | Value | 
| --| -- | 
| address | vpn-covid19.tjpa.jus.br
|  ID | tjpa|
|  secret | tribunal

**projeto**
- https://github.com/streambinder/vpnc


