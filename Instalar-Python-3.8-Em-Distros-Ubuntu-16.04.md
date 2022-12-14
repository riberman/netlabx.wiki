Para o correto funcionamento do projeto em distribuições baseadas em Ubuntu 16.04 ou mais antigas é necessário compilar o Python 3.8 ou mais rescente no equipamento.

### Download o Python 3.8  
Dependencias necessárias:  
`sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev python-tk python3-tk tk-dev`  
Vá até a pasta em que deseja baixar os arquivos necessário para a compilação:  
`cd ~/Downloads`  
Baixe os arquivos necessários:  
`wget https://www.python.org/ftp/python/3.8.2/Python-3.8.2.tgz`  
Descompacte:  
`tar -xvf Python-3.8.2.tgz`  
Acesse a pasta descompactada:  
`cd Python-3.8.2`  

### Compilando o Python  
Execute o arquivo de configuração:  
`sudo ./configure --with-tcltk-includes='-I/usr/include -I/usr/include/tcl' --with-tcltk-libs='-L/usr/lib -ltcl -ltk' --enable-optimizations`  
Compile:  
`make -j2    # replace 2 by number of processor cores you have`  
Instale:  
`sudo make install`  
  
Após esse passo a passo já possível executar em seu terminal o comando **python3.8**, agora precisamos somente do **pip** e do **virtualenv**.  
  
### Instalar pip  
Baixe o arquivo utilizando wget, curl ou o próprio navegador:  
`https://bootstrap.pypa.io/get-pip.py`
Após baixar basta executar utilizando o python3.8:  
`python3.8 get-pip.py`  

### Instalando virtualenv  
`python3.8 -m pip install virtualenv`

Pronto, processo de compilação e instalação do python3.8 finalizada, basta agora seguir o passo a passo normal de execução do projeto seguindo o wiki: https://github.com/riberman/netlabx/wiki/Ambiente-de-Desenvolvimento





