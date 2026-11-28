# Relatório — Projeto CRUD de vagas com SQLite

## 1. Como o projeto funciona

### 1.1 Objetivo da aplicação e o que significa CRUD

O objetivo deste projeto é criar um programa para cadastrar e organizar vagas de estágio. Ele funciona pelo terminal e utiliza um banco de dados SQLite para guardar as informações. Pelo menu, o usuário consegue cadastrar uma vaga, consultar as vagas que já foram salvas, alterar os dados de uma vaga ou excluir um registro.

Essas quatro ações são conhecidas como CRUD. Essa sigla vem de palavras em inglês e representa as principais operações feitas em um banco de dados:

- **Create (Criar):** serve para cadastrar uma nova vaga. No projeto, é utilizada a função `criar_vaga()` junto com o comando SQL `INSERT`.
- **Read (Ler):** permite consultar as vagas cadastradas. Para isso, são usados o comando `SELECT` e as funções `listar_vagas()` e `buscar_vaga()`.
- **Update (Atualizar):** é usado para modificar as informações de uma vaga que já existe. No código, aparecem o comando `UPDATE` e a função `atualizar_vaga()`.
- **Delete (Excluir):** permite remover uma vaga do banco. Essa operação utiliza o comando `DELETE` e a função `remover_vaga()`.

Cada vaga possui um `id`, que funciona como identificador, além de um título, o nome da empresa e um telefone para contato.

### 1.2 Como os dados chegam até o banco `vagas.db`

Quando o usuário escolhe a opção **1 — Cadastrar** no menu, o arquivo `app.py` chama a função `cadastrar()`. Ela utiliza `ler_dados()` para pedir que o usuário digite o título da vaga, o nome da empresa e o telefone. Depois disso, essas informações são enviadas para a função `crud.criar_vaga()`.

No arquivo `crud.py`, a função `criar_vaga()` prepara um comando SQL para inserir os dados na tabela `vaga`:

```sql
INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)
```

Os pontos de interrogação (`?`) indicam onde cada informação será colocada. O título passa pela função `upper()`, que transforma as letras em maiúsculas. Depois, o SQLite verifica se os dados respeitam as regras definidas para a tabela. Se estiver tudo certo, a função `commit()` confirma o cadastro e o programa recebe o ID da nova vaga.
A conexão com o banco é feita pela função `crud.conectar()`, que utiliza `sqlite3.connect()` para acessar o arquivo `vagas.db`. Caso esse arquivo ainda não exista, o SQLite cria um novo. No projeto, ele fica na pasta principal. Além disso, a função `crud.criar_tabela()` executa o conteúdo do arquivo `sql/schema.sql`, garantindo que a tabela necessária exista.
O caminho das informações pode ser entendido desta forma:

```text
Usuário no terminal
       |
       v
app.py — mostra o menu e recebe os dados
       |
       v
crud.py — prepara e executa o comando SQL
       |
       v
SQLite — verifica os dados e as regras da tabela
       |
       v
vagas.db — guarda a vaga, caso os dados estejam corretos
       |
       v
app.py — mostra o resultado para o usuário
```

Se algum dado não respeitar uma regra da tabela, o SQLite gera um erro chamado `sqlite3.IntegrityError`. O `app.py` trata esse erro e mostra uma mensagem no terminal, sem precisar fechar o programa imediatamente.

### 1.3 Para que serve cada arquivo do projeto

| Arquivo ou pasta | Função no projeto |
|---|---|
| `src/app.py` | É a parte que interage com o usuário pelo terminal. Mostra o menu, recebe as informações e chama as funções necessárias. Também apresenta os resultados. |
| `src/crud.py` | É responsável por conversar com o SQLite. Nele ficam as funções que criam, consultam, atualizam e removem vagas. Também abre a conexão e confirma as alterações no banco. |
| `sql/schema.sql` | Define como será a tabela `vaga`, quais são seus campos e quais regras os dados precisam seguir, como `NOT NULL` e `CHECK`. |
| `sql/dados_exemplo.sql` | Possui cinco comandos `INSERT` com vagas de exemplo. Esse arquivo precisa ser executado separadamente, pois o programa não o carrega automaticamente. |
| `sql/exercicios.sql` | Contém exercícios para praticar SQL, como consultas com `SELECT`, filtros, ordenação, cadastros, alterações, exclusões e transações. Também possui um desafio sobre normalização e chave estrangeira. Esse arquivo não faz parte da execução do menu. |
| `vagas.db` | É o arquivo que armazena os dados das vagas. Ele fica na pasta principal do projeto e é criado pelo SQLite quando necessário. |

O arquivo `dados_exemplo.sql` pode ser usado para colocar cinco vagas de demonstração no banco. Para isso, primeiro é necessário criar o banco e a tabela. Depois, o arquivo pode ser executado em um programa que trabalhe com SQLite, como o DB Browser for SQLite. É importante lembrar que, se ele for executado mais de uma vez, os mesmos exemplos serão inseridos novamente.

Outro detalhe é o `commit()`, que confirma as alterações feitas no banco para que elas fiquem salvas. Também é preciso ter cuidado com os comandos `UPDATE` e `DELETE`: quando são usados sem `WHERE`, podem alterar ou apagar todos os registros da tabela, e não apenas uma vaga.

---

## 2. Exemplo de execução do programa

A execução apresentada nesta parte foi feita com os arquivos do projeto organizados nas pastas `src/` e `sql/`, utilizando um banco de dados novo. O registro dessa execução está no arquivo `evidencias/terminal_execucao.txt`.

Como o banco estava vazio no começo, os IDs das vagas começaram em 1. Caso o programa seja executado em outro banco que já tenha registros, esses números podem ser diferentes.

### 2.1 Comando para iniciar o programa

Na pasta principal do projeto, foi utilizado o seguinte comando no terminal:

```bash
python src/app.py
```

### 2.2 Resultado mostrado no terminal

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

### 2.3 Entendendo o que aconteceu em cada etapa

1. **Primeiro cadastro:** foi cadastrada a vaga “Estagiário Python”, da empresa “Tech Campinas”, com um telefone começando por 19. O programa informou que ela recebeu o ID 1.
2. **Segundo cadastro:** foi cadastrada a vaga “Suporte de TI”, da empresa “Inova Sistemas”. Ela recebeu o ID 2.
3. **Listagem:** ao escolher a opção 2, o programa mostrou as duas vagas que estavam salvas. Os títulos apareceram em letras maiúsculas porque o código utiliza `titulo.upper()` na hora de cadastrar.
4. **Atualização:** foi escolhida a opção 4 e informado o ID 1. O título e o telefone dessa vaga foram alterados, e o terminal mostrou a mensagem “Vaga atualizada.”
5. **Remoção:** na opção 5, foi informado o ID 2. O programa removeu essa vaga e confirmou a operação.
6. **Nova listagem:** ao listar novamente, apareceu somente a vaga de ID 1, já com os dados atualizados. Isso mostra que a alteração e a remoção funcionaram.
7. **Cadastro com nome de empresa curto:** foi feita uma tentativa de cadastrar a empresa “AB”. O banco não aceitou porque o nome possui menos de três caracteres.
8. **Cadastro com DDD diferente:** depois, foi informado um telefone começando por 11. O banco também recusou esse cadastro, pois a regra do projeto exige que o telefone comece com 19.
9. **Encerramento:** por último, a opção 0 foi escolhida para sair do programa.

---

## 3. Explicação da função `criar_vaga()`

A função escolhida para explicar foi a `criar_vaga()`, que está no arquivo `src/crud.py`. Ela é responsável por inserir uma nova vaga no banco de dados.

O código da função é:

```python
def criar_vaga(conexao, titulo, empresa, telefone):
    sql = 'INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)'
    cursor = conexao.execute(sql, (titulo.upper(), empresa, telefone))
    conexao.commit()
    return cursor.lastrowid
```

### 3.1 Entendendo o comando SQL

O comando utilizado dentro da função é:

```sql
INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)
```

Cada parte tem uma função:

- `INSERT INTO vaga` informa que um novo registro será colocado na tabela chamada `vaga`.
- `(titulo, empresa, telefone)` mostra quais colunas vão receber os dados.
- `VALUES` indica que os valores dessas colunas serão informados em seguida.
- Os três sinais `?` são espaços reservados para os valores: o primeiro é o título, o segundo é o nome da empresa e o terceiro é o telefone.

Na linha que executa o comando, os valores são enviados nesta ordem: `(titulo.upper(), empresa, telefone)`. Isso quer dizer que o título é convertido para maiúsculas antes de ser salvo. Já o nome da empresa e o telefone são enviados da forma como foram digitados.

### 3.2 Por que são usados os sinais `?`?

Os sinais `?` servem para passar os dados separados do comando SQL. Isso é importante porque o que o usuário digita deve ser entendido como informação, e não como parte de um comando do banco de dados.

Por exemplo, uma pessoa poderia digitar um texto com aspas ou palavras que parecem comandos SQL. Usando os parâmetros com `?`, o SQLite recebe esse conteúdo como um valor. Essa forma de trabalhar ajuda a evitar um problema chamado **SQL Injection**, que acontece quando alguém tenta usar os dados de entrada para modificar uma consulta ou executar comandos SQL que não deveriam ser executados.

### 3.3 O que a função retorna e como o programa utiliza esse valor

Depois de executar o `INSERT`, a função chama `conexao.commit()`. Esse comando confirma a alteração para que o novo registro seja salvo no banco.

Na última linha, `cursor.lastrowid` devolve o ID do registro que acabou de ser inserido. Esse número é útil para identificar a vaga cadastrada.

No arquivo `app.py`, a função `cadastrar()` recebe esse ID na variável `novo_id` e mostra o resultado no terminal:

```python
def cadastrar(conexao):
    novo_id = crud.criar_vaga(conexao, *ler_dados())
    print(f'Vaga cadastrada com o id {novo_id}.')
```

Assim, o arquivo `crud.py` cuida da operação no banco de dados e devolve o identificador da vaga. Depois, o `app.py` usa esse número para avisar ao usuário que o cadastro foi realizado.

---

## 4. Easter egg — regras que fazem o banco recusar uma vaga

Uma parte interessante do projeto são algumas regras que ficam definidas no arquivo `sql/schema.sql`. Elas determinam quais informações podem ser cadastradas na tabela `vaga`.

As duas regras principais aparecem nestas linhas:

```sql
empresa  TEXT NOT NULL CHECK (length(empresa) >= 3),
telefone TEXT NOT NULL CHECK (telefone LIKE '19%')
```

### 4.1 Regra para o campo `empresa`

A condição `length(empresa) >= 3` verifica quantos caracteres foram digitados no nome da empresa. Para o cadastro ser aceito, o nome precisa ter pelo menos três caracteres.

Alguns exemplos:

- `AB`: não é aceito, porque possui somente dois caracteres.
- `IBM`: passa nessa regra, pois possui três caracteres.
- `Tech Campinas`: também passa nessa regra, pois tem mais de três caracteres.

Além disso, `NOT NULL` significa que o campo não pode receber um valor nulo no banco de dados.

### 4.2 Regra para o campo `telefone`

A condição `telefone LIKE '19%'` verifica se o telefone começa com os números 19. O símbolo `%` significa que pode existir qualquer sequência de caracteres depois desses números.

Exemplos:

- `19 3333-1000`: é aceito por essa regra, pois começa com 19.
- `19 9999-0000`: também é aceito por essa regra.
- `11 3333-1000`: é recusado, pois começa com 11.
- `21 9999-0000`: é recusado, pois começa com 21.

Esse campo também utiliza `NOT NULL`, então não pode receber um valor nulo. Vale lembrar que a regra `LIKE '19%'` verifica somente os primeiros números. Ela não confere se o restante do telefone tem a quantidade certa de dígitos ou se está em um formato completo.

### 4.3 E o campo `titulo`?

O campo `titulo` está definido como `TEXT NOT NULL`. Isso significa que ele deve receber um valor de texto e não pode ser nulo.

Diferente dos outros campos, o título não possui uma regra `CHECK` para definir uma quantidade mínima de caracteres. Também é importante entender que `NOT NULL` não significa que o texto não pode ficar vazio. Essa condição impede um valor nulo, mas não é a mesma coisa que impedir uma string vazia.

### 4.4 Qual mensagem aparece quando uma regra não é respeitada?

Quando foi feita uma tentativa de cadastrar a empresa `AB`, apareceu esta mensagem no terminal:

```text
O banco recusou os dados: CHECK constraint failed: length(empresa) >= 3
```

Isso aconteceu porque o nome da empresa não atingiu o mínimo de três caracteres.

Na tentativa de cadastrar um telefone começando por `11`, apareceu outra mensagem:

```text
O banco recusou os dados: CHECK constraint failed: telefone LIKE '19%'
```

Nesse caso, o telefone não seguiu a regra que exige o início com 19.

Essas falhas são identificadas pelo SQLite quando o comando `INSERT` é executado. No Python, elas chegam como uma exceção chamada `sqlite3.IntegrityError`.

O arquivo `app.py` possui um bloco `try/except` para tratar esse tipo de erro:

```python
try:
    OPCOES[escolha][1](conexao)
except sqlite3.IntegrityError as erro:
    print(f'O banco recusou os dados: {erro}')
```

O `try` tenta executar a opção escolhida pelo usuário. Caso aconteça uma falha de integridade, o `except` captura o erro e mostra uma mensagem explicando o motivo. Depois disso, o programa pode voltar a exibir o menu. Como os dados foram recusados, o registro inválido não é salvo.

### 4.5 Por que é importante deixar essas regras no banco de dados?

Na minha compreensão, colocar essas regras diretamente no banco é importante porque os dados ficam protegidos mesmo quando são inseridos por outro programa ou diretamente por uma ferramenta de SQLite.

Se as verificações existissem somente no `app.py`, alguém poderia tentar cadastrar informações por outro caminho, sem passar pelas validações do menu. Como as condições estão no `schema.sql`, o próprio SQLite verifica os dados e impede que registros fora das regras sejam gravados.

Dessa forma, o projeto mantém as informações mais organizadas e diminui a chance de guardar dados inválidos na tabela.
