## 🌿 Bem-vindo(a) à Wiki do Projeto Consulta Laudos Solo

Olá! Bem-vindo(a) à documentação oficial do **Sistema de Gestão e Emissão de Laudos de Análise de Solo**.

Este projeto foi idealizado para modernizar, digitalizar e automatizar o fluxo do Laboratório de Análise de Solo do **IFPE - Campus Belo Jardim**, garantindo mais agilidade, rastreabilidade e segurança para os produtores rurais e para a equipe do laboratório.

Aqui na Wiki, você encontrará tudo o que precisa para entender a arquitetura do sistema, configurar seu ambiente de desenvolvimento e contribuir de forma consistente com o código.

---

## 🎯 Nosso Objetivo

O sistema visa gerenciar todo o ciclo de vida de uma análise de solo, englobando:

* Cadastro e recebimento de amostras.
* Automação dos cálculos químicos e físicos.
* Fluxo de homologação e assinatura digital de responsabilidade técnica (CREA).
* Geração e emissão de laudos finais em formato PDF para os clientes.

---

## 🛠️ Visão Geral da Tecnologia

O projeto adota a arquitetura de **Monorepo**, dividindo a aplicação em três grandes pilares tecnológicos:

* **Backend (API):** Desenvolvido em Python, responsável por toda a regra de negócios, cálculos de calibração, controle de acesso e integração com o banco de dados.
* **Frontend (Web):** Construído com React, TypeScript e Vite, focado em entregar uma interface intuitiva tanto para os analistas do laboratório quanto para os clientes finais.
* **Infraestrutura e DevOps:** Gerenciamento de containers com Docker e Docker Compose, proxy reverso com Nginx, esteiras de CI/CD automatizadas via GitHub Actions e provisionamento de infraestrutura como código (IaC) utilizando Terraform.

---

## 🗺️ Mapa da Wiki (Links Rápidos)

Para facilitar a sua navegação, organizamos a documentação nos seguintes tópicos:

### 🚀 Primeiros Passos

* [[Como rodar o projeto localmente (Setup Local)](https://www.google.com/search?q=%2523&utm_source=gemini)](https://www.google.com/search?q=%2523&utm_source=gemini) *(A ser criado)*
* [[Variáveis de Ambiente e Configurações](https://www.google.com/search?q=%2523&utm_source=gemini)](https://www.google.com/search?q=%2523&utm_source=gemini) *(A ser criado)*

### 📖 Engenharia e Padrões

* [[Guia de Boas Práticas do Projeto](https://www.google.com/search?q=guia_boas_praticas.md&utm_source=gemini)](https://www.google.com/search?q=guia_boas_praticas.md&utm_source=gemini)
* [[Padrões de Branches e Commits (Conventional Commits)](https://www.google.com/search?q=%2523&utm_source=gemini)](https://www.google.com/search?q=%2523&utm_source=gemini) *(Baseado nos arquivos em `docs/conventions/`)*
* [[Arquitetura do Sistema e Diagramas](https://www.google.com/search?q=%2523&utm_source=gemini)](https://www.google.com/search?q=%2523&utm_source=gemini) *(A ser criado)*

### 🧪 Funcionalidades e Domínio

* [[Glossário e Regras de Negócio de Análise de Solo](https://www.google.com/search?q=%2523&utm_source=gemini)](https://www.google.com/search?q=%2523&utm_source=gemini) *(A ser criado)*
* [[Fluxo de Assinatura e Geração de PDF](https://www.google.com/search?q=%2523&utm_source=gemini)](https://www.google.com/search?q=%2523&utm_source=gemini) *(A ser criado)*

---

## 🏁 Como começar a contribuir?

1. **Clone o repositório:** Faça o clone para a sua máquina local e instale as dependências.
2. **Leia o [[Guia de Boas Práticas](https://www.google.com/search?q=guia_boas_praticas.md&utm_source=gemini)](https://www.google.com/search?q=guia_boas_praticas.md&utm_source=gemini):** É fundamental para entender como organizamos nosso código, aplicamos princípios SOLID e garantimos a qualidade através de testes e code reviews.
3. **Configure seu ambiente:** Siga o passo a passo de setup e suba os containers utilizando o Docker Compose ou o DevContainer configurado.
4. **Verifique as Issues:** Dê uma olhada no nosso quadro Kanban ou na aba de Issues do GitHub para encontrar tarefas (bugs ou features) que estejam prontas para desenvolvimento.

Se tiver qualquer dúvida durante o setup ou na compreensão das regras de negócio, não hesite em chamar a equipe!

**Mãos à obra e bom código!** 🚀