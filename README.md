# [🐉 Escudo do Mestre Interativo — Old Dragon 2](https://escudo-mestre-old-dragon-2.netopagnani-e15.workers.dev/)

Um **Escudo do Mestre digital, interativo e 100% offline/client-side** desenvolvido para auxiliar Mestres de **Old Dragon 2ª Edição (OD2)** durante suas sessões de RPG de mesa.

O projeto reúne em uma única interface responsiva todas as ferramentas de tempo real necessárias para conduzir a aventura (rolador de dados, controle de luz e turnos na masmorra, rastreador de iniciativa em 3 blocos) junto a um compêndio completo e pesquisável de regras, classes, magias, equipamentos, tabelas e bestiário.

---

## ✨ Funcionalidades Principais

### 🛠️ Ferramentas em Tempo Real (Coluna Esquerda)

* **🎲 Rolador de Dados OD2:**
  * Suporte a múltiplos dados (`1` a `20`) e modificadores (`-20` a `+50`) para `d4`, `d6`, `d8`, `d10`, `d12`, `d20` e `d100`.
  * Botões dedicados para **Teste Fácil** (`2d20` menor), **Teste Difícil** (`2d20` maior) e **Reação / Moral** (`2d6`).
  * Destaque automático para **Críticos (20 Natural)** e **Falhas Críticas (1 Natural)**, além de histórico das últimas 15 rolagens.
* **🕯️ Rastreador de Masmorra & Luz:**
  * Contagem automática de **Turnos de Exploração (10 minutos)** e tempo total decorrido.
  * Barras visuais de duração para **Tocha (6 turnos / 1h)** e **Lanterna (24 turnos / 4h)** com alertas visuais quando estão prestes a apagar.
  * Alerta automático a cada **2 turnos** com botão rápido para rolagem de **Encontro Aleatório (`1d6`)**.
* **⚔️ Rastreador de Combate (3 Blocos OD2):**
  * Organização automática por ordem de resolução do OD2: **1º Herói Rápido**, **2º Monstro** e **3º Herói Lento** (com alternância rápida de bloco por clique).
  * Controle de **Pontos de Vida (PV)** com botões `-1` / `+1`, exibição de **CA**, contador de rodadas e alerta ao atingir `0 PV`.

### 📚 Compêndio Pesquisável (6 Abas na Coluna Direita)

* **🔍 Busca Global Instantânea & Legenda de Siglas:**
  * Barra de pesquisa superior que filtra simultaneamente todas as seções do escudo.
  * Faixa fixa com as principais siglas (`CA`, `PV`, `MV`, `JP`, `BA`, `DV`, moedas), tooltips interativos ao passar o mouse sobre qualquer sigla dourada e modal completo com as **28 siglas do sistema**.
* **⚔️ Regras Básicas:** Fluxo da rodada de combate, ataques corpo a corpo/distância, críticos, morte a 0 PV, Jogadas de Proteção (`JPD`, `JPC`, `JPS`), surpresa, portas e descanso.
* **🛡️ Todas as Classes & Especializações:** Resumo das 4 classes base (*Guerreiro, Clérigo, Ladrão, Mago*) e suas especializações (*Bárbaro, Paladino, Arqueiro, Anão Aventureiro, Cavaleiro, Druida, Acadêmico, Ranger, Bardo, Assassino, Ilusionista, Necromante, Elfo Aventureiro*), além da tabela de magias extras por atributo.
* **✨ Grimório Completo:** Catálogo filtrável por **Tradição** (*Arcana* / *Divina*), **Círculo** (`1º` ao `9º`) e nome, detalhando alcance, duração, JP e efeito completo.
* **🗡️ Armas & Armaduras:** Tabelas completas com dano, alcance, peso, preço em PO, bônus de CA, penalidades e propriedades.
* **📊 Tabelas do Mestre:** Dificuldade de testes, Tabela de Reação (`2d6`), Moral (`MO`), XP base por DV e tabela de evolução de níveis.
* **🐲 Monstros, Planilha de Encontros & Campanhas Salvas:**
  * **Bestiário Completo:** Mais de 140 criaturas com filtro por nome, conceito e habitat, permitindo enviar monstros direto para o combate ou para a planilha da sessão.
  * **Planilha de Encontros:** Cálculo automático de **XP dos monstros**, **Ouro estimado (PO)** (com opção de *Covil*), bônus manuais e divisão de **XP por personagem**.
  * **Histórico de Partidas:** Salve, carregue e exclua sessões completas (encontros, anotações, combate e turnos) no `localStorage` do navegador, com opção de **Backup em JSON**.

---

## 🚀 Como Executar o Projeto

Não há necessidade de instalar dependências, servidores ou ferramentas de build.

1. Clone este repositório ou baixe os arquivos:

   ```bash
   git clone https://github.com/seu-usuario/escudo-mestre-old-dragon-2.git
   ```
2. Acesse a pasta do projeto:

   ```bash
   cd escudo-mestre-old-dragon-2
   ```
3. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari) no computador, tablet ou celular.

---

## 📁 Estrutura de Arquivos

```text
├── index.html   # Estrutura semântica das ferramentas, abas de regras e modal de siglas
├── style.css    # Tema medieval escuro de alto contraste, tooltips CSS e responsividade
└── script.js    # Lógica do rolador, rastreadores, filtros, bestiário, grimório e persistência JSON
```

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** semântico e acessível
* **CSS3** (CSS Grid, Flexbox, variáveis CSS, tooltips puros e design responsivo para desktop e mobile)
* **JavaScript (ES6+)** puro (Vanilla JS) com persistência via `localStorage` e exportação de dados em JSON

---

## ⚖️ Aviso Legal

Este é um projeto independente feito de fã para fãs com o objetivo de facilitar a mestria em mesa. **Old Dragon 2ª Edição** é uma criação e propriedade intelectual da **Buró Brasil**.
