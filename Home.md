Bem vindos ao youDown

# Introdução
O aplicativo youDown foi criado para que os usuários pudessem fazer download de seus vídeos favoritos do site YouTube de forma rápida e fácil.
# Instalação
Baixe o descompacte o arquivo baixado youDown.tar.gz
tar -xvf youDown.tar.gz

Execute o instalador de acordo com sua Distribuição (Ubuntu/Variantes ou RedHat/Variantes).
./instala-deb.sh

Use o Aplicativo via terminal ou via lançador de aplicativos.
TERMINAL:
youDown

OBS.: Lembre-se que a instalação deve ser feita como ROOT, mas a execução da aplicação deve ser feita pelo usuário comum, pois a aplicação utiliza variáveis de ambiente do usuário sem permissões.

# Dependências
Como dependências temos:
Zenity<br/>
Python PIP<br/>
Youtube-dl<br/>
FFMPEG

# Instando dependências
## Debian/Ubuntu
### Instalação do Zenity

sudo apt-get update <br/>
sudo apt-get install zenity

### Instalação do Python PIP

sudo apt-get install python-pip python-dev build-essential<br/> 
sudo pip install --upgrade pip<br/> 
sudo pip install --upgrade virtualenv 

### Instalação do Youtube-DL

sudo add-apt-repository ppa:nilarimogard/webupd8<br/>
sudo apt-get update<br/>
sudo apt-get install youtube-dl<br/>
sudo wget https://yt-dl.org/downloads/latest/youtube-dl -O /usr/local/bin/youtube-dl<br/>
sudo chmod a+rx /usr/local/bin/youtube-dl

### Instalação do FFMPEG
Instalar FFMPEG no Ubuntu

sudo add-apt-repository ppa:mc3man/trusty-media<br/>
sudo apt-get update<br/>
sudo apt-get install ffmpeg gstreamer0.10-ffmpeg 

## Redhat/Fedora
### Instalação do Zenity

sudo yum update <br/>
sudo yum install zenity

### Instalação do Python PIP
yum clean all<br/>
yum -y update<br/>
yum -y install python-pip

### Instalação do Youtube-DL

yum install youtube-dl<br/>
wget https://yt-dl.org/downloads/latest/youtube-dl -O /usr/local/bin/youtube-dl<br/>
chmod a+rx /usr/local/bin/youtube-dl

### Instalação do FFMPEG

yum install ffmpeg

# Troubleshooting
 


