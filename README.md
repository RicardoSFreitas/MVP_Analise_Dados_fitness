# Análise exploratória do gasto calórico em treinos de academia: fatores associados e qualidade dos dados

MVP de Análise de Dados e Boas Práticas - pós-graduação. Autor Ricardo Soares de Freitas. Versão entregue 19/12/2026 (release v1.0).

## Problema e perguntas
Análise descritiva de 1.800 registros de treino de um dataset de acompanhamento de atividade física, o foco é o gasto calórico `Calories_Burned`. A análise também avalia a qualidade dos dados e documenta as decisões de limpeza e preparação. 
- H1: a duração da sessão está associada ao gasto calórico?
- H2a: Considerando toda a amostra, o gasto calórico difere entre os tipos de treino?
- H2b: Dentro de cada faixa etária, o gasto calórico difere entre os tipos de treino?
- H3: a frequência cardíaca de repouso está associada ao gasto calórico?

O notebook termina na preparação dos dados. Não há treino de modelos.

## Arquivos
| Arquivo | Conteúdo |
|---|---|
| `MVP_Analise_Dados_fitness.ipynb` | Notebook com o código, os resultados e as interpretações |
| `gym_members_exercise_tracking_synthetic_data.csv` | Dados (1.800 linhas, 15 colunas) |
| `README.md`| Este arquivo |

## Como executar
1. Abra o notebook no Google Colab: https://colab.research.google.com/drive/10Il9vvdJ6mHNwTE9KGRMMznkwVx8VCBG?usp=sharing
2. Selecione "Ambiente de execução" e "Executar tudo". Os dados são carregados deste repositório, sem arquivos locais.
3. Bibliotecas (versões do teste): Python 3.13, pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0, seaborn 0.13.2, scipy 1.16.3.

## Fonte dos dados
Kaggle, "Fitness Tracker Dataset" (nadeemajeedch): https://www.kaggle.com/datasets/nadeemajeedch/fitness-tracker-dataset. Licença registrada no Kaggle: CDLA-Sharing-1.0. O dataset é compatível com dados sintéticos.

## Principais resultados e limitações
- H1: Não sustentada; Spearman (ρ = 0,031; p = 0,19, n = 1.754).
- H2a: Diferença geral pequena; Kruskal-Wallis H = 9,06; p = 0,028; n = 1.717. Medianas: Yoga 1.070 kcal, Cardio 1.057 kcal, HIIT = 1.005 kcal e Strength 993 kcal.
- H2b: Parcialmente sustentada; Com limiar de Bonferroni de 0,010, só a faixa de 20-29 anos difere (p = 0,003; n = 463). Nas demais, p entre 0,289 e 0,707.
- H3: Associação negativa fraca; Spearman (ρ = -0,12; p = 4,06 × 10⁻⁷, n = 1.758). Mediana de 959,0 kcal em 70-74 bpm contra 1.113,5 kcal em 50-54 bpm.

## Qualidade dos dados e decisões
- 441 registros (24,5%) têm ao menos um valor ausente; D3 compara três estratégias de tratamento e mantém todos os registro disponíveis em cada análise, após comparar com apagar linhas e imputar mediana/moda.
- `Workout_Type` e `Max_BPM` tinham prefixos \n e \t em alguns valores. D1: removidos com expressão regular, após comparar com tratá-los como ausentes.
- O `BMI` informado difere do calculado (peso/altura²) em mais de 0,5 em 1.643 de 1.723 registros, e 70,3% mudam de categoria. D2: criada a coluna `BMI_calc`, mantendo a original.
- 67 registros têm `Avg_BPM` maior que `Max_BPM`; foram sinalizados em `fc_inconsistente`, sem descarte.
- Em 10 das 11 variáveis numéricas, a moda coincide com o mínimo ou o máximo, e quase todas as correlações entre variáveis ficam próximas de zero (|ρ| ≤ 0,07, exceto `Resting_BPM` com `Calories_Burned` e com `Fat_Percentage`). O conjunto é compatível com dados sintéticos, embora a fonte original não confirme isso.

## Limitações
- As variáveis são quase independentes entre si, o que limita conclusões sobre o mundo real.
- Os resultados são associações, não relações de causa e efeito.
- Não há identificador de alunos, então a independência das linhas é uma premissa.

## Uso de IA
O uso de ferramentas de IA está declarado no final do notebook, na seção "Referências e declaração de uso de IA".

## Autor
Ricardo Soares de Freitas
