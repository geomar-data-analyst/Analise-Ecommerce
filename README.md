# Ecommerce-Analysis
# 🛒 Ecommerce Project - Data Analysis

This project aims to explore and analyze transaction data from an e-commerce platform, using the `ecommerce.csv` dataset. Through exploratory analysis, visualization, and statistical techniques, we seek to understand customer behavior, sales performance, and logistics efficiency.

---

## 📁 Dataset Structure

The `ecommerce.csv` file contains records of purchases made by customers. Each row represents a transaction with the following fields:

| Column | Data Type | Description |
|---------------------|----------------|--------------------------------------------------------------------------|
| `Transaction_ID` | Numeric | Unique transaction identifier. |
| `Purchase_Date` | Temporal | Date and time of purchase. |
| `Customer_ID` | Categorical | Customer identifier. |
| `Product_Category` | Categorical | Category of the purchased product (e.g., "Electronics", "Fashion", "Food"). |
| `Total_Value` | Numeric | Total purchase amount in Brazilian Reais (R$). |
| `Payment_Method` | Categorical | Payment method used (e.g., "Credit Card", "Pix", "Boleto"). |
| `Delivery_Status` | Categorical | Delivery status (e.g., "Delivered", "Canceled", "In Transit"). |
| `Product_Rating` | Numeric | Product rating (scale of 1 to 5). |
| `City` | Categorical | Delivery destination city. |
| `Discount_Applied` | Boolean | Indicates whether a discount was applied to the purchase. |

---

## 📊 Analyses Performed

- **Sales by product category**
- **Total revenue and average ticket**
- **Average ratings by category**
- **Most used payment methods**
- **Delivery status and cancellation rate**
- **Impact of discounts on sales**
- **Geographic distribution of deliveries**

---

## 🧰 Technologies Used

- Python 3.x
- Pandas
- Matplotlib / Seaborn
- Jupyter Notebook
- Locale (for currency formatting)

---






# Analise-Ecommerce
# 🛒 Projeto E-commerce - Análise de Dados

Este projeto tem como objetivo explorar e analisar dados de transações de uma plataforma de e-commerce, utilizando o dataset `ecommerce.csv`. Através de técnicas de análise exploratória, visualização e estatística, buscamos entender o comportamento dos clientes, desempenho de vendas e eficiência logística.

---

## 📁 Estrutura do Dataset

O arquivo `ecommerce.csv` contém registros de compras realizadas por clientes. Cada linha representa uma transação com os seguintes campos:

| Coluna              | Tipo de Dado   | Descrição                                                                 |
|---------------------|----------------|---------------------------------------------------------------------------|
| `ID_Transacao`      | Numérico       | Identificador único da transação.                                         |
| `Data_Compra`       | Temporal       | Data e hora da compra.                                                    |
| `ID_Cliente`        | Categórico     | Identificador do cliente.                                                 |
| `Categoria_Produto` | Categórico     | Categoria do produto comprado (ex: "Eletrônicos", "Moda", "Alimentos").   |
| `Valor_Total`       | Numérico       | Valor total da compra em Reais (R$).                                      |
| `Método_Pagamento`  | Categórico     | Método de pagamento utilizado (ex: "Cartão de Crédito", "Pix", "Boleto"). |
| `Status_Entrega`    | Categórico     | Status da entrega (ex: "Entregue", "Cancelado", "Em Trânsito").           |
| `Avaliacao_Produto` | Numérico       | Avaliação do produto (escala de 1 a 5).                                   |
| `Cidade`            | Categórico     | Cidade de destino da entrega.                                             |
| `Desconto_Aplicado` | Booleano       | Indica se houve desconto na compra.                                       |

---

## 📊 Análises Realizadas

- **Vendas por categoria de produto**
- **Faturamento total e ticket médio**
- **Avaliações médias por categoria**
- **Métodos de pagamento mais utilizados**
- **Status de entrega e taxa de cancelamento**
- **Impacto de descontos nas vendas**
- **Distribuição geográfica das entregas**

---

## 🧰 Tecnologias Utilizadas

- Python 3.x
- Pandas
- Matplotlib / Seaborn
- Jupyter Notebook
- Locale (para formatação monetária)

---

