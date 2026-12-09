
---

![[Pasted image 20261208003416.png]]

---

Fred oficial no NovelAI, aprovado pelo Tlum em 2026-12-08 ("GG, perfeito, não tem o que mudar, já quero usar no livro").
Imagem: `Fred 02 - padrinho NovelAI (aprovado).png`. Histórico dos testes: `novelai/Rascunho do Fred no NovelAI.md`.

Estilo: rabiscado, cor chapada, "parecido com ToG no espírito, mas nosso". O Tlum decidiu seguir esse estilo em vez de perseguir o ToG.

## Como foi feito
1. Geração base: NovelAI Diffusion V5, seed **3096994342**, 832×1216, Steps 23, Guidance 7, karras. Prompt base = o de baixo sem a última frase.
2. Inpaint só da boca (Image2Image → Inpaint), prompt com "Slight confident smirk, one corner of his mouth raised." (nariz preservado).
3. Segundo inpaint da boca em cima do anterior, com a frase final abaixo (seed do resultado: 1370457007).
Dica: arrastar o PNG no NovelAI → Import Metadata recupera tudo.

## Prompt
```
1boy, solo, adult, full body, standing, simple background, white background, flat color, no shading, rough lineart, thick uneven ink lines, sketchy brush pen lines, minimal detail,
Tall, lean, slightly athletic young Brazilian man, mixed-race pardo skin like coffee with milk, slightly long face, narrow chin. Half-lidded vivid violet eyes, relaxed bored confident look. Very short dark brown hair on top with a high skin fade on the sides. Small silver hoop piercings: one on the eyebrow, one on the lower lip corner, small rings on the ears. Charcoal groomsman suit, white dress shirt, dark tie, small white flower boutonniere. One hand in his trouser pocket, the other scratching the corner of his mouth with the tip of his index finger. Cocky, street-smart, relaxed. Wide cocky grin showing his teeth, one corner of his mouth raised higher.
```

## Undesired Content
(o NovelAI soma o preset padrão de UC na frente)
```
long hair, bangs, big hoop earrings, gauges, muscular, skinny, pale skin, dark skin, gradient, glossy, shading, realistic, 3d, text, watermark, multiple boys, child, nsfw
```

## Para outros personagens
Manter a primeira linha (estilo) igual; trocar o bloco de descrição do personagem, roupa e pose.
