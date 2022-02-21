| # | Product    | Wiki | 
| -- |    ---    |  ------  |
| 1 | Java SE Development Kit 11.0.14 | https://github.com/marcuswlima/learning/wiki/Oracle-Products#java-se-development-kit-11014
| 2 | Oracle DataModeler | https://github.com/marcuswlima/learning/wiki/Oracle-Products#datamodeler
| 3 | MySQL Server | https://github.com/marcuswlima/learning/wiki/Oracle-Products#mysql
| 4 | MySQL Workbench | https://github.com/marcuswlima/learning/wiki/Oracle-Products#mysql-workbench
| 5 | Oracle Xe  | https://github.com/marcuswlima/learning/wiki/Oracle-Products#oraclexe


# Pentaho

**Download** 
- https://sourceforge.net/projects/pentaho/
  - Pentaho Server (pentaho-server-ce-*)
  - Pentaho Data Integrator (pdi-ce-*)
  - Pentaho Reporter Designer (prd-rd-*)
  - Pentaho Schema Workbench (psw-sw-*)


**Environment** 
```
export PENTAHO_HOME=/opt/pentaho-9.2
export PENTAHO_JAVA_HOME=$JAVA_HOME
```

**Instalation** 
```
# mkdir $PENTAHO_HOME
# unzip pentaho-server-ce-* -d $PENTAHO_HOME
# unzip pdi-ce-* -d $PENTAHO_HOME
# unzip prd-ce-* -d $PENTAHO_HOME
# unzip psw-ce-* -d $PENTAHO_HOME
```

**Configuring Memory**   
- Xms - Memória mínima
- Xmx - Memória máxima

| Module | File  | 
| -- |    ---    |  
| Server | $PENTAHO_HOME/pentaho-server/start-pentaho.sh|
| Data Integrator | $PENTAHO_HOME/data-integration/spoon.sh|
| Reporter Designer | $PENTAHO_HOME/report-designer/report-designer.sh|
| Schema Workbench | PENTAHO_HOME/schema-workbench/workbench.sh|

 
**Configuring MySQL Connectors**

- https://dev.mysql.com/downloads/connector/j/

```
#---------------
#   Fedora 35
#---------------

# rpm -ivh mysql-connector-java-8.0.28-1.fc35.noarch.rpm
```



**Drivers Folders**   
| Module | Folder  | 
| -- |    ---    |  
| Server | $PENTAHO_HOME/pentaho-server/tomcat/lib|
| Data Integrator | $PENTAHO_HOME/data-integration/lib|
| Reporter Designer | $PENTAHO_HOME/report-designer/lib/jdbc|
| Schema Workbench | PENTAHO_HOME/schema-workbench/drivers|
