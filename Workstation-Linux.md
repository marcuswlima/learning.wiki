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

### pkg
pkg install git

```

# Variáveis Ambiente

```bash
## 
cat << 'EOF' >> ~/.bashrc
######################
### github
######################
export M_DEVELOPER=$HOME/Developer
export M_GITHUB=$M_DEVELOPER/github
export M_LEARNING=$M_GITHUB/learning
EOF

##
source ~/.bashrc
```


# Pastas
```
mkdir $M_DEVELOPER
mkdir $M_GITHUB
```

# Conexão SSH

## Gerar Chaves
```
ssh-keygen -t ed25519 -C "marcuswlima@gmail.com" -f $HOME/.ssh/id_ed25519_github
```
## Mostrar chave 
```
cat $HOME/.ssh/id_ed25519_github
```
## Publicar chave 
```
www.github.com
\---marcuswlima
    \---Settings
        \---SSH and GPR keys
            \---Button `New SSH key`
```

## Configurar o arquivo $HOME/.ssh/config

```bash
## 
cat << 'EOF' >> $HOME/.ssh/config
Host github
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes
EOF
```

## Testar
```
ssh -T git@github.com
```

# Projetos Github

## learning

- https://github.com/marcuswlima/learning     

```
cd $M_GITHUB
git clone git@github.com:marcuswlima/learning.git
cd $M_LEARNING
git config user.name "marcuswlima"
git config user.email "marcuswlima@gmail.com"
git config core.editor "vim --nofork"
git remote set-url origin git@github.com:marcuswlima/learning.git

```

## learning.wiki

- https://github.com/marcuswlima/learning/wiki

```
cd $M_GITHUB
git clone git@github.com:marcuswlima/learning.wiki.git
cd learning.wiki
git config user.name "marcuswlima"
git config user.email "marcuswlima@gmail.com"
git config core.editor "vim --nofork"
git remote set-url origin git@github.com:marcuswlima/learning.wiki.git
```

# vim

## Install
```
### rpm 
sudo yum search vim
sudo yum install vim

### apt
sudo apt-get update
sudo apt-get install vim

### pkg
pkg install vim
```


## Restore ./vimrc

```
cd ~/Developer/github/learning/vim
./restore-vimrc

alias vi='vim' >> ~/.bashrc  #Eliminar /usr/bin/vi
```

## pathogen.vim (plugin manager)

Site
- https://github.com/tpope/vim-pathogen


Install 

```
mkdir -p ~/.vim/autoload ~/.vim/bundle
curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```

Content to `~/.vimrc`
```
execute pathogen#infect()
syntax on
filetype plugin indent on
```

## The NERDTree (plugin)
Site
- https://github.com/preservim/nerdtree

Install 

```
cd ~/.vim/bundle
git clone https://github.com/preservim/nerdtree.git 
```

Activig
```
:NERDTree
```