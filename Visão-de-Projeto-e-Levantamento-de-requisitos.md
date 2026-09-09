# INSTITUTO FEDERAL DE PERNAMBUCO — IFPE CAMPUS BELO JARDIM
**BACHARELADO EM ENGENHARIA DE SOFTWARE**

---

# DOCUMENTO DE VISÃO DO PROJETO
### Sistema de Gestão e Emissão de Laudos de Análise de Solo

**Integrantes:**
- Igor Nayan Ramos Paz
- Gabriel Camelo
- Gabriel Lourinaldo

**Local/Data:** Belo Jardim – PE

---

## Sumário
- [1. Introdução](#1-introdução)
  - [1.1. Propósito](#11-propósito)
  - [1.2. Problema](#12-problema)
- [2. Descrição dos Stakeholders e Usuários](#2-descrição-dos-stakeholders-e-usuários)
- [3. Visão Geral do Produto](#3-visão-geral-do-produto)
  - [3.1. Especificação Formal dos Casos de Uso](#31-especificação-formal-dos-casos-de-uso)
    - [UC01: Registrar Dados Brutos da Análise Química e Física](#uc01-registrar-dados-brutos-da-análise-química-e-física)
    - [UC02: Gerar e Homologar Laudo Técnico Laboratorial](#uc02-gerar-e-homologar-laudo-técnico-laboratorial)
    - [UC03: Consultar Laudo por Protocolo e CPF (Área do Cliente)](#uc03-consultar-laudo-por-protocolo-e-cpf-área-do-cliente)
- [4. Catálogo de Requisitos de Software](#4-catálogo-de-requisitos-de-software)
  - [4.1. Requisitos Funcionais (RF)](#41-requisitos-funcionais-rf)
  - [4.2. Requisitos Não-Funcionais (RNF)](#42-requisitos-não-funcionais-rnf)

---

## 1. Introdução

### 1.1. Propósito
O propósito deste documento é definir a visão geral, os objetivos de negócio, o escopo e os requisitos de alto nível para o desenvolvimento do **Sistema de Gestão e Emissão de Laudos de Análise de Solo** para o Laboratório de Solos do IFPE Campus Belo Jardim.

### 1.2. Problema

| Elemento | Descrição |
| :--- | :--- |
| **O problema de** | Trabalho manual excessivo, retrabalho no preenchimento de planilhas e dificuldade no acesso rápido e seguro do cliente final aos resultados da análise. |
| **Afeta** | O analista do Laboratório de Solos e os clientes (produtores rurais, pesquisadores, empresas agrícolas). |
| **Cujo impacto é** | Risco de perda de dados, necessidade de minimizar impactos de erros na digitação dos dados, lentidão na entrega dos laudos e impossibilidade do cliente consultar o status e baixar seu laudo de forma autônoma. |
| **Uma solução bem-sucedida seria** | Um sistema web/móvel centralizado que automatize o registro de amostras, realize os cálculos de parâmetros do solo, gere laudos em PDF e ofereça uma área de consulta pública por Protocolo e CPF para o cliente acompanhar o status e obter seu laudo técnico. |

---

## 2. Descrição dos Stakeholders e Usuários

| Stakeholder / Usuário | Descrição | Papel no Sistema |
| :--- | :--- | :--- |
| **Analista do Laboratório** | Responsável por cadastrar amostras, alimentar os parâmetros analíticos e homologar os laudos. | **Usuário Administrador/Analista**: Acesso autenticado para gerenciar amostras, inserir dados de bancada, parametrizar curvas e emitir laudos em PDF. |
| **Cliente (Produtor / Solicitante)** | Pessoa física ou jurídica que envia amostras para análise no laboratório do IFPE. | **Usuário Externo/Consulente**: Acessa a página de consulta com o número do Protocolo e CPF para acompanhar o andamento e baixar o laudo emitido. |
| **Equipe de Desenvolvimento** | Estudantes do curso de Engenharia de Software responsáveis por projetar e implementar a solução. | **Desenvolvedores/Manutenção**. |

---

## 3. Visão Geral do Produto

### 3.1. Especificação Formal dos Casos de Uso

#### UC01: Registrar Dados Brutos da Análise Química e Física

* **Ator Principal:** Analista Laboratorial (Professor/Técnico).
* **Pré-condições:** O analista deve estar autenticado e uma amostra de solo cadastrada deve estar selecionada.
* **Pós-condições:** Os valores brutos são persistidos, o motor de cálculo executa as transformações/equações automaticamente e os valores calculados ficam associados à amostra.

**Fluxo Principal:**
1. O analista seleciona a amostra a ser analisada.
2. O sistema exibe o formulário de entrada de dados laboratoriais.
3. O analista informa os valores brutos da Análise Química:
   * pH em água / $\text{CaCl}_2$;
   * Leitura de $\text{Na}$ (Sódio) e $\text{K}$ (Potássio) em $\text{mg/L}$;
   * $\text{Ca}$ (Cálcio), $\text{Mg}$ (Magnésio), $\text{Al}$ (Alumínio) e $\text{H}+\text{Al}$ (Acidez Potencial) em $\text{cmol}_{\text{c}}/\text{dm}^3$;
   * Leitura de absorbância/concentração bruta de $\text{P}$ (Fósforo).
4. O analista informa os dados da Análise Física (granulometria): percentuais ou leituras de Areia, Silte e Argila.
5. O analista clica em "Salvar e Processar Cálculos".
6. O sistema executa as regras de conversão:
   * Converte $\text{Na}$ e $\text{K}$ de $\text{mg/L}$ para $\text{cmol}_{\text{c}}/\text{dm}^3$;
   * Aplica a equação da reta ($y = ax + b$) para calcular o teor real de Fósforo ($\text{P}$) em $\text{mg/dm}^3$;
   * Calcula Soma de Bases ($SB$), CTC Efetiva ($t$), CTC Potencial ($T$), Saturação por Bases ($V\%$), Saturação por Alumínio ($m\%$) e relações entre bases ($\text{Ca}/\text{Mg}$, $\text{Ca}/\text{K}$, $\text{Mg}/\text{K}$, etc.);
   * Determina a Classe Textural do solo com base no triângulo textural (Areia/Silte/Argila).
7. O sistema exibe mensagem de sucesso e prévia dos resultados calculados.

---

#### UC02: Gerar e Homologar Laudo Técnico Laboratorial

* **Ator Principal:** Analista Laboratorial (Professor/Responsável Técnico).
* **Pré-condições:** Análise química/física devidamente preenchida e calculada (UC01).
* **Pós-condições:** Laudo emitido e disponibilizado para consulta externa mediante Protocolo e CPF.

**Fluxo Principal:**
1. O analista solicita a geração/emissão do laudo da amostra.
2. O sistema compila e exibe a visualização formatada do laudo contendo:
   * Identificação da amostra (Código/Protocolo), solicitante, CPF e propriedade;
   * Tabela de Atributos Químicos e Físicos;
   * Complexo Sortivo, CTC ($t$ e $T$), Saturação de Bases ($V\%$) e Relação entre Bases;
   * Classe Textural e percentuais de Areia, Silte e Argila;
   * Seção de Metodologias, Legendas e Referências Analíticas (ex: Embrapa/IAC);
   * Dados do Responsável Técnico (Nome, registro no CREA e assinatura digital/eletrônica).
3. O analista confere os dados, assina/homologa o laudo e confirma a liberação.
4. O sistema gera a versão final em PDF e altera o status da análise para "Concluído/Liberado".

---

#### UC03: Consultar Laudo por Protocolo e CPF (Área do Cliente)

* **Ator Principal:** Cliente (Produtor / Solicitante).
* **Pré-condições:** Amostra previamente cadastrada e número de Protocolo fornecido ao solicitante.
* **Pós-condições:** Status da análise visualizado e laudo em PDF baixado (caso concluído).

**Fluxo Principal:**
1. O cliente acessa a página de consulta pública do sistema.
2. O cliente informa o número do **Protocolo da Amostra** e o **CPF/CNPJ** do titular cadastrado.
3. O sistema valida os dados informados.
4. O sistema exibe o status atual do processamento da amostra (*Em Processamento*, *Aguardando Homologação* ou *Concluído*).
5. Caso o laudo esteja concluído, o sistema apresenta a prévia dos resultados e disponibiliza o botão para download do arquivo PDF oficial.

**Fluxos de Exceção:**
* **FE 3.1 — Protocolo ou CPF Inexistente/Incompatível:** O sistema exibe mensagem de erro informando que os dados não conferem e orienta o usuário a revisar as informações ou contatar o laboratório.

---

## 4. Catálogo de Requisitos de Software

### 4.1. Requisitos Funcionais (RF)

| ID | Nome do Requisito | Descrição | Caso de Uso |
| :--- | :--- | :--- | :---: |
| **RF01** | Entrada de Dados Químicos | O sistema deve permitir a entrada dos parâmetros químicos brutos: pH, $\text{Na}$, $\text{K}$, $\text{Ca}$, $\text{Mg}$, $\text{P}$, $\text{H}+\text{Al}$, $\text{Al}$. | UC01 |
| **RF02** | Conversão de Unidades ($\text{Na}$ e $\text{K}$) | O sistema deve converter automaticamente os valores de Sódio ($\text{Na}$) e Potássio ($\text{K}$) de $\text{mg/L}$ para $\text{cmol}_{\text{c}}/\text{dm}^3$. | UC01 |
| **RF03** | Calibração Interativa da Curva de Fósforo | O sistema deve permitir testar os 5 pontos padrão de calibração, calculando em tempo real a equação da reta ($y = ax + b$), o coeficiente $R^2$ e o gráfico da linha de tendência até a confirmação definitiva para o cálculo de Fósforo ($\text{P}$) em $\text{mg/dm}^3$. | UC01 |
| **RF04** | Entrada de Dados Físicos | O sistema deve permitir a entrada dos teores granulométricos (Areia, Silte e Argila). | UC01 |
| **RF05** | Cálculo do Complexo Sortivo e CTC | O sistema deve calcular Soma de Bases ($SB$), CTC Efetiva ($t$), CTC Potencial ($T$), Saturação por Bases ($V\%$), Saturação por Alumínio ($m\%$) e as relações catiônicas ($\text{Ca}/\text{Mg}$, $\text{Ca}/\text{K}$, $\text{Mg}/\text{K}$). | UC01 |
| **RF06** | Geração de Laudo em PDF | O sistema deve gerar o laudo oficial em PDF contendo identificação do protocolo, dados do solicitante, tabelas analíticas, legendas e referências metodológicas. | UC02 |
| **RF07** | Assinatura e Registro Profissional | O laudo emitido deve conter o nome do Responsável Técnico, número de registro no conselho de classe (CREA) e representação de assinatura. | UC02 |
| **RF08** | Autenticação do Módulo Administrativo | O sistema deve restringir o acesso administrativo aos analistas/professores exclusivamente por meio de autenticação federada com Google OAuth. | UC01, UC02 |
| **RF09** | Consulta Pública por Protocolo e CPF | O sistema deve permitir que o cliente consulte o andamento da análise e baixe o laudo em PDF informando apenas o código de Protocolo e o CPF/CNPJ vinculado, sem exigência de login cadastrado. | UC03 |

---

### 4.2. Requisitos Não-Funcionais (RNF)

| ID | Categoria | Descrição |
| :--- | :--- | :--- |
| **RNF01** | Precisão e Integridade | Os cálculos de conversão e complexo sortivo devem manter precisão de pelo menos duas casas decimais com arredondamento padrão ABNT. |
| **RNF02** | Desempenho | O processamento dos cálculos e a renderização do laudo em PDF não devem ultrapassar 3 segundos após a solicitação. |
| **RNF03** | Segurança e Privacidade | Assegurar que a consulta de laudos exija a combinação exata de Protocolo e CPF/CNPJ válido, impedindo varredura ou acesso não autorizado a dados de terceiros. |
| **RNF04** | Usabilidade | A interface de entrada de bancada deve permitir navegação ágil entre campos via teclado (tecla Tab/Enter), minimizando a necessidade de uso do mouse durante a digitação no laboratório. |
| **RNF05** | Responsividade | A página de consulta pública de laudos deve ser totalmente responsiva para navegação via smartphones e tablets. |