 Wine Quality — Regressão, Classificação e Otimização com PyCaret & Scikit-Learn

Projeto desenvolvido para aplicar técnicas de Análise Exploratória de Dados (EDA), regressão, classificação, validação, tuning de modelos e interpretação estatística utilizando Python e bibliotecas como pandas, statsmodels, scikit-learn e pycaret.

O dataset utilizado é o clássico Wine Quality (UCI Machine Learning Repository), contendo informações físico-químicas de vinhos tintos e brancos, com a variável alvo quality, avaliada por especialistas.

 Objetivos do Projeto

Este projeto atende integralmente às exigências acadêmicas:

1. Análise Exploratória de Dados (EDA)

Limpeza, detecção e tratamento de ausências

Estatísticas descritivas

Identificação de outliers

Testes estatísticos (t-test, correlação, etc.)

Visualizações (histogramas, boxplots, heatmaps)

2. Implementação de Modelos de IA
Regressão

Regressão Linear Simples

Regressão Linear Múltipla

Regressão Polinomial (Pipeline Scikit-Learn)

Classificação

Naive Bayes

Regressão Logística

3. Avaliação de Desempenho

Reg.: MAE, RMSE, R², diagnóstico de resíduos, normalidade, heterocedasticidade, VIF

Clf.: Accuracy, Precision, Recall, F1, AUC-ROC, Matriz de Confusão

4. Otimização

Validação cruzada

GridSearchCV / RandomizedSearchCV

Comparação resumida com PyCaret + tune_model

5. Entregas

Código organizado em Jupyter Notebook

README com instruções

requirements.txt

Dataset (ou link e script de download)

Licença e referência da fonte

 Estrutura do Repositório
.
├── data/
│   ├── winequality-red.csv
│   ├── winequality-white.csv
│   └── (ou script de download)
├── notebook/
│   └── wine_quality.ipynb
├── .env
├── requirements.txt
├── README.md
└── LICENSE

 Variáveis de Ambiente (.env)

Este projeto utiliza um arquivo .env para armazenar configurações, como:

DATA_DIR=./data
RANDOM_STATE=42


O .env não contém dados sensíveis — apenas configuração do ambiente.

Você deve criar o arquivo manualmente ou renomear um .env.example (se criado no repositório).

 Requisitos

Certifique-se de ter Python 3.10+ instalado.

O projeto usa o seguinte requirements.txt:

pandas>=1.5
numpy
matplotlib
seaborn
statsmodels
scikit-learn>=1.4
pycaret==3.3.2
joblib
jupyterlab
notebook
scipy
plotly
python-dotenv

 Como Executar o Projeto
1. Clone o repositório
git clone https://github.com/seu-usuario/seu-repo.git
cd seu-repo

2. Crie o ambiente virtual
python -m venv venv

3. Ative o ambiente
Windows
venv\Scripts\activate

Linux / Mac
source venv/bin/activate

4. Instale as dependências
pip install -r requirements.txt

5. Configure o .env

Crie o arquivo:

nano .env


Cole:

DATA_DIR=./data
RANDOM_STATE=42

 Otimização

Comparação de modelos com pycaret.classification.compare_models()

Ajuste de hiperparâmetros com tune_model

Validação cruzada automática

 Licença e Fonte dos Dados

Dataset:
UCI Machine Learning Repository – Wine Quality
https://archive.ics.uci.edu/ml/datasets/wine+quality

Licença:
Usado conforme política de pesquisa do UCI Repository.

