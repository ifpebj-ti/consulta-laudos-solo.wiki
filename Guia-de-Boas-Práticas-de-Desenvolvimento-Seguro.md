## 1. Introdução

Este guia estabelece as práticas de segurança adotadas no desenvolvimento do **Consulta Laudos Solo** e serve como referência para todos os contribuidores do projeto. O objetivo é garantir que novos recursos e correções sigam os mesmos padrões de segurança aplicados na base de código existente, prevenindo a introdução de vulnerabilidades ao longo do ciclo de vida do software.

O guia cobre seis tópicos fundamentais: autenticação, autorização, validação de entradas, proteção de segredos, logs e tratamento de erros.

---

## 2. Autenticação

### O que fazemos no projeto

O sistema utiliza **dois mecanismos de autenticação distintos por perfil de usuário**, refletindo o princípio de que diferentes contextos de confiança requerem diferentes métodos de verificação de identidade:

**Analista — Google OAuth 2.0:**
- O Analista autentica via Google OAuth, delegando a verificação de identidade a um provedor externo confiável.
- O token Google é validado pelo Backend antes de emitir o JWT interno.
- Isso elimina o risco de vazamento de senhas no sistema — o projeto nunca armazena senhas de Analistas.

**Cliente — Protocolo + CPF com JWT:**
- O Cliente não cria conta nem senha. A autenticação usa o par `(protocolo, CPF)` como fator de conhecimento.
- O Backend valida o par e emite um JWT com role `CLIENTE` e protocolo embutido no payload.
- JWT implementado em `src/core/security.py` com as seguintes garantias:

```python
# Algoritmo forçado (mitiga Algorithm Confusion)
token = jwt.encode(payload, settings.JWT_SECRET_KEY, algorithm=settings.JWT_ALGORITHM)

# Decodificação com lista explícita de algoritmos permitidos
payload = jwt.decode(token, settings.JWT_SECRET_KEY, algorithms=[settings.JWT_ALGORITHM])

# Claims obrigatórios validados pelo PyJWT
options={"require": ["sub", "role", "exp", "iat"]}
```

- Cada token contém um `jti` (JWT ID) único gerado com `uuid.uuid4()`, permitindo revogação granular no futuro.
- Expiração configurável por perfil: `JWT_EXPIRATION_ANALISTA_HOURS` e `JWT_EXPIRATION_CLIENTE_HOURS`.

### O que evitar

- ❌ Nunca aceitar tokens sem verificar a assinatura (`algorithms=["none"]` ou `verify=False`).
- ❌ Nunca armazenar senhas em texto plano — use provedores OAuth ou hashing com bcrypt/argon2.
- ❌ Nunca usar `jwt.decode()` sem especificar explicitamente a lista de algoritmos permitidos.
- ❌ Nunca emitir tokens sem tempo de expiração (`exp`).
- ❌ Nunca reutilizar o `JWT_SECRET_KEY` de desenvolvimento em produção.

---

## 3. Autorização

### O que fazemos no projeto

O sistema implementa **RBAC (Role-Based Access Control)** com duas roles: `ANALISTA` (acesso irrestrito) e `CLIENTE` (acesso restrito ao próprio laudo). A verificação de autorização é centralizada em `src/api/deps.py`:

**Verificação de role genérica:**

```python
def require_role(allowed_role: str) -> Callable:
    def role_checker(user = Depends(get_current_user)) -> Dict:
        if user.get("role") != allowed_role:
            raise HTTPException(status_code=403, ...)
    return role_checker
```

**Mitigação de BOLA (Broken Object Level Authorization):**

```python
def authorize_laudo_access(protocolo: str, user = Depends(get_current_user)):
    if role == "CLIENTE":
        user_protocolo = user.get("protocolo", "").strip().upper()
        if user_protocolo != protocolo_normalizado:
            raise HTTPException(status_code=403, ...)  # 403, não 404
```

A função retorna **HTTP 403** (não 404) para deixar claro que o recurso existe, mas o acesso é negado — isso é intencional para evitar que o Cliente adivinhe se outros protocolos existem apenas pela diferença de resposta.

### Princípios aplicados

- **Menor privilégio**: cada token carrega apenas as permissões mínimas necessárias para a sessão.
- **Autorização no servidor**: nunca confiar no frontend para tomar decisões de autorização.
- **Verificação por recurso**: para recursos com dono (como laudos), verificar sempre se o usuário autenticado é o proprietário do recurso solicitado.

### O que evitar

- ❌ Nunca expor endpoints de Analista sem verificação de role.
- ❌ Nunca usar o ID do recurso na URL como único mecanismo de controle de acesso (isso é exatamente o BOLA).
- ❌ Nunca retornar dados de outros usuários com base apenas em parâmetros da URL sem verificar o token.
- ❌ Nunca confiar na role declarada pelo frontend — sempre ler do payload JWT validado pelo servidor.

---

## 4. Validação de Entradas

### O que fazemos no projeto

Toda entrada do usuário é validada pelo **Pydantic v2** antes de chegar à lógica de negócio. Os schemas estão em `src/schemas/` e são usados como parâmetros dos endpoints FastAPI:

```python
# src/schemas/auth.py
class ClienteAuthRequest(BaseModel):
    protocolo: str
    cpf: str

    @field_validator("cpf")
    @classmethod
    def validar_cpf(cls, v: str) -> str:
        # Remove formatação e valida comprimento
        cpf_limpo = re.sub(r"\D", "", v)
        if len(cpf_limpo) != 11:
            raise ValueError("CPF deve conter 11 dígitos.")
        return cpf_limpo
```

**Princípios de validação aplicados:**

- Tipos estritos: o Pydantic rejeita automaticamente campos com tipo incorreto.
- Sanitização de CPF: apenas dígitos são preservados (`re.sub(r"\D", "", v)`), prevenindo injeção via campos de formatação.
- Protocolo sanitizado na camada de roteamento: `protocolo.strip().upper()` e verificação de caracteres proibidos antes do acesso ao sistema de arquivos.

### O que evitar

- ❌ Nunca usar `dict` puro do request sem validação de schema Pydantic em endpoints FastAPI.
- ❌ Nunca construir queries ou caminhos de arquivo com dados brutos do usuário sem sanitização prévia.
- ❌ Nunca confiar em validação feita apenas no frontend — a validação no Backend é obrigatória e independente.
- ❌ Nunca expor mensagens de validação que revelem detalhes da estrutura interna (ex.: "coluna 'cpf' não encontrada na tabela").
- ❌ Nunca aceitar campos extras silenciosamente — use `model_config = ConfigDict(extra="forbid")` quando apropriado.

---

## 5. Proteção de Segredos

### O que fazemos no projeto

Todos os segredos da aplicação são gerenciados exclusivamente por **variáveis de ambiente**, nunca hardcoded no código-fonte:

- `JWT_SECRET_KEY`: chave de assinatura dos tokens JWT.
- `GOOGLE_CLIENT_ID`: credencial da aplicação no Google Cloud Console.
- `ADMIN_TOKEN` (Segunda Unidade): token de acesso ao endpoint administrativo.

O arquivo `apps/backend/.env.example` serve como template documentado com valores fictícios, sem nenhum segredo real:

```bash
JWT_SECRET_KEY=chave-super-secreta-de-desenvolvimento-local-minimo-32-chars
GOOGLE_CLIENT_ID=         # preencha com seu Client ID real
```

O arquivo `.env` real está listado no `.gitignore` e nunca é commitado no repositório.

### Boas práticas adotadas

- O `settings` do projeto usa `pydantic-settings` com `BaseSettings`, que lê automaticamente do ambiente ou do arquivo `.env`.
- Comparações de segredos são feitas com `secrets.compare_digest` (tempo constante) para prevenir timing attacks:

```python
# src/api/routers/admin.py (Segunda Unidade)
if not secrets.compare_digest(settings.ADMIN_TOKEN, provided_token):
    raise HTTPException(status_code=401, ...)
```

### O que evitar

- ❌ Nunca commitar arquivos `.env` com valores reais no repositório.
- ❌ Nunca usar secrets como padrões de fallback no código (`JWT_SECRET_KEY = os.getenv("JWT_SECRET_KEY", "minha-chave")`).
- ❌ Nunca logar variáveis de ambiente ou segredos nos logs de inicialização.
- ❌ Nunca transmitir segredos em variáveis de query string ou headers não criptografados.
- ❌ Nunca usar a mesma chave JWT em múltiplos ambientes (dev, staging, production devem ter chaves independentes).

---

## 6. Logs

### O que fazemos no projeto

O sistema registra logs para fins de diagnóstico e auditoria, seguindo o princípio de **nunca logar dados pessoais sensíveis**:

**Handler global de exceções** em `src/application/main.py`:

```python
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    # Loga o path e a mensagem de erro — NÃO loga o payload da requisição
    logger.error(
        f"Exceção não tratada na rota {request.url.path}: {str(exc)}",
        exc_info=True  # inclui traceback apenas nos logs do servidor
    )
    return JSONResponse(status_code=500, content={"mensagem": "Erro interno inesperado."})
```

**O que é logado:**
- Caminho da rota onde ocorreu a exceção.
- Tipo e mensagem da exceção.
- Stack trace completo (apenas nos logs do servidor, nunca na resposta HTTP).

**O que NÃO é logado:**
- CPF dos Clientes.
- Tokens JWT (nem parcialmente).
- Conteúdo de parâmetros de formulário.
- Dados pessoais (nome, protocolo em contexto identificável).

### Segunda Unidade — Logging Estruturado JSON

Na Segunda Unidade, o Backend implementará logging estruturado com campos padronizados:

```json
{
  "timestamp": "2026-09-15T14:32:01Z",
  "level": "INFO",
  "logger": "access",
  "http_method": "POST",
  "route": "/api/auth/cliente",
  "status_code": 200,
  "response_time_ms": 45
}
```

O campo `route` registra o padrão da rota (ex.: `/api/laudos/{protocolo}/pdf`), não o valor real do protocolo, evitando correlação com dados do usuário nos logs.

### O que evitar

- ❌ Nunca logar CPF, tokens JWT, senhas ou qualquer dado pessoal identificável.
- ❌ Nunca expor stack traces em respostas HTTP para o cliente.
- ❌ Nunca usar `print()` para logging em produção — use o módulo `logging` do Python.
- ❌ Nunca logar valores de variáveis de ambiente.
- ❌ Nunca desabilitar o logging em produção — logs são essenciais para auditoria de segurança.

---

## 7. Tratamento de Erros

### O que fazemos no projeto

O sistema segue o princípio de **mensagens genéricas para o cliente, detalhes completos nos logs do servidor**:

**Erros de autenticação:**

```python
# src/api/deps.py
except ExpiredTokenError:
    raise HTTPException(
        status_code=401,
        detail={"sucesso": False, "mensagem": "Sessão expirada. Efetue login novamente."},
    )
except InvalidTokenError:
    raise HTTPException(
        status_code=401,
        detail={"sucesso": False, "mensagem": "Token de autenticação inválido."},
    )
```

As mensagens não revelam *por que* o token é inválido (algoritmo errado, assinatura corrompida, claim ausente) — apenas que é inválido.

**Erros de autenticação do Cliente:**

O endpoint `POST /api/auth/cliente` retorna a mesma mensagem genérica tanto para protocolo inexistente quanto para CPF incorreto, evitando que um atacante descubra se o protocolo existe no sistema.

**Handler global:**

```python
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    # Qualquer exceção não tratada → 500 genérico
    return JSONResponse(
        status_code=500,
        content={
            "sucesso": False,
            "mensagem": "Ocorreu um erro interno inesperado ao processar sua solicitação.",
            "codigoErro": "INTERNAL_SERVER_ERROR",
        },
    )
```

O `codigoErro` pode ser usado pelo suporte para correlacionar com logs, mas não expõe detalhes técnicos.

### Padrão de resposta de erro

Todos os erros da API seguem o mesmo formato JSON:

```json
{
  "sucesso": false,
  "mensagem": "Mensagem descritiva e genérica para o usuário final."
}
```

### O que evitar

- ❌ Nunca retornar stack traces, nomes de classes de exceção ou mensagens internas do Python nas respostas HTTP.
- ❌ Nunca diferenciar mensagens de erro entre "usuário não existe" e "senha incorreta" — use sempre a mesma mensagem genérica.
- ❌ Nunca deixar exceções sem tratamento propagarem até o cliente como erro 500 sem handler global configurado.
- ❌ Nunca usar códigos de status HTTP incorretos (ex.: 200 para erros, 500 para erros de validação de entrada que deveriam ser 400/422).
- ❌ Nunca expor IDs internos de banco de dados, nomes de tabelas ou detalhes de infraestrutura em mensagens de erro.

---

## 8. Checklist de Segurança para Code Review

Ao revisar ou submeter um Pull Request, verifique:

- [ ] Todas as entradas de usuário são validadas por schemas Pydantic antes de uso.
- [ ] Nenhum segredo está hardcoded no código (usar `settings.*` via `pydantic-settings`).
- [ ] Nenhum dado pessoal (CPF, token, nome) é logado.
- [ ] Endpoints protegidos usam `Depends(get_current_user)` ou `Depends(require_role(...))`.
- [ ] Recursos com dono verificam autorização por objeto (não apenas por role).
- [ ] Mensagens de erro retornadas ao cliente são genéricas.
- [ ] Novos endpoints de download de arquivo verificam path traversal.
- [ ] O arquivo `.env` não foi commitado acidentalmente (`git status` antes do commit).
