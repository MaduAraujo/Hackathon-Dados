# Netflix Churn Analysis & Prediction

Este projeto explora e visualiza dados de usuários da Netflix para compreender o comportamento, preferências de assinatura e interesses de conteúdo. O objetivo principal é identificar clientes em risco, compreender os fatores que contribuem para o **churn** e desenvolver soluções estratégicas para mitigar essa evasão.

---

## Visão Geral da Base de Dados

O conjunto de dados contém **25.000 linhas** com informações demográficas e de consumo:

| Coluna | Descrição |
| --- | --- |
| `User_ID` | ID exclusivo do usuário |
| `Name` | Nome do usuário |
| `Age` | Idade (13 a 80 anos) |
| `Country` | País de origem |
| `Subscription_Type` | Tipo de plano (Básico, Padrão, Premium) |
| `Watch_Time_Hour` | Total de horas assistidas |
| `Favorite_Genre` | Gênero favorito |
| `Last_Login` | Data do último registro de login |

---

## Ferramentas Utilizadas

| Categoria | Ferramentas |
| --- | --- |
| **Linguagem** | `Python` |
| **Manipulação de Dados** | `Pandas`, `NumPy` |
| **Visualização** | `Matplotlib`, `Seaborn`, `Plotly` |
| **Banco de Dados** | `SQLAlchemy`, `SQLite3` |
| **Ambiente/Sistema** | `OS`, `Glob`, `IO`, `Google Colab` |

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

---

## Resumo e Principais Insights

A análise revelou padrões cruciais sobre por que os usuários abandonam a plataforma.

### Panorama de Churn e Retenção

* **Taxa de Churn Crítica:** **74,7%** dos usuários foram classificados em churn (inatividade > 90 dias).
* **Fidelidade (Tenure):** A mediana do tempo de permanência estimada é de **33 meses**.

> [!IMPORTANT]
> **O Mito do Engajamento:** Não existe diferença significativa no tempo de visualização entre ativos (**501,75h**) e usuários em churn (**500,04h**). Isso prova que alto consumo de conteúdo não garante, por si só, a retenção.

### Perfil e Comportamento

* **Público Alvo:** Média de idade de **46 anos**, abrangendo de adolescentes a idosos.
* **Preferências:** O gênero **Terror** é o favorito absoluto na base global.
* **Planos em Alerta:** O plano **Premium** é o mais popular, mas possui a maior taxa de evasão (**75,29%**).

#### Média de Visualização por Plano

| Tipo de Assinatura | Média de Horas Assistidas |
| --- | --- |
| **Básico** | 502,99h |
| **Premium** | 501,40h |
| **Padrão** | 496,94h |

### Impacto Geográfico e Financeiro

* **Liderança:** O **Reino Unido (UK)** é o mercado mais ativo e com maior número de usuários.
* **Risco Financeiro:** UK, México e Brasil concentram o maior volume de receita em risco devido à alta densidade de usuários ativos em iminência de churn.

---

## Conclusão Estratégica

A análise sugere que a estratégia de retenção deve evoluir de uma visão puramente focada em "tempo de tela" para uma abordagem de **segmentação de valor**:

1. **Revisão do Plano Premium:** Investigar por que o plano mais caro tem a maior evasão.
2. **Campanhas Geolocalizadas:** Foco agressivo em retenção nos mercados do Reino Unido, Brasil e México.
3. **Modelo Preditivo:** Utilizar o classificador desenvolvido para disparar ações de marketing (cupons/conteúdo exclusivo) antes que o usuário atinja os 90 dias de inatividade.

---

> *Projeto desenvolvido como parte da trilha de Dados - Ada Tech*