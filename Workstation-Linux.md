# TODO list
1. VSCode ubuntu
1. Adicionar chamadas específicas no sqlcl e colocá-las como recuperação TJPA
1. Instalação do `vpnc` para OracleLinux
1. Data Modeler ñ RPM
1. ODI
1. Ajustar o ICONE do SQLDeveloper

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
```

## vpnc

### Install

```
$ sudo apt-get update
$ sudo apt-get install vpnc
```

### Acessing TJPA

| IPSec | Value | 
| --| -- | 
| address | vpn-covid19.tjpa.jus.br
|  ID | tjpa|
|  secret | tribunal


## Java SE Development Kit 11.0.14

Download [aqui](https://www.oracle.com/java/technologies/downloads/#java11)

```
### rpm 
$ sudo rpm -ivh jdk-11.0.14*

### apt
$ sudo dpkg -i jdk-11.0*

```
Adicionar ao arquivo `/etc/profile` a linha export `JAVA_HOME=/usr/lib/jvm/jdk-11/`

# Projects

## TJPA

```
$ mkdir -p ~/Developer/TJPA
```

 - [Datawarehouse](https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git)   
 ```
 $ cd ~/Developer/TJPA  
 $ git clone https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git
 ```  
 - [marcuswilliam](https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git)   
 ```
 $ cd ~/Developer/TJPA
 $ git clone https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git
 ```

## Github
```
$ mkdir -p ~/Developer/github
```

- [learning](https://github.com/marcuswlima/learning)  
```
$ cd ~/Developer/github
$ git clone https://github.com/marcuswlima/learning.git
```

- [learning.wiki](https://github.com/marcuswlima/learning/wiki)  
```
$ cd ~/Developer/github
$ git clone https://github.com/marcuswlima/learning.wiki.git
```

# Oracle Products

## [SQLcl](https://www.oracle.com/tools/downloads/sqlcl-downloads.html)  

### Requirements
- JDK 11

### Install 

```
### Download
$ cd ~/Downloads
$ wget https://download.oracle.com/otn_software/java/sqldeveloper/sqlcl-latest.zip

### Instalação
$ cd /opt
$ sudo unzip ~/Downloads/sqlcl-latest.zip
$ sudo ln -s /opt/sqlcl/bin/sql /usr/local/bin/sqlcl

### Icon
$ cp ~/Developer/github/learning.wiki/arquivos/sqlcl.jpg /opt/sqlcl/

```

### sqlcl.desktop
```
# cat << EOF > /usr/share/applications/sqlcl.desktop
  [Desktop Entry]
  Name=Oracle SQLcl
  Exec=/usr/local/bin/sqlcl /nolog
  Terminal=true
  Icon=/opt/sqlcl/sqlcl.jpg
  Type=Application
EOF
```


## DataModeler

### Requirements
- JDK 11

### Download
- Download SQL Developer Data Modeler [aqui](https://www.oracle.com/tools/downloads/sql-data-modeler-downloads.html)


### Install .rpm
```
$ sudo rpm -Uvh datamodeler-21.4.1*
```


### Install .deb
```
### Baixar o arquivo .rpm
$ sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
$ sudo alien datamodeler*
$ sudo dpkg -i datamodeler*
```


## SQLDeveloper

### Requirements
- JDK 11

### Download 
- Download SQL Developer [aqui](https://www.oracle.com/tools/downloads/sqldev-downloads.html)

### Install from RPM

```
$ sudo rpm -Uvh sqldeveloper-21.4.1*
```

### Install from Others Plataforms

```
$ cd /opt
$ sudo unzip sqldeveloper-*
$ sudo ln -s /opt/sqldeveloper/sqldeveloper.sh /usr/local/bin/sqldeveloper
```

Novo conteúdo para `/opt/sqldeveloper/sqldeveloper.sh`
```
#!/bin/bash
/opt/sqldeveloper/sqldeveloper/bin/sqldeveloper $*
```

####  sqldeveloper.desktop
```
# cat << EOF > /usr/share/applications/sqldeveloper.desktop
[Desktop Entry]
  Name=Oracle SQL Developer
  Comment=SQL Developer from Oracle
  GenericName=SQL Tool
  Exec=/usr/local/bin/sqldeveloper
  Icon=/opt/sqldeveloper/icon.png
  Type=Application
  StartupNotify=true
  Categories=Utility;Oracle;Development;SQL;
EOF
```


### Restore TJPA Elements 

#### 1. Git pull

Providenciar `git pull` do projeto marcuswilliam@gitlab.tjpa.jus.br

#### 2. Connections 

| Step | Screnn Title | Action |
| --| -- | -- | 
| 1 | Destilation File |/home/marcus/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/connections.json|
| 2 | Password Handing | Encripton Key: oracle
| 3 | Select Connectios| Select all

#### 3. User Defined Reports

```
$ cp -vf ~/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/UserReports.xml .sqldeveloper/
```

## Oracle Data Integrator 11gR1 (11.1.1.9.0)


### Requirements
- [Java 11](https://www.oracle.com/java/technologies/downloads/#java11)

```
$ sudo rpm -ivh jdk-11.0.14*
```


### Install 
- Download Oracle Data Integrator [aqui](https://www.oracle.com/middleware/technologies/data-integrator-downloads.html)

```
$ unzip ofm_odi_generic_11.1.1.9.0_disk1_1of2.zip
$ unzip ofm_odi_generic_11.1.1.9.0_disk1_2of2.zip
$ cd Disk1
$ DISPLAY=:0; export DISPLAY
$ ./runInstaller -jreLoc /usr/java/jdk-11.0.14/
```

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

### Install 

Download [aqui](https://www.jetbrains.com/pycharm/download/#section=linux)

```
$ sudo tar -xvzf pycharm-community-2021.3.2.tar.gz -C /opt
```

### pycharm.desktop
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

# Officce
- [LibreOfficce](https://www.libreoffice.org/download/download/)
# Internet
- Thunderboard
- FireFox
## Multmidia
- Video
- Audio
