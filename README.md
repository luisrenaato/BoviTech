# 🐄 BoviTech

Dashboard web que transforma as respostas de uma pesquisa acadêmica sobre criação de bovinos em gráficos, filtros e análises estatísticas.

Site no ar: [luisrenaato.github.io/BoviTech](https://luisrenaato.github.io/BoviTech/)

<a href="https://developer.mozilla.org/pt-BR/docs/Web/HTML"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="30" alt="HTML5"></a> <a href="https://developer.mozilla.org/pt-BR/docs/Web/CSS"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="30" alt="CSS3"></a> <a href="https://developer.mozilla.org/pt-BR/docs/Web/JavaScript"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="30" alt="JavaScript"></a> <a href="https://www.chartjs.org/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/chartjs/chartjs-original.svg" width="30" alt="Chart.js"></a> <a href="https://www.google.com/sheets/about/"><img src="https://cdn.jsdelivr.net/npm/simple-icons@v13/icons/googlesheets.svg" width="30" alt="Google Sheets"></a>

<img src="docs/bovitech-cabecalho.png" alt="BoviTech: o boizinho e o nome do projeto" width="360">

_A marca do BoviTech: o boizinho e o nome do projeto, nas cores originais do site._

## 📋 Sobre

O BoviTech é o painel de dados de uma pesquisa acadêmica sobre criação de bovinos, reunindo informações sobre rebanho, alimentação, saúde, manejo, ambiente e desempenho dos animais.

De onde vêm os dados:

**Formulário → planilha do Google Sheets → este painel**

1. As respostas da pesquisa são coletadas por um formulário.
2. Elas ficam guardadas em uma planilha do Google Sheets.
3. Ao abrir, o painel lê a planilha publicada (em formato CSV) e monta as páginas temáticas, os gráficos interativos e o laboratório estatístico.

A planilha da pesquisa pode ser vista aqui: [Google Sheets — respostas da pesquisa](https://docs.google.com/spreadsheets/d/1IH9S__uyU11xFJYprjBrnsidPENbqzpfXx-cZ51QjhI/edit)

Tudo roda no navegador: não há servidor nem banco de dados por trás do painel.

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| Leitura da planilha | Lê as respostas do Google Sheets (em CSV) ao abrir a página e ao clicar em "Atualizar dados" |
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
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="18"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="18"> HTML5 e CSS3 | Estrutura e estilos do painel |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18"> JavaScript (puro) | Leitura dos dados, filtros, estatísticas e controle dos gráficos |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/chartjs/chartjs-original.svg" width="18"> Chart.js | Gráficos interativos |
| chartjs-plugin-datalabels | Rótulos de valores nos gráficos |
| <img src="https://cdn.jsdelivr.net/npm/simple-icons@v13/icons/googlesheets.svg" width="18"> Google Sheets | Fonte dos dados, lida como CSV publicado |
| Google Fonts | Fonte Montserrat |


---

## 🚀 Como executar

1. Clone o repositório.
2. Abra o `index.html` no navegador (ou rode com o Live Server do VS Code).
3. É preciso estar conectado à internet: os dados vêm da planilha publicada e as bibliotecas de gráficos vêm de CDN.

Para apontar o dashboard para outra planilha, basta trocar o identificador e o nome da aba nas constantes no início do `app.js`.


---

![O painel do BoviTech em funcionamento, com o gráfico mudando de tipo](docs/bovitech-graficos.gif)

_O BoviTech em funcionamento: o painel com os dados reais da pesquisa e o gráfico principal alternando entre barras, setores, pontos, linhas e ogiva._


---

## 👥 Autoria

Projeto acadêmico desenvolvido por Luis Renato, Thalita Oliveira e Luis Gustavo.


---

## 📌 Status

Publicado no GitHub Pages e em uso para a análise dos dados da pesquisa.


---

## ❓ Perguntas frequentes

**O tema escuro fica salvo?**
Sim. Ao trocar o tema, a escolha é gravada no navegador (`localStorage`, chave `bovitech-tema`) e reaplicada antes de a página desenhar, para não "piscar" o tema claro ao abrir. Limpar os dados do site no navegador apaga essa preferência.

**Como a aba do navegador identifica o painel?**
A página é `pt-BR`, com título "BoviTech — Dashboard do Rebanho" e favicon próprio (`favicon.svg`, com `favicon.ico` de reserva). Ainda não há `meta description` nem `theme-color`, então a prévia ao compartilhar o link usa só o título.

**E se a planilha falhar ao carregar ou atualizar?**
A leitura busca o CSV publicado sem cache (`cache: "no-store"`). Se a atualização falhar e já houver dados na tela, o painel mantém tudo visível e avisa "Falha ao atualizar — exibindo os dados anteriores"; se ainda não houver dado nenhum, mostra a tela de erro pedindo para verificar se a planilha está publicada para a Web. A coluna de e-mail da planilha é descartada antes de montar os dados, então ela não aparece no painel.

**O painel respeita quem prefere menos movimento?**
Sim. Com `prefers-reduced-motion: reduce` ativo no sistema, o CSS desliga a rolagem suave e as animações da dica de rolagem e do carregamento, e o JavaScript troca a rolagem suave do botão de descer por rolagem imediata (`behavior: "auto"`).
