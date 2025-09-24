
🚢 Análise do Dataset Titanic

Este projeto realiza uma análise exploratória do famoso dataset **Titanic**, muito usado em estudos de **Data Science e Machine Learning**.  
O objetivo é entender os dados, tratar valores ausentes e visualizar informações importantes sobre os passageiros.

---

## 📂 Estrutura do Projeto

- `AnaliseDataSetTitanic.ipynb` → Notebook Jupyter com toda a análise.
- `train.csv` → Dataset utilizado na análise (obtido do Kaggle).

---

## 🛠️ Bibliotecas Utilizadas

- **pandas** → manipulação e análise de dados  
- **matplotlib** → criação de gráficos  
- **seaborn** → visualizações mais elaboradas  

---

## 📊 Etapas da Análise

1. **Carregamento do dataset**
   - Leitura do arquivo `train.csv` usando `pandas`.

2. **Exploração inicial**
   - Visualização das primeiras linhas (`head()`).
   - Estrutura do dataframe (`info()`).

3. **Tratamento de dados ausentes**
   - Preenchimento da coluna `Age` com a **mediana**.
   - Análise de colunas com valores nulos.

4. **Visualização de dados**
   - Gráficos exploratórios para entender melhor as variáveis.

---

## ▶️ Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/mnuuu/AnaliseDatasetTitanic.git
   cd AnaliseDatasetTitanic
````

2. Instale as dependências (recomenda-se usar um ambiente virtual):

   ```bash
   pip install pandas matplotlib seaborn
   ```

3. Abra o notebook no Jupyter ou Google Colab:

   ```bash
   jupyter notebook AnaliseDataSetTitanic.ipynb
   ```

---

## 📈 Resultados Esperados

* Entendimento das principais características do dataset Titanic.
* Identificação e tratamento de valores ausentes.
* Criação de gráficos para insights iniciais.

---

## 📌 Fonte do Dataset

O dataset Titanic pode ser baixado diretamente do [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic).

````

