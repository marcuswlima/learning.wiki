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
$ sudo ln -sf /opt/sqlcl/bin/sql /usr/local/bin/sqlcl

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
$ sudo unzip sqldeveloper-* -d /opt
$ sudo ln -sf /opt/sqldeveloper/sqldeveloper.sh /usr/local/bin/sqldeveloper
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
| 1 | Source File |~/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/connections.json|
| 2 | Password Handing | Encripton Key: oracle
| 3 | Select Connectios| Select all

**3. User Defined Reports**

Os relatórios estão armazenados no arquivo `~/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/UserReports.xml`
- Linux
```
$ relatorios=~/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/UserReports.xml
$ cp -vf relatorios ~/.sqldeveloper/
```
- Windows

```
c:\> set RELATORIOS="~/Developer/TJPA/marcuswilliam/OracleSQLDeveloper/UserReports.xml"

c:\> copy %RELATORIOS %SQL_DEVELOPER_GIT% D:\Users\marcus.william\AppData\Roaming\SQL Developer

```


**4. Configuring Englis Language**
- Adicionar as 2 linhas de contúdo no arquivo `sqldeveloper\sqldeveloper\bin\sqldeveloper.conf`
```
AddVMOption -Duser.language=en
AddVMOption -Duser.country=US
```
- Linux 
- Windows  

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
# MySQL Workbench

**Download**
- https://dev.mysql.com/downloads/workbench/

**Install .rpm**
```
$ sudo yum install mysql-workbench-community*
```

**Install .deb**
```
$ sudo dpkg -i  mysql-workbench-community*

```

# Pentaho

**Requirements - OpenJDK 8**
- https://github.com/marcuswlima/learning/wiki/Developer-tools#open-jdk

**Download**

- https://sourceforge.net/projects/pentaho/
  - Pentaho Server (pentaho-server-ce-*)
  - Pentaho Data Integrator (pdi-ce-*)
  - Pentaho Reporter Designer (prd-rd-*)
  - Pentaho Schema Workbench (psw-sw-*)


**Instalation**

```
export PENTAHO_HOME=/opt/pentaho-9.3  >> /etc/profile
export PENTAHO_JAVA_HOME=$JAVA_HOME   >> /etc/profile

# mkdir $PENTAHO_HOME
# unzip pentaho-server-ce-* -d $PENTAHO_HOME
# unzip pdi-ce-* -d $PENTAHO_HOME
# unzip prd-ce-* -d $PENTAHO_HOME
# unzip psw-ce-* -d $PENTAHO_HOME
```

**Configuring Memory**
- Xms - Memória mínima
- Xmx - Memória máxima

| Module | File  | Line
| -- |    ---    |  :---:    |  
| Server | $PENTAHO_HOME/pentaho-server/start-pentaho.sh|51
| Data Integrator | $PENTAHO_HOME/data-integration/spoon.sh|250
| Reporter Designer | $PENTAHO_HOME/report-designer/report-designer.sh|30 e 32
| Schema Workbench | PENTAHO_HOME/schema-workbench/workbench.sh|62

**Drivers Folders**
 
| Module | Folder  | 
| -- |    ---    |  
| Server | $PENTAHO_HOME/pentaho-server/tomcat/lib|
| Data Integrator | $PENTAHO_HOME/data-integration/lib|
| Reporter Designer | $PENTAHO_HOME/report-designer/lib/jdbc|
| Schema Workbench | PENTAHO_HOME/schema-workbench/drivers|


**Manutenções**

data-integration/spoon.sh   
- 60, BASEDIR=$PENTAHO_HOME/data-integration
- 43, export SWT_GTK3=1

data-integration/set-pentaho-env.sh   
- 80, _PENTAHO_JAVA="$_PENTAHO_JAVA_HOME

**Launcher**

```
$ sudo ln -sf /opt/pentaho-9.3/data-integration/spoon.sh /usr/local/bin/spoon

# cat << EOF > /usr/share/applications/spoon.desktop
[Desktop Entry]
Name=Pentaho Data Integration
Comment=Pentaho Data Integration
GenericName=SQL Tool
Exec=/usr/local/bin/spoon
Icon=/opt/pentaho-9.3/data-integration/spoon.png
Type=Application
StartupNotify=true
Categories=Utility;Oracle;Development;SQL;
EOF

```
