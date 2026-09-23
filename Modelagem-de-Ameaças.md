## 1. Introdução

Esta página documenta as principais ameaças de segurança identificadas no **Consulta Laudos Solo** e as mitigações implementadas no código do Backend. A análise segue uma abordagem orientada por vetores de ataque, descrevendo para cada ameaça: o mecanismo de exploração, o impacto potencial e a contramedida aplicada, com referência direta ao código-fonte.

O processo de modelagem de ameaças foi conduzido com base no modelo **STRIDE** (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege), priorizando as ameaças mais relevantes para um sistema de consulta de documentos com dados pessoais (CPF, nome, laudo de solo).

---

## 2. Ameaças Identificadas e Mitigações

| # | Ameaça | Vetor de Ataque | Impacto | Mitigação Implementada | Referência no Código |
|---|---|---|---|---|---|
| T-01 | **BOLA — Broken Object Level Authorization** | Cliente autenticado altera o `protocolo` na URL para tentar acessar o laudo de outro cliente | Vazamento de laudos e dados pessoais (CPF, nome, parâmetros de solo) de terceiros | `authorize_laudo_access` compara o campo `protocolo` do payload JWT com o protocolo da URL; retorna **HTTP 403** imediatamente se houver divergência | `src/api/deps.py` → função `authorize_laudo_access` |
| T-02 | **Path Traversal** | Protocolo na URL contém sequências como `../`, `..\\`, ou caracteres de separação de caminho para navegar além do `STORAGE_DIR` | Leitura de arquivos arbitrários do sistema de arquivos da VM, incluindo segredos, configurações e outros dados | Verificação dupla: (1) rejeição explícita de `/`, `\\` e `..` no protocolo; (2) `Path.resolve().is_relative_to(base_storage)` garante que o caminho resolvido permanece dentro do diretório autorizado | `src/api/routers/laudos.py` → função `baixar_pdf_laudo` |
| T-03 | **Enumeração de CPF via Timing Attack** | Atacante mede a diferença de tempo de resposta entre CPF correto e incorreto para determinar quais CPFs estão cadastrados para um determinado protocolo | Descoberta de CPFs válidos vinculados a protocolos, facilitando ataques de engenharia social ou fraude de identidade | `secrets.compare_digest` garante tempo de execução constante independentemente do resultado; quando o protocolo não existe, uma comparação dummy é executada igualmente para equalizar o tempo de resposta | `src/services/laudo_service.py` → método `autenticar_cliente` |
| T-04 | **Brute Force / Credential Stuffing** | Atacante automatiza requisições ao endpoint de autenticação do cliente (`POST /api/auth/cliente`) ou ao endpoint de download (`GET /api/laudos/{protocolo}/pdf`) para tentar combinações de protocolo + CPF | Acesso não autorizado a laudos de terceiros; sobrecarga do servidor | Rate limiting por IP: **10 requisições/minuto** via SlowAPI; requests acima do limite recebem **HTTP 429 Too Many Requests** | `src/core/limiter.py` + `src/api/routers/laudos.py` → decorador `@limiter.limit("10/minute")` |

---

## 3. Detalhamento das Mitigações

### T-01 — BOLA (Broken Object Level Authorization)

**STRIDE:** Elevation of Privilege / Information Disclosure

A ameaça BOLA é a vulnerabilidade #1 do OWASP API Security Top 10. Em APIs REST, ela ocorre quando um endpoint aceita um identificador de recurso (como `protocolo`) sem verificar se o usuário autenticado tem autorização para acessar *aquele* recurso específico.

**Como a mitigação funciona:**

Quando um Cliente autentica com sucesso, o token JWT emitido contém o campo `protocolo` no payload:

```python
# src/core/security.py — create_access_token
payload = {
    "sub": subject,       # protocolo
    "role": "CLIENTE",
    "protocolo": protocolo,
    ...
}
```

Na função `authorize_laudo_access` em `src/api/deps.py`, o protocolo da URL é comparado com o protocolo do token:

```python
if role == "CLIENTE":
    user_protocolo = user.get("protocolo", "").strip().upper()
    if user_protocolo != protocolo_normalizado:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail={"sucesso": False, "mensagem": "Você não possui permissão para acessar este laudo."},
        )
```

Mesmo que o Cliente modifique o protocolo na URL, o token JWT não pode ser alterado (é assinado com `JWT_SECRET_KEY`), portanto a verificação sempre detectará a tentativa.

---

### T-02 — Path Traversal

**STRIDE:** Information Disclosure / Tampering

Um ataque de path traversal tenta usar sequências como `../../etc/passwd` em parâmetros de caminho para acessar arquivos fora do diretório pretendido.

**Como a mitigação funciona:**

A proteção é implementada em camadas em `src/api/routers/laudos.py`:

```python
# Camada 1: rejeição explícita de caracteres maliciosos
if "/" in clean_protocolo or "\\" in clean_protocolo or ".." in clean_protocolo:
    raise HTTPException(status_code=400, ...)

# Camada 2: verificação canônica de caminho
base_storage = Path(settings.STORAGE_DIR).resolve()
target_path = (base_storage / f"{clean_protocolo}.pdf").resolve()

is_safe = target_path.is_relative_to(base_storage)
if not is_safe or not target_path.is_file():
    raise HTTPException(status_code=404, ...)
```

A função `Path.resolve()` expande todos os links simbólicos e normaliza o caminho antes da verificação, tornando a proteção efetiva mesmo contra variantes de encoding.

---

### T-03 — Enumeração de CPF (Timing Attack)

**STRIDE:** Information Disclosure

Em um timing attack, o atacante explora diferenças de tempo de execução entre comparações bem-sucedidas e falhas para inferir informações sobre os dados armazenados. Por exemplo, `cpf == laudo.cpf` em Python pode terminar mais rápido quando o primeiro caractere difere — revelando indiretamente se o protocolo existe.

**Como a mitigação funciona** em `src/services/laudo_service.py`:

```python
@staticmethod
def autenticar_cliente(protocolo: str, cpf_limpo: str) -> Optional[dict]:
    laudo = BASE_LAUDOS_MOCK.get(protocolo)
    if not laudo:
        # Executa comparação dummy para manter tempo equivalente
        secrets.compare_digest(cpf_limpo, "00000000000")
        return None

    # Comparação em tempo constante — não termina mais cedo se diferir
    if not secrets.compare_digest(laudo["cpf"], cpf_limpo):
        return None

    return laudo
```

`secrets.compare_digest` garante que o tempo de execução é proporcional ao comprimento das strings, não ao resultado da comparação.

---

### T-04 — Brute Force / Credential Stuffing

**STRIDE:** Elevation of Privilege

Um ataque de brute force tenta sistematicamente combinações de protocolo + CPF até encontrar uma válida. Credential stuffing usa listas de credenciais vazadas de outros sistemas.

**Como a mitigação funciona:**

O `SlowAPI` aplica rate limiting baseado em IP, configurado em `src/core/limiter.py`:

```python
limiter = Limiter(key_func=get_remote_address)
```

E aplicado por endpoint via decorador:

```python
@router.get("/{protocolo}/pdf")
@limiter.limit("10/minute")
async def baixar_pdf_laudo(request: Request, ...):
```

Requisições que excedem o limite recebem `HTTP 429 Too Many Requests`. O `SlowAPI` também está configurado no `application/main.py` com handler global para o erro `RateLimitExceeded`.

> **Limitação conhecida:** O rate limiting por IP pode ser contornado com rotação de proxies. Para um nível de proteção adicional, considerar CAPTCHA no frontend ou rate limiting por protocolo/CPF na Segunda Unidade.

---

## 4. Mitigações Adicionais Implementadas

Além das quatro ameaças principais, o sistema implementa as seguintes contramedidas de defesa em profundidade:

### 4.1 Security Headers HTTP

Configurados via middleware em `src/application/main.py`:

```python
response.headers["X-Content-Type-Options"] = "nosniff"
response.headers["X-Frame-Options"] = "DENY"
response.headers["X-XSS-Protection"] = "1; mode=block"
```

| Header | Proteção |
|---|---|
| `X-Content-Type-Options: nosniff` | Impede que o browser interprete o tipo MIME de forma diferente do declarado (MIME sniffing attack) |
| `X-Frame-Options: DENY` | Bloqueia a renderização da aplicação dentro de `<iframe>`, prevenindo ataques de Clickjacking |
| `X-XSS-Protection: 1; mode=block` | Habilita o filtro XSS integrado de browsers legados |

### 4.2 Mitigação de Algorithm Confusion (JWT)

**STRIDE:** Spoofing / Elevation of Privilege

O ataque de "Algorithm Confusion" em JWT ocorre quando um servidor aceita tokens com algoritmo `none` ou troca HS256 por RS256 usando a chave pública como segredo. A mitigação em `src/core/security.py`:

```python
payload = jwt.decode(
    token,
    settings.JWT_SECRET_KEY,
    algorithms=[settings.JWT_ALGORITHM],  # Lista explícita — rejeita qualquer outro algoritmo
    options={"require": ["sub", "role", "exp", "iat"]},
)
```

A lista `algorithms=[settings.JWT_ALGORITHM]` força o algoritmo HS256 e rejeita qualquer token com algoritmo diferente, incluindo `none`.

### 4.3 Limitação de Concorrência no Download de PDF (DoS)

**STRIDE:** Denial of Service

Downloads simultâneos de PDFs grandes podem esgotar memória ou I/O do servidor. A mitigação usa um semáforo assíncrono em `src/api/deps.py`:

```python
pdf_download_semaphore = asyncio.Semaphore(10)
```

Aplicado no endpoint de download:

```python
async with pdf_download_semaphore:
    return FileResponse(path=target_path, ...)
```

Limita a **10 downloads simultâneos** no máximo, garantindo que picos de tráfego não degradem o serviço para todos os usuários.

### 4.4 Handler Global de Exceções (Information Disclosure)

**STRIDE:** Information Disclosure

Stack traces e mensagens de erro internas podem revelar detalhes de implementação úteis para um atacante. O handler global em `src/application/main.py` captura todas as exceções não tratadas e retorna uma mensagem genérica:

```python
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    logger.error(f"Exceção não tratada: {str(exc)}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content={"sucesso": False, "mensagem": "Ocorreu um erro interno inesperado.", ...},
    )
```

O traceback completo é registrado nos logs do servidor (para depuração), mas nunca exposto na resposta HTTP.

---

## 5. Superfície de Ataque Residual

As seguintes áreas estão fora do escopo da Primeira Unidade e serão endereçadas na Segunda Unidade:

| Área | Risco Atual | Plano de Mitigação |
|---|---|---|
| Persistência de dados | Mock em memória; sem banco de dados real | Segunda Unidade: banco de dados com queries parametrizadas |
| Revogação de tokens JWT | Não implementada — token válido até expirar | Segunda Unidade: endpoint admin com blacklist de `jti` |
| CORS | `allow_origins=["*"]` em dev | Produção já usa origem restrita ao domínio do sistema |
| Auditoria de acessos | Logs básicos sem correlação | Segunda Unidade: logging estruturado JSON com Loki |
