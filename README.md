# laravel-project

Skeleton do **Laravel 10** (PHP ^8.1) usado como base de estudo de rotas,
controllers e views Blade. É a continuação do repositório `project`, que guarda
o mesmo framework antes das primeiras rotas.

## O que tem aqui

- `routes/web.php` — as rotas de estudo:
  - `/` — página padrão (`welcome.blade.php`)
  - `/olamundo` — retorna `ola mundo` direto da rota
  - `/faleconosco/{id?}` — parâmetro opcional na URL
  - `/contato` (POST) — primeiro com `dd($_POST)`, depois apontando para o controller
- `app/Http/Controllers/ContatoController.php` — monta uma lista de contatos
  fictícios (tema + título) e devolve a view `contatos.index`
- `resources/views/contatos/index.blade.php` — laço `@foreach` imprimindo os
  contatos passados via `compact()`
- O resto é o esqueleto padrão: migrations de users/password reset/failed jobs/
  personal access tokens, `routes/api.php` com `/user` via `auth:sanctum`,
  Vite no `package.json`

## Como rodar

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate        # SQLite é o padrão
php artisan serve          # http://localhost:8000
```

Depois abra `/olamundo`, `/faleconosco/42` e mande um POST em `/contato`.

## Git

Último commit: 2024-03-09 — "ALTERADO variável no view contato".