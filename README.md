# Atividade RNA e Neuro-Fuzzy — Inteligência Computacional

Comparação experimental de 4 algoritmos de Inteligência Computacional — duas Redes Neurais Artificiais (MLP com 1 e 2 camadas ocultas) e dois sistemas fuzzy/neuro-fuzzy (FCM-TSK e ANFIS, implementados do zero) — em 4 conjuntos de dados reais:

| Conjunto | Arquivo | Tarefa |
|---|---|---|
| Pima Diabetes | `diabetes.csv` | Classificação (2 classes) |
| Glass Identification | `glass.data` | Classificação (6 classes) |
| Energy Efficiency (ENB2012) | `ENB2012_data.xlsx` | Regressão (carga de aquecimento Y1) |
| AI Student Impact | `ai_student_impact_dataset (1).csv` | Regressão (GPA pós-semestre) |

## Estrutura

- `trabalho_RNA_NF.ipynb` — notebook com todo o trabalho: descrição dos dados, análise exploratória, implementação dos modelos, busca em grade, 21 execuções independentes, métricas, gráficos e testes estatísticos.
- `diabetes.csv`, `glass.data`, `ENB2012_data.xlsx`, `ai_student_impact_dataset (1).csv` — conjuntos de dados (devem estar na mesma pasta do notebook).
- `requirements.txt` — dependências.
- `IC_016_Atividade_RNA_NF.pdf` — enunciado da atividade.

## Como executar

1. Instale as dependências (Python ≥ 3.10):

```bash
pip install -r requirements.txt
```

2. Execute o notebook (interativamente ou pela linha de comando):

```bash
jupyter notebook trabalho_RNA_NF.ipynb
# ou, para executar tudo de uma vez:
jupyter nbconvert --to notebook --execute --inplace trabalho_RNA_NF.ipynb
```

A execução completa (busca em grade + 4 algoritmos × 4 conjuntos × 21 execuções) leva alguns minutos em um computador comum.

## Metodologia (resumo)

- Divisão 60% treino / 20% validação / 20% teste (estratificada na classificação), idêntica para todos os algoritmos em cada semente.
- Busca em grade com seleção pela métrica de validação (acurácia / RMSE); o teste é usado apenas na avaliação final.
- 21 execuções independentes (sementes 0–20) com a melhor configuração; resultados como média ± desvio-padrão.
- Métricas: acurácia, precisão, revocação, F1 e matriz de confusão (classificação); MSE, RMSE, MAE e R² (regressão).
- Testes estatísticos: Friedman + Wilcoxon pareado pós-hoc com correção de Holm (α = 0,05).
