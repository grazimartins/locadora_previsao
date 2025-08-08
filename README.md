# Previsão de Indicadores para Locadora de Veículos

Este projeto realiza a previsão de **Diárias Locadas** e **Diária Média** para uma locadora de veículos com operações nacionais, cobrindo o período de julho/2025 a junho/2026, com base em dados históricos de contratos (jan/2023 a jun/2025).

## Objetivo
Desenvolver um pipeline de ciência de dados para prever os indicadores por loja e por mês, utilizando análise exploratória, modelagem preditiva com quatro modelos (Regressão Linear, Random Forest, XGBoost e Prophet) e avaliação com métricas como RMSE, MAE e MAPE. O projeto inclui uma apresentação executiva com os resultados.

## Estrutura do Projeto
- `data/`
  - `contratos.csv`: Dados históricos de contratos (simulados ou fornecidos).
- `notebooks/`
  - `01_EDA_Analise_Descritiva_e_Preparacao.ipynb`: Análise exploratória, descritiva e preparação dos dados.
  - `02_Modelagem_e_Previsoes.ipynb`: Modelagem preditiva, avaliação de modelos e geração de previsões.
- `outputs/`
  - `graficos/`: Gráficos gerados, como `tendencia_diarias_locadas.png` e `previsao_diaria_media.png`.
  - `previsoes/`: Arquivos CSV com previsões por loja e mês (ex.: `previsoes_locadora_L1_2025-2026.csv`).
  - `metricas/`: Tabelas de métricas dos modelos (ex.: `metricas_modelos.csv`, `importancia_variaveis.csv`).
- `apresentacao.pdf`: Apresentação executiva com resultados e recomendações.
- `requirements.txt`: Dependências do projeto para replicação do ambiente.

## Como Executar
1. Clone o repositório:
   ```bash
   git clone <URL_DO_REPOSITORIO>
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Execute os notebooks na ordem:
   - `01_EDA_Analise_Descritiva_e_Preparacao.ipynb`
   - `02_Modelagem_e_Previsoes.ipynb`
4. Os resultados (gráficos, previsões e métricas) serão salvos na pasta `outputs/`.
5. Consulte `apresentacao.pdf` para os resultados finais e insights.

## Requisitos
- Python 3.8 ou superior
- Jupyter Notebook
- Bibliotecas listadas em `requirements.txt` (ex.: pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, prophet)

## Notas
- O arquivo `base_locadora.csv` contém os dados históricos e não deve ser modificado diretamente.
- Os notebooks geram automaticamente os arquivos de saída em `outputs/`, incluindo gráficos, previsões por loja e métricas dos modelos.
- Para mais detalhes, consulte a apresentação executiva (`apresentacao.pdf`).