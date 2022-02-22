# Todo
1. melhorar a eliminaçaõ do VI

# Primary Tools

## Google Chrome
```
### Fedora 35
$ sudo dnf install fedora-workstation-repositories
$ sudo dnf config-manager --set-enabled google-chrome
$ sudo dnf install google-chrome-stable

$ wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
$ sudo dpkg -i google-chrome-stable_current_amd64.deb

```

## Git

```
### rpm 
$ sudo yum search git
$ sudo yum install git

### apt
$ sudo apt-get update
$ sudo apt-get install git

### configuring
$ git config --global user.name "Marcus William"
$ git config --global user.email "marcuswlima@gmail.com"
$ git config --global user.email "marcus.william@tjpa.jus.br"
```

## Projects

**Github**
```
$ mkdir -p ~/Developer/github
```

- [learning](https://github.com/marcuswlima/learning)  
```
$ cd ~/Developer/github
$ git clone https://github.com/marcuswlima/learning.git
$ cd ~/Developer/github/learning
$ git config --global user.name "Marcus William"
$ git config --global user.email "marcuswlima@gmail.com"

$ export LEARNING=~/Developer/github/learning >> ~/.bashrc
```

- [learning.wiki](https://github.com/marcuswlima/learning/wiki)  
```
$ cd ~/Developer/github
$ git clone https://github.com/marcuswlima/learning.wiki.git
$ cd ~/Developer/github/learning.wiki
$ git config --global user.name "Marcus William"
$ git config --global user.email "marcuswlima@gmail.com"
```

**TJPA**

```
$ mkdir -p ~/Developer/TJPA
```

 - [Datawarehouse](https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git)   
```
$ cd ~/Developer/TJPA  
$ git clone https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git
$ cd ~/Developer/TJPA/datawarehouse
$ git config --global user.name "Marcus William"
$ git config --global user.email "marcus.william@tjpa.jus.br"
```  
 - [marcuswilliam](https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git)   
```
$ cd ~/Developer/TJPA
$ git clone https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git
$ cd ~/Developer/TJPA/marcuswilliam
$ git config --global user.name "Marcus William"
$ git config --global user.email "marcus.william@tjpa.jus.br"
```

## vim

**Yum**
```
sudo yum install vim-enhanced
```

**Restore ./vimrc**

```
$ cd ~/Developer/github/learning/vim
$ ./restore-vimrc
```
**Eliminate /usr/bin/vi**
```
Colocar as duas linhas no arquivo ~/.bashrc

# Marcus William
alias vi='vim'
```


## vpnc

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


# Oracle Products

| Product    | Wiki | 
|    ---    |  ------  |
| JDK | https://github.com/marcuswlima/learning/wiki/Oracle-Products#java-se-development-kit-11014
|SQLcl | https://github.com/marcuswlima/learning/wiki/Oracle-Products#sqlcl
|DataModeler |https://github.com/marcuswlima/learning/wiki/Oracle-Products#datamodeler
|SQLDeveloper | https://github.com/marcuswlima/learning/wiki/Oracle-Products#sqldeveloper
|ODI | https://github.com/marcuswlima/learning/wiki/Oracle-Products#oracle-data-integrator-11gr1-111190|
|MySql Server|https://github.com/marcuswlima/learning/wiki/Oracle-Products#mysql|
|OracleXe | https://github.com/marcuswlima/learning/wiki/Oracle-Products#oraclexe

# Database



# Developer Tools

## VSCode

```
## Adding repository
$ sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
$ sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'

## Update cache and install
$ yum check-update
$ sudo yum install code
```

## PyCharm

**Download**

- https://www.jetbrains.com/pycharm/download/#section=linux

**Install**
```
$ sudo tar -xvzf pycharm-community-2021.3.2.tar.gz -C /opt
```

**pycharm.desktop**
```
# cat << EOF > /usr/share/applications/pycharm.desktop
  [Desktop Entry]
  Name=PyCharm
  Comment=PyCharm 2121.3.2 (Community Edition)
  GenericName=Python Tool
  Exec=/usr/local/bin/pycharm
  Icon=/opt/pycharm-community-2021.3.2/bin/pycharm.png
  Type=Application
  StartupNotify=true
EOF

$ sudo ln -s /opt/pycharm-community-2021.3.2/bin/pycharm.sh /usr/local/bin/pycharm

```