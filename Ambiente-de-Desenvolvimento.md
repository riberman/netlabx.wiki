### Ambiente de Desenvolvimento:

Para compilação do projeto utilizamos o virtualenv, facilitando assim o download das dependencias necessárias.
Primeiramente instalar o virtualenv em seu equipamento, utilizando pip, ou snap a sua escolha, após a instalação basta seguir o passo a passo.

### Criar um novo virtualenv

`    $ virtualenv <env_name>  `  
    `$ source <env_name>/bin/activate `  

### Instalar dependencias do projeto

`(<env_name>)$ pip install -r requirements.txt`  

### Executar projeto

Após criar o virtualenv e baixar as dependencias basta acessar o virtualenv normalmente e executar o main Python.

`$ source <env_name>/bin/activate`  
`$ python netlabx.py`  

Para verificar se o seu terminal já esta utilizando o venv, no terminal é apresentado desta maneira:

`(<env_name>) usuario@nome-computador ~/caminho-da-pasta $`
