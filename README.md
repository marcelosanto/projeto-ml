
Este código cria um aplicativo web simples usando **Streamlit** para prever o preço de uma pizza com base em seu diâmetro. Ele utiliza um modelo de **Regressão Linear** treinado com dados de um arquivo CSV.

### **Como Funciona**

1.  **Importação:** O código importa as bibliotecas necessárias:
    
    -   `streamlit` para criar a interface web.
    -   `pandas` para carregar e manipular os dados do arquivo `pizzas.csv`.
    -   `LinearRegression` da biblioteca `scikit-learn` para criar o modelo de machine learning.
2.  **Carregamento de Dados:** Ele lê o arquivo `pizzas.csv` e o carrega em um DataFrame do pandas.
    
3.  **Treinamento do Modelo:**
    
    -   Um modelo de **Regressão Linear** é criado. Este modelo tentará encontrar uma relação linear (uma linha reta) entre o diâmetro da pizza (`x`) e seu preço (`y`).
    -   O comando `modelo.fit(x, y)` treina o modelo usando os dados do DataFrame. O modelo "aprende" como o diâmetro influencia o preço com base nos exemplos do arquivo.
4.  **Interface do Usuário:**
    
    -   `st.title()`: Exibe o título principal na página da web.
    -   `st.divider()`: Adiciona uma linha horizontal para separar o título do conteúdo.
    -   `st.number_input()`: Cria um campo onde o usuário pode digitar o diâmetro da pizza que deseja consultar.
5.  **Previsão e Exibição:**
    
    -   O código verifica se um valor de `diametro` foi inserido.
    -   `modelo.predict([[diametro]])`: Usa o modelo treinado para prever o preço com base no diâmetro fornecido pelo usuário.
    -   `st.text()`: Exibe o resultado da previsão em uma frase formatada.
    -   `st.balloons()`: Mostra uma animação de balões na tela para celebrar a previsão bem-sucedida.
