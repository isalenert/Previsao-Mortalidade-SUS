# Previsão de Mortalidade Hospitalar (SIH-SUS) 🏥

Este projeto de Ciência de Dados visa prever o risco de óbito em internações hospitalares utilizando dados do SUS. O objetivo é fornecer uma ferramenta de apoio à decisão clínica para alocação eficiente de recursos (como leitos de UTI).

---

## 1. O Problema de Negócio
A mortalidade hospitalar é um indicador crítico. Identificar pacientes com alto risco de óbito no momento da admissão permite intervenções mais rápidas e precisas.

* **Pergunta:** Quais fatores (idade, UTI, permanência) mais influenciam o óbito?
* **Meta:** Maximizar a detecção de óbitos reais (**Recall**), pois deixar de identificar um paciente grave (Falso Negativo) é o pior cenário (Risco de vida).

## 2. Pipeline de Dados
O projeto seguiu um fluxo estruturado de Data Lake:
1.  **Limpeza:** Remoção de dados inconsistentes do dataset `sih_sus_limpo.csv`.
2.  **Engenharia de Features:**
    * Criação de flags para uso de UTI (`USOU_UTI`).
    * Categorização de faixas etárias e tempo de permanência.
3.  **Pré-processamento:** Padronização (`StandardScaler`) e codificação (`One-Hot Encoding`).

## 3. Resultados da Modelagem

Foram testados 5 algoritmos. O modelo campeão foi escolhido com base no **Recall** (Sensibilidade).

| Modelo | Recall (Sensibilidade) | AUC-ROC | F1-Score |
| :--- | :---: | :---: | :---: |
| **Logistic Regression** 🏆 | **85.71%** | **0.8892** | 0.2162 |
| Decision Tree | 50.00% | 0.7680 | 0.3111 |
| XGBoost | 42.86% | 0.8779 | 0.3871 |
| Random Forest | 35.71% | 0.8268 | 0.3333 |
| Gradient Boosting | 21.43% | 0.8299 | 0.3000 |

> **Conclusão:** A **Regressão Logística** foi superior na identificação dos pacientes de risco, capturando 85% dos casos de óbito, enquanto modelos mais complexos como XGBoost identificaram menos da metade.

## 4. Estrutura do Projeto
* `data/`: Contém o dataset base `sih_sus_limpo.csv`.
* `notebooks/`: Jupyter Notebook com a análise exploratória e treinamento.
* `models/`: Arquivos `.pkl` do modelo treinado e scalers.
* `requirements.txt`: Lista de bibliotecas necessárias.

---

## 5. Como Executar

### Opção A: Google Colab (Recomendado)
1.  Baixe o arquivo `data/sih_sus_limpo.csv` deste repositório.
2.  Abra o notebook que está na pasta `notebooks/` no Google Colab.
3.  **Importante:** No menu lateral esquerdo do Colab (ícone de pasta), faça o upload do arquivo `sih_sus_limpo.csv`.
4.  Execute as células do notebook.

### Opção B: Localmente (Python)
1.  Clone o repositório e instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```
2.  Para fazer previsões com o modelo salvo (`models/melhor_modelo.pkl`), utilize o `joblib`:

    ```python
    import joblib
    import pandas as pd

    # Carregar artefatos
    modelo = joblib.load('models/melhor_modelo.pkl')
    scaler = joblib.load('models/scaler.pkl')
    
    # Exemplo de uso
    # ... (código de preparação dos dados igual ao do notebook) ...
    # previsao = modelo.predict(dados_paciente)
    ```

---
**Autores:** Isabela Lenert e Gabriela Constante de Oliveira
**Disciplina:** Ciência de Dados e Análise Preditiva - 2025
