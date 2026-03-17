# 🚢 Análise de Sobrevivência no Titanic | Modelagem Preditiva e Insights Estratégicos

## 📌 Resumo Executivo

Este projeto tem como objetivo identificar os principais fatores que influenciaram a sobrevivência dos passageiros do Titanic, utilizando técnicas de análise exploratória de dados e modelagem preditiva.

A análise demonstra que a sobrevivência não ocorreu de forma aleatória, sendo fortemente impactada por variáveis socioeconômicas e demográficas, como sexo, classe social e idade.

---

## 🎯 Problema de Negócio

Sob a perspectiva analítica, o objetivo central é responder:

> **Quais perfis de passageiros apresentaram maior probabilidade de sobrevivência?**

A compreensão desses padrões permite simular cenários de decisão e identificar variáveis críticas que influenciam resultados em situações de risco.

---

## 📊 Base de Dados

* Fonte: Kaggle (Titanic Dataset)
* Volume: 891 passageiros
* Principais variáveis:

  * Idade (Age)
  * Sexo (Sex)
  * Classe do passageiro (Pclass)
  * Tarifa paga (Fare)
  * Relações familiares (SibSp, Parch)

---

## 🔍 Metodologia

### 1. Preparação dos Dados

* Tratamento de valores ausentes (Age, Embarked)
* Conversão de variáveis categóricas
* Padronização dos dados para modelagem

### 2. Análise Exploratória (EDA)

* Distribuição de sobrevivência por sexo, classe e idade
* Análise da correlação entre tarifa e sobrevivência
* Avaliação do impacto de familiares a bordo

### 3. Engenharia de Variáveis

* Criação de variáveis derivadas (tamanho da família, faixas etárias)
* Codificação de variáveis categóricas

### 4. Modelagem Preditiva

* Algoritmo utilizado: **Random Forest**
* Divisão treino/teste: 80/20
* Métrica de avaliação: Acurácia

---

## 🤖 Performance do Modelo

* Modelo: Random Forest Classifier
* Acurácia: **~80%** (ajuste conforme seu resultado)

### Variáveis mais relevantes:

* Sexo (principal fator)
* Classe do passageiro (Pclass)
* Idade
* Tarifa (Fare)

---

## 📈 Principais Insights

### 1. Impacto do Sexo (Fator determinante)

* Passageiras do sexo feminino apresentaram maior taxa de sobrevivência
* Evidência de priorização no resgate ("mulheres e crianças primeiro")

### 2. Influência Socioeconômica (Classe)

* Passageiros da 1ª classe tiveram maior probabilidade de sobrevivência
* Indica desigualdade no acesso aos recursos de evacuação

### 3. Idade

* Crianças tiveram maior chance de sobrevivência
* Reforça priorização de grupos mais vulneráveis

### 4. Tarifa (Proxy de renda)

* Passageiros com maior tarifa apresentaram maior sobrevivência
* Relacionado à posição social e localização no navio

### 5. Estrutura Familiar

* Passageiros com pequenas famílias tiveram melhores resultados do que viajantes sozinhos

---

## 🧠 Conclusão Analítica

Os resultados indicam que a sobrevivência foi influenciada por fatores estruturais e decisões humanas, e não por aleatoriedade.

A análise reforça a importância de:

* Critérios de priorização em situações críticas
* Influência de fatores socioeconômicos em cenários de risco
* Tomada de decisão orientada por perfis e vulnerabilidade

---

## 🛠️ Tecnologias Utilizadas

* Python
* Pandas / NumPy
* Matplotlib / Seaborn
* Scikit-learn

---

## 📁 Estrutura do Projeto

```bash
titanic-analise/
│
├── data/
├── notebook/
├── images/
└── README.md
```

---

## 🚀 Como Executar

1. Clone o repositório
2. Instale as dependências:

```bash
pip install -r requirements.txt
```

3. Execute o notebook:

```bash
jupyter notebook
```

---

## 👨‍💼 Autor

**Gustavo Henrique Barbosa da Silva**
Análise de Dados | Compliance | Estratégia

---

## 🔗 Próximos Passos

* Otimização do modelo (tuning de hiperparâmetros)
* Feature engineering avançada (ex: títulos, cabine)
* Integração com dashboards (Power BI / Streamlit)
* Deploy do modelo preditivo
