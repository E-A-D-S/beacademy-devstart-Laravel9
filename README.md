# Usuários e postagens com Laravel 9

Aplicação das aulas de Laravel: autenticação, gestão de usuários com foto, postagens por usuário e área restrita ao administrador.

![Listagem de usuários](docs/telas/usuarios.webp)

## O que faz

- Login e cadastro (Laravel Breeze).
- CRUD de usuários com busca, paginação, envio de foto e mensagens de retorno.
- Validação em uma classe própria (Form Request) e exceção para usuário não encontrado.
- Postagens ligadas ao usuário (relacionamento um para muitos) e modelo de times (muitos para muitos).
- Middleware que libera o painel apenas para administradores.
- Exemplo de consulta ao ViaCEP (rota deixada comentada).

| Login | Validação |
|---|---|
| ![Tela de login](docs/telas/login.webp) | ![Mensagens de validação](docs/telas/validacao.webp) |
| **Postagens** | **Postagens de um usuário** |
| ![Todas as postagens](docs/telas/postagens.webp) | ![Postagens de um usuário](docs/telas/postagens-usuario.webp) |

## O que pratiquei

Rotas e grupos com middleware, controllers, Eloquent e relacionamentos, Blade com layout compartilhado, Form Requests, upload para o storage e mensagens de sessão.

## Tecnologias

Laravel 9.20, PHP 8.0 ou 8.1 (versões aceitas pelo `composer.lock`), Laravel Breeze 1.11, Blade e Bootstrap 5.

## Como rodar

```bash
cd meu-app-laravel
composer install
cp .env.example .env
php artisan key:generate
php artisan storage:link
php artisan serve
```

A pasta `database/` não foi versionada (está no `.gitignore`), então as tabelas são criadas à mão. Para usar SQLite, ajuste o `.env` com `DB_CONNECTION=sqlite` e `DB_DATABASE=/caminho/completo/database.sqlite` e execute neste arquivo o SQL abaixo:

<details>
<summary>SQL das tabelas (SQLite)</summary>

```sql
CREATE TABLE users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, email TEXT NOT NULL UNIQUE,
  email_verified_at DATETIME, password TEXT NOT NULL, remember_token TEXT,
  is_admin INTEGER NOT NULL DEFAULT 0, image TEXT, created_at DATETIME, updated_at DATETIME);
CREATE TABLE posts (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER NOT NULL, title TEXT, post TEXT,
  active INTEGER NOT NULL DEFAULT 1, created_at DATETIME, updated_at DATETIME);
```
</details>

Crie sua conta em `/register`. Para ver o painel de administrador, marque `is_admin = 1` no seu usuário. Os arquivos de front-end já compilados estão em `public/build`.

## Sobre o projeto

Feito entre junho e julho de 2022, no curso Devstart (Paylivre e BeAcademy). Projeto de estudo mantido como registro; as versões são as da época.

Em 2026 reorganizei o repositório, revisando os dados de exemplo e a documentação, com IA como ferramenta de apoio nessa revisão.
