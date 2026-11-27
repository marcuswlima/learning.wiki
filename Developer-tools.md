# Java

## Open JDK

- https://openjdk.java.net/

```bash
## yum
su -c "yum install java-1.8.0-openjdk-devel"

## apt
sudo apt-get install openjdk-8-jdk
```

## Oracle Java

<<<<<<< HEAD
=======
### Download

>>>>>>> c1e16db (docs(Developer-tools): detalha instalação do Oracle Java por distro)
- https://www.oracle.com/java/technologies/downloads/


### Ubuntu 26

- x64 Compressed Archive

```bash
## Criar pasta
sudo mkdir -p /opt/java

## Desconpactar
cd /opt/java
sudo tar -xzf ~/Downloads/jdk-xx.x.xx_linux-x64_bin.tar.gz
```

### Fedora

- x64 RPM Package

```bash
## rpm
sudo rpm -ivh jdk-11.0*

## apt
sudo dpkg -i jdk*
```

<<<<<<< HEAD
## `update-alternatives`
=======
### /etc/profile.d/java.sh

```bash
#Criar
sudo vi /etc/profile.d/java.sh

#Conteúdo
export JAVA_HOME=/opt/java/jdk-xx.x.xx
export PATH=$JAVA_HOME/bin:$PATH

#Privilégio
sudo chmod +x /etc/profile.d/java.sh
```




## `update-alternatives` 
>>>>>>> c1e16db (docs(Developer-tools): detalha instalação do Oracle Java por distro)

```bash
## JDK 11
sudo update-alternatives --install /usr/bin/java  java  /usr/lib/jvm/jdk-11/bin/java  2
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk-11/bin/javac 2

## JDK 17
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk-17.0.2/bin/java 20

## escolher a versão padrão
sudo update-alternatives --config java
```

## `JAVA_HOME` em `~/.bash_profile`

```bash
export JAVA_HOME=/usr/lib/jvm/jdk-17.0.16-oracle-x64
export PATH=$JAVA_HOME/bin:$PATH
```

# PowerShell

## Instalação

```bash
## Obter chave pública da Microsoft
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

## Criar repositório local da Microsoft
curl https://packages.microsoft.com/config/rhel/7/prod.repo | sudo tee /etc/yum.repos.d/microsoft.repo

## Atualizar metadados dos repositórios
sudo dnf makecache

## Instalar
sudo dnf install powershell

## Ícone
sudo cp ~/Developer/github/learning.wiki/arquivos/powershell.svg /opt/microsoft/powershell/
```

## `powershell.desktop`

```bash
sudo vim /usr/share/applications/powershell.desktop
```

```ini
[Desktop Entry]
Name=PowerShell
Comment=Abrir o PowerShell no Fedora
Exec=pwsh
Icon=/opt/microsoft/powershell/powershell.svg
Terminal=true
Type=Application
Categories=Development;Utility;
```

```bash
cp /usr/share/applications/powershell.desktop ~/Desktop
chmod +x ~/Desktop/powershell.desktop
```

# Remmina

## Instalação

```bash
sudo dnf install remmina remmina-plugins-rdp
```

## `remmina.desktop`

```ini
[Desktop Entry]
Version=1.0
Name=Remmina
GenericName=Cliente de Área de Trabalho Remota
Comment=Conectar a desktops remotos via RDP, VNC, SSH e mais
Exec=remmina
Icon=org.remmina.Remmina
Terminal=false
Type=Application
Categories=Network;RemoteAccess;
StartupNotify=true
```

# VSCode

## Instalação

```bash
## Obter chave pública da Microsoft
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

## Criar repositório local da Microsoft
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'

## Atualizar cache e instalar
yum check-update
sudo yum install code
```

## Extensões

- Oracle
- markdownlint
- PlantUML
- Fabric Studio
- Power BI Studio

# PyCharm

**Download**

- https://www.jetbrains.com/pycharm/download/#section=linux

**Install**

```bash
sudo tar -xvzf pycharm-community-2021.3.2.tar.gz -C /opt
sudo ln -sf /opt/pycharm-community-2021.3.2/bin/pycharm.sh /usr/local/bin/pycharm
```

**pycharm.desktop**

```bash
sudo tee /usr/share/applications/pycharm.desktop > /dev/null << 'EOF'
[Desktop Entry]
Name=PyCharm
Comment=PyCharm 2021.3.2 (Community Edition)
GenericName=Python Tool
Exec=/usr/local/bin/pycharm
Icon=/opt/pycharm-community-2021.3.2/bin/pycharm.png
Type=Application
StartupNotify=true
EOF
```

# Eclipse IDE for Java Developers

**Download (packages)**

- https://www.eclipse.org/downloads/packages/

**Install**

```bash
sudo tar -xzvf eclipse-java-2021-12-R-linux-gtk-x86_64.tar.gz -C /opt/
sudo mv /opt/eclipse /opt/eclipse-java
```

**Linking the Eclipse executable**

```bash
sudo ln -sf /opt/eclipse-java/eclipse /usr/bin/eclipse-java
```

**eclipse-java.desktop**

```bash
sudo tee /usr/share/applications/eclipse-java.desktop > /dev/null << 'EOF'
[Desktop Entry]
Encoding=UTF-8
Name=Eclipse IDE Java
Comment=Eclipse IDE for Java Developers
Exec=/usr/bin/eclipse-java
Icon=/opt/eclipse-java/icon.xpm
Categories=Application;Development;Java;IDE
Type=Application
Terminal=false
EOF
```

# Eclipse IDE for C++ Developers

**Download (packages)**

- https://www.eclipse.org/downloads/packages/

**Install**

```bash
sudo tar -xzvf eclipse-cpp-2021-12-R-linux-gtk-x86_64.tar.gz -C /opt/
sudo mv /opt/eclipse /opt/eclipse-cpp
```

**Linking the Eclipse executable**

```bash
sudo ln -sf /opt/eclipse-cpp/eclipse /usr/bin/eclipse-cpp
```

**eclipse-cpp.desktop**

```bash
sudo cp ~/Developer/github/learning.wiki/arquivos/eclipse-c++.png /opt/eclipse-cpp/

sudo tee /usr/share/applications/eclipse-cpp.desktop > /dev/null << 'EOF'
[Desktop Entry]
Encoding=UTF-8
Name=Eclipse C++
Comment=Eclipse IDE for C++ Developers
Exec=/usr/bin/eclipse-cpp
Icon=/opt/eclipse-cpp/eclipse-c++.png
Categories=Application;Development;IDE
Type=Application
Terminal=false
EOF
```

# C++

**MySQL Connector**

```bash
sudo apt install libmysqlcppconn-dev
```
