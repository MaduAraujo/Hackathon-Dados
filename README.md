# Análise e Predição de Churn para Serviços de Streaming

Este projeto explora e visualiza dados de usuários da Netflix para compreender o comportamento do usuário, preferências de assinatura e interesses de conteúdo. O objetivo é identificar clientes em risco, compreender os fatores que contribuem para o churn e desenvolver solução para mitigar essa evasão.

## Visão geral da base de dados

O conjunto de dados contém as seguintes 8 colunas e 25.000 linhas:


| Nome da coluna      | Descrição                                    |
|---------------------|----------------------------------------------|
| `User_ID	`         | ID de usuário exclusivo                      |
| `Name`              | Nome do usuário                              |
| `Age`               | Idade do usuário                             |
| `Country`           | País do usuário                              |
| `Subscription_Type` | Tipo de assinatura                           |
| `Watch_Time_Hour`   | Total de horas assistidas                    |
| `Favorite_Genre`    | Gênero de conteúdo favorito do usuário       |
| `Last_Login`        | Último registro de login                     |

---

## Técnicas Utilizadas

- Pré-Processamento de Dados
- Análise Exploratória (EDA)
- Modelagem de Machine Learning
- Simulações Estratégicas

---

## Ferramentas Utilizadas

| Categoria | Bibliotecas |
| --- | --- |
| **Manipulação** | `Pandas`, `NumPy` |
| **Visualização** | `Matplotlib`, `Seaborn`, `Plotly` |
| **Banco de Dados** | `SQLAlchemy` / `SQLite3` |
| **Sistema/Arquivos** | `OS`, `Glob`, `IO`, `Google.colab` |

### Machine Learning (Classificação)

O pipeline de modelos foi construído com foco em **dados desbalanceados** e validação robusta.

#### Pré-processamento e Tratamento

* **Transformação:** `LabelEncoder` (codificação de variáveis categóricas).
* **Normalização:** `StandardScaler` (padronização de escalas).
* **Equilíbrio de Classes:** `SMOTE` (Synthetic Minority Over-sampling Technique) para lidar com datasets desbalanceados.

#### Validação 

* **Estratégias:** `train_test_split` e `StratifiedKFold` (garantia de proporção entre as classes).
* **Métricas de Performance:** `cross_val_score`, `F1-Score`, `Precision`, `Recall` e `ROC AUC`.

#### Algoritmos Utilizados

* **Lineares:** `Logistic Regression`.
* **Ensemble (Árvores):** `Random Forest Classifier`.
* **Boosting:** `Gradient Boosting Classifier`.

### Avaliação de Resultados

Para medir a eficácia dos modelos, foram geradas:

* **Matriz de Confusão:** Visualização de falsos positivos e negativos.
* **Curva ROC:** Análise da taxa de verdadeiros positivos vs. falsos positivos.
* **Classification Report:** Resumo detalhado das métricas de classificação.

## Resumo e Principais Insights

Este projeto analisou o comportamento de uma base de dados de usuários da Netflix para entender os fatores que levam à evasão (**churn**). Abaixo, os pontos mais relevantes extraídos da análise:

### Panorama de Churn e Retenção

* **Taxa de Churn Crítica:** **74,7%** dos usuários foram classificados em churn (critério de inatividade > 90 dias).
* **Fidelidade (Tenure):** A mediana do tempo de permanência estimada é de **33 meses**.
* **O Mito do Engajamento:** > **Insight:** Não existe diferença significativa no tempo de visualização entre ativos (**501,75h**) e em churn (**500,04h**). Isso prova que alto consumo de conteúdo não garante a retenção.

### Perfil e Comportamento

* **Público Alvo:** Abrange idades de **13 a 80 anos**, com média de **46 anos**.
* **Preferências:** O gênero **Terror** é o favorito absoluto na base. Usuários das categorias *Senior* e *Master* concentram-se em Documentários, Terror e Drama.
* **Assinaturas:** O plano **Premium** é o mais popular, porém é o que apresenta a maior taxa de evasão (**75,29%**).

#### Média de Visualização por Plano

| Tipo de Assinatura | Média de Horas Assistidas |
| --- | --- |
| **Básica** | 502,99h |
| **Premium** | 501,40h |
| **Padrão** | 496,94h |

### Impacto Geográfico e Financeiro

* **Liderança de Mercado:** O **Reino Unido (UK)** possui o maior número de usuários e é o país mais ativo no dataset.
* **Receita em Risco:** UK, México e Brasil são os mercados com maior potencial de perda financeira baseada no volume de usuários ativos em risco.

---

### Conclusão Estratégica

A análise sugere que a estratégia de retenção não deve focar apenas em "tempo de tela", mas sim em segmentação por tipo de plano (especialmente o Premium) e em campanhas geolocalizadas para os mercados líderes.