# 📊 Análise de Cancelamento de Clientes (Churn) com Python

Projeto de **Análise de Dados** desenvolvido em Python durante aulas da **Hashtag Programação** com foco em entender os **motivos de cancelamento de clientes (churn)** a partir de uma base de dados realista. O objetivo é identificar padrões, gerar insights de negócio e apoiar decisões estratégicas para retenção de clientes.

> Projeto desenvolvido com base nas aulas da Hashtag Programação. Implementação, análise exploratória e estruturação por **Caio Marques** para fins de estudo e portfólio.

---

## 🎯 Objetivo do Projeto

Responder à pergunta:

> **Por que os clientes estão cancelando o serviço?**

A partir dessa análise, o projeto busca:

* Identificar perfis de clientes com maior probabilidade de cancelamento
* Encontrar variáveis que mais influenciam o churn
* Gerar insights práticos para o time de negócio e marketing

---

## ⚙️ Solução Desenvolvida

O projeto segue um fluxo completo de **Análise Exploratória de Dados (EDA)**:

1. Importação da base de dados
2. Limpeza e tratamento de dados (valores nulos e inconsistentes)
3. Análise estatística inicial
4. Análise visual das variáveis mais relevantes
5. Interpretação dos padrões de cancelamento
6. Geração de conclusões orientadas a negócio

---

## 🧠 Principais Insights Extraídos

* Clientes com **contrato mensal** apresentam maior taxa de cancelamento
* **Atrasos no pagamento acima de 20 dias** aumentam significativamente o risco de churn
* Certos serviços adicionais reduzem a chance de cancelamento
* Existe correlação entre tipo de plano e tempo de permanência

---

## 📊 Técnicas Utilizadas

* Análise Exploratória de Dados (EDA)
* Agrupamentos por categoria
* Distribuições percentuais
* Visualização de dados com gráficos interativos

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.10+**
* **Pandas** — Manipulação e análise de dados
* **Plotly Express** — Visualização de dados
* **Jupyter Notebook** — Ambiente de desenvolvimento
* **NumPy** — Operações matemáticas

---

## 📂 Estrutura do Projeto

```bash
📁 analise-churn-clientes
 ├── inicial.ipynb
 ├── clientes.csv
 └── README.md
```

---

## ▶️ Como Executar o Projeto

### 1️⃣ Clone o repositório

```bash
git clone https://github.com/seu-usuario/analise-churn-clientes.git
cd analise-churn-clientes
```

### 2️⃣ Crie e ative o ambiente virtual

```bash
python -m venv venv

# Windows
venv\\Scripts\\activate

# Linux/Mac
source venv/bin/activate
```

### 3️⃣ Instale as dependências

```bash
pip install pandas numpy plotly jupyter
```

### 4️⃣ Execute o notebook

```bash
jupyter notebook
```

Abra o arquivo `inicial.ipynb` no navegador e execute as células em ordem.

---

## 🔄 Fluxo do Projeto

```text
Base de Dados
     ↓
Limpeza e Tratamento
     ↓
Análise Estatística
     ↓
Visualização de Dados
     ↓
Geração de Insights
     ↓
Conclusões de Negócio
```

---

## 🔮 Melhorias Futuras

* 🤖 Criar modelo de **Machine Learning para prever churn**
* 🌐 Transformar a análise em uma **API com FastAPI**
* 📊 Criar dashboard interativo com Streamlit ou Power BI
* 💾 Armazenar resultados em banco de dados
* 🐳 Containerizar o projeto com Docker

---

## ⭐ Considerações Finais

Este projeto conecta **dados com decisões de negócio**, mostrando como análises bem estruturadas podem impactar diretamente estratégias de retenção e crescimento. Ele serve como base para evoluir a solução em um sistema inteligente de previsão de churn em ambiente de produção.

Se esse projeto te ajudou ou inspirou, deixa uma ⭐ no repositório — isso fortalece muito meu portfólio! 🚀🔥
