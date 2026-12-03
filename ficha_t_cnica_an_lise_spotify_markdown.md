# Ficha Técnica — Análise Spotify: Performance de Playlists Editoriais

## Título do Projeto

**Análise Spotify** — Performance de Playlists Editoriais

## Objetivo

Avaliar se o investimento na curadoria humana do time editorial gera o retorno esperado em volume de streams e identificar padrões que ajudem a priorizar apostas editoriais com base em dados, consolidando os achados em um dashboard executivo no Looker Studio (*storytelling* visual para o board) e fornecendo um diagnóstico fundamentado à VP de Produto (Marina Costa) para a revisão orçamentária até o fim do mês.

### Perguntas de Negócio

1. Consigo defender, com dados, que a curadoria editorial gera valor?
2. Existem sinais precoces para ajudar o time editorial a priorizar apostas com confiança?
3. Existe algum padrão (gênero, país, quantidade de artistas, época de lançamento) que deva orientar a estratégia de curadoria?
4. Há diferenciação no desempenho de músicas em playlists editoriais versus as demais?
5. Músicas presentes em mais playlists do Spotify têm, de fato, mais streams?
6. Músicas que entram nos charts do Spotify têm mais streams do que as que não entram?
7. Existe relação entre a presença em múltiplas plataformas (Spotify, Apple Music, Deezer, Shazam) e o volume de streams?
8. Características da música (nº de artistas, gênero principal, país de origem) têm relação com o volume de streams?
9. O momento de lançamento (ano, mês) influencia o volume de streams acumulado?

## Ferramentas e Tecnologias

| Ferramenta | Para quê |
| --- | --- |
| **Claude (IA)** | Análise da thread de e-mails da equipe, organização do briefing, estruturação das perguntas de negócio e ferramenta de apoio durante as análises. |
| **Google BigQuery (SQL)** | Importação, renomeação, limpeza completa de dados (tipagem, nulos, duplicados, categóricas e numéricas), criação de *views* (`vw_spotify_limpa`, `vw_competition_limpa` e `vw_musicas_completa`), união (`LEFT JOIN`) e cálculos estatísticos de correlação (`CORR`). |
| **Looker Studio** | Conexão direta com a fonte única `vw_musicas_completa` no BigQuery, criação de campos calculados (`ano_lancamento`, `periodo_lancamento`, faixas de playlists, grupo de plataformas, situação nos charts, mês e grupo de artistas), tabelas dinâmicas, gráficos (mapa de bolhas, pizza, dispersão com linha de tendência, barras e funil), KPIs por média e construção do dashboard executivo de 6 páginas ($1280 \times 720$). |
| **GitHub** | Versionamento e hospedagem pública dos scripts SQL de limpeza, criação de *views* e análises estatísticas para consulta aberta por avaliadores e terceiros. |

## Contexto dos dados

Conjunto de dados do catálogo do Spotify referente a 2023, dividido em duas tabelas no dataset `dados-laboratoria.spotify` relacionadas pela chave `track_id`, além das respectivas *views* limpas e da *view* consolidada usada no dashboard:

| Tabela / View | Linhas x Colunas (Pós-limpeza) | Esquema Completo (`coluna` — `TIPO`) |
| --- | --- | --- |
| `track_in_spotify` / `vw_spotify_limpa` | $834 \times 12$ | `track_id` (`INT64`), `track_name` (`STRING`), `artists_name` (`STRING`), `artist_count` (`INT64`), `main_music_genre` (`STRING`), `main_country` (`STRING`), `released_year` (`INT64`), `released_month` (`INT64`), `released_day` (`INT64`), `in_spotify_playlists` (`INT64`), `in_spotify_charts` (`INT64`), `streams` (`INT64`). |
| `track_in_competition` / `vw_competition_limpa` | $948 \times 6$ | `track_id` (`INT64`), `in_apple_playlists` (`INT64`), `in_apple_charts` (`INT64`), `in_deezer_playlists` (`INT64`), `in_deezer_charts` (`INT64`), `in_shazam_charts` (`INT64`). |
| **Base Unificada (`vw_musicas_completa` via `LEFT JOIN`)** | $834 \times 17$ | Cruzamento de `vw_spotify_limpa` (esquerda) com `vw_competition_limpa` (direita) via `track_id`, reunindo as 12 colunas do Spotify + as 5 métricas das concorrentes (Apple, Deezer e Shazam). Fonte única conectada a todas as 6 páginas do Looker Studio para garantir consistência numérica (além dos campos calculados no Looker: `periodo_lancamento`, faixas de playlists, grupo de plataformas, situação nos charts, mês e grupo de artistas). |

* **Observação estrutural:** Há 114 IDs presentes apenas em `track_in_competition` ($948 - 834$) sem correspondência na tabela do Spotify.

## Processamento e análises

### 1. Limpeza e Padronização de Dados (BigQuery SQL)

* **Padronização e Tipagem:** Renomeação das tabelas para `track_in_spotify` e `track_in_competition`; conversão de `track_id` para `INTEGER` após remover a linha 925 (`0:00`) via `SAFE_CAST(track_id AS INT64) IS NULL`; conversão de `in_spotify_playlists` para `INTEGER` após remover o registro corrompido de *"Love Grows (Where My Rosemary Goes)"* (`track_id` 4061483, com texto técnico e `streams = -1`). Conferência com `WHERE streams <= 0` retornou 0 registros.
* **Valores Nulos:** Preenchimento de `main_music_genre` (`"Pop"`) e `main_country` (`"United States"`) em *"Style"* (Taylor Swift) com base nas outras 33 faixas da artista na base. Manutenção de `NULL` em `in_spotify_charts` (4 registros) e `in_shazam_charts` (50 registros originais / 48 no resultado unificado), diferenciando dado não registrado de posição `0`.
* **Duplicados:** Remoção de 4 cópias idênticas de `track_id` em `track_in_spotify` (*BackOutsideBoyz*, *Privileged Rappers*, *The Astronaut* e *Broke Boys*) via `GROUP BY` em todas as colunas. Consolidação de 4 faixas repetidas por `track_name + artists_name` com IDs distintos (*About Damn Time*, *SNAP*, *SPIT IN MY FACE!* e *Take My Breath*) mantendo ID/data mais antigos e somando playlists, charts e `streams` (exceto *About Damn Time*, onde ambos os registros tinham `723.894.473` streams e manteve-se apenas um valor), replicando a junção em `track_in_competition`.
* **Variáveis Categóricas:** Padronização de `MX`, `PR` e `USA` para `Mexico`, `Puerto Rico` e `United States` (41 $\rightarrow$ 38 países); ajuste de `Disco-pop` para `Disco pop` e substituição de `"Main genre"` (metadado vazado em 2 músicas do Nirvana) por `"Grunge"` (84 $\rightarrow$ 82 gêneros).
* **Variáveis Numéricas e *Outliers*:** Validação com `MIN`, `MAX`, `AVG` e `SAFE_CAST`. Mantidos *outliers* legítimos de streams altos (ex.: *Blinding Lights*, 3,7 bi) e baixos (lançamentos de 2023). Em *Que Vuelvas* (`2.762` streams para 763 playlists e 26 charts), `streams` foi convertido para `NULL` mantendo a linha. O ano de *Riptide* foi corrigido de `1975` para `2013` (pesquisa externa), mantendo as 61 datas padrão `01/01` e anotando o empate exato de `395.591.396` streams entre *White Christmas* e *A Holly Jolly Christmas*.
* **Consulta Geral de Limpeza:** Script SQL único e idempotente (`CREATE OR REPLACE TABLE` com `CASE WHEN`, `SAFE_CAST` e `WHERE`) consolidando as etapas de saneamento para reexecução segura no sandbox (**834 linhas** em `track_in_spotify` e **948 linhas** em `track_in_competition`).

### 2. Criação de *Views* e União das Tabelas (BigQuery SQL)

* **Criação de *Views* Limpas:** Criação de `vw_spotify_limpa` (834 linhas) e `vw_competition_limpa` (948 linhas), armazenando apenas a consulta sem duplicar dados.
* **Cruzamento (`LEFT JOIN`) e View Final:** União partindo de `vw_spotify_limpa` (esquerda) para `vw_competition_limpa` (direita) via `track_id` (**834 linhas × 17 colunas**), consolidada na *view* `vw_musicas_completa`, preservando todas as faixas do Spotify e descartando os 114 IDs exclusivos da tabela de concorrentes por ausência de metadados.
* **Análise Preliminar:** Verificação de integridade (834 correspondências, 48 nulos em Shazam) e comparação das 10 músicas com mais playlists no Spotify frente a Apple Music e Deezer.

### 3. Análise Exploratória, Correlação e Respostas de Negócio (BigQuery + Looker Studio)

* **Tabelas Dinâmicas e Gráficos Exploratórios:** Construção de tabelas dinâmicas de países (`main_country`) e gêneros (`main_music_genre` ordenada por contagem de músicas), gráfico de barras dos Top 10 gêneros, série temporal de lançamento (`ano_lancamento`) e gráfico de pizza por período (`periodo_lancamento`: `2022`, `2023` e `Antes de 2022`).
* **Análise de Correlação e Dispersão:** Cálculos de correlação linear (`CORR`) no BigQuery (`in_spotify_playlists` × `streams` e cruzamentos entre Spotify, Apple Music e Deezer) combinados com gráfico de dispersão no Looker Studio (`track_name` como dimensão e linha de tendência).
* **Consolidação em Fonte Única e Perguntas de Negócio:** Migração de todos os gráficos para a *view* única `vw_musicas_completa` e cálculo de médias acompanhadas da contagem de músicas para responder às perguntas principais e de aprofundamento.

### 4. Estruturação do Dashboard Executivo (Looker Studio)

* **Arquitetura Visual e *Storytelling* (6 páginas, formato $1280 \times 720$):**

| Página | Título | Conteúdo |
| --- | --- | --- |
| **1** | **Arrasando nos charts** | 4 KPIs (834 músicas, 38 países, média de 539 mi de streams, média de 5,6 mil playlists), mapa de bolhas por país e 3 achados principais. |
| **2** | **De quando e de onde vêm as músicas?** | Pizza por período de lançamento e tabela dos 10 países com mais músicas. |
| **3** | **O que anda junto com mais streams dentro do Spotify?** | Dispersão playlists × streams, média por faixa de playlists e média por entrada nos charts. |
| **4** | **Plataformas, artistas e calendário** | Funil por número de artistas, barras por plataformas extras e média por mês de lançamento. |
| **5** | **Vai DJ, mais fortchy!** | Top 10 gêneros por quantidade de músicas e tabela com a média de streams por gênero. |
| **6** | **Respondendo ao board** | Um cartão por pergunta com a resposta direta (`SIM`, `NÃO`, `GLOBAL`, `SEM PADRÃO CLARO`) e o que falta investigar. |

* **Decisões Metodológicas e de Design Consolidadas:**

| Decisão | Motivo |
| --- | --- |
| **Usar `CORR` junto com o gráfico de dispersão** | Combinar cálculo e visualização permite que o coeficiente resuma a força da relação enquanto o gráfico revela dispersões, padrões e comportamentos ocultos. |
| **Utilizar apenas variáveis numéricas na correlação** | Segue as boas práticas analíticas e atende ao requisito técnico da função `CORR`. |
| **Manter os grandes hits e a limpeza da base** | Os grandes hits são valores reais e legítimos; o valor inválido de `streams` de *Que Vuelvas* foi convertido para `NULL` na etapa de tratamento e é ignorado automaticamente pela função `CORR`. |
| **Comparar plataformas por correlação, não por valores absolutos** | Cada serviço contabiliza playlists em escalas distintas; a correlação avalia se os valores sobem e descem conjuntamente, independentemente da escala. |
| **Usar `track_name` como dimensão do gráfico de dispersão** | Garante que cada ponto plotado na dispersão represente uma faixa musical. |
| **Médias por grupo sempre com contagem de músicas ao lado** | A média isolada engana quando o tamanho do grupo é pequeno. |
| **Média, não soma, nos KPIs da capa** | Somas totais (ex.: 449 bi de streams) não representam uma música típica; a agregação por média (539 mi de streams e 5,6 mil playlists) traduz melhor o desempenho médio do catálogo. |
| **Campos calculados de texto numerado para categorias** | No Looker, categorias numéricas (faixa de playlists, grupo de plataformas, situação nos charts, mês, grupo de artistas) ordenam pela soma; prefixos numerados (`"1)"`, `"2)"`...) garantem a ordem lógica. |
| **Plataforma sem dado contabilizada como "não presente"** | Um campo vazio no Shazam foi tratado como ausência na plataforma, e não como erro de registro. |
| **Excluir países com menos de 10 músicas do ranking** | Representam 79 músicas no total, cujas médias estatísticas não são confiáveis. |
| **Considerar `in_spotify_charts > 0` como "entrou nos charts"** | O significado exato da coluna é ambíguo na documentação original, adotando-se essa regra padronizada para a análise. |
| **Tabela de gêneros ordenada por quantidade (Top 10 mais frequentes)** | Ordenada pela média, aparecia gênero com 1 música e a legenda *"Pop rock tem a maior média"* ficava falsa; filtrando os 10 mais frequentes, a leitura torna-se verdadeira. |
| **Pizza por período em vez de gráfico de linha por ano** | O gráfico de linha por ano não respondia diretamente à pergunta de negócio de recência do catálogo, sendo substituído pela pizza por período. |
| **Estrutura de *storytelling* do geral para o específico** | Capa com resumo executivo, seguida por perfil da base, fatores internos do Spotify, fatores externos, gêneros e página final de respostas — permitindo compreender o essencial apenas vendo a primeira e a última página. |
| **Página final com cartões de perguntas e respostas diretas** | Cada cartão responde objetivamente a uma pergunta do board (`SIM`, `NÃO`, `GLOBAL`, `SEM PADRÃO CLARO`), facilitando o acompanhamento da apresentação. |
| **Identidade visual e títulos orientados à conclusão** | Uso da paleta de cores da Laboratoria em ordem inversa de destaque (lilás, azul, pink, amarelo, verde-água) com fundo verde-água e cartões brancos arredondados (sem identidade institucional da marca), títulos com tom próprio (*"Arrasando nos charts"*, *"Vai DJ, mais fortchy!"*) e subtítulos/títulos que já entregam a conclusão (*"EUA e Reino Unido concentram mais da metade das músicas"*). |

## Resultados e conclusões

### 1. Indicadores Gerais do Catálogo (KPIs — Página 1 do Dashboard)

* **Volume e Alcance:** **834 músicas** analisadas, distribuídas em **38 países**, com média de **539 milhões de streams** e média de **5,6 mil playlists** por faixa.
* **Recência e Concentração por Gênero:** *Pop* lidera com **153 músicas** (~18% da base), seguido por *Heavy metal* (94), *Reggaeton* (74), *K-pop* (57) e *R&B* (55) — os 10 principais gêneros concentram ~65% do catálogo. Em período de lançamento, **59,3%** das faixas são recentes (**41,7%** de 2022 e **17,6%** de 2023) e **40,6%** são anteriores a 2022.

### 2. Correlação Playlists × Streams e Desempenho Multiplataforma (BigQuery + Looker Studio)

| Relação Analisada | Correlação (`CORR`) | Leitura |
| --- | --- | --- |
| **Playlists no Spotify × `streams`** | **0,79** | Positiva e forte |
| **Spotify × Deezer (playlists)** | **0,83** | Positiva e forte (a maior entre plataformas) |
| **Spotify × Apple Music (playlists)** | **0,71** | Positiva e forte |
| **Apple Music × Deezer (playlists)** | **0,47** | Positiva e moderada (a menor entre plataformas) |

* **Insights da Correlação e Dispersão:** Forte associação linear entre playlists e streams ($r = 0,79$) e consistência entre plataformas (destaque para Spotify × Deezer com $r = 0,83$), com clássicos antigos posicionados abaixo da linha de tendência de streams (acúmulo histórico em playlists sem o mesmo volume recente de reproduções).

### 3. Respostas às Perguntas Principais de Negócio (`vw_musicas_completa`)

1. **Músicas em mais playlists do Spotify têm mais streams? (Pergunta 5 — Resposta: SIM)**
   Músicas em **20.000 playlists ou mais** têm média de **~1,78 bi de streams** (`1.775,6 mi`) contra **~153,5 mi** nas faixas com menos de 1.000 playlists — diferença de cerca de **11,6 vezes**:

| Faixa de playlists | Músicas | Média de streams |
| --- | --- | --- |
| Até 999 | 228 | cerca de 153,5 mi |
| 1.000 a 4.999 | 363 | cerca de 335,8 mi |
| 5.000 a 19.999 | 182 | cerca de 1.010,4 mi |
| 20.000 ou mais | 61 | cerca de 1.775,6 mi |

2. **Músicas presentes em mais plataformas têm mais streams? (Pergunta 7 — Resposta: SIM)**
   A média cresce conforme aumenta a presença nas três plataformas extras (**Apple, Deezer e Shazam**), indo de **~319,1 mi** (só Spotify) para **~575,2 mi** (Spotify + 3 plataformas — cerca de **1,8 vez** a média):

| Plataformas além do Spotify | Músicas | Média de streams |
| --- | --- | --- |
| 0 | 4 | cerca de 319,1 mi |
| 1 | 23 | cerca de 330,6 mi |
| 2 | 329 | cerca de 503,6 mi |
| 3 | 478 | cerca de 575,2 mi |

### 4. Perguntas de Aprofundamento (Perguntas 6, 8 e 9)

* **Charts do Spotify (Pergunta 6 — Resposta: SIM):** **473 músicas** entraram nos charts (média de **~666,6 mi** de streams) contra **357** que não entraram (média de **~372,1 mi**) — desempenho cerca de **1,8 vez maior** (4 músicas sem dado).
* **Mês de Lançamento (Pergunta 9 — Resposta: SEM PADRÃO CLARO):** A média varia de **~373 mi** (fevereiro e dezembro) a **~796 mi** (setembro), sem padrão sazonal consistente, embora **setembro** e **janeiro** (maior concentração, com 117 músicas) apresentem as maiores médias.
* **Número de Artistas (Pergunta 8):** A média cai progressivamente conforme aumenta o número de colaboradores: **~586 mi** (solo, 532 músicas), **~490 mi** (2 artistas), **~410 mi** (3 artistas), **~353 mi** (4 artistas) e **~158 mi** (5 artistas ou mais, apenas 9 músicas).
* **País (Pergunta 8 — Resposta: GLOBAL):** **EUA e Reino Unido** somam cerca de **56%** das músicas da base. **Austrália** (~973 mi), **Reino Unido** (~825 mi) e **Canadá** (~632 mi) lideram as maiores médias de streams, enquanto **Brasil** (~174 mi), **México** (~249 mi) e **Coreia do Sul** (~256 mi) registram as menores. Streams e playlists caminham juntos.

## Limitações / Próximos passos

### Limitações Declaradas (Dashboard e Apresentação ao Board)

* **Associação não implica causalidade:** Todos os resultados representam associações estatísticas, não relações de causa e efeito. Músicas muito populares também tendem a ser mais incluídas em playlists ($r = 0,79$) e em múltiplas plataformas, e a base não mostra qual evento ocorre primeiro.
* **Impossibilidade de medir valor editorial, diferenciar playlists ou detectar sinais precoces:** A base atual não permite responder se a curadoria editorial gera valor financeiro (Pergunta 1), comparar playlists editoriais com playlists algorítmicas/de usuários (Pergunta 4), nem identificar sinais precoces de sucesso (Pergunta 2). Para essas respostas faltam **investimento editorial por faixa**, **marcação/identificação das playlists editoriais** e **séries temporais de streams diários**.
* **Sensibilidade e instabilidade de grupos pequenos:** Médias de recortes reduzidos são altamente sensíveis a poucos títulos — caso de **Austrália** (14 músicas), **5 artistas ou mais** (9 músicas), **só Spotify / 0 plataformas extras** (4 músicas) e **"Sem dado" nos charts** (4 músicas).
* **Confiabilidade de gênero, origem geográfica e recorte temporal:** Rótulos de gênero são pouco confiáveis (94 músicas classificadas como *"Heavy metal"*, incluindo artistas de outros estilos como Drake, e Metallica em *"Grunge"*). O país considerado é o registrado na base, sem verificação cruzada com a origem real do artista. Além disso, a base reúne dados apenas de músicas do catálogo de 2023, e a hipótese de que 2023 esteja incompleto (147 lançamentos contra 348 em 2022) não foi verificada, assim como o impacto da idade da faixa e das 61 datas `"01/01"` na leitura mensal.
* **Agrupamento por Nome no Gráfico de Dispersão:** O uso de `track_name` como dimensão agrega músicas homônimas em um único ponto.
* **Comparação Entre Plataformas e Ajustes Pontuais:** Uso obrigatório de correlação/posição relativa entre plataformas de escalas distintas; exclusão dos 114 IDs exclusivos de `track_in_competition`; correções externas (*Grunge* no Nirvana e ano `2013` em *Riptide*); invalidação de `streams` em *Que Vuelvas* (`NULL`); empate entre *White Christmas* e *A Holly Jolly Christmas*; soma nas 4 faixas multi-ID; e 48 registros `NULL` em `in_shazam_charts`.

### Próximos Passos

* Solicitar ao time de **Data Engineering** (conforme recomendado explicitamente no dashboard) a incorporação de três novas fontes/colunas para habilitar as respostas estratégicas pendentes:
  1. **Investimento editorial por faixa** (para cálculo real de ROI da curadoria humana).
  2. **Marcação/classificação das playlists** (diferenciando playlists editoriais, algorítmicas e de usuários).
  3. **Série temporal de streams diários** (para detecção de sinais precoces de tração).
* Realizar a apresentação executiva do dashboard de 6 páginas ao board e à VP de Produto (Marina Costa).

## Links de interesse

* **Dashboard Executivo e Apresentação Visual (Looker Studio — 6 páginas):** https://datastudio.google.com/s/iTLyEgF7phA
* **Repositório Público dos Scripts SQL (GitHub):** https://github.com/carolhbarbosa/LaboratoriaDados
* **Consultas Salvas e *Views* no Google BigQuery (acesso restrito ao projeto `dados-laboratoria`):** https://console.cloud.google.com/bigquery?ws=!1m7!1m6!12m5!1m3!1sdados-laboratoria!2ssouthamerica-east1!3s7f95c08d-cad7-42bd-97e5-3743d617129c!2e1