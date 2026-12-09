<p align="center">
  <h1 align="center">🍲 RGEats</h1>
  <p align="center">
    <b>Plataforma Web para Gestão, Rastreabilidade e Minimização do Desperdício Alimentar em Rio Grande da Serra</b>
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-TCC_Apresentado_e_Concluído-brightgreen?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Instituição-ETEC_Rio_Grande_da_Serra-blue?style=for-the-badge" alt="ETEC">
  <img src="https://img.shields.io/badge/ODS_ONU-ODS_2_|_ODS_12-green?style=for-the-badge" alt="ODS ONU">
</p>

---

## 📌 Sumário
- [1. Visão Geral do Projeto](#1-visão-geral-do-projeto)
- [2. Contextualização e Problemática](#2-contextualização-e-problemática)
- [3. Solução e Funcionalidades Implementadas](#3-solução-e-funcionalidades-implementadas)
- [4. Pesquisa de Campo e Validação](#4-pesquisa-de-campo-e-validação)
- [5. Arquitetura e Stack Tecnológica](#5-arquitetura-e-stack-tecnológica)
- [6. Como Executar o Projeto](#6-como-executar-o-projeto)
- [7. Etapas Concluídas](#7-etapas-concluídas)
- [8. Autores e Créditos](#8-autores-e-créditos)

---

## 1. Visão Geral do Projeto

O **RGEats** é uma plataforma web desenvolvida e defendida como **Trabalho de Conclusão de Curso (TCC)** no curso Técnico em Informática para a Internet da **ETEC de Rio Grande da Serra (Centro Paula Souza)**.

O projeto aplica engenharia de software, modelagem de banco de dados relacional e desenvolvimento web full-stack para resolver um desafio socioambiental real do município: conectar comércios geradores de excedentes alimentares a instituições sociais locais antes que os insumos percam a validade.

### 🌐 Alinhamento com a Agenda 2030 (ONU)
- **ODS 2 (Fome Zero e Agricultura Sustentável):** Combate à insegurança alimentar por meio do reaproveitamento seguro de alimentos.
- **ODS 12 (Consumo e Produção Responsáveis):** Estímulo à economia circular e redução do descarte precoce de perecíveis.

---

## 2. Contextualização e Problemática

Em Rio Grande da Serra, parcelas da população enfrentam vulnerabilidade alimentar, enquanto feiras livres, hortifrutis e mercados descartam diariamente alimentos próprios para consumo devido a entraves logísticos e prazos comerciais curtos.

### 🔍 Gargalos Endereçados pelo Sistema:
1. **Ineficiência Logística:** Criação de um canal direto e ágil entre doadores e receptores dentro da janela de validade dos produtos.
2. **Invisibilidade dos Dados:** Centralização das informações sobre oferta de excedentes e demandas locais.
3. **Escassez de Recursos:** Redução do custo operacional de busca para entidades assistenciais.

---

## 3. Solução e Funcionalidades Implementadas

A plataforma atua como uma ponte digital simplificada e responsiva entre estabelecimentos parceiros e entidades assistenciais.

### 🎯 Principais Recursos Entregues:
- **Gestão de Usuários e Perfis:** Cadastro e autenticação diferenciada para estabelecimentos doadores e instituições receptoras.
- **Mapeamento e Vitrine de Excedentes:** Registro de lotes disponíveis com descrição, quantidade e prazo de retirada.
- **Fluxo Ágil de Reserva e Notificação:** Comunicação rápida para sinalização e reserva de doações disponíveis.
- **Rastreabilidade de Impacto:** Histórico de transações concluídas para acompanhamento do volume de alimentos reaproveitados.

## 📸 Capturas de Tela

> Substitua os caminhos abaixo pelos arquivos de imagem salvos no seu repositório (ex.: `assets/vitrine.png`).

### Tela Inicial / Vitrine de Alimentos
![Tela Inicial e Vitrine de Alimentos do RGEats](assets/Tela-inicial.png)

### Cadastro e Gestão de Doações
![Tela de Cadastro e Gestão de Doações do RGEats](assets/Tela-Inicial2.png)

---

## 4. Pesquisa de Campo e Validação

O desenvolvimento foi embasado em dados empíricos coletados junto à comunidade de Rio Grande da Serra:

1. **Ideação e Escopo:** Dinâmicas de *Design Thinking* para definição de personas e regras de negócio.
2. **Pesquisa Quantitativa:** Aplicação de formulário estruturado (*Google Forms*) para mapear hábitos de consumo e percepção sobre o desperdício na cidade.
3. **Mapeamento Local:** Levantamento de feirantes, mercados e associações de bairro para validar a viabilidade operacional do fluxo de doação.

---

## 5. Arquitetura e Stack Tecnológica

O sistema foi projetado com foco em leveza, responsividade e compatibilidade com ambientes de hospedagem web padrão.

* **Front-end:** HTML5, CSS3, JavaScript
* **Back-end:** PHP
* **Banco de Dados:** MySQL (Modelagem relacional)
* **Prototipagem e Modelagem:** Figma, Draw.io (Fluxogramas e DER)
* **Ambiente e Versionamento:** Git, GitHub, XAMPP, FileZilla, VS Code, Brackets
* **Apoio ao Desenvolvimento:** Gemini, Claude e ChatGPT (auxílio em revisão de código, documentação e depuração)

---

## 6. Como Executar o Projeto

Para rodar o **RGEats** localmente em seu ambiente de desenvolvimento:

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/SEU-USUARIO/RGEats.git](https://github.com/SEU-USUARIO/RGEats.git)
   ```
2. **Configure o servidor local:**
   - Mova a pasta do projeto para o diretório `htdocs` do **XAMPP** (ou equivalente).
   - Inicie os serviços **Apache** e **MySQL**.
3. **Importe o banco de dados:**
   - Acesse `http://localhost/phpmyadmin`.
   - Crie um banco de dados (ex: `rgeats`) e importe o arquivo `.sql` disponível na pasta `/database` do repositório.
4. **Ajuste a conexão:**
   - Verifique as credenciais de acesso no arquivo de configuração do banco (ex: `conexao.php`).
5. **Acesse no navegador:**
   - Abra `http://localhost/RGEats`.

---

## 7. Etapas Concluídas

- [x] **Fase 1: Concepção e Ideação** — Levantamento de requisitos, fluxogramas (Draw.io) e estruturação inicial (Figma).
- [x] **Fase 2: Pesquisa de Campo & Mapeamento** — Coleta de dados via Google Forms e mapeamento de atores locais.
- [x] **Fase 3: Prototipagem e Modelagem** — Wireframes de alta fidelidade (Figma) e Diagrama Entidade-Relacionamento (DER).
- [x] **Fase 4: Desenvolvimento e Integração** — Implementação do Front-end, Back-end em PHP e integração com MySQL.
- [x] **Fase 5: Testes, Homologação e Defesa Final** — Validação das funcionalidades, ajustes pós-banca e apresentação oficial do TCC.

---

## 8. Autores e Créditos

### 👨‍💻 Equipe de Desenvolvimento
- **Gustavo Alves dos Santos**
- **José Vitor dos Santos Pereira**
- **Raphael Pierre Lima da Silva**
- **Ryan Rodrigues Gonçalves**
- **Thiago Siqueira Russo**

**Orientador:** Prof. José Victor Moreira da Silva dos Santos  
**Coordenação / Apoio:** Corpo Docente do Curso Técnico em Informática para a Internet  
**Instituição:** ETEC de Rio Grande da Serra — Centro Paula Souza  
**Ano de Conclusão:** 2026
