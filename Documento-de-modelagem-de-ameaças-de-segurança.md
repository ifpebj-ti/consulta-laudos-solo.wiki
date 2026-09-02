DOCUMENTO DE MODELAGEM DE AMEAÇAS DE SEGURANÇA
Projeto: Sistema de Gestão e Emissão de Laudos de Análise de Solo
Instituição: Instituto Federal de Pernambuco — IFPE Campus Belo Jardim
Curso: Bacharelado em Engenharia de Software
Autores do Documento de Visão: Igor Nayan Ramos Paz, Gabriel Camelo, Gabriel Lourinaldo
Fase de Aplicação: Design de Software / Arquitetura
1. Etapa 1: Projeto (Design)
1.1. Descrição Geral e Contexto do Sistema
O Sistema de Gestão e Emissão de Laudos de Análise de Solo visa informatizar e automatizar os processos do Laboratório de Solos do IFPE Campus Belo Jardim. O sistema abrange a entrada de parâmetros químicos e físicos de amostras de solo, execução automatizada de cálculos do complexo sortivo, parametrização de curvas de calibração de Fósforo (R^2), geração e assinatura de laudos em PDF e consulta pública por terceiros mediante combinação de Protocolo e CPF/CNPJ.
1.2. Mapeamento de Questões de Projeto
 * Ambiente e Hospedagem: Aplicação web e móvel. Módulo administrativo interno com controle de acesso federado e portal público responsivo.
 * Identidade e Autenticação: O acesso administrativo de analistas e professores é restrito via autenticação federada com Google OAuth (RF08). O acesso do cliente/produtor é não autenticado, baseado na validação da chave (Protocolo + CPF/CNPJ) (RF09).
 * Dados Críticos: Dados pessoais de solicitantes (CPF/CNPJ, nomes, propriedades), dados analíticos brutos de bancada, curvas de calibração de Fósforo, chaves/certificados de assinatura eletrônica do Responsável Técnico (CREA) e arquivos PDF de laudos.
1.3. Diagrama de Fluxo de Dados (DFD) — Nível 1
                  +-----------------------------------+
                  |      Entidades Externas (E)       |
                  +-----------------------------------+
                  | E1: Analista Laboratorial (OAuth) |
                  | E2: Cliente / Produtor Rural      |
                  +-----------------------------------+
                                   |
                  (Autenticação / Protocolo + CPF)
                                   v
========================== LIMITE DE CONFIANÇA 1 ==========================
                                   |
                  +-----------------------------------+
                  |           Processos (P)           |
                  +-----------------------------------+
                  | P1: Módulo de Entrada & Cálculos  |
                  | P2: Emissor & Assinador de Laudos |
                  | P3: Mecanismo de Consulta Pública |
                  +-----------------------------------+
                        |                       |
               (Persistência/Leitura)     (Geração PDF)
                        v                       v
========================== LIMITE DE CONFIANÇA 2 ==========================
                        |                       |
                  +-----------------------------------+
                  |      Armazenamento / Fluxos       |
                  +-----------------------------------+
                  | D1: Banco de Dados Relacional     |
                  | D2: Repositório de Laudos (PDFs)  |
                  | F1-F4: Fluxos HTTPS (TLS 1.3)     |
                  +-----------------------------------+

2. Etapa 2: Quebrar (Análise de Ameaças com STRIDE)
Seguindo a matriz de aplicabilidade de ameaças do modelo STRIDE para cada elemento do DFD:
 * Entidade Externa: Spoofing, Repudiation
 * Processo: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege
 * Armazenamento de Dados: Tampering, Repudiation, Information Disclosure, Denial of Service
 * Fluxo de Dados: Tampering, Information Disclosure, Denial of Service
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+
| ID      | Elemento do DFD          | Ameaça STRIDE | Descrição do Cenário de Ameaça                                                                                          |
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+
| T-01    | E1: Analista             | Spoofing      | Atacante forja o callback de autenticação do Google OAuth para obter sessão administrativa sem credenciais válidas.    |
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+
| T-02    | P1: Entrada & Cálculos   | Tampering     | Modificação maliciosa de dados de bancada ou manipulação da equação da reta (y=ax+b) alterando laudos emitidos.         |
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+
| T-03    | D1: Banco de Dados       | Repudiation   | Analista altera resultados brutos de uma amostra e nega a alteração por falta de logs estruturados de auditoria.        |
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+
| T-04    | P3: Consulta Pública     | Info. Discl.  | Atacante realiza força bruta sequencial nos números de Protocolo e CPF (Enumeration/IDOR) para baixar laudos de terceiros.|
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+
| T-05    | P2: Emissor em PDF       | DoS           | Solicitação massiva e concorrente de geração de laudos pesados em PDF esgotando CPU/memória da aplicação.               |
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+
| T-06    | P1: Entrada & Cálculos   | Elev. Priv.   | Injeção de código ou SQL Injection nos campos de entrada do formulário de bancada para obter acesso ao banco de dados.  |
+---------+--------------------------+---------------+-------------------------------------------------------------------------------------------------------------------------+

3. Etapa 3: Consertar (Estratégias de Mitigação e Controles)
Mapeamento de cada ameaça identificada aos seus respectivos controles de segurança, priorização e decisão de resolução:
| ID Ameaça | Classificação de Risco | Decisão de Resolução | Técnica de Mitigação / Controle Recomendado (OWASP / STRIDE) |
|---|---|---|---|
| T-01 | Crítico | Reduzir | Validação rigorosa de tokens JWT/OAuth no backend (state, nonce e assinatura de chave pública do Google OAuth). |
| T-02 | Alto | Reduzir | Sanitize e validação rigorosa de entrada no backend; uso de assinaturas HMAC/hashes para verificar a integridade dos cálculos antes da homologação. |
| T-03 | Médio | Reduzir | Implementação de trilha de auditoria (audit log) imutável com carimbo de data/hora para todas as criações e edições de dados de bancada. |
| T-04 | Alto | Reduzir | Implementação de Rate Limiting por IP/Sessão, verificação de CPF via algoritmo oficial com hash de busca e adição de reCAPTCHA no endpoint de consulta. |
| T-05 | Médio | Reduzir | Uso de fila assíncrona para geração de PDF, cache de laudos previamente homologados e limitação de requisições. |
| T-06 | Crítico | Reduzir | Uso de ORM com Prepared Statements (evitando SQLi), sanitização de HTML/CSS na renderização do PDF e princípio do menor privilégio na conexão do banco de dados. |
4. Etapa 4: Verificar (Garantia e Validação de Segurança)
Checklist de Validação Pré-Implantação:
 * Verificação de Autenticação e Sessão: Garantir que o módulo administrativo rejeita tokens expirados, adulterados ou sem vínculo direto com os e-mails institucionais autorizados no Google OAuth.
 * Testes de Estresse na Consulta Pública: Submeter a rota pública UC03 a testes de brute-force automatizados para certificar o bloqueio do Rate Limiting e do reCAPTCHA.
 * Validação de Precisão e Arredondamento: Realizar testes unitários automatizados para garantir que os cálculos do complexo sortivo e a retenção de precisão ABNT (RNF01) resistam a cenários de injeção de valores limítrofes (boundary testing).
 * Proteção do Armazenamento de PDF: Certificar que os arquivos salvos em armazenamento (D2) possuam nomes baseados em hashes UUIDv4 e não permitam navegação por diretório (directory traversal).
