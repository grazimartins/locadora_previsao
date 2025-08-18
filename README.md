# Desafio de Previsão para Locadora de Veículos

## Contexto
O objetivo é prever os resultados para os próximos 12 meses (julho/2025 a junho/2026) com base nos dados históricos dos contratos realizados entre janeiro/2023 e junho/2025.

## Objetivo
Projetar os seguintes indicadores por loja e por mês:
- Diárias Locadas
- Diária Média

## Base de Dados
A base contém registros simulados de contratos de locação com as seguintes colunas principais:
- id_contrato
- data_inicio_locacao
- duracao_locacao (dias)
- id_loja
- cidade, estado
- dias_antecedencia
- categoria_veiculo
- diaria_media
- valor_total_locacao

## Pipeline de Ciência de Dados
O projeto está dividido em três notebooks principais:

### 1. 01_ED_Analise_e_Preparação.ipynb
- Análise exploratória do contexto e variáveis
- Identificação de tendências, sazonalidade, diferenças entre lojas/cidades/categorias
- Preparação dos dados para modelagem

### 2. 02_Modelagem_por_loja.ipynb
- Modelagem preditiva considerando cada loja separadamente
- Feature engineering: lags, médias móveis, dummies de mês
- Teste de 4 modelos: LinearRegression, RandomForest, XGBoost, Prophet
- Validação por backtesting (TimeSeriesSplit)
- Avaliação por RMSE, MAE, MAPE
- Resultados: XGBoost e RandomForest se destacam para diária média; XGBoost é mais robusto para diárias locadas

### 3. 02_Modelagem_por_loja_unica.ipynb
- Modelagem considerando cada loja como unidade única (id_loja + cidade)
- Mesma abordagem de feature engineering e validação
- Resultados confirmam que modelos de árvore (RandomForest, XGBoost) são superiores para diária média; XGBoost é o melhor para diárias locadas em lojas com padrão não-linear

## Principais Resultados
- **Diárias Locadas:** XGBoost apresenta menor erro (MAPE ~17-20%) em lojas com padrão não-linear. LinearRegression tem erro alto na maioria das lojas.
- **Diária Média:** RandomForest e XGBoost apresentam os menores erros (MAPE ~4-5%). Prophet não se destacou para nenhum dos alvos.
- **Recomendação:** Utilizar XGBoost para diárias locadas e RandomForest/XGBoost para diária média. LinearRegression pode ser útil em lojas com padrão mais simples.

## Como Executar
1. Instale as dependências do `requirements.txt`.
2. Execute os notebooks na ordem sugerida para reproduzir todo o pipeline.
3. Os resultados e previsões finais estão disponíveis nas pastas de outputs.

## Entregáveis
- Notebooks com todas as etapas comentadas: análise, preparação, modelagem e previsão.
- Apresentação executiva (PDF ou slides) com principais insights e recomendações.

## Observações
- O pipeline está preparado para ser expandido com novos modelos ou variáveis.
- Resultados podem variar conforme a granularidade (por loja ou loja única).
- Recomenda-se analisar resíduos e importância de variáveis para insights adicionais.