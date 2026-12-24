# UID-000 — Adequação AdsGram cláusula 11

Data: 24/12/2026. Base autorizada: commit `fc420a51fba6e852754df51f75d4a422d19ebb16`.
Backup/rollback: branch `backup-miniapp-2026-12-24-1956-pre-requisitos-adsgram`.

## O que foi adequado sem remover mecânica

- Duelo 1×1, duelo de duplas e batalha 3×3 usam seletor de cartas possuídas de todos os universos.
- Carta bloqueada continua visível na coleção, mas não luta.
- Mão de batalha tem 4 cartas diferentes, escolhidas pelo jogador e salvas em `P.loadout.battleIds` no estado do servidor.
- Seleção de duelo e dupla também é salva em `P.loadout`.
- MAX GRADE fica em Wedding/MARRY. A carta MAX completa é desenhada inteira, sem corpo grade C. Ela só entra em luta se a carta base estiver possuída e o jogador selecionar a MAX deliberadamente.
- Moldura 000 recebe selo corrigido `000 / MAX GRADE` no topo.
- Botão de três pontinhos abre guia com Meme Guide e Wedding separados, sem reduzir a barra TAP, MARRY, ALBUM, DUEL, BATTLE, FORGE e SHOP.
- Meme Guide usa cartas fora de Wedding/MAX, com voto APPROVE ou FREAK OUT salvo no estado do jogador e caminho grátis pelo TAP/CARDS.
- Anúncio recompensado continua opcional, com recompensa clara e crédito somente após conclusão confirmada. O bloco AdsGram 67439 permanece `active:false` até nova aprovação; nenhum anúncio recusado é chamado.
- Open Telegram fora do Telegram abre nova aba/janela. Dentro do Telegram usa link nativo. Nunca carrega `t.me` dentro do iframe do itch.io.

## Preservado

TAP, MARRY, ALBUM, DUEL, PAIR DUELS, BATTLE, FORGE, SHOP, Boost, envelopes, cartas, fusão/forja, Imbuir/Desimbuir, sigilo, multiplayer, leilão, Stars, som, gemas, loading/tutorial, verso de duelo, batalha 3×3, duelo 1×1, dupla 2×2, catálogo, runas, naipes, inventário, Season e progresso dos jogadores.

## itch.io

Configurar o embed em portrait **420×760**, com o botão Open Telegram visível. A build publicada deve sair do commit aprovado no Git/HF, nunca de arquivo local como fonte.

## Antes de reenviar AdsGram

1. Commit autorizado no Git e sincronização HF/superfícies a partir desse commit.
2. Prova pública: abrir, TAP, MARRY, ALBUM, DUEL com carta não-casamento, dupla, BATTLE com mão salva, FORGE, SHOP, Meme Guide, Wedding MAX e Open Telegram no itch.io.
3. Prints antes/depois conferidos.
4. Só então pedir revisão/reenviar citando plataforma 62723 e bloco 67439.
5. Se houver regressão, parar e usar rollback seguro para a branch de backup.

## Testes executados antes do commit (24/12/2026)

Ambiente controlado executando o script real do patch, com estado de jogador
de teste e API simulada somente no teste (nenhum dado real alterado):

- Boot: 291/291 imagens, 0 erros, créditos preservados.
- TAP: clique no coração contou 321 -> 322.
- Três pontinhos: abriu menu; Meme Guide abriu, voto APPROVE salvou;
  Wedding abriu separado; coleção MAX mostrou só cartas MAX.
- MARRY, ALBUM, FORGE e SHOP abriram pelas abas reais.
- DUEL: seletor amplo mostrou cartas possuídas de vários universos;
  filtro MAX mostrou Debra/Joyce/Starlight/Wednesday MAX; Debra MAX foi
  escolhida, salva no loadout e atacou causando dano.
- DUO 2x2: Dexter entrou na dupla e salvou no loadout.
- BATTLE 3x3: mão foi remontada para Chun-Li, Ryu, Eleven, Dexter,
  salvou no loadout, carta da mão foi selecionada e jogada causando dano.
- Carta bloqueada (Lydia MAX sem posse) foi recusada: "Locked cards
  cannot fight".
- AdsGram recusado continua inativo: clique em anúncio opcional não
  creditou Boost e mostrou "coming soon — approval pending".
- Open Telegram dentro do Telegram chamou a rota nativa para
  https://t.me/copieimeupromptbot?startapp. Fora do Telegram o código usa
  nova aba/janela (`window.open(..., '_blank', 'noopener,noreferrer')`),
  sem carregar t.me dentro de iframe.

Defeitos encontrados pelo teste e corrigidos no próprio patch:

1. Clique nos três pontinhos/ajuda na tela TAP caía no coração.
2. Loadout salvo antigo sobrescrevia a carta recém-escolhida ao iniciar
   duelo/dupla; agora o salvo hidrata uma vez e a escolha atual vence.
3. Mão de batalha não aceitava reordenar cartas já presentes; agora
   escolher carta de outro slot troca os slots, sem duplicar.
4. Seletor abria com MAX no topo; agora cartas possuídas não-MAX vêm
   primeiro e MAX fica no filtro próprio/Wedding.

Limite honesto: o Chromium local desta máquina não abriu a porta de
controle para screenshot automatizado do canvas. Os prints de modelo
aprovados foram conferidos visualmente um a um (duelo, batalha, Meme
Guide e Wedding MAX). Screenshot público depois do commit continua
obrigatório antes de reenviar ao AdsGram.
