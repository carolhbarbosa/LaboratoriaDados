🎧 Arrasando nos charts: análise de músicas do Spotify (2023)

O que anda junto com o sucesso de uma música no Spotify?

Projeto final do curso Dados e IA (Laboratoria, Rota B). Analisei 834 músicas do Spotify de 2023 para entender como o número de streams se relaciona com playlists, charts, outras plataformas, número de artistas, país, gênero e mês de lançamento. O resultado é um dashboard no Looker Studio com 6 páginas.

🔗 Dashboard:https://datastudio.google.com/s/uOS2kUPVQmI

🎯 Contexto e perguntas de negócio

O board quer defender com dados que a curadoria editorial de playlists gera valor. A base não permite responder isso diretamente, então a análise investiga o que está associado a mais streams e aponta o que ainda falta medir.

Perguntas investigadas:

Mais playlists no Spotify significam mais streams?
Entrar nos charts do Spotify faz diferença?
O sucesso é global ou de uma plataforma só (Apple Music, Deezer, Shazam)?
Mais artistas na música significa mais streams?
O momento de lançamento (ano e mês) importa?
De onde vêm os sucessos (país) e quais gêneros aparecem mais?
📊 Principais resultados
Pergunta	Resposta	Números
Mais playlists, mais streams?	Sim	Músicas em 20 mil playlists ou mais têm média de 1,78 bi de streams contra 153 mi nas de menos de mil (cerca de 11,6x)
Entrar nos charts ajuda?	Sim	Média de 666 mi para quem entrou contra 372 mi para quem não entrou (cerca de 1,8x)
Sucesso global ou de uma plataforma?	Global	Média de 319 mi só no Spotify e 575 mi em Spotify + 3 plataformas
Mais artistas, mais streams?	Não	Músicas solo: 586 mi de média; 5 artistas ou mais: 158 mi
Momento de lançamento?	Sem padrão claro	Setembro e janeiro têm as maiores médias, sem padrão consistente
De onde vêm os sucessos?	EUA e Reino Unido concentram cerca de 56% das músicas	Austrália, Reino Unido e Canadá têm as maiores médias de streams

⚠️ Todos os resultados são associações, não causas.

🗂️ Dados

Base de músicas do Spotify de 2023, em duas tabelas no BigQuery (projeto dados-laboratoria, dataset spotify) ligadas por track_id:

track_in_spotify: track_id, track_name, artists_name, artist_count, main_music_genre, main_country, released_year, released_month, released_day, in_spotify_playlists, in_spotify_charts, streams

track_in_competition: track_id, in_apple_playlists, in_apple_charts, in_deezer_playlists, in_deezer_charts, in_shazam_charts

🛠️ Ferramentas
BigQuery (sandbox): limpeza, views e consultas em SQL
Python / Google Colab: exploração dos dados
Looker Studio: dashboard
Gems / IA: apoio ao longo do curso
🔄 Como o projeto foi feito
Exploração e limpeza dos dados, com views vw_spotify_limpa e vw_competition_limpa (tratamento de tipos com SAFE_CAST, valores nulos e categorias).
View unificada vw_musicas_completa: junta as duas bases com LEFT JOIN por track_id e cria a variável n_plataformas_extra (quantas plataformas além do Spotify a música aparece). Resultado: 834 músicas.
Análises em SQL com agrupamentos por faixa de playlists, presença nos charts, plataformas, número de artistas, mês, país e gênero.
Dashboard no Looker Studio com campos calculados para categorias ordenadas.
📁 Estrutura do repositório

Ajuste os nomes conforme os arquivos que você subiu.

.
├── README.md
├── sql/
│   ├── limpeza_e_views.sql        # views de limpeza + vw_musicas_completa
│   └── analises_meta_10.sql       # consultas de análise comentadas
├── notebooks/                     # notebooks do Colab (se houver)
├── dashboard/
│   └── dashboard.pdf              # PDF das 6 páginas
└── docs/
    └── ficha_tecnica.pdf
📑 Páginas do dashboard
Arrasando nos charts: capa com KPIs, mapa e principais achados
De quando e de onde vêm as músicas?: período de lançamento e países
O que anda junto com mais streams dentro do Spotify?: playlists e charts
Plataformas, artistas e calendário: fatores fora do Spotify
Vai DJ, mais fortchy!: gêneros
Respondendo ao board: respostas diretas e próximos passos
⚠️ Limitações
Os resultados mostram associação, não causa. Músicas muito populares também tendem a entrar em mais playlists.
Grupos pequenos têm médias instáveis (por exemplo, Austrália com 14 músicas e 5 artistas ou mais com 9).
Os rótulos de gênero são pouco confiáveis (94 músicas aparecem como "Heavy metal", incluindo artistas de outros estilos). O país é o registrado na base, sem verificação.
A base cobre apenas músicas de 2023 e usa médias, que são puxadas para cima por poucos grandes sucessos.
Não é possível responder, com esta base, se a curadoria editorial gera valor, como as playlists editoriais se comparam às demais ou se existe sinal precoce de sucesso.
🔭 Próximos passos

Pedir ao time de Data Engineering:

investimento editorial por faixa;
marcação de quais playlists são editoriais;
série diária de streams.
👩‍💻 Autora

Carolina Barbosa: projeto do curso Dados e IA, Laboratoria.
