## 1. Pré-requisitos

Antes de executar o projeto localmente, certifique-se de ter instalado:

| Ferramenta | Versão Mínima | Verificação |
|---|---|---|
| **Docker** | 24.x | `docker --version` |
| **Docker Compose** | 2.20.x (plugin integrado ao Docker CLI) | `docker compose version` |
| **Git** | 2.x | `git --version` |

> **Dica:** Docker Desktop para Windows e macOS já inclui o Docker Compose como plugin. Em Linux, instale via `apt install docker-compose-plugin` ou equivalente.

Não é necessário instalar Python, Node.js ou qualquer outra dependência diretamente na máquina — tudo é gerenciado dentro dos containers.

---

## 2. Execução Local — Passo a Passo

### 2.1 Clonar o Repositório

```bash
git clone https://github.com/ifpebj-ti/consulta-laudos-solo.git
cd consulta-laudos-solo
```

### 2.2 Configurar as Variáveis de Ambiente do Backend

```bash
cp apps/backend/.env.example apps/backend/.env
```

Para desenvolvimento local, os valores padrão do `.env.example` já funcionam sem modificação. O `ENABLE_MOCK_AUTH=true` permite autenticação sem configurar o Google OAuth real.

> **Atenção:** Nunca commite o arquivo `.env` — ele já está listado no `.gitignore`.

### 2.3 Subir o Ambiente

```bash
docker compose up --build
```

Na primeira execução, o Docker irá:
1. Construir a imagem do **Frontend** (Node 20 Alpine → Vite build → Nginx Alpine).
2. Construir a imagem do **Backend** (Python 3.12 Slim → instalação de dependências → Uvicorn).
3. Iniciar os containers e expor as portas configuradas.

Aguarde até ver no terminal a mensagem indicando que o servidor Uvicorn está pronto:

```
backend  | INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### 2.4 Verificar a Saúde dos Serviços

```bash
curl http://localhost:8000/api/health
```

Resposta esperada:

```json
{"status": "ok", "ambiente": "dev"}
```

Se a resposta for recebida, todos os serviços estão funcionando corretamente.

### 2.5 Parar o Ambiente

```bash
# Parar os containers mantendo os volumes
docker compose down

# Parar e remover volumes (útil para reset completo)
docker compose down -v
```

---

## 3. Serviços Disponíveis

Após `docker compose up --build`, os seguintes serviços estarão acessíveis:

| Serviço | URL | Descrição |
|---|---|---|
| **Frontend** | http://localhost:5173 | Interface web React (dev server do Vite) |
| **Backend API** | http://localhost:8000/api | API REST FastAPI |
| **Documentação Interativa (Swagger)** | http://localhost:8000/api/docs | Disponível apenas em `ENVIRONMENT=dev` |
| **Health Check** | http://localhost:8000/api/health | Verificação de saúde do backend |

> **Nota:** A documentação Swagger (`/api/docs`) e o schema OpenAPI (`/api/openapi.json`) são desabilitados automaticamente quando `ENVIRONMENT=production`, evitando exposição da API em produção.

---

## 4. Variáveis de Ambiente

O backend é configurado exclusivamente por variáveis de ambiente definidas no arquivo `apps/backend/.env`. A tabela abaixo descreve as variáveis disponíveis:

| Variável | Padrão (dev) | Obrigatória em Produção | Descrição |
|---|---|---|---|
| `ENVIRONMENT` | `dev` | Sim | Ambiente de execução. Valores: `dev`, `staging`, `production`. Controla CORS, Swagger e outros comportamentos. |
| `API_PREFIX` | `/api` | Não | Prefixo de todas as rotas da API. |
| `JWT_SECRET_KEY` | `chave-super-secreta-de-desenvolvimento-local-minimo-32-chars` | Sim | Chave secreta para assinatura e verificação dos tokens JWT. Em produção, use um valor aleatório de no mínimo 64 caracteres. **Nunca reutilize o valor de desenvolvimento.** |
| `GOOGLE_CLIENT_ID` | *(vazio)* | Sim | Client ID do Google OAuth 2.0. Obtido no [Google Cloud Console](https://console.cloud.google.com/). Necessário para autenticação do Analista. |
| `ENABLE_MOCK_AUTH` | `true` | Não (deve ser `false`) | Quando `true`, habilita autenticação mock para desenvolvimento sem Google OAuth configurado. **Jamais usar em produção.** |
| `STORAGE_DIR` | `/app/storage` | Sim | Caminho absoluto do diretório onde os arquivos PDF dos laudos são armazenados dentro do container. |

### 4.1 Configuração do Google OAuth (Desenvolvimento)

Para habilitar o login real do Analista em desenvolvimento:

1. Acesse o [Google Cloud Console](https://console.cloud.google.com/).
2. Crie um projeto e habilite a API "Google Identity Services".
3. Em "Credenciais", crie um ID do cliente OAuth 2.0 do tipo "Aplicativo da Web".
4. Adicione `http://localhost:5173` como origem autorizada e `http://localhost:5173/auth/callback` como URI de redirecionamento.
5. Copie o "Client ID" gerado e cole em `GOOGLE_CLIENT_ID` no arquivo `.env`.
6. Defina `ENABLE_MOCK_AUTH=false`.

---

## 5. Estrutura do Projeto

```
consulta-laudos-solo/
├── apps/
│   ├── frontend/          # React + Vite + TypeScript
│   │   ├── src/           # Código-fonte
│   │   ├── Dockerfile     # Build multi-stage (Node → Nginx)
│   │   └── package.json
│   └── backend/           # FastAPI (Python)
│       ├── src/           # Código-fonte
│       ├── tests/         # Testes unitários e de integração
│       ├── Dockerfile     # Build (Python 3.12 Slim)
│       ├── requirements.txt
│       └── requirements-dev.txt
├── infra/                 # Terraform — Oracle Cloud Infrastructure
├── docs/
│   ├── conventions/       # Convenções de branches e commits
│   └── wiki/              # Fontes das páginas da Wiki GitHub
├── .github/
│   ├── workflows/         # GitHub Actions CI/CD
│   └── ISSUE_TEMPLATE/    # Templates de issues
└── docker-compose.yml     # Orquestração local de desenvolvimento
```

---

## 6. Executando Testes do Backend

Para rodar os testes localmente (sem Docker):

```bash
# Instalar dependências de desenvolvimento
cd apps/backend
pip install -r requirements.txt -r requirements-dev.txt

# Rodar testes com cobertura
pytest --cov=src --cov-report=term-missing --cov-report=xml:coverage.xml

# Checar cobertura mínima de 70%
pytest --cov=src --cov-fail-under=70
```

Os testes são executados automaticamente no pipeline CI/CD a cada push para `main`.

---

## 7. Operação em Produção

> **Nota:** A infraestrutura de produção é descrita em detalhe na Segunda Unidade do projeto.

Em produção, o sistema utiliza `docker-compose.prod.yml` com os seguintes componentes adicionais:

- **Nginx** com configuração SSL (TLS 1.2/1.3) e redirecionamento HTTP → HTTPS.
- **Certbot** para emissão e renovação automática de certificados Let's Encrypt.
- **Portainer** para gerenciamento visual dos containers.
- **Stack de Observabilidade**: Prometheus + Loki + Grafana para métricas, logs e alertas.

Para deploy em produção:

```bash
# Na VM de produção (OCI)
cp .env.prod.example .env.prod
# Edite .env.prod com as variáveis de produção reais

docker compose -f docker-compose.prod.yml up -d
```

As imagens de produção são publicadas automaticamente no GHCR pelo pipeline CI/CD:

- `ghcr.io/ifpebj-ti/consulta-laudos-frontend:latest`
- `ghcr.io/ifpebj-ti/consulta-laudos-backend:latest`

---

## 8. Solução de Problemas Comuns

| Problema | Causa Provável | Solução |
|---|---|---|
| `docker compose up` falha com "port already in use" | Porta 5173 ou 8000 já está em uso | Pare o processo que usa a porta: `lsof -i :8000` (Linux/Mac) ou `netstat -ano | findstr :8000` (Windows) |
| `curl http://localhost:8000/api/health` retorna connection refused | Container do backend ainda está iniciando | Aguarde alguns segundos e tente novamente |
| Login do Analista falha com "Client ID inválido" | `GOOGLE_CLIENT_ID` não configurado | Defina `ENABLE_MOCK_AUTH=true` para dev ou configure o Google Cloud Console |
| PDF não encontrado (404) | Arquivo ausente no `STORAGE_DIR` | Verifique se o volume do container está montado corretamente e se o arquivo existe |
