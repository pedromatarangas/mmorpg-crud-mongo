# Sistema de Gerenciamento de MMORPG (MongoDB)

Trabalho C3 da disciplina de **Banco de Dados** (FAESA, 2026/2), professor Howard Roatti.

Aplicação de terminal em **Python** que faz o CRUD (inserir, atualizar, remover e relatórios) de um MMORPG no banco não relacional **MongoDB**: jogadores, guildas e personagens. É a continuação do trabalho C2, feito em Oracle ([mmorpg-crud-oracle](https://github.com/pedromatarangas/mmorpg-crud-oracle)).

## Integrantes

- Pedro Marques Matarangas
- Davi de Brito Teixeira
- Samuel Floriano Oliveira de Siqueira
- Artur Carmo dos Santos
- Gabriel Leal Hoffoman

## Vídeo de demonstração

[Assista no YouTube](https://youtu.be/8L9hBuLPTXY)

## Modelo de dados

O sistema tem três coleções, com os mesmos nomes das tabelas da C2. Um jogador possui vários personagens e uma guilda agrupa vários personagens; cada personagem guarda o `id_jogador` e o `id_guilda` do seu dono e da sua guilda.

| Coleção | Campos |
|---|---|
| guildas | id_guilda (principal), nome, data_criacao |
| jogadores | id_jogador (principal), nickname, email, data_cadastro |
| personagens | id_personagem (principal), nome, classe, nivel, id_jogador, id_guilda |

O diagrama relacional está em [diagrams/](diagrams/).

## Organização

- `diagrams/`: diagrama relacional.
- `sql/`: scripts da C2 que criam as tabelas no Oracle (usados pela migração).
- `src/conexion/`: conexões com o MongoDB (`mongo_queries.py`) e com o Oracle (`oracle_queries.py`, usado só na migração).
- `src/migrar_oracle_para_mongo.py`: lê as tabelas da C2 no Oracle e cria as coleções e os documentos no MongoDB.
- `src/model/`: classes das entidades (Guilda, Jogador, Personagem).
- `src/controller/`: classes que inserem, atualizam e removem documentos.
- `src/reports/`: relatórios, feitos com o `aggregate` do MongoDB.
- `src/utils/`: menus, splash screen e leitura de dados do teclado.
- `src/principal.py`: programa principal.

## Como executar (Linux, na VM da disciplina)

### 1. Ligar os bancos

Na pasta dos serviços da VM (onde fica o `docker-compose.yml`):

```bash
docker compose up -d oracle
docker compose up -d mongo
```

Aguarde cerca de 2 minutos para o Oracle terminar de iniciar.

### 2. Baixar o projeto e instalar as bibliotecas

```bash
git clone https://github.com/pedromatarangas/mmorpg-crud-mongo.git
cd mmorpg-crud-mongo/src
pip3 install -r requirements.txt --break-system-packages
```

São usadas a `pymongo` (MongoDB) e a `oracledb` (Oracle, apenas na migração).

### 3. Conferir os dados de conexão

- **MongoDB:** topo do arquivo `src/conexion/mongo_queries.py`. Padrão: usuário `mongoadmin`, senha `secret`, `localhost`, porta `27017`, banco `labdatabase`.
- **Oracle:** topo do arquivo `src/conexion/oracle_queries.py`. Padrão: usuário `labdatabase`, senha `lab@Database2025`, `localhost`, porta `1521`, service name `XEPDB1`.

Para testar a conexão com o MongoDB:

```bash
python3 teste_conexao_mongo.py
```

### 4. Criar os dados

Primeiro, as tabelas e os dados de exemplo no Oracle (projeto C2). Depois, a migração para o MongoDB:

```bash
python3 criar_tabelas.py
python3 migrar_oracle_para_mongo.py
```

A migração apaga e recria as coleções `guildas`, `jogadores` e `personagens` e copia todos os registros das tabelas como documentos.

### 5. Executar o sistema

```bash
python3 principal.py
```

O programa principal usa apenas o MongoDB.

## Como usar

Ao iniciar, a tela inicial mostra o total de documentos de cada coleção. No menu principal:

1. **Relatórios:** personagens por classe (agrupamento), personagens por guilda (agrupamento com junção) e lista completa de personagens (junção).
2. **Inserir documentos:** escolha a coleção e informe os dados pedidos.
3. **Atualizar documentos:** escolha a coleção, o documento pelo ID e informe os novos dados.
4. **Remover documentos:** escolha a coleção e o documento pelo ID. Um jogador com personagens pode ser removido junto com eles, após confirmação. Uma guilda com personagens não pode ser removida: transfira os personagens para outra guilda antes.
5. **Sair.**

## Uso de IA

Os prompts usados como apoio estão registrados em [PROMPTS.md](PROMPTS.md).
