# Todo list
1. OK - Mysql - install via Yum Repository
1. Mysql no Oracle Linux

# Java SE Development Kit 11.0.14

**Download**

- https://www.oracle.com/java/technologies/downloads/#java11

**Instalação**

```
### rpm 
$ sudo rpm -ivh jdk-11.0.14*

### apt
$ sudo dpkg -i jdk-11.0*

```
**Configuração**

Adicionar ao arquivo `/etc/profile` a linha export `JAVA_HOME=/usr/java/jdk-11.0.14/`


# DataModeler

**Requirements**
- JDK 11

**Download**
- https://www.oracle.com/tools/downloads/sql-data-modeler-downloads.html


**Install .rpm**
```
$ sudo rpm -Uvh datamodeler-21.4.1*
```
**Install .deb**

```
$ sudo apt-get update 
$ sudo apt-get upgrade
$ sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
$ sudo alien datamodeler*
$ sudo dpkg -i datamodeler*
```


# MySQL

**Using MySQL APT Repository**

1. Download **MySQL APT repository**
   - https://dev.mysql.com/downloads/repo/apt/
1. Adding the **MySQL APT Repository**
   - `$  sudo dpkg -i mysql-apt-config_w.x.y-z_all.deb`
1. Update system package information
   - `$ sudo apt-get update`
1. Installing MySQL
   - `$ sudo apt-get install mysql-community-server`
1. Adminstration
   - `$ sudo systemctl [status|start|stop] mysql`

- https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/

**Using MySQL Yum Repository**

1. Download **MySQL Yum repository**
   - https://dev.mysql.com/downloads/repo/yum/
1. Adding the MySQL Yum Repository
   - `$ sudo yum install mysql80-community-release-x-y.noarch.rpm`
1. Update system package information
   - `$ sudo yum update`
1. Installing
   - `$ sudo yum install mysql-community-server`
1. Starting service
   - `$ sudo systemctl start mysqld`
1. Reveal root password
   - `$ sudo grep 'temporary password' /var/log/mysqld.log`
1. Configuring MySQL before the first use
   - `S sudo mysql_secure_installation`
1. Adminstration
   - `$ sudo systemctl [status|start|stop] mysqld`

- https://dev.mysql.com/doc/refman/8.0/en/linux-installation-yum-repo.html

**MySQL Connectors**

- https://www.mysql.com/products/connector/

**Administração**


```
$ mysql -f -v -u root --password=M$ql1974 < script.sql > _script.log
```


# MySQL Workbench

**Download**
- https://dev.mysql.com/downloads/workbench/

**Install .rpm**
```
$ sudo rpm -ivh mysql-workbench-community*
```


# OracleXe

**Download**

- https://www.oracle.com/br/database/technologies/xe-downloads.html

**Install .rpm**

- https://docs.oracle.com/en/database/oracle/oracle-database/21/xeinl/installing-oracle-database-xe.html#GUID-728E4F0A-DBD1-43B1-9837-C6A460432733  


**Install .deb**

```
$ sudo apt-get update 
$ sudo apt-get upgrade
$ sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
$ sudo alien oracle-data-xe*
$ sudo dpkg -i oracle-data-xe*
```


# SQLcl

**Download**
- https://www.oracle.com/tools/downloads/sqlcl-downloads.html

**Requirements**
- JDK 11

**Install**

```
### Download
$ cd ~/Downloads
$ wget https://download.oracle.com/otn_software/java/sqldeveloper/sqlcl-latest.zip

### Instalação
$ sudo unzip ~/Downloads/sqlcl-latest.zip -C /opt
$ sudo ln -s /opt/sqlcl/bin/sql /usr/local/bin/sqlcl

### Icon
$ cp ~/Developer/github/learning.wiki/arquivos/sqlcl.jpg /opt/sqlcl/

```

**sqlcl.desktop**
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


# SQLDeveloper

**Requirements**
- JDK 11

**Download** 
- https://www.oracle.com/tools/downloads/sqldev-downloads.html

**Install from RPM**

```
$ sudo rpm -Uvh sqldeveloper-21.4.1*
```

**Install from Others Plataforms**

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

sqldeveloper.desktop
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


**Restore TJPA Elements**

**1. Git pull**

Providenciar `git pull` do projeto marcuswilliam@gitlab.tjpa.jus.br

**2. Connections** 

| Step | Screnn Title | Action |
| --| -- | -- | 
| 1 | Destilation File |/home/marcus/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/connections.json|
| 2 | Password Handing | Encripton Key: oracle
| 3 | Select Connectios| Select all

**3. User Defined Reports**

```
$ cp -vf ~/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/UserReports.xml .sqldeveloper/
```

# Oracle Data Integrator 11gR1 (11.1.1.9.0)


**Requirements**
- [Java 11](https://www.oracle.com/java/technologies/downloads/#java11)

**Download**  
- https://www.oracle.com/middleware/technologies/data-integrator-downloads.html

**Instalação**

```
$ unzip ofm_odi_generic_11.1.1.9.0_disk1_1of2.zip
$ unzip ofm_odi_generic_11.1.1.9.0_disk1_2of2.zip
$ cd Disk1
$ DISPLAY=:0; export DISPLAY
$ ./runInstaller -jreLoc /usr/java/jdk-11.0.14/
```
