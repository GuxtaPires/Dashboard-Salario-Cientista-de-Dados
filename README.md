# 📊 Dashboard de Salários — Área de Dados | Python & Streamlit

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analytics-3776AB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Plotly-Visualização-3F4F75?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Projeto-Portfólio-blue?style=for-the-badge" />
</p>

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

## 🛠️ Tecnologias e ferramentas

| Tecnologia | Aplicação |
| :--- | :--- |
| **Python** | Linguagem principal para processamento e lógica da aplicação. |
| **Streamlit** | Framework utilizado para construção e deploy da interface web interativa. |
| **Pandas** | Manipulação, filtragem e agregação da base de dados salariais. |
| **Plotly Express** | Criação de gráficos dinâmicos, histogramas, proporções e mapa coroplético. |

---

## 📊 Estrutura da solução

A aplicação organiza a análise em quatro blocos principais:

### 1. Filtros Interativos (Barra Lateral)
Segmentação dinâmica dos dados por **ano**, **nível de senioridade**, **tipo de contrato** e **porte da empresa**.

### 2. Indicadores Gerais (KPIs)
Cartões de resumo exibindo o **salário médio**, **salário máximo**, **cargo mais frequente** e o **total de registros** filtrados.

### 3. Gráficos Dinâmicos
- **Top Cargos por Salário:** ranking comparativo das remunerações médias por função.
- **Distribuição Salarial:** análise da concentração e dispersão das faixas salariais.
- **Modelo de Trabalho:** proporção entre regimes presencial, híbrido e remoto.
- **Mapa Global de Salários:** distribuição geográfica da remuneração por país.

### 4. Tabela Detalhada
Exibição tabular completa dos registros filtrados para consulta granular.

```text
Dashboard-Salario-Cientista-de-Dados/
├── app.py              # Código principal da aplicação Streamlit
├── requirements.txt    # Dependências do projeto (opcional)
└── README.md           # Documentação do repositório
```

---

## 🔄 Processo de desenvolvimento e execução

### Execução Local

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/GuxtaPires/Dashboard-Salario-Cientista-de-Dados.git](https://github.com/GuxtaPires/Dashboard-Salario-Cientista-de-Dados.git)
   ```
2. **Acessar o diretório do projeto:**
   ```bash
   cd Dashboard-Salario-Cientista-de-Dados
   ```
3. **Instalar as dependências:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Caso não utilize o `requirements.txt`, instale diretamente via `pip install streamlit pandas plotly`)*
4. **Executar a aplicação:**
   ```bash
   streamlit run app.py
   ```

---

## 📌 Status do projeto

<code>🟢 Projeto concluído e publicado</code>

Dashboard finalizado e implantado no **Streamlit Community Cloud**, desenvolvido originalmente durante a Imersão Dados da Alura e estruturado para portfólio.

---

## 👨‍💻 Autor

**Gustavo da Silva Pires**  
[LinkedIn](https://www.linkedin.com/in/gustavodasilvapires/) | [GitHub](https://github.com/GuxtaPires)

Projeto desenvolvido para portfólio com foco em **Data Analytics, Python e Visualização de Dados**.
