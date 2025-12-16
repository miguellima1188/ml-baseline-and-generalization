# Jornada Machine Learning: Semana 1
## Baseline, Generalização e Primeiros Modelos

> **Foco:** Estabelecer uma régua de performance (Baseline) e entender a importância da separação de dados (Train/Test Split) para evitar auto-engano em modelagem preditiva.

---

### Objetivos de Aprendizado
- [x] Entender o conceito de **Baseline** (Hipótese Nula em ML).
- [x] Aplicar divisão de dados **Treino vs. Teste** para garantir generalização.
- [x] Identificar o **Paradoxo da Acurácia** em dados desbalanceados.
- [x] Comparar um classificador "bobo" (*Dummy*) contra um modelo linear (*Logistic Regression*).
- [x] Interpretar a **Matriz de Confusão** para tomada de decisão de negócio.

---

### Stack Tecnológico
* **Linguagem:** Python
* **Bibliotecas:** `scikit-learn`, `pandas`, `numpy`, `matplotlib`
* **Dados:** Sintéticos (`make_classification`), simulando um cenário de ruído e classes desbalanceadas (70/30).

---

### O Experimento

Criamos um cenário controlado para simular um problema de classificação binária (ex: Fraude/Não Fraude) onde a classe de interesse é minoritária.

#### 1. Configuração dos Dados
* **Total de Amostras:** 1000
* **Features:** 20 (apenas 2 informativas, simulando ruído real).
* **Proporção de Classes:** 70% Classe 0 (Majoritária) | 30% Classe 1 (Alvo).

#### 2. Metodologia
Utilizamos a estratégia de **Hold-out** (separação simples) com estratificação para manter a proporção das classes.
* **Baseline:** `DummyClassifier` (Estratégia: chutar sempre a classe mais frequente).
* **Desafiante:** `LogisticRegression` (Modelo linear simples).

---

### Resultados

| Métrica | Baseline (Dummy) | Logistic Regression | Análise |
| :--- | :---: | :---: | :--- |
| **Acurácia** | 70.00% | ~86.33% | Ganho de +16% de acerto global. |
| **Detecção (Classe 1)** | 0% | ~70% (Recall) | O Baseline é cego para o alvo. |

#### Análise da Matriz de Confusão

O ponto crucial da decisão não foi a acurácia, mas a capacidade de discriminação observada na matriz de confusão:

**Modelo Baseline:**
> Previu 0 (Zero) casos da classe de interesse.
> *Impacto:* Falha total na detecção de risco.

**Modelo Regressão Logística:**
> **Verdadeiros Positivos (Acertos do Alvo):** 63 casos
> **Falsos Positivos (Alarmes Falsos):** 14 casos
> **Falsos Negativos (Perdidos):** 27 casos

---

### Conclusão e Defesa do Modelo

Embora o Baseline tenha 70% de acurácia, ele é inútil para o negócio pois possui **sensibilidade zero** para o problema que queremos resolver.

A implementação da **Regressão Logística** é justificada pois:
1.  Sai da cegueira total (0 detecções) para capturar **63 eventos reais** de interesse.
2.  Mantém um custo operacional baixo (apenas 14 alarmes falsos).
3.  Reduz drasticamente o risco de "falsos negativos" (deixar o problema passar despercebido).

---

### Próximos Passos (Semana 2)
Na próxima etapa, o foco será investigar a estabilidade desse modelo:
* O modelo decorou os dados? (**Overfitting**)
* Como garantir que esse resultado se mantém em diferentes fatias de dados? (**Cross-Validation**)