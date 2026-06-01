# Módulo 37 — Regressão Logística II

**Aluna:** Alessandra Vaz Cardoso  
**Curso:** Profissão: Cientista de Dados — EBAC  
**Data de entrega:** 01/06/2026  

---

## 📋 Sobre o Exercício

Este exercício aborda a construção de um **modelo de credit scoring** para cartão de crédito utilizando **Regressão Logística**, com um desenho amostral de **15 safras** e janela de performance de **12 meses**.

---

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| `M37_Exercicio_02_AlessandraVazCardoso.ipynb` | Notebook principal com toda a resolução |
| `credit_scoring.ftr` | Base de dados em formato Feather |
| `README.md` | Este arquivo de descrição |

---

## 🔍 Etapas desenvolvidas no notebook

1. **Carregamento dos dados** — leitura do arquivo `credit_scoring.ftr`
2. **Amostragem** — separação das 3 últimas safras como base OOT (*out of time*)
3. **Análise descritiva univariada** — estatísticas e visualizações por variável
4. **Análise descritiva bivariada** — relação de cada preditora com a variável-alvo `mau`
5. **Pré-processamento** — tratamento de missings, outliers, categorias escassas e zeros estruturais
6. **Modelagem** — Regressão Logística com pipeline de padronização
7. **Avaliação** — Acurácia, KS, Gini e AUC-ROC nas bases de desenvolvimento e OOT

---

## 🛠️ Como executar

### No Google Colab:
1. Faça upload dos arquivos `M37_Exercicio_02_AlessandraVazCardoso.ipynb` e `credit_scoring.ftr`
2. Execute as células em ordem

### Dependências:
```
pandas
numpy
matplotlib
seaborn
scikit-learn
```
