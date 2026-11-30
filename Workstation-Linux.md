# open-ssh

- Projeto: https://www.openssh.com

**Install**

```bash
## apt-get
sudo apt-get update
sudo apt-get install openssh-server net-tools


## dnf
sudo dnf install openssh openssh-server

## Acionar
sudo systemctl start sshd
sudo systemctl enable sshd

```

**Start**

```bash
sudo service ssh start
```

# Google Chrome

```bash
## dnf (Fedora)
sudo dnf install fedora-workstation-repositories
sudo dnf config-manager --set-enabled google-chrome
sudo dnf install google-chrome-stable

## apt
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

# Git

```bash
## rpm
sudo yum search git
sudo yum install git

## apt
sudo apt-get update
sudo apt-get install git

## pkg
pkg install git
```

# Variáveis de Ambiente

```bash
## incluir no ~/.bashrc
cat << 'EOF' >> ~/.bashrc
######################
### github
######################
export M_DEVELOPER=$HOME/Developer
export M_GITHUB=$M_DEVELOPER/github
export M_LEARNING=$M_GITHUB/learning
EOF

## aplicar
source ~/.bashrc

## conferir
env | grep '^M_'
```

# Pastas

```bash
mkdir -p $M_GITHUB
```

# Conexão SSH

## github.com

### Gerar chaves

```bash
ssh-keygen -t ed25519 -C "marcuswlima@gmail.com" -f $HOME/.ssh/id_ed25519_github
```

### Mostrar chave

```bash
cat $HOME/.ssh/id_ed25519_github.pub
```

### Publicar chave

```text
www.github.com
\---marcuswlima
    \---Settings
        \---SSH and GPG keys
            \---Button `New SSH key`
```

### Configurar o arquivo `$HOME/.ssh/config`

```bash
cat << 'EOF' >> $HOME/.ssh/config
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes
EOF
```

### Testar

```bash
ssh -T git@github.com
```

# Projetos Github

## learning

- https://github.com/marcuswlima/learning

```bash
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

```bash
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

```bash
## rpm
sudo yum search vim
sudo yum install vim

## apt
sudo apt-get update
sudo apt-get install vim

## pkg
pkg install vim
```

## Restore .vimrc

```bash
cd $M_LEARNING/vim
./restore-vimrc
```

## pathogen.vim (plugin manager)

- Site: https://github.com/tpope/vim-pathogen

**Install**

```bash
mkdir -p ~/.vim/autoload ~/.vim/bundle
curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```

**Conteúdo para `~/.vimrc`**

```vim
execute pathogen#infect()
syntax on
filetype plugin indent on
```

## The NERDTree (plugin)

- Site: https://github.com/preservim/nerdtree

**Install**

```bash
cd ~/.vim/bundle
git clone https://github.com/preservim/nerdtree.git
```

**Ativar**

```vim
:NERDTree
```
