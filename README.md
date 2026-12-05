# 🐄 BoviTech

Dashboard web que transforma as respostas de uma pesquisa acadêmica sobre criação de bovinos em gráficos, filtros e análises estatísticas.

Site no ar: [luisrenaato.github.io/BoviTech](https://luisrenaato.github.io/BoviTech/)

![JavaScript](https://img.shields.io/badge/JavaScript--F7DF1E?style=flat&logo=javascript&logoColor=black) ![Chart.js](https://img.shields.io/badge/Chart.js--FF6384?style=flat&logo=chartdotjs&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google Sheets-fonte de dados-34A853?style=flat&logo=googlesheets&logoColor=white) ![site](https://img.shields.io/badge/site-no_ar-brightgreen?style=flat)

<img src="docs/bovitech-cabecalho.png" alt="BoviTech: o boizinho e o nome do projeto" width="360">

_A marca do BoviTech: o boizinho e o nome do projeto, nas cores originais do site._

<img src="https://raw.githubusercontent.com/luisrenaato/BoviTech/main/favicon.svg" alt="Logotipo do BoviTech" width="120">

_Logotipo do BoviTech._

## 📋 Sobre

O BoviTech é o painel de dados de uma pesquisa acadêmica sobre criação de bovinos, reunindo informações sobre rebanho, alimentação, saúde, manejo, ambiente e desempenho dos animais.

As respostas são coletadas por formulário e ficam em uma planilha do Google Sheets. O dashboard lê essa planilha (publicada como CSV) e apresenta os dados em páginas temáticas, com gráficos interativos e um laboratório estatístico — sem servidor e sem banco de dados: tudo roda no navegador.

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| Leitura da planilha | Busca as respostas do Google Sheets como CSV ao abrir e no botão "Atualizar dados" |
| Páginas temáticas | Visão geral, Rebanho, Alimentação, Saúde & manejo, Ambiente e Estatística |
| Filtros globais | Filtro por qualquer coluna da planilha e por valor, aplicado a todos os gráficos |
| Gráficos interativos | Cada gráfico pode alternar entre barras, setores, pontos, linhas e ogiva |
| Laboratório estatístico | Estatística descritiva da variável numérica escolhida, com histograma, boxplot e tabela de frequência |
| Tema claro e escuro | Alternância de tema salva no navegador |
| Status de conexão | Indicador de carregamento e de atualização dos dados na barra lateral |


---

## 📊 As páginas

| Página | Conteúdo |
|---|---|
| Visão geral | Resumo dos dados da pesquisa |
| Rebanho | Composição e características dos animais |
| Alimentação | Alimentação, água, suplementação e custos |
| Saúde & manejo | Saúde, vacinação, acompanhamento e manejo |
| Ambiente | Ambiente, temperatura, água, pastagem e sombra |
| Estatística | Laboratório estatístico: medidas calculadas sobre os dados da planilha |


---

## 🗂️ Estrutura do repositório

| Caminho | O que é |
|---|---|
| `index.html` | Página única do dashboard: barra lateral de navegação, filtros e as seis páginas |
| `app.js` | Toda a lógica: leitura do CSV, filtros, gráficos, temas e o laboratório estatístico |
| `style.css` | Estilos do painel, dos gráficos e dos temas claro e escuro |
| `favicon.svg` / `favicon.ico` | Ícone do site (a marca da vaca, também usada no cabeçalho) |
| `README.md` | Este arquivo |


---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 e CSS3 | Estrutura e estilos do painel |
| JavaScript (puro) | Leitura dos dados, filtros, estatísticas e controle dos gráficos |
| Chart.js | Gráficos interativos |
| chartjs-plugin-datalabels | Rótulos de valores nos gráficos |
| Google Sheets | Fonte dos dados, lida como CSV publicado |
| Google Fonts | Fonte Montserrat |


---

## 🚀 Como executar

1. Clone o repositório.
2. Abra o `index.html` no navegador (ou rode com o Live Server do VS Code).
3. É preciso estar conectado à internet: os dados vêm da planilha publicada e as bibliotecas de gráficos vêm de CDN.

Para apontar o dashboard para outra planilha, basta trocar o identificador e o nome da aba nas constantes no início do `app.js`.


---

![Painel do BoviTech aberto na visão geral](docs/bovitech-layout.png)

_O painel do BoviTech: a barra lateral com a marca e as páginas da pesquisa, e os cartões da visão geral calculados a partir das respostas da planilha._


---

## 👥 Autoria

Projeto acadêmico desenvolvido por Luis Renato, com colaboração de Luis Gustavo.


---

## 📌 Status

Publicado no GitHub Pages e em uso para a análise dos dados da pesquisa.
