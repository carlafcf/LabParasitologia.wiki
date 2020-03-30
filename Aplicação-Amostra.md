A aplicação é controlada basicamente por 4 elementos:
1. `models.py` indica as tabelas que serão criadas e os atributos de cada tabela
2. `urls.py` indica os caminhos referentes a essa aplicação que podem ser acessados no sistema. Neste caso, são os caminhos ('amostra/', 'amostra/listar', 'amostra/adicionar')
3. `views.py` indica as funções que são feitas quando cada uma das páginas indicadas em `urls.py` é acessado
4. `templates/amostra` possui todas as páginas html do sistema
5. `forms.py` possui a representação dos formulários que existirão no sistema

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

### `admin.py`

* Permite manipular os dados de Amostra através do site do admin
* Para usar o site do admin, use o seguinte comando: `python manage.py createsuperuser`

### `forms.py`

* Indicar o que vai ter quando for necessário um formulário para criar novos elementos do tipo Amostra

### `models.py`

* Adicionei os elementos que farão parte da tabela Amostra
* `def __str__` indica como os elementos de Amostra serão identificados quando forem selecionados
* `class Meta` permite adicionar algumas características à tabela. Nesse caso, adicionei que deve ser ordenado de forma decrescente pela data da coleta

### `urls.py`

* `app_name = 'amostra'` indica como deve ser identificado os caminhos desta aplicação
* Em `path` você indica o caminho do site, qual view ele irá acessar, e como ele será acessado

Com isso, se quiser acessar o caminho que leva a listar as amostras, deve-se indicar o nome `amostra:listar`

### `views.py`

Neste arquivo são colocadas quaisquer funções que sejam necessárias para a execução das funções do sistema, e as funções que são executadas quando as páginas são abertas.

* `def home(request)` renderiza a página `index.html` quando o caminho 'localhost:8000/amostra' for acessado
* `def listar(request)` renderiza a página `listar.html` quando o caminho 'localhost:8000/amostra/listar' for acessado, passando como parâmetro (context) todos os objetos do tipo Amostra
* `def adicionar(request)` renderiza a página `adicionar.html` quando o caminho 'localhost:8000/amostra/adicionar' for acessado
