# Spotify Top 128 — The Ultimate Music Bracket

**128 músicas. Uma campeã. Você decide.**

Um mata-mata de sete rodadas com as 128 faixas mais reproduzidas da história do Spotify. Os streams históricos definem só o chaveamento inicial; quem escolhe a campeã é você, um confronto de cada vez.

Feito em HTML, CSS e JavaScript puro, sem frameworks, sem API paga e sem servidor obrigatório.

---

## Como executar

**Jeito mais rápido:** abra o arquivo `index.html` no navegador (dois cliques). Funciona porque os dados também estão em `data/songs.js`, que o navegador carrega mesmo sem servidor.

**Jeito recomendado (servidor local):** com um servidor, o site lê `data/songs.json` diretamente e as capas oficiais (quando houver link direto) carregam com mais confiabilidade.

```bash
cd spotify-top128
python3 -m http.server 8000      # ou: npx serve .
```

Depois abra `http://localhost:8000`.

Navegadores testados: Chromium 141 (desktop e emulação de celular). O código usa apenas recursos presentes em Chrome, Edge, Firefox e Safari atuais (`<dialog>`, container queries, `color-mix`).

## Arquivos

```
index.html              estrutura da página
style.css               visual, layout responsivo e animações
script.js               lógica do torneio, persistência e interface
data/songs.json         as 128 músicas (fonte da verdade)
data/songs.js           cópia de songs.json para abrir o site sem servidor
tools/atualizar-dados.mjs  atualiza os dados a partir do Kworb (Node 18+)
tests/core.test.js      testes automatizados da lógica do torneio
README.md               este arquivo
```

---

## De onde vêm os dados

| Item | Valor |
|---|---|
| Fonte do ranking | Kworb — *Spotify Most Streamed Songs of All Time* (`https://kworb.net/spotify/songs.html`) |
| Data de referência | **30/11/2026** (página consultada nesta data; o Kworb atualiza diariamente) |
| Conferência | Wikipedia — *List of Spotify streaming records*, tabela do top 100 atualizada em 19/09/2026 |
| O que é medido | Streams acumulados de cada faixa no Spotify, desde o lançamento |

**Critério de seleção.** As 128 primeiras faixas *musicais* do ranking do Kworb, na ordem do Kworb. O ranking mede streams acumulados ao longo de toda a história, não popularidade atual.

**Exclusão.** A posição 73 do Kworb é *Clean Baby Sleep White Noise (Loopable)*, de Dream Supplier: uma faixa de ruído branco para bebês, não uma música. Ela foi retirada, e por isso a lista vai até a posição 129 do Kworb. A posição original de cada faixa foi preservada no campo `rank`; a cabeça de chave (`seed`, de 1 a 128) é a ordem entre as participantes.

**Duplicatas.** Nenhuma das 128 se repete. O Kworb lista versões diferentes como faixas separadas (por exemplo, duas versões de *Despacito* e de *Levitating*); neste recorte, apenas a versão mais ouvida de *Levitating* aparece, e as outras versões ficaram abaixo da posição 129.

**Participações.** O Kworb mostra só o artista principal. As participações das posições 1 a 101 do Kworb foram conferidas na tabela da Wikipedia; as das posições 102 a 129 vêm dos créditos oficiais conhecidos das faixas (campo `creditsSource` em cada música).

**Conferência cruzada.** A ordem do top 100 da Wikipedia (19/09/2026) bate com a do Kworb, com pequenas trocas de posição entre faixas com streams muito próximos, o que é esperado com três semanas de diferença.

### Player do Spotify

Cada música tem um botão **Tocar** que toca a faixa dentro do site, num player fixo no rodapé. O player é o **Embed oficial do Spotify**, controlado pela IFrame API (`https://open.spotify.com/embed/iframe-api/v1`):

- sem login no Spotify, toca a prévia de 30 segundos; com login no Spotify neste navegador, a faixa completa;
- uma música por vez: tocar outra troca a faixa no mesmo player, e o botão vira Pausar/Continuar;
- tocar nunca registra voto, e a música continua enquanto você vota e navega;
- o player só é carregado quando alguém aperta Tocar; sem internet, aparece um aviso e o botão Tentar de novo.

**O player precisa do ID de cada faixa.** As 128 músicas já vêm com o ID (`spotifyId` em `data/songs.json`). A tabela do ranking do Kworb não tem links, então o script de atualização busca cada ID na página de músicas do artista no Kworb, exigindo o mesmo título e a mesma contagem de streams. Em 14/10/2026, os 128 IDs foram conferidos um a um em `open.spotify.com/track/<ID>` (título e artista batem). Se alguma música ficar sem ID, o botão aparece como **Vincular faixa**: ele abre a busca do Spotify para você copiar o link certo e colar no site uma única vez; o vínculo fica salvo no navegador. Também dá para importar na página *Dados* um arquivo com a coluna `spotify_id`.

O player funciona abrindo o `index.html` direto ou num servidor local, desde que haja internet. Ele **não funciona dentro do Artifact publicado no Claude**, porque a página publicada bloqueia scripts e conteúdos de outros sites, incluindo o do Spotify.

---

## As 128 músicas

<!-- tabela:inicio (gerada por tools/atualizar-dados.mjs) -->
`Cab.` é a cabeça de chave. `Kworb` é a posição original no ranking do Kworb em 30/11/2026.

| Cab. | Kworb | Música | Artista(s) | Streams |
|---:|---:|---|---|---:|
| 1 | 1 | Blinding Lights | The Weeknd | 5.701.901.815 |
| 2 | 2 | Shape of You | Ed Sheeran | 5.210.298.011 |
| 3 | 3 | Sweater Weather | The Neighbourhood | 5.066.535.302 |
| 4 | 4 | Starboy | The Weeknd com Daft Punk | 4.893.793.956 |
| 5 | 5 | As It Was | Harry Styles | 4.735.016.650 |
| 6 | 6 | One Dance | Drake com Wizkid, Kyla | 4.590.866.230 |
| 7 | 7 | Sunflower | Post Malone com Swae Lee | 4.579.564.771 |
| 8 | 8 | Someone You Loved | Lewis Capaldi | 4.513.487.118 |
| 9 | 9 | Perfect | Ed Sheeran | 4.203.809.264 |
| 10 | 10 | Die With A Smile | Lady Gaga com Bruno Mars | 4.179.327.600 |
| 11 | 11 | STAY | The Kid LAROI | 4.151.785.801 |
| 12 | 12 | I Wanna Be Yours | Arctic Monkeys | 4.142.546.305 |
| 13 | 13 | BIRDS OF A FEATHER | Billie Eilish | 4.134.567.344 |
| 14 | 14 | Yellow | Coldplay | 4.115.413.528 |
| 15 | 15 | The Night We Met | Lord Huron | 4.065.358.345 |
| 16 | 16 | Riptide | Vance Joy | 4.034.314.547 |
| 17 | 17 | Believer | Imagine Dragons | 4.029.369.233 |
| 18 | 18 | Heat Waves | Glass Animals | 4.013.240.417 |
| 19 | 19 | Closer | The Chainsmokers com Halsey | 3.978.059.949 |
| 20 | 20 | lovely | Billie Eilish com Khalid | 3.952.574.583 |
| 21 | 21 | Every Breath You Take | The Police | 3.907.543.321 |
| 22 | 22 | Iris | The Goo Goo Dolls | 3.900.229.401 |
| 23 | 23 | Something Just Like This | The Chainsmokers com Coldplay | 3.855.608.135 |
| 24 | 24 | Another Love | Tom Odell | 3.791.038.568 |
| 25 | 25 | Say You Won't Let Go | James Arthur | 3.755.250.760 |
| 26 | 26 | Counting Stars | OneRepublic | 3.749.853.494 |
| 27 | 27 | Take Me To Church | Hozier | 3.669.275.699 |
| 28 | 28 | Locked Out of Heaven | Bruno Mars | 3.633.737.873 |
| 29 | 29 | Mr. Brightside | The Killers | 3.632.974.740 |
| 30 | 30 | Viva La Vida | Coldplay | 3.631.884.157 |
| 31 | 31 | Photograph | Ed Sheeran | 3.631.237.573 |
| 32 | 32 | Can't Hold Us | Macklemore & Ryan Lewis com Ray Dalton | 3.606.069.400 |
| 33 | 33 | Just the Way You Are | Bruno Mars | 3.588.784.787 |
| 34 | 34 | Dance Monkey | Tones And I | 3.553.671.782 |
| 35 | 35 | Cruel Summer | Taylor Swift | 3.548.915.028 |
| 36 | 36 | Die For You | The Weeknd | 3.525.301.504 |
| 37 | 37 | That's What I Like | Bruno Mars | 3.497.021.505 |
| 38 | 38 | rockstar | Post Malone com 21 Savage | 3.494.326.526 |
| 39 | 39 | In the End | Linkin Park | 3.489.581.693 |
| 40 | 40 | Señorita | Shawn Mendes com Camila Cabello | 3.484.270.586 |
| 41 | 41 | Watermelon Sugar | Harry Styles | 3.451.361.348 |
| 42 | 42 | Love Yourself | Justin Bieber | 3.442.429.671 |
| 43 | 43 | Billie Jean | Michael Jackson | 3.402.350.302 |
| 44 | 44 | When I Was Your Man | Bruno Mars | 3.382.175.425 |
| 45 | 45 | Don’t Start Now | Dua Lipa | 3.375.356.417 |
| 46 | 46 | Circles | Post Malone | 3.354.202.991 |
| 47 | 47 | Bohemian Rhapsody | Queen | 3.349.245.196 |
| 48 | 48 | Let Me Love You | DJ Snake com Justin Bieber | 3.319.457.013 |
| 49 | 49 | Without Me | Eminem | 3.317.665.341 |
| 50 | 50 | Wake Me Up | Avicii | 3.302.155.335 |
| 51 | 51 | Treat You Better | Shawn Mendes | 3.287.953.469 |
| 52 | 52 | Thinking out Loud | Ed Sheeran | 3.286.798.924 |
| 53 | 53 | goosebumps | Travis Scott com Kendrick Lamar | 3.283.528.168 |
| 54 | 54 | Creep | Radiohead | 3.282.868.599 |
| 55 | 55 | All The Stars | Kendrick Lamar com SZA | 3.272.462.912 |
| 56 | 56 | Beautiful Things | Benson Boone | 3.271.186.330 |
| 57 | 57 | Espresso | Sabrina Carpenter | 3.271.087.982 |
| 58 | 58 | All Of Me | John Legend | 3.259.974.942 |
| 59 | 59 | Stressed Out | Twenty One Pilots | 3.250.542.224 |
| 60 | 60 | Lucid Dreams | Juice WRLD | 3.247.697.295 |
| 61 | 61 | God's Plan | Drake | 3.246.718.795 |
| 62 | 62 | Do I Wanna Know? | Arctic Monkeys | 3.244.322.479 |
| 63 | 63 | The Hills | The Weeknd | 3.233.106.669 |
| 64 | 64 | Shallow | Lady Gaga com Bradley Cooper | 3.226.313.166 |
| 65 | 65 | Wonderwall | Oasis | 3.221.046.416 |
| 66 | 66 | See You Again | Tyler, The Creator com Kali Uchis | 3.215.628.288 |
| 67 | 67 | Demons | Imagine Dragons | 3.211.158.115 |
| 68 | 68 | Smells Like Teen Spirit | Nirvana | 3.197.487.303 |
| 69 | 69 | Thunder | Imagine Dragons | 3.168.142.328 |
| 70 | 70 | Unforgettable | French Montana com Swae Lee | 3.163.908.355 |
| 71 | 71 | 505 | Arctic Monkeys | 3.159.922.331 |
| 72 | 72 | Seven | Jung Kook com Latto | 3.158.670.431 |
| 73 | 73 | Sorry | Justin Bieber | 3.156.698.112 |
| 74 | 75 | No Role Modelz | J. Cole | 3.115.291.086 |
| 75 | 76 | End of Beginning | Djo | 3.104.802.658 |
| 76 | 77 | Lose Yourself | Eminem | 3.090.507.769 |
| 77 | 78 | There's Nothing Holdin' Me Back | Shawn Mendes | 3.086.712.196 |
| 78 | 79 | The Scientist | Coldplay | 3.085.481.182 |
| 79 | 80 | Don't Stop Believin' | Journey | 3.081.639.015 |
| 80 | 81 | Dreams | Fleetwood Mac | 3.049.621.882 |
| 81 | 82 | Flowers | Miley Cyrus | 3.043.416.993 |
| 82 | 83 | HUMBLE. | Kendrick Lamar | 3.030.648.123 |
| 83 | 84 | drivers license | Olivia Rodrigo | 3.028.011.483 |
| 84 | 85 | Numb | Linkin Park | 3.014.272.745 |
| 85 | 86 | Take on Me | a-ha | 3.014.225.575 |
| 86 | 87 | bad guy | Billie Eilish | 3.011.589.505 |
| 87 | 88 | One Of The Girls | The Weeknd com JENNIE, Lily-Rose Depp | 2.989.927.911 |
| 88 | 89 | 7 rings | Ariana Grande | 2.983.823.955 |
| 89 | 90 | Sweet Child O' Mine | Guns N' Roses | 2.983.669.150 |
| 90 | 91 | Kill Bill | SZA | 2.955.772.109 |
| 91 | 92 | Let Her Go | Passenger | 2.950.421.210 |
| 92 | 93 | Save Your Tears | The Weeknd | 2.918.898.643 |
| 93 | 94 | Payphone | Maroon 5 com Wiz Khalifa | 2.895.016.743 |
| 94 | 95 | Cold Heart | Elton John com Dua Lipa, PNAU | 2.867.390.414 |
| 95 | 96 | Lean On | Major Lazer com MØ, DJ Snake | 2.863.342.642 |
| 96 | 97 | Danza Kuduro | Don Omar com Lucenzo | 2.862.221.491 |
| 97 | 98 | Uptown Funk | Mark Ronson com Bruno Mars | 2.861.807.226 |
| 98 | 99 | Africa | TOTO | 2.845.789.512 |
| 99 | 100 | One Kiss | Calvin Harris com Dua Lipa | 2.842.457.094 |
| 100 | 101 | Don't Stop Me Now | Queen | 2.837.446.948 |
| 101 | 102 | We Don't Talk Anymore | Charlie Puth com Selena Gomez | 2.835.229.862 |
| 102 | 103 | Somewhere Only We Know | Keane | 2.806.559.958 |
| 103 | 104 | Night Changes | One Direction | 2.804.665.369 |
| 104 | 105 | LA CANCIÓN | J Balvin com Bad Bunny | 2.794.868.225 |
| 105 | 106 | Everybody Wants To Rule The World | Tears For Fears | 2.792.272.162 |
| 106 | 107 | Hips Don't Lie | Shakira com Wyclef Jean | 2.782.963.489 |
| 107 | 108 | Someone Like You | Adele | 2.771.444.084 |
| 108 | 109 | We Found Love | Calvin Harris com Rihanna | 2.765.489.535 |
| 109 | 110 | good 4 u | Olivia Rodrigo | 2.764.667.144 |
| 110 | 111 | Happier | Marshmello com Bastille | 2.746.113.362 |
| 111 | 112 | Lose Control | Teddy Swims | 2.745.635.386 |
| 112 | 113 | APT. | ROSÉ com Bruno Mars | 2.725.825.190 |
| 113 | 114 | Gangsta's Paradise | Coolio com L.V. | 2.724.298.514 |
| 114 | 115 | Levitating | Dua Lipa | 2.721.516.310 |
| 115 | 116 | SICKO MODE | Travis Scott com Drake | 2.715.931.719 |
| 116 | 117 | Lush Life | Zara Larsson | 2.710.036.279 |
| 117 | 118 | Attention | Charlie Puth | 2.704.319.680 |
| 118 | 119 | Me Rehúso | Danny Ocean | 2.700.193.721 |
| 119 | 120 | The Less I Know The Better | Tame Impala | 2.699.375.582 |
| 120 | 121 | Stitches | Shawn Mendes | 2.698.894.285 |
| 121 | 122 | Apocalypse | Cigarettes After Sex | 2.692.979.815 |
| 122 | 123 | Blank Space | Taylor Swift | 2.689.926.213 |
| 123 | 124 | 7 Years | Lukas Graham | 2.677.456.963 |
| 124 | 125 | Somebody That I Used To Know | Gotye com Kimbra | 2.677.066.964 |
| 125 | 126 | New Rules | Dua Lipa | 2.676.291.058 |
| 126 | 127 | Pumped Up Kicks | Foster The People | 2.672.526.364 |
| 127 | 128 | I'm Not The Only One | Sam Smith | 2.661.715.617 |
| 128 | 129 | Mockingbird | Eminem | 2.661.690.920 |

<!-- tabela:fim -->

---

## Como o chaveamento funciona

### Rodadas

| # | Rodada | Músicas | Confrontos |
|---|---|---|---|
| 1 | Rodada de 128 | 128 | 64 |
| 2 | Rodada de 64 | 64 | 32 |
| 3 | Rodada de 32 | 32 | 16 |
| 4 | Oitavas de final | 16 | 8 |
| 5 | Quartas de final | 8 | 4 |
| 6 | Semifinais (Final Four) | 4 | 2 |
| 7 | Grande final | 2 | 1 |

São 127 confrontos. Os nomes seguem a convenção do futebol: "oitavas" são as 16 últimas, "quartas" as 8, e a Final Four são as semifinais.

### Formato 1: cabeças de chave (padrão)

A ordem dos slots da primeira rodada é construída de forma recursiva: começando com `[1, 2]`, cada cabeça `s` de um chaveamento de tamanho `n/2` passa a enfrentar `n + 1 − s` no chaveamento de tamanho `n`. Para 128 isso gera `1×128, 64×65, 32×97, 33×96, ...`, a mesma lógica do March Madness. Consequências:

- a soma das cabeças em todo confronto da primeira rodada é 129;
- as cabeças 1 e 2 só podem se encontrar na final; 1, 2, 3 e 4 só nas semifinais;
- se as favoritas vencerem sempre, as semifinais são 1×4 e 2×3.

O chaveamento é dividido em quatro **lados** de 32 músicas (Lado A com a cabeça 1, B com a 4, C com a 2 e D com a 3). O vencedor de cada lado vai à Final Four: A enfrenta B e C enfrenta D.

### Formato 2: sorteio salvo

As 128 músicas são embaralhadas (Fisher–Yates) por um gerador pseudoaleatório determinístico (mulberry32) iniciado com um número sorteado uma única vez. O número e a ordem resultante ficam salvos, então recarregar a página nunca muda os confrontos. Antes do primeiro voto dá para *Sortear de novo*; depois do primeiro voto o formato fica travado.

### Escolhas, correções e desfazer

O estado guarda só duas coisas: a ordem dos 128 slots e a vencedora de cada confronto decidido. As participantes de qualquer confronto são sempre **calculadas** a partir disso, nunca copiadas. Por isso o chaveamento não pode exibir vencedoras inconsistentes.

- **Votar duas vezes no mesmo confronto** não faz nada: a segunda escolha igual é ignorada, e os botões ficam desativados durante a animação.
- **Trocar um resultado antigo** muda a participante do confronto seguinte. Esse confronto e todos os que dependem dele são apagados em cascata, e o site avisa antes quantos resultados serão perdidos. Uma música eliminada nunca reaparece onde não deveria.
- **Desfazer** guarda, para cada alteração, a escolha anterior e tudo o que ela apagou; desfazer restaura exatamente o estado anterior. Dá para desfazer em sequência até o início.
- **Tocar** é um botão separado do voto e nunca registra uma escolha.

### Persistência

Tudo é salvo no `localStorage` a cada voto:

| Chave | Conteúdo |
|---|---|
| `st128:state:v1` | as 128 músicas usadas, formato, número do sorteio, ordem dos confrontos, vencedoras e histórico para desfazer |
| `st128:links:v1` | links do Spotify adicionados por você (sobrevivem à reinicialização) |
| `st128:covers:v1` | endereços das capas oficiais já carregadas |
| `st128:settings:v1` | preferência de avanço automático |

Ao abrir o site, o estado salvo é validado: músicas, ordem e cada vencedora. Resultados incoerentes são descartados com aviso; um estado ilegível é copiado para `st128:state:backup` antes de um novo torneio começar. Se o torneio for alterado em outra aba, as demais se atualizam em vez de sobrescrever o progresso. Se o navegador bloquear o armazenamento (modo privado restrito), um aviso explica que o progresso vale só até fechar a aba.

**Reiniciar** pede confirmação e apaga só o torneio; a lista de músicas e os links continuam.

---

## Telas

- **Início:** nome, explicação, participantes, fase atual, confrontos restantes, progresso por rodada, escolha do formato e reinício.
- **Confronto:** as duas músicas lado a lado (empilhadas no celular), com capa, cabeça de chave, posição histórica, streams, *Tocar* (player do Spotify) e *Escolher vencedora*; comparação de streams; navegação entre confrontos; desfazer; tela cheia para votar em grupo num telão.
- **Chaveamento:** os quatro lados e a Final Four, com classificadas, eliminadas e o próximo voto destacados. Cada confronto pronto é clicável.
- **Músicas:** busca por nome e por artista (inclui participações), ordenação por ranking, streams ou nome, filtro por situação (aguardando, classificada, eliminada, campeã) e links.
- **Estatísticas:** totais, rodada atual, progresso, campeã, artistas com mais músicas vivas e a maior surpresa.
- **Campeã:** capa, dados, mensagem, caminho até o título com as sete adversárias derrotadas e novo torneio.
- **Dados:** fonte e data, links, importação e exportação.

**Atalhos na tela de confronto:** `1` e `2` escolhem a vencedora, `←` e `→` trocam de confronto, `Z` desfaz.

---

## Como atualizar os dados no futuro

### Automático (recomendado)

```bash
node tools/atualizar-dados.mjs
```

O script baixa o ranking do Kworb, descarta faixas que não são música e duplicatas, pega as 128 primeiras, mantém os IDs do Spotify e as participações já cadastradas, busca nas páginas de artista do Kworb o ID das músicas que entraram e regrava `data/songs.json`, `data/songs.js` e a tabela deste README. No final, lista o que entrou e o que saiu. Se uma música nova entrar sem participações cadastradas, ele avisa para você conferir.

Também aceita uma cópia salva da página: `node tools/atualizar-dados.mjs pagina-kworb.html`.

> O script foi testado contra a página ao vivo do Kworb em 14/10/2026. Se o Kworb mudar o HTML, o script para com uma mensagem clara em vez de gravar dados ruins.

Um workflow do GitHub Actions (`.github/workflows/atualizar-dados.yml`) roda o script uma vez por dia e só faz commit quando os dados mudam. Como os streams mudam todo dia, na prática há um commit quase diário.

Um torneio em andamento continua com as músicas com que começou. Quando houver dados novos, a página *Dados* oferece começar um torneio novo com eles.

### Manual

Edite `data/songs.json` e depois recrie a cópia para uso sem servidor:

```bash
node -e "const d=require('./data/songs.json');require('fs').writeFileSync('data/songs.js','window.SPOTIFY_TOP128_DATA = '+JSON.stringify(d,null,2)+';\n')"
```

### Importando pelo site

Na página *Dados*, escolha um arquivo. O site valida antes de usar e lista os problemas encontrados.

**JSON:** mesmo formato de `data/songs.json`:

```json
{
  "meta": { "referenceDate": "2026-10-12", "source": { "name": "...", "url": "..." } },
  "songs": [
    { "id": "kw-001", "rank": 1, "title": "Blinding Lights", "artist": "The Weeknd",
      "features": [], "streams": 5629909555, "dailyStreams": 1553322, "spotifyId": null }
  ]
}
```

**CSV:** separado por vírgula ou ponto e vírgula, com cabeçalho. Obrigatórias: `rank, title, artist, streams`. Opcionais: `features` (nomes separados por `;` ou `|`), `spotify_id` (aceita link, URI `spotify:track:` ou ID), `daily`.

```csv
rank,title,artist,features,streams,spotify_id
1,Blinding Lights,The Weeknd,,5629909555,
6,One Dance,Drake,Wizkid; Kyla,4511040864,
```

**Regras de validação:** exatamente 128 músicas; nome, artista, posição e streams obrigatórios; posições e identificadores únicos; a mesma música (artista + título) não pode aparecer duas vezes; links do Spotify inválidos são ignorados com aviso; streams fora de ordem decrescente geram aviso.

---

## Testes realizados

### Automatizados (`node --test`)

Rode na raiz do projeto. No Node 22 ou mais novo, `node --test tests/` não funciona, porque o argumento é tratado como padrão de arquivo; use `node --test` sem argumentos ou `node --test tests/*.test.js`.

Lógica do torneio (`tests/core.test.js`):

1. Os dados padrão têm exatamente 128 músicas únicas, com fonte, data e streams válidos.
2. A ordem de cabeças de chave segue 1×128, 64×65..., com 1 e 2 em metades opostas e 1 a 4 em quartos diferentes.
3. Com as favoritas sempre vencendo, as semifinais são 1×4 e 2×3 e a final é 1×2.
4. O torneio completo tem 127 confrontos, uma campeã, 127 eliminadas e um caminho de 7 vitórias.
5. Repetir a mesma escolha não conta duas vezes.
6. Não aceita voto em confronto incompleto, inexistente ou em música de fora do confronto.
7. Trocar um resultado da primeira rodada apaga as 6 rodadas dependentes e nenhuma eliminada reaparece.
8. Desfazer restaura exatamente o estado anterior, inclusive o que foi apagado em cascata.
9. O sorteio é determinístico com o mesmo número e muda com outro.
10. O estado sobrevive a salvar e recarregar sem alterações.
11. Um estado adulterado é reparado (vencedoras impossíveis descartadas) ou recusado (ordem inválida).
12. A validação recusa listas com 127 músicas, duplicadas ou sem streams.
13. Links do Spotify: aceita link, link com `intl-pt`, URI e ID; recusa álbum, outros sites e `javascript:`.
14. CSV com aspas, vírgula no nome do artista, ponto e vírgula como separador e participações.

Script de atualização (`tests/atualizar-dados.test.js`):

1. Lê a tabela de texto do ranking do Kworb (formato da página ao vivo).
2. Lê o índice de artistas e a página de músicas de cada artista.
3. Escolhe a versão certa da faixa pelo título e pelos streams, e deixa sem ID quando nada bate.
4. Regrava a tabela do README entre os marcadores.

### Ponta a ponta no navegador (Chromium headless, 46 de 46 verificações)

Torneio completo até a campeã; primeiro confronto 1×128; links com `target="_blank"` e `rel="noopener noreferrer"`; abrir o Spotify não registra voto; destaque da vencedora e da eliminada; avanço automático e manual; atalhos de teclado sem voto duplo; progresso após recarregar; sorteio salvo após recarregar; confirmação com contagem ao trocar resultado; desfazer pelo botão e pela tecla Z; voto feito em outra aba preservado; busca por música e artista; filtros e ordenação; link inválido recusado e link válido salvo; estatísticas; importação recusando lista incompleta; reinício cancelado e confirmado; estado corrompido com aviso; ausência de rolagem horizontal no celular (390 px) em todas as telas; site funcionando aberto direto do arquivo (`file://`); nenhum erro de JavaScript no console.

---

## Limitações conhecidas

- **Músicas novas no ranking** só ganham link direto se o artista estiver na lista de artistas do Kworb. Se o script não achar o ID, ele avisa e o botão vira *Vincular faixa*.
- **Capas oficiais** usam o oEmbed público do Spotify, chamado pelo navegador. Se o Spotify bloquear a requisição (por política de CORS ou limite de uso), a capa gerada continua sendo exibida.
- **Os números mudam todo dia.** Os streams são uma foto do dia da última atualização; o site sempre mostra a data de referência.
- **Fonte tipográfica** (Archivo) vem do Google Fonts. Sem internet, o site usa uma fonte condensada do sistema e continua funcionando.
- **Progresso por navegador:** o torneio fica no `localStorage` daquele navegador e aparelho; não há sincronização entre dispositivos.
- **Reprodução de áudio** não acontece dentro do site, de propósito: a música abre no Spotify.

Projeto de fãs, sem vínculo com o Spotify ou com o Kworb.
