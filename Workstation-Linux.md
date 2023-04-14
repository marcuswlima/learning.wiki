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
$ sudo yum search git
$ sudo yum install git

### apt
$ sudo apt-get update
$ sudo apt-get install git
```

# Projects

## Github

1. **Criar pasta**
    ```
    $ mkdir -p ~/Developer/github
    ```
1. **Gerar Token**
    - https://github.com/settings/tokens

1. **learning**
    - https://github.com/marcuswlima/learning     

    ```
    $ cd ~/Developer/github
    $ git clone https://github.com/marcuswlima/learning.git
    $ cd ~/Developer/github/learning
    $ git config --global user.name "marcuswlima"
    $ git config --global user.email "marcuswlima@gmail.com"
    $ git config --global core.editor "vim --nofork"
    $ git remote set-url origin https://<token-gerado>@github.com/marcuswlima/learning.git

    export LEARNING=~/Developer/github/learning >> ~/.bashrc
    ```

1. **learning.wiki**

    - https://github.com/marcuswlima/learning/wiki

    ```
    $ cd ~/Developer/github
    $ git clone https://github.com/marcuswlima/learning.wiki.git
    $ cd ~/Developer/github/learning.wiki
    $ git config --global user.name "marcuswlima"
    $ git config --global user.email "marcuswlima@gmail.com"
    $ git config --global core.editor "vim --nofork"
    $ git remote set-url origin https://<token-gerado>@github.com/marcuswlima/learning.git

    ```

## TJPA

```
$ mkdir -p ~/Developer/TJPA
```

### datawarehouse

 - https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git
```
$ cd ~/Developer/TJPA  
$ git clone https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git
$ cd ~/Developer/TJPA/datawarehouse
$ git config --global user.name "Marcus William"
$ git config --global user.email "marcus.william@tjpa.jus.br"
$ git config --global core.editor "vim --nofork"

export TJPA=~/Developer/TJPA >> ~/.bashrc

```  

### marcuswilliam
- https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git
```
$ cd ~/Developer/TJPA
$ git clone https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git
$ cd ~/Developer/TJPA/marcuswilliam
$ git config --global user.name "Marcus William"
$ git config --global user.email "marcus.william@tjpa.jus.br"
$ git config --global core.editor "vim --nofork"

export TJPA=~/Developer/TJPA >> ~/.bashrc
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

