<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=Dashboard%20de%20Sal%C3%A1rios&fontColor=ffffff&fontSize=42&fontAlignY=40&desc=Data%20Analytics%20%7C%20Python%20%7C%20Streamlit%20%7C%20Plotly&descAlignY=62&descSize=16" width="100%" alt="Dashboard de Salários"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data_Analytics-813dd1?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-Web_App-813dd1?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-Manipulação-813dd1?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Plotly-Visualização-813dd1?style=for-the-badge&logo=plotly&logoColor=white"/>
</p>

<p align="center">
  <b>Aplicação web interativa desenvolvida em Python com Streamlit para análise exploratória e visualização de dados salariais da área de Dados.</b>
</p>

---

## 📌 Sobre o projeto

O **Dashboard de Salários — Área de Dados** é uma aplicação web interativa desenvolvida em Python com Streamlit para análise exploratória da remuneração no mercado de dados.

A ferramenta permite investigar tendências salariais, comparar diferentes cargos e níveis de senioridade, avaliar formatos de contratação e visualizar a distribuição geográfica dos salários de forma dinâmica e intuitiva.

🌐 **Acesse a aplicação online:** [Visualizar Dashboard no Streamlit](https://dashboard-salario-cientista-de-dados.streamlit.app/)

---

## 🎯 Objetivos

- Aplicar conceitos de análise e visualização de dados utilizando Python e Pandas.
- Construir uma interface web interativa com Streamlit para exploração dinâmica de indicadores.
- Criar gráficos interativos com Plotly Express para facilitar a leitura de padrões salariais e distribuição geográfica.
- Disponibilizar filtros segmentados para análise personalizada por perfil profissional e porte de empresa.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Python** | Linguagem principal para processamento e lógica da aplicação |
| **Streamlit** | Framework utilizado para construção e deploy da interface web interativa |
| **Pandas** | Manipulação, filtragem e agregação da base de dados salariais |
| **Plotly Express** | Criação de gráficos dinâmicos, histogramas, proporções e mapa coroplético |

---

## 🏗️ Arquitetura e estrutura

A aplicação organiza a análise em quatro blocos principais, estruturados em um diretório enxuto:

- **Filtros Interativos (Barra Lateral):** Segmentação dinâmica dos dados por **ano**, **nível de senioridade**, **tipo de contrato** e **porte da empresa**.
- **Indicadores Gerais (KPIs):** Cartões de resumo exibindo o **salário médio**, **salário máximo**, **cargo mais frequente** e o **total de registros** filtrados.
- **Gráficos Dinâmicos:** Visualizações construídas com Plotly Express cobrindo **Top Cargos por Salário**, **Distribuição Salarial**, **Modelo de Trabalho** (presencial, híbrido e remoto) e **Mapa Global de Salários** por país.
- **Tabela Detalhada:** Exibição tabular completa dos registros filtrados para consulta granular.

<pre>
Dashboard-Salario-Cientista-de-Dados/
├── app.py              # Código principal da aplicação Streamlit
├── requirements.txt    # Dependências do projeto (opcional)
└── README.md           # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar o projeto localmente, é necessário ter:

- **Python 3.8** ou superior instalado.
- Gerenciador de pacotes **pip** atualizado.
- Editor de código, como Visual Studio Code (opcional).
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/Dashboard-Salario-Cientista-de-Dados.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd Dashboard-Salario-Cientista-de-Dados
</pre>

### 3. Instale as dependências

<pre>
pip install -r requirements.txt
</pre>

*(Caso não utilize o `requirements.txt`, instale diretamente via `pip install streamlit pandas plotly`)*

### 4. Execute a aplicação

<pre>
streamlit run app.py
</pre>

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos importantes para análise e visualização de dados com Python:

- Análise Exploratória de Dados (EDA) com Pandas.
- Manipulação, limpeza, filtragem e agregação de DataFrames.
- Criação de gráficos interativos e mapas geográficos com Plotly Express.
- Desenvolvimento de aplicações de dados e dashboards web com Streamlit.
- Estruturação de KPIs e filtros dinâmicos orientados à experiência do usuário.
- Deploy de aplicações analíticas na nuvem via Streamlit Community Cloud.

---

## 🔮 Possíveis evoluções

- Adição de filtros por moeda local e conversão automática para Real (BRL).
- Inclusão de análises comparativas de evolução salarial ano a ano (YoY).
- Implementação de download direto dos dados filtrados em formato CSV ou Excel.
- Criação de aba complementar com projeções salariais utilizando modelos preditivos simples.
- Adição de insights automáticos baseados nos filtros selecionados pelo usuário.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido durante a Imersão Dados da Alura e estruturado para portfólio com foco em Data Analytics e Visualização de Dados.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
