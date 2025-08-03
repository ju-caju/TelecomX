# 📊 Projeto Telecom X – Análise de Evasão de Clientes (Churn)

Este projeto tem como objetivo analisar o comportamento dos clientes da empresa **Telecom X**, identificando padrões que levam à **evasão (churn)**. Através da análise exploratória e visualizações de dados, buscamos fornecer **insights estratégicos** que ajudem a empresa a **reduzir o número de cancelamentos** e a reter clientes de forma mais eficiente.

---

## 🎯 Propósito da Análise

A **Telecom X** enfrenta um número crescente de cancelamentos de clientes, o que impacta diretamente sua receita e previsibilidade financeira. O objetivo deste projeto é:

- Identificar características e padrões de clientes que cancelam o serviço.
- Compreender o impacto de variáveis como tipo de contrato, forma de pagamento e tempo como cliente na decisão de churn.
- Preparar os dados para uso em **modelos preditivos futuros**.
- Apoiar decisões estratégicas que reduzam a taxa de evasão.

---

## 🗂️ Estrutura do Projeto

---

## 📈 Exemplos de Gráficos e Insights Obtidos

### 1. **Distribuição Geral de Churn**
![Exemplo - Churn Geral](img/churn_distribuicao.png)

> **26% dos clientes cancelaram o serviço.**

---

### 2. **Churn por Tipo de Contrato**
![Exemplo - Contrato](img/contrato_churn.png)

> Clientes com **contrato mensal** são os que mais cancelam. Contratos anuais e bienais têm churn muito menor.

---

### 3. **Tempo de Permanência (Tenure)**
![Exemplo - Tenure](img/tenure_churn.png)

> Clientes que saem costumam ter um **tempo de permanência menor**. Aqueles com menos de 12 meses têm risco muito maior de churn.

---

### 4. **Método de Pagamento e Evasão**
![Exemplo - Pagamento](img/pagamento_churn.png)

> Clientes que utilizam **cheque eletrônico** têm maior taxa de evasão, enquanto métodos automáticos como cartão e transferência retêm mais clientes.

---

## 📌 Insights Relevantes

- Contratos **mensais** são fortemente associados ao churn.
- **Tempo de permanência baixo** está ligado ao risco de saída.
- Clientes com **contas diárias mais altas** tendem a cancelar.
- Métodos de pagamento automáticos **reduzem a evasão**.

---

## 🛠️ Instruções para Executar o Notebook

### ✅ Pré-requisitos

- Python 3.8 ou superior
- Jupyter Notebook ou Google Colab
- Bibliotecas:
  - `pandas`
  - `matplotlib`
  - `seaborn`
  - `json`

### ✅ Etapas

1. Clone o repositório ou baixe os arquivos:
```bash
git clone https://github.com/ju-caju/TelecomX_Churn_Analysis.git
