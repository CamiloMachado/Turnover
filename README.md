# Análise de Rotatividade de Funcionários (Turnover) com Árvore de Decisão

Projeto de análise exploratória de dados (AED), avaliação de *Information Value* (IV) e classificação preditiva em Python para identificar fatores associados à saída de colaboradores a partir da base `base_rh.csv`.

## Contexto e Objetivo
A rotatividade voluntária gera custos de contratação, treinamento e perda de produtividade. Este projeto investiga os padrões de saída nas variáveis de RH e treina um modelo interpretável de **Árvore de Decisão** (`DecisionTreeClassifier`) para apoiar diagnósticos de retenção.

## Estrutura do Repositório
* Notebook principal de análise e modelagem em Python (`18-Decision_Tree.ipynb`)
* Módulo auxiliar `aed.py` (para cálculo de *Information Value* e análise bivariada)
* Base de dados `base_rh.csv`

## Estrutura da Análise
1. **Exploração de Dados e Agrupamentos:** Inspeção geral (`info()`, `describe()`), contagem da variável `Funcionario_Deixou_Empresa`, agrupamentos por variáveis como formação, horas extras, equilíbrio de vida, estado civil e frequência de viagens, além de gráficos exploratórios.
2. **Information Value (IV) e Análise Bivariada:** Cálculo do IV para priorizar variáveis preditivas e análise bivariada (incluindo *odds*) para variáveis como `Tempo_de_empresa`.
3. **Preparação e Separação dos Dados:** Definição da variável alvo binária (`Target`: `1` para saída e `0` para permanência), transformação categórica com `pd.get_dummies()`, exclusão das colunas originais da variável alvo nas features e divisão treino/teste (`80/20`, `random_state=42`).
4. **Modelagem e Avaliação:** Treinamento de um `DecisionTreeClassifier` (`max_depth=3`, `random_state=42`), visualização gráfica da árvore e avaliação no conjunto de teste com `accuracy_score` e `classification_report`.

## Principais Achados
* As variáveis com maior *Information Value* destacadas na análise foram `Faz_hora_extras` (`0.40`), `Tempo_de_empresa` (`0.34`) e `Idade` (`0.31`), apontando maior incidência de saída associada a horas extras, estado civil solteiro e faixas etárias mais jovens (como idade até 34 anos).
* Gráficos com muitas combinações simultâneas de categorias tornam-se pouco legíveis visualmente, sendo mais adequados para painéis interativos (como Power BI) ou tabelas resumidas.

## Resultados (Conjunto de Teste — 294 registos)
* **Acurácia:** `0.864` (86,4%)
* **Classe `0` — Não saíram da empresa (`support = 255`):** Precision `0.88` | Recall `0.97` | F1-score `0.93`
* **Classe `1` — Saíram da empresa (`support = 39`):** Precision `0.46` | Recall `0.15` | F1-score `0.23`
* **Médias:** Macro avg F1 `0.58` | Weighted avg F1 `0.83`

### Análise Crítica
A base de teste apresenta desequilíbrio entre as classes (`255` casos de permanência vs. `39` casos de saída). Como resultado, o modelo apresenta forte desempenho na identificação de quem permanece, mas *recall* reduzido (`0.15`) na detecção de saídas — um ponto essencial para melhorar com mais dados da classe minoritária, ajuste de limiar/pesos e avaliação de *recall*/*F1* em cenários de retenção de talento.

## Tecnologias Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** `pandas`, `numpy`
* **Visualização:** `matplotlib`, `seaborn`
* **Estatística e Modelagem:** `statsmodels`, `scikit-learn` (`DecisionTreeClassifier`, `train_test_split`, `accuracy_score`, `classification_report`)
* **Análise de IV:** `aed`

## Limitações e Próximos Passos
* Ampliar a quantidade de registos de colaboradores que deixaram a empresa (ou aplicar abordagens adequadas para desequilíbrio de classes sem alterar artificialmente os valores observados) e avaliar a matriz de confusão.
* Testar diferentes profundidades (`max_depth`) e incluído um `requirements.txt` para facilitar a reprodutibilidade do projeto.
