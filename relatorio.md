# Relatório — Projeto CRUD de vagas com SQLite

**Integrantes:** __________________________________ e __________________________________  
**Turma:** ____________________  
**Data:** ____/____/________

## 1. Como o projeto funciona

### 1.1 Objetivo da aplicação e significado de CRUD

O objetivo da aplicação é cadastrar e administrar vagas de estágio usando um menu no terminal e um banco de dados SQLite. O usuário pode inserir vagas, consultar os registros, atualizar os dados de uma vaga e remover uma vaga.

CRUD é a sigla das quatro operações básicas realizadas em dados:

- **Create (Criar):** inserir uma nova vaga. No projeto, essa operação usa o comando SQL `INSERT` e a função `criar_vaga()`.
- **Read (Ler):** consultar vagas. São usados os comandos `SELECT` e as funções `listar_vagas()` e `buscar_vaga()`.
- **Update (Atualizar):** modificar os dados de uma vaga existente. São usados `UPDATE` e `atualizar_vaga()`.
- **Delete (Excluir):** remover uma vaga. São usados `DELETE` e `remover_vaga()`.

Cada vaga possui um identificador (`id`), um título, o nome da empresa e um telefone.

### 1.2 Caminho de um dado desde o menu até `vagas.db`

Quando o usuário escolhe a opção **1 — Cadastrar**, o `app.py` chama a função `cadastrar()`. Essa função usa `ler_dados()` para receber o título, a empresa e o telefone digitados no terminal. Em seguida, chama `crud.criar_vaga()` e envia os três valores.

No `crud.py`, `criar_vaga()` prepara um comando `INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)`. Os valores são passados separadamente ao SQLite. O título é convertido para letras maiúsculas com `upper()`. O banco verifica as restrições definidas na tabela. Se os dados forem aceitos, a função confirma a gravação com `commit()` e devolve o ID gerado. O `app.py` mostra esse ID ao usuário.

A conexão é aberta por `crud.conectar()`, que usa `sqlite3.connect()` com o caminho do arquivo `vagas.db`. Se o arquivo ainda não existir, o SQLite o cria. No projeto, o caminho é definido para que o banco fique na raiz da pasta do projeto. A função `crud.criar_tabela()` lê e executa o conteúdo de `sql/schema.sql` para garantir que a tabela exista.

O fluxo pode ser resumido assim:

```text
Usuário no terminal
       |
       v
app.py — recebe a opção e os dados
       |
       v
crud.py — chama a função e prepara o SQL
       |
       v
SQLite — executa o comando e verifica as regras do schema.sql
       |
       v
vagas.db — armazena a vaga se os dados forem válidos
       |
       v
app.py — informa o resultado ao usuário
```

Se uma regra do banco for violada, o SQLite gera uma exceção `sqlite3.IntegrityError`. O `app.py` captura essa exceção e apresenta uma mensagem em vez de encerrar o menu imediatamente.

### 1.3 Papel dos arquivos

| Arquivo ou pasta | Papel no projeto |
|---|---|
| `src/app.py` | É a interface de terminal. Exibe o menu, recebe os dados e os IDs, chama as funções do CRUD e mostra os resultados. |
| `src/crud.py` | Faz a comunicação com SQLite. Abre a conexão, executa os comandos SQL de criação, consulta, atualização e remoção, confirma alterações e devolve resultados ao `app.py`. |
| `sql/schema.sql` | Define a estrutura da tabela `vaga`, seus campos e as restrições de integridade, incluindo `NOT NULL` e `CHECK`. |
| `sql/dados_exemplo.sql` | Contém cinco comandos `INSERT` para preencher a tabela com vagas de exemplo. Precisa ser executado separadamente; o `app.py` não o carrega automaticamente. |
| `sql/exercicios.sql` | Reúne exercícios de SQL com `SELECT`, filtros, ordenação, `INSERT`, `UPDATE`, `DELETE`, transações e um desafio sobre normalização e chave estrangeira. Não é executado pelo menu do CRUD. |
| `vagas.db` | É o arquivo do banco SQLite, criado na raiz do projeto quando a conexão é aberta, caso ainda não exista. Armazena os registros. |

O arquivo `dados_exemplo.sql` é útil para popular o banco com cinco vagas de demonstração. Para usá-lo, primeiro é necessário ter o banco e a tabela criados; depois, o script pode ser executado em uma ferramenta de SQLite, como o DB Browser for SQLite. Executar esse script mais de uma vez insere os mesmos exemplos novamente, pois os comandos são `INSERT` comuns.

O `commit()` confirma as alterações para que permaneçam gravadas no arquivo. Já um comando `UPDATE` ou `DELETE` sem `WHERE` pode afetar todas as linhas da tabela, por isso a condição deve ser usada com atenção.

---

## 2. Exemplo de execução

A sequência abaixo foi executada com os arquivos do projeto organizados nas pastas `src/` e `sql/` e com um banco novo. O registro da interação está disponível em `evidencias/terminal_execucao.txt`. Os IDs começam em 1 porque o banco usado nessa execução estava vazio. Em outro computador ou em um banco que já tenha registros, os IDs podem ser diferentes.

### 2.1 Comando usado para iniciar o programa

Na pasta principal do projeto, o comando é:

```bash
python src/app.py
```

### 2.2 Saída do terminal

```text
=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 1
Título: Estagiário Python
Empresa: Tech Campinas
Telefone (DDD 19): 19 3333-1000
Vaga cadastrada com o id 1.

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 1
Título: Suporte de TI
Empresa: Inova Sistemas
Telefone (DDD 19): 19 4444-2000
Vaga cadastrada com o id 2.

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 2
[1] ESTAGIÁRIO PYTHON | Tech Campinas | 19 3333-1000
[2] SUPORTE DE TI | Inova Sistemas | 19 4444-2000

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 4
ID da vaga: 1
Título: Desenvolvedor Python
Empresa: Tech Campinas
Telefone (DDD 19): 19 9999-0000
Vaga atualizada.

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 5
ID da vaga: 2
Vaga removida.

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 2
[1] DESENVOLVEDOR PYTHON | Tech Campinas | 19 9999-0000

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 1
Título: Analista
Empresa: AB
Telefone (DDD 19): 19 3333-1000
O banco recusou os dados: CHECK constraint failed: length(empresa) >= 3

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 1
Título: Estagiário
Empresa: Empresa Boa
Telefone (DDD 19): 11 3333-1000
O banco recusou os dados: CHECK constraint failed: telefone LIKE '19%'

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 0
```

### 2.3 O que cada passo fez

1. **Primeiro cadastro:** foi criada a vaga “Estagiário Python”, da empresa “Tech Campinas”, com telefone iniciado em 19. O programa informou o ID 1.
2. **Segundo cadastro:** foi criada a vaga “Suporte de TI”, da empresa “Inova Sistemas”. O programa informou o ID 2.
3. **Listagem:** a opção 2 exibiu as duas vagas armazenadas. Os títulos aparecem em letras maiúsculas porque `criar_vaga()` usa `titulo.upper()`.
4. **Atualização:** a opção 4 localizou o ID 1 e substituiu seu título e telefone pelos novos valores. O programa exibiu “Vaga atualizada.”
5. **Remoção:** a opção 5 removeu o registro de ID 2 e mostrou “Vaga removida.”
6. **Listagem final:** a opção 2 mostrou apenas a vaga de ID 1, já atualizada, confirmando que a outra foi removida.
7. **Tentativa com empresa curta:** foi tentado cadastrar a empresa “AB”. O banco recusou porque o nome possui menos de três caracteres.
8. **Tentativa com DDD inválido:** foi tentado um telefone iniciado por 11. O banco recusou porque o telefone não começa com 19.
9. **Saída:** a opção 0 encerrou o menu.

---

## 3. Explicação da função `criar_vaga()`

A função escolhida foi `criar_vaga()`, localizada em `src/crud.py`:

```python
def criar_vaga(conexao, titulo, empresa, telefone):
    sql = 'INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)'
    cursor = conexao.execute(sql, (titulo.upper(), empresa, telefone))
    conexao.commit()
    return cursor.lastrowid
```

### 3.1 Explicação do comando SQL

O comando usado é:

```sql
INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)
```

- `INSERT INTO vaga` indica que será inserido um novo registro na tabela chamada `vaga`.
- `(titulo, empresa, telefone)` identifica as colunas que receberão os valores.
- `VALUES` indica que, em seguida, serão fornecidos os valores correspondentes.
- Os três `?` são marcadores de parâmetros. O primeiro recebe o título, o segundo recebe a empresa e o terceiro recebe o telefone.

Na chamada de `execute()`, os valores são fornecidos nesta ordem: `(titulo.upper(), empresa, telefone)`. Portanto, o título é convertido para maiúsculas antes de ser armazenado, enquanto empresa e telefone são enviados como foram recebidos.

### 3.2 Por que usar `?` em vez de colar os valores no SQL?

Os valores são enviados separadamente do texto do comando. Isso evita que um conteúdo digitado pelo usuário seja interpretado como parte da instrução SQL. Por exemplo, um texto que contenha aspas e palavras parecidas com comandos SQL é tratado como dado, e não como uma nova instrução.

Essa prática ajuda a prevenir **SQL Injection**, que é uma forma de ataque em que entradas são usadas para tentar alterar a consulta ou executar comandos SQL indevidos. Os marcadores `?` permitem que o SQLite trate os parâmetros como valores.

### 3.3 O que a função devolve e como o `app.py` usa o retorno

Depois da execução, `conexao.commit()` confirma a gravação no banco. A expressão `cursor.lastrowid` devolve o ID do último registro inserido por aquela conexão.

No `app.py`, a função `cadastrar()` recebe esse retorno na variável `novo_id` e mostra uma mensagem ao usuário:

```python
def cadastrar(conexao):
    novo_id = crud.criar_vaga(conexao, *ler_dados())
    print(f'Vaga cadastrada com o id {novo_id}.')
```

Assim, o `crud.py` realiza a operação no banco e devolve o identificador; o `app.py` utiliza esse identificador para informar qual vaga foi cadastrada.

---

## 4. Easter egg — regras que fazem o banco recusar uma vaga

O comportamento escondido está definido em `sql/schema.sql`, na criação da tabela `vaga`. As duas restrições principais são escritas com `CHECK`:

```sql
empresa  TEXT NOT NULL CHECK (length(empresa) >= 3),
telefone TEXT NOT NULL CHECK (telefone LIKE '19%')
```

### 4.1 Regra do campo `empresa`

A expressão `length(empresa) >= 3` verifica o comprimento do texto informado no campo `empresa`. O resultado precisa ser maior ou igual a 3. Portanto, o nome da empresa deve ter pelo menos três caracteres.

Exemplos:

- `AB`: recusado, porque tem apenas dois caracteres.
- `IBM`: aceito pela regra de tamanho, porque tem três caracteres.
- `Tech Campinas`: aceito pela regra de tamanho.

O campo também tem `NOT NULL`, então não pode receber um valor SQL nulo.

### 4.2 Regra do campo `telefone`

A expressão `telefone LIKE '19%'` exige que o texto comece com os caracteres `19`. O símbolo `%` representa qualquer sequência de caracteres depois de `19`.

Exemplos:

- `19 3333-1000`: aceito por essa regra.
- `19 9999-0000`: aceito por essa regra.
- `11 3333-1000`: recusado, porque começa com `11`.
- `21 9999-0000`: recusado, porque começa com `21`.

O campo também possui `NOT NULL`. A verificação do `CHECK`, porém, só exige o prefixo `19`: ela não valida se o restante do telefone tem a quantidade correta de dígitos ou um formato completo.

### 4.3 E o campo `titulo`?

O campo `titulo` está definido como `TEXT NOT NULL`. Isso significa que ele não pode receber um valor SQL nulo. O schema não define para o título um `CHECK` de tamanho mínimo. `NOT NULL` também não é a mesma coisa que proibir texto vazio: são regras diferentes.

### 4.4 Qual erro aparece e de onde ele vem?

Quando o cadastro da empresa `AB` foi tentado, o terminal exibiu:

```text
O banco recusou os dados: CHECK constraint failed: length(empresa) >= 3
```

Quando foi tentado um telefone iniciado por `11`, o terminal exibiu:

```text
O banco recusou os dados: CHECK constraint failed: telefone LIKE '19%'
```

A violação da restrição é detectada pelo SQLite durante a execução do `INSERT`. A biblioteca `sqlite3` do Python apresenta essa falha como uma exceção do tipo `sqlite3.IntegrityError`.

O `app.py` possui um bloco `try/except` que captura especificamente essa exceção:

```python
try:
    OPCOES[escolha][1](conexao)
except sqlite3.IntegrityError as erro:
    print(f'O banco recusou os dados: {erro}')
```

O programa imprime a mensagem do erro e volta a exibir o menu. O registro inválido não é gravado. Portanto, a aplicação não precisa ser encerrada para informar que os dados foram recusados.

### 4.5 Por que é importante deixar essas regras no próprio banco?

As regras no banco protegem a integridade dos dados independentemente da interface usada para inserir informações. Se as validações existissem apenas no `app.py`, outro programa ou uma consulta SQL executada diretamente poderia tentar inserir dados que não seguem as regras. Com as restrições no `schema.sql`, o próprio SQLite rejeita esses registros.

Isso centraliza as regras importantes, reduz a chance de dados inválidos e protege a tabela mesmo quando ela é acessada por outra aplicação.
