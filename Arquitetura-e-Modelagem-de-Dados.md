## 1. Visão Geral da Arquitetura

O **Consulta Laudos Solo** segue uma arquitetura de três camadas (apresentação, aplicação e armazenamento) organizada como monorepo. Em produção, todos os componentes são conteinerizados via Docker e orquestrados por Docker Compose, com o Nginx atuando como proxy reverso e terminador SSL na borda.

## 2. Diagrama de Arquitetura

```mermaid
graph TD
    subgraph Usuários
        A[Browser — Cliente / Analista]
    end

    subgraph OCI_VM["VM Oracle Cloud Infrastructure"]
        B[Nginx\nProxy Reverso + SSL]
        C[Frontend\nReact + Vite\nservido pelo Nginx]
        D[Backend\nFastAPI + Uvicorn\nporta 8000]
        E[Storage\nArquivos PDF em disco\nSTORAGE_DIR]
    end

    subgraph CICD["CI/CD — GitHub Actions"]
        F[Pipeline ci-cd.yml\nbuild + test + trivy]
        G[GHCR\nghcr.io/ifpebj-ti/*\nimagens Docker]
    end

    A -- "HTTPS :443" --> B
    B -- "HTTP :80 → redirect HTTPS" --> B
    B -- "/  → proxy" --> C
    B -- "/api/ → proxy" --> D
    D -- "lê/serve PDFs" --> E

    F -- "publica imagens" --> G
    G -- "docker pull na VM" --> B
```

> **Nota:** Em desenvolvimento local, o Frontend é servido pelo servidor de desenvolvimento do Vite (porta 5173) e o Backend pelo Uvicorn (porta 8000) diretamente, sem Nginx.

## 3. Descrição dos Componentes

### 3.1 Frontend — React + Vite + TypeScript

Localizado em `apps/frontend/`, o Frontend é a interface web do sistema. Responsável por:

- Renderizar as telas de login do Analista (Google OAuth) e do Cliente (protocolo + CPF).
- Exibir os dados do laudo e disponibilizar o link de download do PDF após autenticação bem-sucedida.
- Gerenciar tokens JWT no lado do cliente (armazenamento em memória ou `sessionStorage`).
- Em produção, a build estática gerada por `vite build` é servida pelo Nginx via container `nginx:alpine`.

**Tecnologias:** React 18, TypeScript, Vite, CSS Modules.

### 3.2 Backend — FastAPI + Uvicorn

Localizado em `apps/backend/src/`, o Backend é a API REST principal do sistema. Responsável por:

- Autenticar o Analista via token Google OAuth (`routers/auth.py`).
- Autenticar o Cliente via protocolo + CPF e emitir JWT (`routers/auth.py`).
- Servir PDFs de laudos com controle de acesso RBAC e mitigação de path traversal (`routers/laudos.py`).
- Aplicar rate limiting via SlowAPI (`core/limiter.py`).
- Emitir e validar tokens JWT com algoritmo forçado HS256 (`core/security.py`).
- Expor endpoint `/api/health` para verificação de saúde.

**Tecnologias:** Python 3.12, FastAPI, Uvicorn, PyJWT, SlowAPI, Pydantic v2.

### 3.3 Storage — Arquivos PDF

Os arquivos PDF dos laudos são armazenados no sistema de arquivos local da VM, no diretório configurado pela variável de ambiente `STORAGE_DIR`. O acesso é feito exclusivamente pelo Backend, que valida o caminho resolvido com `Path.resolve().is_relative_to(base_storage)` antes de servir qualquer arquivo, prevenindo path traversal.

**Estado atual:** A camada de dados usa um dicionário em memória (`BASE_LAUDOS_MOCK` em `services/laudo_service.py`) como mock temporário até a integração com banco de dados relacional (prevista para versão futura).

### 3.4 Nginx — Proxy Reverso e Terminador SSL

Em produção, o Nginx atua como ponto único de entrada, realizando:

- Redirecionamento HTTP (porta 80) → HTTPS (porta 443).
- Terminação SSL com certificado Let's Encrypt.
- Roteamento: requisições para `/api/` são encaminhadas ao Backend; demais requisições ao Frontend.
- Configuração de protocolos seguros: `ssl_protocols TLSv1.2 TLSv1.3`.

### 3.5 GitHub Actions CI/CD

O pipeline `.github/workflows/ci-cd.yml` executa automaticamente a cada push para `main`:

1. **test-and-lint**: roda pytest com cobertura ≥ 70%, gera `coverage.xml`.
2. **build-push-ghcr**: constrói imagens multi-arch (linux/amd64, linux/arm64) e publica no GHCR com tags `latest` e `<sha-do-commit>`.
3. **trivy-scan**: executa varredura de vulnerabilidades CRITICAL/HIGH em cada imagem publicada; falha o job se encontrar CRITICAL.

## 4. Modelagem de Dados

### 4.1 Entidades

#### Laudo

Representa um laudo de análise de solo emitido pelo laboratório.

| Atributo | Tipo | Restrições | Descrição |
|---|---|---|---|
| `protocolo` | `string` | PK, único, não nulo | Identificador único do laudo (ex.: `"20101.2306"`, `"2026-SOLO-00123"`). Formato livre. |
| `cpf` | `string` | FK → Cliente, não nulo | CPF do cliente (11 dígitos, apenas números, sem formatação). |
| `status` | `enum` | `CONCLUIDO` ou `PENDENTE` | Situação atual do laudo. |
| `cliente_nome` | `string` | não nulo | Nome completo do cliente vinculado ao laudo. |
| `propriedade` | `string` | opcional | Nome ou descrição da propriedade rural analisada. |
| `data_emissao` | `datetime` | não nulo, com timezone UTC | Data e hora de emissão do laudo. |
| `parametros` | `object` | não nulo | Resultados técnicos da análise (ver abaixo). |
| `tem_pdf` | `boolean` | não nulo | Indica se o arquivo PDF correspondente existe no `STORAGE_DIR`. |

**Atributos de `parametros`:**

| Campo | Tipo | Exemplo |
|---|---|---|
| `ph` | `float` | `6.2` |
| `materiaOrganica` | `string` | `"2.8%"` |
| `fosforo` | `string` | `"15 mg/dm³"` |
| `potassio` | `string` | `"0.35 cmolc/dm³"` |

#### Cliente

Representa o contratante da análise de solo. Na implementação atual, o Cliente é derivado dos dados do Laudo — não existe tabela independente.

| Atributo | Tipo | Restrições | Descrição |
|---|---|---|---|
| `cpf` | `string` | PK, 11 dígitos | Chave de identificação do cliente. Armazenada sem formatação. |
| `nome` | `string` | derivado de `laudo.cliente_nome` | Nome completo (obtido a partir do laudo associado). |

#### Protocolo

O Protocolo não é uma entidade independente — é o atributo `protocolo` do Laudo que também serve como chave de acesso do Cliente no processo de autenticação.

| Atributo | Tipo | Descrição |
|---|---|---|
| `valor` | `string` | Identificador único do laudo; fornecido ao Cliente no momento da contratação. |

### 4.2 Relacionamentos

```
Cliente (cpf) ──< Laudo (cpf) : 1 Cliente possui N Laudos
Laudo (protocolo) ──1 Protocolo : 1 Laudo tem 1 Protocolo (são o mesmo campo)
```

- Um **Cliente** (identificado pelo CPF) pode ter **um ou mais Laudos** vinculados ao seu CPF.
- Cada **Laudo** tem exatamente **um Protocolo** — o número de protocolo é o próprio `laudo.protocolo`.
- O **Cliente** usa `(protocolo, cpf)` como par de credenciais para autenticação; o sistema valida que o CPF do token bate com o CPF armazenado no laudo referenciado pelo protocolo.

### 4.3 Diagrama ER Simplificado

```
┌─────────────────┐        ┌──────────────────────────────────────────┐
│    Cliente      │        │               Laudo                      │
├─────────────────┤        ├──────────────────────────────────────────┤
│ cpf  (PK)       │──────< │ protocolo    (PK)                        │
│ nome            │        │ cpf          (FK → Cliente.cpf)          │
└─────────────────┘        │ status       (CONCLUIDO | PENDENTE)      │
                           │ cliente_nome                             │
                           │ propriedade                              │
                           │ data_emissao                             │
                           │ parametros   { ph, matOrg, fosforo, K }  │
                           │ tem_pdf      (boolean)                   │
                           └──────────────────────────────────────────┘
```

## 5. Fluxo de Dados — Autenticação do Cliente

O diagrama abaixo ilustra o fluxo completo desde a requisição do Cliente até o retorno do token JWT:

```mermaid
sequenceDiagram
    participant C as Cliente (Browser)
    participant B as Backend (FastAPI)
    participant S as LaudoAuthService
    participant J as JWTService

    C->>B: POST /api/auth/cliente { protocolo, cpf }
    B->>S: autenticar_cliente(protocolo, cpf_limpo)
    S->>S: BASE_LAUDOS_MOCK.get(protocolo)
    S->>S: secrets.compare_digest(laudo.cpf, cpf_limpo)
    S-->>B: laudo | None
    alt Credenciais válidas
        B->>J: create_access_token(subject=protocolo, role="CLIENTE")
        J-->>B: token JWT (HS256, exp, jti)
        B-->>C: 200 { sucesso: true, token, laudo_resumo }
    else Credenciais inválidas
        B-->>C: 401 { sucesso: false, mensagem: "..." }
    end
```
