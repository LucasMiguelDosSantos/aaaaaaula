# aaaaaaula

# 💻 Sistema de Gerenciamento de Produtos

> Projeto educacional — Curso Técnico em Desenvolvimento de Sistemas

![Next.js](https://img.shields.io/badge/Next.js-Frontend-black)
![PHP](https://img.shields.io/badge/PHP-Backend-777BB4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED)
![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-orange)

## 1. Identificação

| Informação | Descrição |
|---|---|
| Instituição | [Nome da instituição] |
| Curso | Técnico em Desenvolvimento de Sistemas |
| Disciplina | [Nome da disciplina] |
| Professor | Remilton Silva |
| Turma | [Turma] |
| Alunos | [Nome dos integrantes] |
| Ano letivo | 2026 |

## 2. Sobre o projeto

Aplicação web educacional destinada ao gerenciamento de usuários, produtos, departamentos e categorias. O projeto integra uma interface web responsiva a uma API REST e a um banco de dados relacional, utilizando containers para padronizar o ambiente de desenvolvimento.

## 3. Objetivos

### Objetivo geral

Desenvolver uma aplicação full-stack aplicando conceitos de programação, arquitetura de software, banco de dados, segurança, UX/UI e versionamento de código.

### Objetivos específicos

- Desenvolver interfaces responsivas e acessíveis.
- Criar componentes reutilizáveis.
- Implementar uma API REST em PHP.
- Integrar frontend e backend por requisições HTTP.
- Implementar autenticação e autorização por perfil.
- Realizar operações CRUD com PostgreSQL.
- Utilizar Docker e Docker Compose.
- Aplicar testes, documentação e controle de versão.

## 4. Tecnologias

| Tecnologia | Finalidade |
|---|---|
| HTML e CSS | Estrutura e apresentação das interfaces |
| JavaScript / TypeScript | Lógica e interatividade |
| React / Next.js | Desenvolvimento frontend |
| PHP | Desenvolvimento da API REST |
| PostgreSQL | Persistência dos dados |
| Docker / Docker Compose | Ambiente de desenvolvimento |
| Git / GitHub | Versionamento e colaboração |
| JWT | Autenticação, caso adotada pela implementação |

## 5. Funcionalidades previstas

- [ ] Login e logout
- [ ] Cadastro e gerenciamento de usuários
- [ ] Três níveis de acesso
- [ ] Dashboard administrativo
- [ ] Cadastro de departamentos
- [ ] Cadastro de categorias
- [ ] Cadastro, consulta, edição e exclusão de produtos
- [ ] Pesquisa e filtros
- [ ] Validação de formulários
- [ ] Proteção de rotas e endpoints
- [ ] Layout responsivo
- [ ] Tratamento de erros

## 6. Arquitetura proposta

```mermaid
flowchart LR
    U[Usuário] --> F[Frontend Next.js]
    F -->|HTTP / JSON| A[API REST PHP]
    A --> D[(PostgreSQL)]
```

O frontend é responsável pela interação com o usuário. O backend concentra as regras de negócio, validações e autorização. O banco de dados armazena as informações persistentes.

## 7. Estrutura sugerida de diretórios

```text
projeto/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── services/
│   └── public/
├── backend/
│   ├── public/
│   ├── src/
│   │   ├── Controllers/
│   │   ├── Models/
│   │   ├── Repositories/
│   │   └── Middleware/
│   └── config/
├── database/
│   ├── migrations/
│   └── seeds/
├── docs/
├── .env.example
├── .gitignore
├── compose.yaml
└── README.md
```

Adapte os nomes à estrutura real do repositório.

## 8. Instalação e execução

### Pré-requisitos

- Git
- Docker Engine ou Docker Desktop
- Docker Compose V2
- Visual Studio Code (recomendado)

### Clonar o repositório

```bash
git clone <URL_DO_REPOSITORIO>
cd <PASTA_DO_PROJETO>
```

### Configurar variáveis de ambiente

Caso o projeto disponibilize `.env.example`, copie-o para `.env`:

```bash
cp .env.example .env
```

No PowerShell, utilize `Copy-Item .env.example .env`.

Exemplo de configuração (ajuste conforme o Compose e a API):

```dotenv
DB_HOST=postgres
DB_PORT=5432
DB_NAME=app_db
DB_USER=app_user
DB_PASSWORD=SUBSTITUA_POR_UMA_SENHA_SEGURA
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

Nunca publique o arquivo `.env` com credenciais reais. Variáveis `NEXT_PUBLIC_` são públicas e não devem conter segredos.

### Iniciar os containers

```bash
docker compose up -d --build
docker compose ps
```

### Acessar a aplicação

| Serviço | Endereço de exemplo |
|---|---|
| Frontend | http://localhost:3000 |
| API | http://localhost:8000/api |

Confirme as portas no arquivo Compose do projeto.

### Consultar logs e encerrar

```bash
docker compose logs -f
# Pressione Ctrl+C para sair dos logs.
docker compose down
```

## 9. Banco de dados

Entidades previstas:

| Entidade | Responsabilidade |
|---|---|
| users | Usuários e perfis de acesso |
| departments | Departamentos |
| categories | Categorias de produtos |
| products | Produtos |

### Migrations e seeds

As migrations controlam a evolução da estrutura do banco. Os seeds inserem dados iniciais para desenvolvimento e testes.

Documente aqui os comandos reais do projeto:

```text
Migrations: [comando utilizado]
Seeds: [comando utilizado]
```

Não execute rotinas destrutivas em bancos de produção.

## 10. API REST

Contrato de referência a ser ajustado às rotas implementadas:

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | /api/auth/login | Autenticar usuário |
| GET | /api/users | Listar usuários |
| GET | /api/products | Listar produtos |
| GET | /api/products/{id} | Consultar produto |
| POST | /api/products | Cadastrar produto |
| PUT | /api/products/{id} | Atualizar produto |
| DELETE | /api/products/{id} | Excluir produto |
| GET | /api/categories | Listar categorias |
| GET | /api/departments | Listar departamentos |

### Códigos HTTP

| Código | Significado |
|---|---|
| 200 | Requisição bem-sucedida |
| 201 | Recurso criado |
| 204 | Sucesso sem conteúdo |
| 400 | Requisição inválida |
| 401 | Autenticação necessária ou inválida |
| 403 | Acesso não autorizado |
| 404 | Recurso não encontrado |
| 422 | Erro de validação semântica |
| 500 | Erro interno do servidor |

## 11. Perfis de acesso propostos

| Permissão | Administrador | Operador | Visualizador |
|---|:---:|:---:|:---:|
| Consultar produtos | Sim | Sim | Sim |
| Cadastrar e editar produtos | Sim | Sim | Não |
| Excluir produtos | Sim | Não | Não |
| Gerenciar usuários | Sim | Não | Não |

A autorização deve ser validada no backend, independentemente dos controles visuais do frontend.

## 12. Segurança

- Armazenar senhas utilizando hash seguro (`password_hash` e `password_verify` em PHP).
- Validar dados no frontend e no backend.
- Utilizar consultas parametrizadas para prevenir SQL Injection.
- Proteger endpoints e verificar permissões.
- Configurar CORS de forma restritiva.
- Utilizar HTTPS em produção.
- Não versionar credenciais, tokens ou arquivos `.env`.
- Caso utilize JWT, validar assinatura, expiração e demais claims pertinentes.

## 13. Testes de software

| Cenário | Resultado esperado | Status |
|---|---|---|
| Login válido | Acesso autorizado | Pendente |
| Login inválido | Acesso negado | Pendente |
| Acesso sem autenticação | HTTP 401 | Pendente |
| Acesso sem permissão | HTTP 403 | Pendente |
| Cadastro de produto válido | Produto cadastrado | Pendente |
| Cadastro com dados inválidos | Erro de validação | Pendente |
| Consulta de produto inexistente | HTTP 404 | Pendente |
| Interface em dispositivo móvel | Layout responsivo | Pendente |

## 14. Versionamento com Git

Crie uma branch para cada funcionalidade:

```bash
git switch -c feature/cadastro-produtos
git status
git add .
git commit -m "feat: implementar cadastro de produtos"
git push -u origin feature/cadastro-produtos
```

Utilize Pull Requests para revisão e integração das alterações.

| Prefixo | Finalidade |
|---|---|
| feat | Nova funcionalidade |
| fix | Correção de erro |
| docs | Documentação |
| style | Formatação de código |
| refactor | Refatoração |
| test | Testes |
| chore | Manutenção |

## 15. Planejamento das entregas

- [ ] Sprint 1 — Configuração do ambiente e banco de dados
- [ ] Sprint 2 — API REST e autenticação
- [ ] Sprint 3 — Interface de login e rotas protegidas
- [ ] Sprint 4 — Dashboard e gerenciamento de usuários
- [ ] Sprint 5 — CRUD de produtos, categorias e departamentos
- [ ] Sprint 6 — Testes, segurança e melhorias de UX/UI
- [ ] Sprint 7 — Documentação e apresentação final

## 16. Evidências do projeto

Adicione capturas de tela da interface, diagramas e resultados dos testes em `docs/`. Depois, inclua os links neste documento.

## 17. Autores e contribuições

| Integrante | Responsabilidade | GitHub |
|---|---|---|
| [Aluno 1] | [Responsabilidade] | [Perfil] |
| [Aluno 2] | [Responsabilidade] | [Perfil] |

## 18. Referências

- [Next.js](https://nextjs.org/docs)
- [PHP](https://www.php.net/docs.php)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Docker](https://docs.docker.com/)
- [Git](https://git-scm.com/doc)
- [Material didático do professor](https://prof.remiltonsilva.com.br/)

## 19. Licença

Projeto desenvolvido para fins educacionais. A licença de distribuição deverá ser definida pelos autores e responsáveis antes da publicação ou reutilização por terceiros.

---

**Curso Técnico em Desenvolvimento de Sistemas — 2026**  
**Professor: Remilton Silva**


**Aluno:Lucas Miguel Dos Santos**
**302**