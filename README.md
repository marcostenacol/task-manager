# Task Manager

Plataforma de gestão de tarefas com backend Laravel modular e frontend Nuxt 4. Projeto de portfólio, feito para demonstrar decisões de arquitetura backend em um sistema funcional: organização por domínio, autenticação e autorização no próprio PostgreSQL (funções PL/pgSQL), RBAC por permissão e cache Redis.

## Stack

| | |
|---|---|
| API | Laravel 13, PHP 8.3+, PostgreSQL (schemas `admin` e `public`), Redis, Pest |
| UI | Nuxt 4 (Vue 3 + TypeScript), módulos por domínio |
| Infra | Docker, Nginx, Supervisor, Makefile, GitHub Actions |

## Funcionalidades

- Login, registro, logout e refresh token, com validação de token via PL/pgSQL.
- CRUD de tarefas com status, prioridades e filtros.
- Perfil do usuário com avatar e contatos.
- Painel administrativo: usuários, roles e histórico de status.
- RBAC com permissões por role.
- Cache Redis em listagens e tokens.

## Estrutura

```
task-manager-api/   API Laravel, organizada em packages por domínio
task-manager-ui/    Interface Nuxt
```

Detalhes de arquitetura, convenções e comandos estão em `task-manager-api/README.md` e `task-manager-ui/README.md`.

## Como rodar

O `Makefile` da raiz concentra os comandos de setup e execução:

```bash
make help
```

Há arquivos de compose e configuração de Nginx por ambiente (local, desenvolvimento, homologação e produção). Copie `.env.example` para `.env` antes de subir.
