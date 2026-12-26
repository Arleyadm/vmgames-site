---
id: 2026-12-26-godot-coordenadas-locais-globais
slug: godot-coordenadas-locais-globais
titulo: "Coordenadas nos games: por que um objeto acompanha outro quando ele gira"
subtitulo: "Um objeto pode ter uma posição medida em relação ao mundo ou em relação a outro objeto."
resumo: "Um objeto pode ter uma posição medida em relação ao mundo ou em relação a outro objeto."
status: publicado
tipo: guia
categoria: guias
tags: [games, curiosidades, desenvolvimento]
autor: arley
publicado_em: 2026-12-26T09:38:00-03:00
destaque: false
confiabilidade: confirmado
capa:
  arquivo: capas/publicar-jogo-steam-custos-steam-direct-real.webp
  alt: "Computador de mesa para jogos de PC"
  legenda: "Computador de mesa para jogos de PC."
  credito: "Brian Wong / Wikimedia Commons"
  licenca: CC BY-SA 2.0
fontes:
  - url: "https://docs.godotengine.org/en/stable/tutorials/2d/2d_transforms.html"
    veiculo: Godot
    titulo: "Documentação oficial"
    tipo: primaria
    consultado_em: 2026-12-26T09:38:00-03:00
seo:
  titulo: "Coordenadas nos games: por que um objeto acompanha outro quando ele gira"
  descricao: "Um objeto pode ter uma posição medida em relação ao mundo ou em relação a outro objeto."
origem: manual
---

Um objeto pode ter uma posição medida em relação ao mundo ou em relação a outro objeto. Imagine uma seta desenhada acima de um carro. Se a seta estiver presa ao carro, ela pode acompanhá-lo mesmo quando o carro muda de direção.

## Na prática

Pense no canhão de uma nave. Sua posição local indica o deslocamento em relação ao centro da nave. Para criar o disparo no espaço do jogo, é preciso considerar também a posição e a rotação da nave. Assim, o projétil começa na boca do canhão mesmo durante uma curva.

## O que conferir

Essa distinção também aparece na interface. Um ícone preso à tela continua no mesmo canto quando a câmera anda. Um ícone preso a um personagem muda de lugar na tela porque acompanha a posição dele no mundo.
