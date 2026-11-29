# Entre Abas

Organizador de leituras para quem lê fanfics e livros. Em vez de manter dezenas de abas abertas, o leitor reúne tudo em uma única estante pessoal.

**Site:** https://entre-abas-ya4r.onrender.com/

Projeto desenvolvido para a disciplina de Desenvolvimento Web do CEUB.

## Sobre o projeto

O Entre Abas é uma plataforma web de organização de leituras. Cada pessoa cria uma conta, cadastra as obras que acompanha e as organiza em quatro estantes fixas:

- **Lendo**
- **Lido**
- **Quero Ler**
- **Favoritos**

Uma mesma obra pode estar em mais de uma estante ao mesmo tempo.

## Funcionalidades

- Cadastro, login e logout, com opção "Lembrar de mim" (30 dias).
- Cadastro manual de obras (título, autor, plataforma e link), para fanfics de AO3, Wattpad, Spirit, Tumblr e outras.
- Busca de livros pela API pública da [Open Library](https://openlibrary.org/), com adição direta à estante.
- Edição dos dados da obra e das estantes em que ela está.
- Mover ou copiar a obra entre estantes.
- Remoção da obra com janela de confirmação.
- Perfil com totais, barra de progresso de lidas e abas por estante.
- Página "Sobre" e recursos de acessibilidade (navegação por teclado, foco visível, leitores de tela).

## Tecnologias

- PHP 8 com PDO
- PostgreSQL
- HTML, CSS e JavaScript (sem frameworks)
- Docker (imagem `php:8.3-apache`)
- Hospedagem na Render

## Estrutura do projeto

```
.
├── config/            conexão com o banco, leitura do .env e proteção de páginas
├── database/
│   └── schema.sql     esquema do PostgreSQL (tabelas, índices, triggers e views)
├── public/            raiz do servidor: páginas e arquivos estáticos
│   ├── actions/       ações (POST) que gravam no banco
│   ├── assets/        CSS e JavaScript
│   └── partials/      layout compartilhado
├── src/               regras de negócio: cadastro, login, "lembrar de mim", sessão
└── Dockerfile
```

Fluxo de uma requisição: a página exibe o formulário, o formulário envia um POST para uma ação em `public/actions/`, a ação chama a regra em `src/`, que usa a conexão de `config/` para acessar o banco, e depois redireciona de volta para a página.

## Banco de dados

Tabelas principais:

| Tabela | Função |
|---|---|
| `usuarios` | contas de usuário |
| `tokens_login` | tokens do "lembrar de mim" |
| `estantes` | as quatro estantes fixas |
| `obras` | obras cadastradas por cada usuário |
| `obras_estantes` | relação muitos-para-muitos entre obras e estantes |

O banco também aplica regras de integridade: e-mail e nome de usuário únicos sem diferenciar maiúsculas, obra única por usuário (título, autor e plataforma), estantes protegidas contra alteração e exclusão, e obrigatoriedade de cada obra estar em pelo menos uma estante.

## Como rodar localmente

### Requisitos

- PHP 8 com as extensões `pdo_pgsql` e `curl`
- PostgreSQL

### Passo a passo

1. Crie um banco e carregue o esquema:

   ```
   createdb entre_abas
   psql -d entre_abas -f database/schema.sql
   ```

2. Crie um arquivo `.env` na raiz do projeto:

   ```
   DATABASE_URL=postgresql://postgres:SUA_SENHA@localhost:5432/entre_abas
   DATABASE_SSLMODE=disable
   ```

   `DATABASE_SSLMODE=disable` só é necessário em banco local sem SSL. Em produção, o SSL é exigido por padrão.

3. Inicie o servidor, com `public/` como raiz:

   ```
   php -S localhost:8000 -t public
   ```

4. Acesse http://localhost:8000.

A pasta `public/` precisa ser a raiz do servidor, pois os links das páginas começam com `/`.

## Rodar com Docker

```
docker build -t entre-abas .
docker run -p 10000:10000 -e DATABASE_URL="postgresql://usuario:senha@host:5432/banco" entre-abas
```

O container lê a porta pela variável `PORT` (padrão 10000), o que permite publicar na Render sem alterações.

## Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `DATABASE_URL` | endereço de conexão com o PostgreSQL (obrigatória) |
| `DATABASE_SSLMODE` | use `disable` para testar localmente sem SSL |
| `PORT` | porta do servidor no Docker (padrão 10000) |

Nunca envie o arquivo `.env` para o repositório.

## Rotas de ação

| Rota | O que faz |
|---|---|
| `POST /actions/cadastrar_usuario.php` | cria conta |
| `POST /actions/login.php` | login (com "lembrar de mim") |
| `POST /actions/logout.php` | encerra a sessão e revoga o token lembrado |
| `POST /actions/cadastrar_obra.php` | cadastra obra (manual ou Open Library) em uma ou mais estantes |
| `POST /actions/editar_obra.php` | edita título, autor, plataforma e link |
| `POST /actions/editar_estantes.php` | altera as estantes da obra |
| `POST /actions/excluir_obra.php` | remove da estante aberta e apaga a obra se for a última |
| `POST /actions/mover_obra.php` | move ou copia a obra para outra estante |

## Segurança

- Senhas guardadas com `password_hash`; nunca em texto puro.
- Consultas com prepared statements do PDO, contra SQL Injection.
- Toda saída de dados do usuário passa por `htmlspecialchars`, contra XSS.
- `session_regenerate_id` no login, contra session fixation.
- Cookie "lembrar de mim" com `HttpOnly`, `SameSite=Lax` e `Secure` (em HTTPS). O banco guarda só o hash do validador, que é trocado a cada uso.
- Cada ação confere se a obra pertence ao usuário logado.


## Equipe

- Ana Júlia
- Beatriz Dezotti
- Grazielle Santana
- Lara Abreu
