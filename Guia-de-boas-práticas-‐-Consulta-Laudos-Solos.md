# Guia de Boas Práticas - Consulta Laudos Solo

Bem-vindo ao Guia de Boas Práticas do projeto **Consulta Laudos Solo**. Este documento centraliza as diretrizes arquiteturais, padrões de código e fluxos de trabalho que devem ser seguidos por todos os desenvolvedores para garantir a manutenibilidade, escalabilidade e qualidade do software.

---

## 1. Visão Geral da Arquitetura
O repositório está organizado como um monorepo contendo três pilares principais:
*   **Backend (`apps/backend`):** API RESTful desenvolvida em Python (FastAPI).
*   **Frontend (`apps/frontend`):** Single Page Application (SPA) desenvolvida em React com TypeScript e Vite.
*   **Infraestrutura (`infra`):** Infraestrutura como Código (IaC) provisionada com Terraform.

### 1.1. Ambiente de Desenvolvimento Padrão
Recomendamos fortemente o uso do **Devcontainer** (`.devcontainer/`) para garantir que todos os desenvolvedores tenham um ambiente idêntico (dependências, extensões e configurações). Alternativamente, utilize o `docker-compose.yml` na raiz do projeto para subir os serviços localmente.

---

## 2. Controle de Versão e Fluxo de Trabalho (Git)

Nosso fluxo de trabalho baseia-se em PRs (Pull Requests) e validações automatizadas.

*   **Padrão de Branches:** Siga rigorosamente as diretrizes documentadas em `docs/conventions/BRANCHES.md`. (Ex: `feature/nome-da-tarefa`, `bugfix/descricao-do-erro`).
*   **Padrão de Commits:** Utilizamos *Conventional Commits*. Leia `docs/conventions/COMMITS.md` para detalhes. (Ex: `feat: adiciona login de analista`, `fix: corrige cálculo no laudo`).
*   **Pull Requests:**
    *   Utilize o template padrão configurado em `.github/pull_request_template.md`.
    *   Nenhum código deve ser mergeado diretamente nas branches principais (`main`/`develop`).
    *   A aprovação no CI (GitHub Actions) é obrigatória.

---

## 3. Padrões de Qualidade de Código

Para manter a consistência em todo o repositório, utilizamos ferramentas de formatação e linting automatizadas.

*   **Pre-commit Hooks:** O projeto utiliza o `pre-commit` (configurado no `pre-commit-config.yaml`). Certifique-se de instalá-lo localmente (`pre-commit install`) para que os linters rodem automaticamente antes de cada commit.
*   **EditorConfig:** O arquivo `.editorconfig` define os padrões básicos de formatação de texto (tamanho da indentação, final de linha, etc). Certifique-se de que sua IDE possui suporte ativo a ele.

---

## 4. Backend (Python / FastAPI)

Localizado em `apps/backend`.

### 4.1. Estrutura de Diretórios
A arquitetura do backend segue uma separação clara de responsabilidades:
*   `api/`: Controladores, dependências de rotas (`deps.py`) e endpoints (`routers/`).
*   `application/`: Casos de uso e inicialização da aplicação (`main.py`).
*   `core/`: Configurações centrais, segurança (`security.py`) e rate limiting (`limiter.py`).
*   `schemas/`: Modelos de dados do Pydantic para validação de entrada/saída (ex: `auth.py`, `laudo.py`).
*   `services/`: Lógica de negócio e integrações externas (ex: `google_auth_service.py`).

### 4.2. Boas Práticas Específicas
*   **Gerenciamento de Dependências:** Utilize os arquivos `requirements.txt` e `requirements-dev.txt`. Mantenha as versões fixadas para evitar quebras silenciosas.
*   **Tipagem:** Utilize *Type Hints* rigorosamente em todas as funções, assinaturas de métodos e variáveis.
*   **Testes:** Todos os novos fluxos devem ser acompanhados de testes unitários ou de integração (localizados na pasta `tests/`). Utilizamos o `pytest`. Execute-os localmente antes de enviar um PR.

---

## 5. Frontend (React / TypeScript)

Localizado em `apps/frontend`.

### 5.1. Estrutura de Diretórios
O projeto segue uma arquitetura orientada a *features* (Feature-Sliced Design simplificado):
*   `components/`: Componentes globais e reutilizáveis separados por domínio lógico (ex: `layout/`, `ui/`).
*   `features/`: Agrupamento de páginas, lógicas e estilos específicos de um domínio de negócio (ex: `auth/`, `home/`, `laudos/`).
*   `hooks/`: Custom hooks reutilizáveis (ex: `useDecimalField`, `useGoogleIdentity`).
*   `services/`: Funções de comunicação com a API (`apiClient.ts`).
*   `styles/`: CSS global e design tokens.
*   `types/`: Definições globais de interfaces e tipagens TypeScript.

### 5.2. Boas Práticas Específicas
*   **TypeScript:** Uso obrigatório. Evite o uso de `any`. Crie as tipagens adequadas dentro da pasta `types/` ou próximo ao escopo de uso.
*   **Componentização:** Mantenha componentes pequenos e focados em uma única responsabilidade.
*   **Estilização:** O projeto utiliza arquivos CSS puros (ex: `.css`). Utilize as variáveis globais definidas em `tokens.css` para manter o padrão visual (cores, espaçamentos, tipografia).
*   **Gestão de Estado:** Prefira contextos (`context/`) para estados globais leves (como a autenticação) e hooks locais para estados de UI.

---

## 6. Infraestrutura (Terraform)

Localizada em `infra/`.

*   **Módulos:** Utilize a pasta `modules/` para componentes de infraestrutura reutilizáveis (`compute`, `network`, `registry`). Não repita configurações.
*   **Ambientes:** A separação por ambiente (`dev`, `prod`) ocorre em `environments/`. Modificações de infraestrutura devem ser testadas primeiramente em `dev`.
*   **Variáveis e Secrets:** Nunca comite segredos ou credenciais de infraestrutura. Utilize o provedor de nuvem apropriado para o gerenciamento de secrets (injetados via CI/CD ou `variables.tf`).

---

## 7. CI/CD (GitHub Actions)

A pipeline está declarada em `.github/workflows/ci-cd.yml`.
*   **Integração Contínua (CI):** Disparada em todos os PRs. Executa linting de código, validações de tipagem (frontend) e execução da suíte de testes (backend).
*   **Deploy Contínuo (CD):** Realizado automaticamente nas branches mapeadas após a conclusão bem-sucedida do CI. O deploy baseia-se na construção de imagens Docker (ver `Dockerfiles` no frontend e backend).

---
*Este documento é vivo. Caso tenha sugestões de melhoria para os padrões do projeto, abra uma Issue ou discuta com o time arquitetural.*