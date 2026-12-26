---
id: 2026-12-26-loop-jogo-atualizacao-desenho
slug: loop-jogo-atualizacao-desenho
titulo: "Como funciona o loop de um jogo: entrada, atualização e desenho"
subtitulo: "Durante uma partida, o jogo repete um ciclo de trabalho."
resumo: "Durante uma partida, o jogo repete um ciclo de trabalho."
status: publicado
tipo: guia
categoria: guias
tags: [games, curiosidades, desenvolvimento]
autor: arley
publicado_em: 2026-12-26T09:39:00-03:00
destaque: false
confiabilidade: confirmado
capa:
  arquivo: capas/60-fps-120-fps-diferenca-games-real.webp
  alt: "Mesa com dois monitores, teclado e mouse"
  legenda: "Mesa com dois monitores, teclado e mouse."
  credito: "Elimende Inagella / Wikimedia Commons"
  licenca: CC BY-SA 4.0
fontes:
  - url: "https://developer.mozilla.org/en-US/docs/Games/Anatomy"
    veiculo: MDN Web Docs
    titulo: "Documentação oficial"
    tipo: primaria
    consultado_em: 2026-12-26T09:39:00-03:00
seo:
  titulo: "Como funciona o loop de um jogo: entrada, atualização e desenho"
  descricao: "Durante uma partida, o jogo repete um ciclo de trabalho."
origem: manual
---

Durante uma partida, o jogo repete um ciclo de trabalho. Ele lê ou processa comandos, atualiza o estado do mundo e apresenta uma imagem. O ciclo permite que um botão pressionado se transforme em movimento visível na tela.

## Na prática

Em uma corrida, o acelerador altera a velocidade e a simulação estima a posição seguinte do carro. A etapa de desenho usa esse estado para montar o quadro que aparece no monitor. Uma imagem pode chegar tarde por diversos motivos, inclusive por uma atualização mais cara do que as anteriores.

## O que conferir

Muitos jogos separam a frequência da simulação da frequência de apresentação. Isso permite atualizar a física em intervalos regulares mesmo quando os quadros variam. Para quem está aprendendo a programar jogos, um teste útil é fazer o mesmo movimento em duas taxas de quadros e comparar a distância percorrida no mesmo intervalo.
