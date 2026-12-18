# Quem fica de fora? Uma análise do viés de seleção nos resultados do ENEM 2023

Dos quase quatro milhões de inscritos no ENEM 2023, cerca de um terço ficou sem nota de Matemática. O que sabemos sobre esses inscritos e como sua exclusão afeta a interpretação dos resultados do exame?

Desenvolvido como MVP da pós-graduação em Ciência de Dados e Analytics da PUC-Rio, este trabalho investiga a relação entre renda familiar, participação no ENEM e viés de seleção, com especial atenção às consequências das decisões de pré-processamento.

## Principais resultados

- Aproximadamente 58% dos inscritos sem renda familiar obtiveram nota de Matemática. Nas faixas de maior renda, essa proporção chegou a cerca de 85%.
- As três categorias de menor renda representam aproximadamente 55% dos inscritos, mas apenas 50,4% daqueles com nota de Matemática.
- Exigir as cinco notas do exame, em vez de apenas a de Matemática, pouco altera a distribuição de renda do grupo selecionado.

Os resultados mostram por que é importante considerar as características dos inscritos que ficam de fora das análises de desempenho.

## Origem e preparação dos dados

Utilizamos os [Microdados do ENEM 2023](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem), disponibilizados publicamente pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP).

Como o arquivo original ocupa aproximadamente **1,74 GB**, selecionamos as 16 variáveis necessárias à investigação e dividimos a base resultante em 16 arquivos CSV menores.

Nessa etapa, reduzimos apenas o número de colunas. Todas as **3.933.955 inscrições** foram preservadas, inclusive as dos participantes ausentes ou eliminados.

Os arquivos preparados estão disponíveis na pasta [`dados/`](dados/).

## Organização do repositório

| Arquivo ou pasta | Conteúdo |
|---|---|
| [`dados/`](dados/) | Os 16 arquivos CSV que compõem a base utilizada no estudo. |
| [`ENEM_2023_Vies_de_Selecao.ipynb`](ENEM_2023_Vies_de_Selecao.ipynb) | Notebook principal, com a análise exploratória, as decisões de pré-processamento, os gráficos e a interpretação dos resultados. |
| [`Preparacao_Microdados_ENEM_2023.ipynb`](Preparacao_Microdados_ENEM_2023.ipynb) | Notebook auxiliar **opcional** que documenta como obtivemos os microdados originais e produzimos os arquivos disponíveis em `dados/`. |

## Como executar

- [**Abrir o notebook principal no Google Colab**](https://colab.research.google.com/drive/1FTIDpVIBhzGivVqxtCO1LP70CfQqG6AD)
- [Abrir o notebook auxiliar de preparação dos dados](https://colab.research.google.com/drive/1bN1HQNDQIhULzSBECtmg2m_GAd_-gz4b)

Para reproduzir a análise, basta executar as células do notebook principal na sequência. Os dados serão carregados diretamente deste repositório.

**A execução do notebook auxiliar é opcional.** Ele foi incluído para que qualquer interessado possa consultar e reproduzir o procedimento de obtenção e redução da base original do INEP.

## Fonte dos dados

Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP). *Microdados do ENEM 2023*. Disponível no [portal de dados abertos do INEP](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem).

## Autor

Filipe Ferreira Calvario — Pós-graduação em Ciência de Dados e Analytics, PUC-Rio.
