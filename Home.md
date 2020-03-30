Welcome to the LabParasitologia wiki!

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

# Mudanças na aplicação Amostra

## Arquivos/pastas adicionados
* Pasta `templates`
* Pasta `static`
* Arquivo `templates/base.html`, com um modelo base de layout das páginas, a ser utilizado por todas as páginas do site

## Como foi criada

1. `python manage.py createapp Amostra`
2. Adicionar os seguintes arquivos ao projeto:
   * `urls.py`
   * `forms.py`
   * Pasta `amostra` - adicionado à pasta `templates`

## Modificações que foram feitas

### `models.py`

* Adicionei os elementos que farão parte da tabela Amostra
* `def __str__` indica como os elementos de Amostra serão identificados quando forem selecionados
* `class Meta` permite adicionar algumas características à tabela. Nesse caso, adicionei que deve ser ordenado de forma decrescente pela data da coleta

### `admin.py`

* Permite manipular os dados de Amostra através do site do admin
* Para usar o site do admin, use o seguinte comando: `python manage.py createsuperuser`

### `forms.py`