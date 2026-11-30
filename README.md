# 🏢 SmartOccupy: Pipeline Preditivo de Eficiência Energética na Indústria 4.0

## 🎓 Informações Acadêmicas
*   **Aluno:** Isaac Trenard
*   **Instituição:** Programa SCTEC (em parceria com o SENAI)
*   **Curso:** Integração de IA com Dados
*   **Projeto:** Desafio Final de Módulo - Construção de Pipeline de Machine Learning

## 📌 Sobre o Projeto
Este projeto foi desenvolvido como parte do meu portfólio de Ciência de Dados. O objetivo principal é construir um **Pipeline Preditivo ponta a ponta** capaz de prever, em tempo real, se salas técnicas e escritórios operacionais estão ocupados ou vazios.

## 🎯 O Problema que Resolvemos
Em um complexo industrial equipado com sensores ambientais IoT, o desperdício de energia com sistemas de ar-condicionado (HVAC) e iluminação em salas vazias é altíssimo. 
O algoritmo desenvolvido analisa os dados dos sensores (Temperatura, Umidade, Luminosidade e CO2) para prever a variável alvo `Occupancy` (0 = Desocupado, 1 = Ocupado). Com essa previsão confiável, o sistema permite **automatizar o desligamento inteligente** desses equipamentos, gerando uma enorme economia energética sem comprometer o conforto dos usuários.

## 🛠️ Tecnologias e Técnicas Utilizadas
O projeto foi construído inteiramente em **Python**, utilizando as seguintes ferramentas:
*   **Manipulação e Limpeza de Dados:** `Pandas`, `Numpy`.
*   **Análise Exploratória (EDA) e Visualização:** `Matplotlib`, `Seaborn`.
*   **Machine Learning e Métricas:** `Scikit-Learn`.

### Pipeline de Ciência de Dados Aplicado:
1.  **EDA (Análise Exploratória):** Identificação de padrões temporais, histogramas de distribuição, heatmap de correlação de Pearson e análise de proporção da variável alvo (aprox. 77% desocupado / 23% ocupado).
2.  **Data Prep e Limpeza:** Verificação de dados ausentes e tratamento de outliers (que foram mantidos intencionalmente, pois representam picos reais de ocupação e não erros de medição).
3.  **Feature Engineering:** Criação da variável `Preditoria` (Razão CO2 / Luz), cruzando o sinal biológico (respiração humana) com o sinal físico (iluminação).
4.  **Split Estratificado:** Divisão 80/20 para treino e teste, utilizando `stratify=y` para evitar o viés de classe.
5.  **Escalonamento (Prevenção de Data Leakage):** Uso do `StandardScaler` (fit apenas no treino e transform no teste) para o modelo KNN.
6.  **Modelagem e Combate ao Overfitting:** Treinamento e comparação de dois modelos clássicos:
    *   **Árvore de Decisão:** Testada com diferentes profundidades (`max_depth`).
    *   **K-Nearest Neighbors (KNN):** Testado com diferentes números de vizinhos (`K`).
7.  **Avaliação Final:** Escolha do modelo campeão baseado na acurácia no conjunto de teste.

## 📈 Resultados Obtidos
Ambos os modelos apresentaram excelente desempenho (acima de 98%). No entanto, a Árvore de Decisão sofreu com *overfitting* quando não limitada (atingiu 100% no treino, mas estagnou no teste). 
O **KNN (com K=9)** demonstrou maior estabilidade e resistência ao *overfitting*, alcançando uma **acurácia final de 99.15%** no conjunto de teste. Portanto, foi o modelo escolhido para o sistema de automação, garantindo alta precisão para a tomada de decisão energética.

## 🚀 Como Executar o Projeto
Para rodar este projeto na sua máquina, siga os passos abaixo:

Clone este repositório:

   git clone https://github.com/isaaclicCode/Projeto_de_Machine_Learning_Isaac_Trenard.git

   Crie um ambiente virtual (opcional, mas recomendado) e ative-o.

Instale as dependências listadas no arquivo requirements.txt:

pip install -r requirements.txt
Navegue até a pasta notebooks e abra o Jupyter Notebook:

jupyter notebook
Abra o arquivo EDA.ipynb e execute as células de cima para baixo.

🔮 Melhorias Futuras
Testar algoritmos mais robustos baseados em árvores, como Random Forest ou XGBoost, para comparar com o KNN.

Implementar o modelo em uma API (usando FastAPI ou Flask) para conectar diretamente aos sensores IoT em tempo real.

Criar um dashboard (Streamlit ou Power BI) para monitoramento do consumo energético e ocupação do prédio.

Dataset utilizado: Occupancy Detection Dataset (UCI Machine Learning Repository) 
Link: https://archive.ics.uci.edu/dataset/357/occupancy+detection
