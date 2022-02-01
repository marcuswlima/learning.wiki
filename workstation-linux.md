# Git

RPM-like
```
yum search git
yum install git
```
Debian-like
```
apt-get update
apt-get install git
```

# Java

Debian-like
```
apt-get update
sudo apt install default-jre
```

# VPNC

```
mkdir -p ~/Developer/TJPA
mkdir -p ~/Developer/_dados
```


# Projetos

```
mkdir -p ~/Developer/_dados
```


### TJPA

```
mkdir -p ~/Developer/TJPA
```

 - [Datawarehouse](https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git)   
 ```
 cd ~/Developer/TJPA  
 git clone https://gitlab.tjpa.jus.br/administracao-de-dados/datawarehouse.git
 ```  
 - [marcuswilliam](https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git)   
 ```
 cd ~/Developer/TJPA
 git clone https://gitlab.tjpa.jus.br/administracao-de-dados/marcuswilliam.git
 ```

- SQLDeveloper
    - Conexoes
    - relatórios


### Github
- [learning](https://github.com/marcuswlima/learning)  
```
cd ~/Developer/
git clone https://github.com/marcuswlima/learning.git
```

# Oracle
## [SQLcl](https://www.oracle.com/tools/downloads/sqlcl-downloads.html)  

### Requirements
- [Java 11](https://www.oracle.com/java/technologies/downloads/#java11)

```
$ sudo rpm -ivh jdk-11.0.14*
```

### Install 

```
### Download
cd ~/Downloads
wget https://download.oracle.com/otn_software/java/sqldeveloper/sqlcl-latest.zip

### Instalação
cd /opt
sudo unzip ~/Downloads/sqlcl-latest.zip
sudo ln -s /opt/sqlcl/bin/sql /usr/local/bin/sqlcl
```

### sqlcl.desktop
```
cat <<EOF > /usr/share/applications/sqlcl.desktop
[Desktop Entry]
Name=Oracle SQLcl
Exec=/usr/local/bin/sqlcl /nolog
Terminal=true
Type=Application
Path=/home/marcus/Developer/TJPA/marcuswilliam/work_sqlplus
EOF
```


## DataModeler

### Requirements
- [Java 11](https://www.oracle.com/java/technologies/downloads/#java11)


### Steps
1. Download Java SE Development Kit 11.0.14 [aqui](https://www.oracle.com/java/technologies/downloads/#java11)
1. Download SQL Developer Data Modeler [aqui](https://www.oracle.com/tools/downloads/sql-data-modeler-downloads.html)

```
$ rpm -Uvh jdk-11.0.14*
$ rpm -Uvh datamodeler-21.4.1*

```
## SQLDeveloper

### Requirements
- [Java 11](https://www.oracle.com/java/technologies/downloads/#java11)

### Steps
1. Download Java SE Development Kit 11.0.14 [aqui](https://www.oracle.com/java/technologies/downloads/#java11)
1. Download SQL Developer [aqui](https://www.oracle.com/tools/downloads/sqldev-downloads.html)

```
$ rpm -Uvh jdk-11.0.14*
$ rpm -Uvh sqldeveloper-21.4.1*
```


## ODI

1. Download Oracle Data Integrator [aqui](https://www.oracle.com/middleware/technologies/data-integrator-downloads.html)


# Developer Tools
- [VSCode](https://code.visualstudio.com/download)
- [PyCharm](https://www.jetbrains.com/pycharm/download/#section=linux)

# Officce
- [LibreOfficce](https://www.libreoffice.org/download/download/)
# Internet
- Chrome
- Thunderboard
- FireFox
## Multmidia
- Video
- Audio
