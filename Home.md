Welcome to the LabParasitologia wiki!

# Pacotes

1. `pip install django-bootstrap4`
2. `pip install django-crispy-forms`
3. `pip install python-dateutil`

# Criar projeto

1. Criar uma pasta para adicionar o projeto
2. No terminal, digitar o comando `git init`, para inicializar um repositório naquela pasta
3. No GitHub, criar um repositório
4. No terminal, digitar o comando `git clone [ssh_repositório]` para fazer o link com o repositório
5. No terminal, digitar o comando `conda create -n MyEnv django`, criando um ambiente virtual com a versão mais recente do Django e do Python
6. No terminal, digitar o comando `conda activate MyEnv`
7. No terminal, digitar o comando `django-admin startproject Nome_Projeto`

# Utilizar Projeto Já Existente

1. Criar uma pasta para adicionar o projeto
2. No terminal, digitar o comando `git init`, para inicializar um repositório naquela pasta
3. No terminal, digitar o comando `git clone git@github.com:carlafcf/LabParasitologia.git` para baixar os arquivos do projeto para o seu computador
4. No terminal, digitar o comando `conda activate MyEnv`

# Mudanças feitas no projeto

* Para cada aplicação que for adicionada, deve ser adicionado o seu nome em `settings.py` na área de INSTALLED_APPS
* Foram feitas mudanças acerca de TEMPLATE e STATIC, já foram feitas

# Como usar o GitHub

Cada vez que forem feitas mudanças no sistema, executar os seguintes comandos:
1. `git add .`
2. `git commit -m "Mensagem"` - utilizar uma mensagem significativa, que indique realmente o que foi modificado desta vez
3. `git push origin master`

Sempre fazer commits quando forem feitas mudanças no sistema.