# Análise Exploratória e Visualização de Dados com Python (NHANES 2015–2016)

Este repositório contém anotações práticas, comandos e visualizações desenvolvidos durante os estudos do curso **Understanding and Visualizing Data with Python** (Coursera), além de testes pessoais e métodos complementares para análise exploratória de dados (EDA).

Os códigos estão disponíveis tanto em formato de script Python (`.py`) quanto em Jupyter Notebook / Google Colab (`.ipynb`).

---

## Conteúdo do Repositório

- **`Alguns_Metodos_Python_e_Graficos_SNS_NHANES.ipynb`**: Notebook completo com explicações teóricas em Markdown, células de código e saídas gráficas geradas no Google Colab.
- **`alguns_metodos_python_e_graficos_sns_nhanes.py`**: Versão em script Python contendo todo o código estruturado.

---

## O que é abordado no projeto?

1. **Carregamento e Inspeção Inicial de Dados**
   - Leitura de datasets diretamente de URLs (`pandas.read_csv`).
   - Verificação de dimensões (`.shape`), nomes de colunas (`.columns`) e tipos de dados (`.dtypes`).
2. **Dicionário de Dados Automatizado (Web Scraping CDC)**
   - Script utilizando `requests` e `re` (Expressões Regulares) para consultar diretamente as páginas de *codebook* do CDC (NHANES 2015–2016) e extrair os significados oficiais das variáveis.
3. **Fatiamento e Manipulação de DataFrames**
   - Seleção por rótulos (`.loc`) e por índices posicionais (`.iloc`).
   - Funções de agregação (`.max()`, `.min()`, `.sum()`, `.mean()`) e filtragem condicional.
   - Tratamento e contagem de valores nulos (`pd.isnull()`, `pd.notnull()`).
   - Criação de cópias seguras (`.copy()`), renomeação de colunas/categorias (`.rename()`, `.replace()`) e remoção de variáveis (`.drop()`).
4. **Estatística e Visualização de Dados (`Seaborn`, `Matplotlib` e `SciPy`)**
   - **SciPy**: Cálculo de Função de Distribuição Acumulada (CDF) na distribuição normal padrão (`stats.norm.cdf`).
   - **Histogramas (`sns.histplot`)**: Análise de distribuição de frequências e boas práticas sobre o uso de curva de densidade (`kde=True/False`) para variáveis contínuas vs. categóricas.
   - **Gráficos de Dispersão (`sns.scatterplot`)**: Relação entre idade, IMC, etnia e escolaridade, com aplicação de filtros ("zoom") e posicionamento externo de legendas.
   - **Boxplots (`sns.boxplot`)**: Análise de quartis, outliers, mediana, estratificação por grupos (`hue`) e customização visual (`notch`, `flierprops`, linhas de referência).
   - **Grades Múltiplas (`sns.FacetGrid`)**: Subplots estratificados por nível educacional.

---

## Bases de Dados Utilizadas

- **NHANES (2015–2016)**: *National Health and Nutrition Examination Survey* (dados demográficos, consumo de álcool, tabagismo, pressão arterial e medidas corporais).
- **Cartwheel Dataset**: Conjunto de dados auxiliar utilizado para exemplos introdutórios de visualização.

---

## Tecnologias e Bibliotecas

- **Python 3**
- **Pandas** & **NumPy** (manipulação e estruturação de dados)
- **Matplotlib** & **Seaborn** (visualização de dados)
- **SciPy** (estatística e probabilidades)
- **Requests** & **Re** (extração automatizada de metadados do CDC)

---

## Como Executar

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
2. Instale as dependências necessárias:

pip install pandas numpy seaborn matplotlib scipy requests tabulate
Abra o arquivo .ipynb no Jupyter Notebook, VS Code ou Google Colab, ou execute o script .py diretamente no seu ambiente Python.

Referências

Curso: Understanding and Visualizing Data with Python — University of Michigan (Coursera): https://www.coursera.org/learn/understanding-visualization-data/

Documentação Oficial dos Dados: CDC / NHANES 2015-2016: https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2015
