# Roteiro 06 — Parte 2: Vitrine Comunitária no MariaDB

**Programação para a Internet 2 (ProgWeb 2)** · CST em Sistemas para a Internet · IFSC Câmpus Garopaba
Estudante: Rafael Bittencourt Fenianos · Prof. André Moraes

## Objetivo
Adaptar a Vitrine Comunitária do Roteiro 05 de SQLite para **MariaDB**, mantendo o mesmo contrato
REST (`/api/servicos`, mesmos nomes de campos) e tratando falhas reais do banco sem gravar no navegador.

## Tecnologias
Python 3 · Flask · flask-cors · PyMySQL · python-dotenv · MariaDB (XAMPP / phpMyAdmin) ·
HTML5 · Bootstrap 5 · JavaScript ES6 Modules · Fetch API (async/await)

## Estrutura
```
sql/00-preparar-banco.sql | 01-categorias.sql | 02-servicos.sql
backend/app.py            # GET/POST/PUT/DELETE /api/servicos + /api/status
backend/db.py             # conexão PyMySQL (.env)
backend/migrar_sqlite.py  # migração opcional do vitrine.db do Roteiro 05
backend/.env.example      # modelo (o .env real NÃO é versionado)
frontend/index.html, styles.css
frontend/js/main.js | services/vitrineService.js | views/vitrineView.js | utils/formatters.js
evidencias/
```

## Como executar
1. XAMPP: inicie **MySQL/MariaDB** e **Apache**; no phpMyAdmin execute `sql/00-preparar-banco.sql`
   e, dentro de `progweb2_mariadb`, `sql/01-categorias.sql` e `sql/02-servicos.sql`.
2. Backend:
   ```sh
   cd backend
   python -m pip install -r requirements.txt
   cp .env.example .env          # Windows PowerShell: Copy-Item .env.example .env
   python app.py
   ```
3. Frontend (outro terminal): `cd frontend` e `python -m http.server 5500 --bind 127.0.0.1`;
   abra `http://127.0.0.1:5500` (com cache desativado nas ferramentas do navegador).
4. Migração opcional: copie o `vitrine.db` do Roteiro 05 como `backend/vitrine-origem.db`,
   esvazie a tabela (`DELETE FROM servicos;`) e rode `python migrar_sqlite.py`.

## Testes realizados (ver pasta `evidencias/`)
- **C** — dois serviços cadastrados pelo modal (`POST` 201), gravados no MariaDB
- **R** — Recarregar lista os registros do banco; filtro por categoria funciona
- **U** — edição do preço base (`PUT` 200), exibido como R$ 199,90 (DECIMAL no banco)
- **D** — exclusão (`DELETE` 204)
- **Persistência** — API reiniciada e `SELECT id, nome, precoBase FROM servicos ORDER BY id DESC;` confere os dados
- **Validação** — `POST` incompleto retorna HTTP 422 com a mensagem do campo
- **Falha controlada** — com o MariaDB parado, o erro aparece dentro do modal e nada é salvo no LocalStorage

> Testes executados com MariaDB 10.11; a consulta de comprovação foi feita pelo cliente de linha de
> comando do MariaDB (o mesmo SQL do phpMyAdmin).

## O que mudou entre SQLite e MariaDB? Por que o frontend continua usando as mesmas rotas?
No Roteiro 05 o banco era um arquivo (`vitrine.db`) aberto diretamente pelo Flask com o módulo
`sqlite3`. Agora o banco é um **servidor** (MariaDB, porta 3306) acessado pela rede através do
conector PyMySQL, com usuário próprio de permissões limitadas e credenciais lidas do `.env`. Também
mudaram o dialeto SQL (`AUTO_INCREMENT`, `DECIMAL` para o preço, placeholders `%s`) e o tratamento de
erros: se o servidor de banco cair, a API responde 503 e o frontend mostra o erro em vez de gravar no
navegador. O frontend continua igual porque ele só conhece o **contrato HTTP** da API — as rotas
`/api/servicos`, os verbos e os nomes dos campos em JSON. Como a troca de banco ficou isolada no
backend, a camada de serviços do frontend não precisou saber qual banco existe por trás da API.

## Desafio complementar (proposta de projeto)
Uma categoria (tabela da Parte 1) possui vários serviços: criar `servicos.categoria_id INT UNSIGNED`
com `FOREIGN KEY (categoria_id) REFERENCES categorias(id) ON DELETE RESTRICT`, listar com
`SELECT s.*, c.nome AS categoria FROM servicos s JOIN categorias c ON c.id = s.categoria_id` e
preencher o `<select>` do modal a partir de `GET /api/categorias`. Com `RESTRICT`, excluir uma
categoria ainda usada falha (a API devolve 409) e o usuário precisa mover ou excluir os serviços antes.

## GitHub Pages
Não se aplica: a Vitrine desta parte depende da API Flask + MariaDB locais (sem fallback LocalStorage,
por decisão do roteiro). O projeto deve ser executado conforme acima.

## Segurança
O `.env` está no `.gitignore` e não foi publicado. A senha do `.env.example` é a senha didática do roteiro, de uso local.
