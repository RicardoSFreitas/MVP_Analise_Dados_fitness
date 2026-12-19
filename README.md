# Análise exploratória do gasto calórico em treinos de academia: fatores associados e qualidade dos dados

MVP de Análise de Dados e Boas Práticas, pós graduação. Autor Ricardo Soares de Freitas.

## Problema e perguntas
Análise descritiva de 1.800 registros de treino de um dataset de acompanhamento de academia, com três hipóteses sobre o gasto calórico (`Calories_Burned`):
- H1: a duração da sessão está associada ao gasto calórico.
- H2: o gasto calórico difere entre os tipos de treino, também por faixa etária.
- H3: a frequência cardíaca de repouso está associada ao gasto calórico.

o notebook termina na preparação dos dados. Não há treino de modelos.

## Arquivos
| Arquivo | Conteúdo |
|---|---|
| `MVP_Analise_Dados_fitness.ipynb` | Notebook com o código, os resultados e as interpretações |
| `gym_members_exercise_tracking_synthetic_data.csv` | Dados (1.800 linhas, 15 colunas) |
| `README.md`| Este arquivo |

## Como executar
1. Abra o notebook no Google Colab: (https://colab.research.google.com/drive/10Il9vvdJ6mHNwTE9KGRMMznkwVx8VCBG?usp=sharing)
2. Selecione "Ambiente de execução" e "Executar tudo". Os dados são carregados deste repositório. sem arquivos locais.
3. Bibliotecas (versões do teste): Python 3.13, pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0, seaborn 0.13.2, scipy 1.16.3.

## Fonte dos dados
Kaggle, "Fitness Tracker Dataset" (nadeemajeedch): https://www.kaggle.com/datasets/nadeemajeedch/fitness-tracker-dataset. Licença registrada no Kaaggle: CDLA_Sharing-1.0. O dataset é compatível com dados sintéticos.

## Principais resultados e limitações
- H1: não sustentada (ρ = 0,031; *p* = 0,19).
- H2: diferença geral pequena; por faixa, só 20-29 anos passa no limiar de Bonferroni (p = 0,003 < 0,010).
- H3: associação negativa fraca (ρ = -0,12; p = 4,06 × 10⁻⁷, n = 1.758); por faixas, Kruskal–Wallis H = 38,17, p = 1,03 × 10⁻⁷.
- As variáveis são quase independentes entre si, o que limita conclusões sobre o mundo real. Os resultados são associações, não causas.
- 441 registros (24,5%) têm ao menos um valor ausente; a decisão D3 compara três estratégias de tratamento.

## Autor
Ricardo Soares de Freitas
