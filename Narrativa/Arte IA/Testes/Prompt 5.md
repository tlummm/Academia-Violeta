
---

![[Referência de rosto 05 — teste v5.png]]

---

# Prompt de estilo da webnovel (ChatGPT)

Guia de arte da webnovel: estilo inspirado no anime de Tower of God, 1ª temporada (2020), descrito em traços, sem citar a obra nem subir imagens dela no GPT.
Atualizado em 2026-12-04 (v6).

## Como usar
- Sempre numa **conversa nova** do ChatGPT, colando o prompt **inteiro** (o GPT não tem nenhum contexto nosso).
- O prompt tem blocos: **STYLE** (traço, fixo), **ANATOMY** (rosto, olhos e corpo, muda por personagem), **CHARACTER**, **SCENE** e **DO NOT**.
- Ajustes pequenos: pedir na mesma conversa, só o que muda. Mudança grande: conversa nova.
- Quando uma imagem acertar, salvar aqui como referência.

## Referências salvas
| Arquivo                                                           | O que é                                                                                                     |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `Referência de estilo 01 — protagonista genérico.png`             | Primeiro acerto de composição (estilo antigo, polido; não reproduzível exatamente)                          |
| `Referência de estilo 02 — ladina elfa (v2).png`                  | Primeiro acerto do traço ToG 1: linha falha, zero sombra, cabelo silhueta                                   |
| `Referência de estilo 03 — sacerdotisa (teste de reprodução).png` | Prova de que o estilo sai do prompt, do zero                                                                |
| `Referência de rosto 04 — teste v4.png`                           | Teste de rosto v4: tudo certo menos os olhos (2026-12-04)                                                   |
| `Referência de rosto 05 — teste v5.png`                           | **Melhor resultado até agora** (prompt v5): "o mais perto que chegamos", olho quase todo certo (2026-12-04) |

## O que já aprendemos (regras do traço)
1. **Zero sombra** no personagem; cor chapada. Exceções: a sombra opaca da pálpebra no olho e a sombra do queixo.
2. **Linha de tinta falha:** grossura variando, tremida, com falhas; nunca vetor limpo. Vale também para a linha de cima do olho.
3. **Cabelo como silhueta:** uma cor só, sem faixa de brilho, 3 a 5 linhas internas. Mas com 5 a 10 brilhinhos sutis e chapados em mechas pontuais, **curtos** (tamanho do brilho do nariz), nunca riscos longos seguindo a mecha.
4. **Cabelo e sobrancelha nunca tão escuros quanto a linha** (senão o contorno some).
5. **Pouco detalhe** em rosto e roupa; o olho é a parte mais trabalhada.
6. **Fundo simples e suave**, nunca realista.
7. **Olho (base Khun):** íris grande (~62% da largura do olho), contorno preto bem grosso; branco do olho branco puro (cinza só na faixa de sombra). Três cores na íris: (1) cor da íris, uma só, sem clarear embaixo; (2) faixa de sombra opaca da pálpebra no topo (escurece íris e branco); (3) pupila redonda com contorno próprio, num tom **bem** mais escuro que a sombra (quase preto, mas ainda colorido); e dentro dela uma bolinha preta **oval** (vertical), ~40% da pupila, mais perto do topo da pupila que do centro. Faixa fina de branco embaixo da íris. Brilho minúsculo em "C" com contorno preto, exceto no lado aberto, que se soma ao branco; na diagonal de baixo e **sempre na mesma posição nos dois olhos** (uma luz só).
8. **Sobrancelha** média, levemente curva, pontas afinadas; fina só como traço de personagem.
9. **Nariz** com tracinho, furinho de narina e leve brilho no topo; **boca** com a linha cortada no meio.
10. **Pescoço** fino; **sombra do queixo** horizontal, espalhando até o contorno do lado para onde o rosto vira, em tom de pele mais escuro (escolha nossa, diferente do ToG, que usa preto). Orelha mais detalhada que o ToG também é escolha nossa.
11. **Anatomia é livre por personagem** (olho grande, pequeno, de ponto, sem olho, chibi, aberração): o STYLE nunca muda.

## Avaliação do teste de rosto 05 (Tlum, 2026-12-04)
"Foi mais perto que chegamos full." Olho quase todo certo: íris grande, contorno grosso, branco limpo, brilho em "C" com contorno e na mesma posição nos dois olhos.
Problemas: brilhinhos do cabelo saíram como linhas longas seguindo a mecha (sem sentido); pupila da mesma cor da sombra da íris (pediu mais escura); bolinha preta pequena e centralizada, deveria ser oval, ~40% da pupila e mais perto do topo da pupila.
Corrigido no prompt v6 abaixo.

## Prompt atual de teste de rosto (v6, completo)

```
Create a 2D anime character face study that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (rendering only, fixed):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: none on skin and hair, except the chin shadow described below. Only flat solid color fills inside the lines.
- Hair: a strong silhouette shape in one single flat color, no highlight band, only 3 to 5 decisive strand lines. Add 5 to 10 very small, subtle flat highlight marks on a few individual strands only: SHORT tiny slivers or ticks of lighter color, each no longer than the small highlight on the nose, placed near the edge of a strand. Never long streaks or lines running along the strands.
- Hair and eyebrows must never be as dark as the black lineart: always a distinctly lighter flat color so the outline stays readable.
- Detail: minimal. The eyes are the most detailed part of the face.
- Palette: bright, clean, saturated flat colors.

ANATOMY:
Realistic young adult proportions, stylized and slightly long face, narrow chin.
Neck: slim and natural for a young adult, clearly narrower than the jaw.
Chin shadow: one flat, mostly horizontal shadow shape under the jaw in a darker skin tone; it spreads sideways and merges into the neck outline on the side the face is turned toward.
Nose: small, one or two short rough lines, a tiny nostril mark, one small flat light highlight on the top of the nose bridge.
Mouth: a thin line slightly broken in the middle, drawn as two short strokes with a tiny gap.

EYES (most important part, follow exactly):
- Size: large almond shape. The iris is BIG, about 62% of the eye's width, its top cut off by the upper eyelid, with only a thin band of white visible below it.
- White of the eye: pure clean white, not grayish. Only the eyelid shadow area is gray.
- Iris outline: a VERY THICK solid black circle line, clearly thicker than the face lines.
- Exactly three flat colors inside the iris, plus black:
  1. The iris main color: ONE single flat vivid color filling the iris. No lighter color at the bottom of the iris.
  2. The eyelid shadow: one fully opaque flat band at the top of the eye, a darker shade of the iris color over the iris, continuing as gray over the top of the white.
  3. The pupil: a perfectly round circle in the center of the iris with its OWN black outline, filled with a VERY dark shade of the iris color (almost black but still visibly colored), much darker than the eyelid shadow band. The pupil and the eyelid shadow must be two clearly different colors.
  Inside the pupil: one solid black OVAL dot, vertical, about 40% of the pupil's width, placed in the upper part of the pupil (closer to the top edge of the pupil than to its center).
- Highlight: one tiny white shape on the lower edge of the iris, at a diagonal. It has a black outline drawn as an open "C"; the open side has no line and faces the white band below, so the highlight's white merges with the white of the eye.
- Lighting consistency: there is one single light source. The highlight is in EXACTLY the same position in BOTH eyes (for example, both at the lower-right of the iris, around 4 to 5 o'clock). Never mirrored, never pointing toward each other.
- Upper eyelid line: thick but rough and sketchy, uneven and slightly broken. Short, thin, broken lower lid line.
- Eyebrows: medium thickness, slightly curved, tapered or rounded ends, flat color clearly lighter than the black lineart, outlined.

CHARACTER:
A young adult man with short messy dark brown hair (clearly lighter than the black lines) and vivid green eyes, calm neutral expression, plain dark collar visible at the bottom.

SCENE:
Head-and-shoulders portrait, front three-quarter view, eye level, plain pure white background, nothing else in the image. Square format.

DO NOT:
No generic isekai or light novel look, no mirrored highlights in the two eyes, no grayish white of the eye, no small iris surrounded by white, no lighter color at the bottom of the iris, no pupil in the same color as the eyelid shadow, no tiny centered round dot in the pupil, no long highlight streaks in the hair, no pupil without outline, no highlight without outline, no thin iris outline, no thick neck, no black hair or eyebrows that merge with the lineart, no highlight band in the hair, no stray lines crossing the hair, no semi-transparent eyelid shadow, no gradients, no bloom, no glossy shine, no clean perfect vector lines, no painterly or realistic rendering, no 3D look, no text.
```

---

# Histórico (versões anteriores, para consulta)

## Prompt de teste de rosto v5 (gerou a Referência 05)

```
Create a 2D anime character face study that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (rendering only, fixed):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: none on skin and hair, except the chin shadow described below. Only flat solid color fills inside the lines.
- Hair: a strong silhouette shape in one single flat color, no highlight band, only 3 to 5 decisive strand lines. Add 5 to 10 very small, subtle flat highlight marks on a few individual strands only, like small slivers of lighter color, similar to the small highlight on the nose.
- Hair and eyebrows must never be as dark as the black lineart: always a distinctly lighter flat color so the outline stays readable.
- Detail: minimal. The eyes are the most detailed part of the face.
- Palette: bright, clean, saturated flat colors.

ANATOMY:
Realistic young adult proportions, stylized and slightly long face, narrow chin.
Neck: slim and natural for a young adult, clearly narrower than the jaw.
Chin shadow: one flat, mostly horizontal shadow shape under the jaw in a darker skin tone; it spreads sideways and merges into the neck outline on the side the face is turned toward.
Nose: small, one or two short rough lines, a tiny nostril mark, one small flat light highlight on the top of the nose bridge.
Mouth: a thin line slightly broken in the middle, drawn as two short strokes with a tiny gap.

EYES (most important part, follow exactly):
- Size: large almond shape. The iris is BIG, about 62% of the eye's width, its top cut off by the upper eyelid, with only a thin band of white visible below it.
- White of the eye: pure clean white, not grayish. Only the eyelid shadow area is gray.
- Iris outline: a VERY THICK solid black circle line, clearly thicker than the face lines.
- Exactly three flat colors inside the iris, plus black:
  1. The iris main color: ONE single flat vivid color filling the iris. No lighter color at the bottom of the iris.
  2. The eyelid shadow: one fully opaque flat band at the top of the eye, a darker shade of the iris color over the iris, continuing as gray over the top of the white.
  3. The pupil: a circle in the center with its OWN black outline, filled with a color clearly darker than the eyelid shadow color.
  Then, in the center of the pupil, one small solid black dot.
- Highlight: one tiny white shape on the lower edge of the iris, at a diagonal. It has a black outline drawn as an open "C"; the open side has no line and faces the white band below, so the highlight's white merges with the white of the eye.
- Lighting consistency: there is one single light source. The highlight is in EXACTLY the same position in BOTH eyes (for example, both at the lower-right of the iris, around 4 to 5 o'clock). Never mirrored, never pointing toward each other.
- Upper eyelid line: thick but rough and sketchy, uneven and slightly broken. Short, thin, broken lower lid line.
- Eyebrows: medium thickness, slightly curved, tapered or rounded ends, flat color clearly lighter than the black lineart, outlined.

CHARACTER:
A young adult man with short messy dark brown hair (clearly lighter than the black lines) and vivid green eyes, calm neutral expression, plain dark collar visible at the bottom.

SCENE:
Head-and-shoulders portrait, front three-quarter view, eye level, plain pure white background, nothing else in the image. Square format.

DO NOT:
No generic isekai or light novel look, no mirrored highlights in the two eyes, no grayish white of the eye, no small iris surrounded by white, no lighter color at the bottom of the iris, no pupil in the same color as the iris shadow, no pupil without outline, no highlight without outline, no thin iris outline, no thick neck, no black hair or eyebrows that merge with the lineart, no highlight band in the hair, no stray lines crossing the hair, no semi-transparent eyelid shadow, no gradients, no bloom, no glossy shine, no clean perfect vector lines, no painterly or realistic rendering, no 3D look, no text.
```


### Avaliação do teste de rosto 04 (Tlum, 2026-12-04)
Acertos: pescoço, traço, roupa, cabelo, nariz, boca, orelha e rosto "100% perfeitos". Só falta o olho.
Problemas: faltam brilhinhos sutis no cabelo; contorno da íris fino; "C" sem contorno; branco do olho acinzentado; íris pequena; pupila da mesma cor da sombra da íris, sem contorno; GPT pôs um verde mais claro embaixo da íris; brilhos virados em direções opostas nos dois olhos.
Corrigido no prompt v5 abaixo.


## Prompt de teste de rosto v4 (gerou a Referência 04)

```
Create a 2D anime character face study that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (rendering only, fixed):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: none on skin and hair, except the chin shadow described below. Only flat solid color fills inside the lines.
- Hair: a strong silhouette shape in one single flat color, no highlight band, no shine, only 3 to 5 decisive strand lines.
- Hair and eyebrows must never be as dark as the black lineart: always a distinctly lighter flat color so the outline stays readable.
- Detail: minimal. The eyes are the most detailed part of the face.
- Palette: bright, clean, saturated flat colors.

ANATOMY:
Realistic young adult proportions, stylized and slightly long face, narrow chin.
Neck: slim and natural for a young adult, clearly narrower than the jaw, not thick or muscular.
Chin shadow: one flat, mostly horizontal shadow shape under the jaw on the neck; it spreads sideways and merges into the neck outline on the side the face is turned toward. Not a vertical triangle.
Nose: small, drawn with one or two short rough lines, a tiny nostril mark, and one small flat light highlight on the top of the nose bridge.
Mouth: a thin line slightly broken in the middle, drawn as two short strokes with a tiny gap.
Eyes: large almond shape. The iris is big, about 62% of the eye's width, its top cut off by the upper eyelid. The iris must NOT touch the lower lid: there is always a clear band of white below it, so the bottom of the iris circle is fully visible.
Iris colors, from outside to inside: a THICK solid black outline; the light, vivid main iris color; a flat darker band at the top where the upper eyelid's fully opaque shadow falls (this same shadow also darkens the top of the white of the eye); in the center, a pupil area that is a circle of an even darker shade of the iris color, darker than the eyelid shadow; and inside it, a small solid black dot.
Highlight: one tiny white shape on the lower edge of the iris, placed diagonally (around 4 to 5 o'clock), outlined with a medium-weight black line drawn as an open "C" whose narrow, sharp opening faces the white band below, so its white flows into the white of the eye. Never cut by the eyelid.
Upper eyelid line: thick but rough and sketchy, uneven and slightly broken. Short, thin, broken lower lid line.
Eyebrows: medium thickness, slightly curved, tapered or rounded ends, flat color clearly lighter than the black lineart, outlined.

CHARACTER:
A young adult man with short messy dark brown hair (clearly lighter than the black lines) and light, vivid green eyes, calm neutral expression, plain dark collar visible at the bottom.

SCENE:
Head-and-shoulders portrait, front three-quarter view, eye level, plain pure white background, nothing else in the image. Square format.

DO NOT:
No generic isekai or light novel look, no thick neck, no vertical triangle chin shadow, no iris touching the lower eyelid, no highlight cut in half, no pupil in the same color as the iris shadow, no black hair or eyebrows that merge with the lineart, no stray lines crossing the hair, no semi-transparent eyelid shadow, no thick straight bar eyebrows, no gradients, no bloom, no glossy shine, no big highlights, no striped iris, no thin iris outline, no clean perfect vector lines, no painterly or realistic rendering, no 3D look, no text.
```


Referência aprovada: `Referência de estilo 01 - protagonista genérico.png` (Tlum, 2026-12-03).
Referência v2: `Referência de estilo 02 - ladina elfa (v2).png` (Tlum: "quase perfeito"). STYLE mantido exatamente como gerou essa imagem.
Reprodução confirmada (2026-12-03): sacerdotisa gerada do zero numa conversa nova com o mesmo STYLE, `Referência de estilo 03 - sacerdotisa (teste de reprodução).png`.
Pendente: teste só de olhos no futuro. O olho ainda parece "anime moderno em rabisco perfeito"; o resto do estilo está aprovado.
v2 (2026-12-03): STYLE refeito após a comparação ToG 1 x ToG 2 do Tlum: zero sombra, linha falha e irregular, cabelo como silhueta de cor única, pouco detalhe.
Usar sempre numa conversa nova. O bloco STYLE é fixo para todos os personagens; o bloco CHARACTER muda.

```
Create a 2D anime illustration that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (fixed for every character):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: NONE. No shadows, no gradients, no highlights, no rim light anywhere on the character (skin, hair, clothes). Only flat solid color fills inside the lines.
- Hair: read mainly as a strong silhouette shape. One single flat color, no highlight band, no shine. Very few strand lines, only 3 to 5 decisive ones. A different color only if it is a real dyed streak.
- Face and clothes: minimal detail. Only the lines that matter: few folds on clothes, few lines on the face.
- Faces: stylized and slightly long, narrow chin, small nose drawn with one or two short lines, thin mouth.
- Eyes (default for open-eyed characters): almond-shaped, thick solid black upper eyelid line, thin lower lid line, colored iris with a darker outer ring, black pupil, one sharp white highlight dot. The eyes are the most detailed part of the drawing.
- Palette: bright, clean, saturated flat colors.
- Proportions: realistic adult proportions, head not oversized, natural arm length.
- Background: simple and soft, painted with gentle color and little detail, never photorealistic or heavily textured.

CHARACTER:
A lean, tall man in his mid-twenties, messy dark brown hair, amber eyes. His eyes are his trait: narrow, heavy-lidded and half-closed, with a flat, thick upper eyelid line sitting low over the iris, a tired and calm, slightly unsettling stare. Thin, neutral, unimpressed mouth. Plain long-sleeved black tunic with a high collar, brown leather belt with a brass buckle, a long light beige hooded cloak fastened at the chest with a round clasp. He holds a plain steel longsword lowered at his side, the hand at upper-thigh height, away from the body.

SCENE:
Three-quarter view, slightly low angle, from head to upper thighs. Bright blue sky with white clouds, a golden wheat field, green bushes, and distant pale cliffs with a castle on top. 16:9.

DO NOT:
No generic isekai or light novel look, no shading, no gradients, no bloom, no glossy shine, no clean perfect vector lines, no painterly rendering on the character, no 3D look, no chibi or teenage proportions, no text.
```

## Para outro personagem
Trocar só o bloco CHARACTER e a SCENE. Se o personagem tiver olhos abertos, não descrever pálpebra pesada: o padrão do bloco STYLE já cobre.

## Prompt exato da Referência 02 (ladina elfa, teste de estilo, não cânone)

```
Create a 2D anime illustration that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (fixed for every character):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: NONE. No shadows, no gradients, no highlights, no rim light anywhere on the character (skin, hair, clothes). Only flat solid color fills inside the lines.
- Hair: read mainly as a strong silhouette shape. One single flat color, no highlight band, no shine. Very few strand lines, only 3 to 5 decisive ones. A different color only if it is a real dyed streak.
- Face and clothes: minimal detail. Only the lines that matter: few folds on clothes, few lines on the face.
- Faces: stylized and slightly long, narrow chin, small nose drawn with one or two short lines, thin mouth.
- Eyes (default for open-eyed characters): almond-shaped, thick solid black upper eyelid line, thin lower lid line, colored iris with a darker outer ring, black pupil, one sharp white highlight dot. The eyes are the most detailed part of the drawing.
- Palette: bright, clean, saturated flat colors.
- Proportions: realistic adult proportions, head not oversized, natural arm length.
- Background: simple and soft, painted with gentle color and little detail, never photorealistic or heavily textured.

CHARACTER:
A young adult elf woman in her early twenties, a nimble rogue. Short, messy dark green hair with a thin braid on one side, long pointed ears with a small gold hoop earring, a few freckles drawn as simple dots. Very large, wide-open, expressive light-green eyes. Expression: playful and mischievous, one eyebrow raised, a confident lopsided grin, like she just stole something and loves it. Plain brown leather vest with two pouches over a cream shirt with rolled-up sleeves, red scarf, fingerless gloves. She spins a small dagger between her fingers near her face.

SCENE:
Waist-up, three-quarter view, eye level. Background: an underground market inside a stone dungeon, warm orange lantern light, a few simple stalls, kept soft and simple. 16:9.

DO NOT:
No generic isekai or light novel look, no shading, no gradients, no bloom, no glossy shine, no clean perfect vector lines, no painterly or realistic rendering, no 3D look, no chibi or teenage proportions, no text.
```

## Prompt exato da Referência 03 (sacerdotisa, teste de reprodução, não cânone)

Gerado do zero numa conversa nova, sem imagens anteriores (2026-12-03). Mesmos acertos e mesmos erros da Referência 02: confirma que o estilo está no prompt.

```
Create a 2D anime illustration that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (fixed for every character):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: NONE. No shadows, no gradients, no highlights, no rim light anywhere on the character (skin, hair, clothes). Only flat solid color fills inside the lines.
- Hair: read mainly as a strong silhouette shape. One single flat color, no highlight band, no shine. Very few strand lines, only 3 to 5 decisive ones. A different color only if it is a real dyed streak.
- Face and clothes: minimal detail. Only the lines that matter: few folds on clothes, few lines on the face.
- Faces: stylized and slightly long, narrow chin, small nose drawn with one or two short lines, thin mouth.
- Eyes (default for open-eyed characters): almond-shaped, thick solid black upper eyelid line, thin lower lid line, colored iris with a darker outer ring, black pupil, one sharp white highlight dot. The eyes are the most detailed part of the drawing.
- Palette: bright, clean, saturated flat colors.
- Proportions: realistic adult proportions, head not oversized, natural arm length.
- Background: simple and soft, painted with gentle color and little detail, never photorealistic or heavily textured.

CHARACTER:
A young adult human woman in her mid-twenties, a priestess and healer. Long straight light-brown hair tied low behind her back, a few loose strands framing her face. Large, open, gentle dark-blue eyes. Expression: kind and slightly worried, soft small smile, eyebrows tilted up. Plain white hooded robe with a simple dark-blue sash and a small wooden holy symbol on a cord around her neck. She holds both hands together in front of her chest, a faint warm light between her palms.

SCENE:
Waist-up, three-quarter view, eye level. Background: a small stone room with a single candle and a straw bed, kept soft and simple. 16:9.

DO NOT:
No generic isekai or light novel look, no shading, no gradients, no bloom, no glossy shine, no clean perfect vector lines, no painterly or realistic rendering, no 3D look, no chibi or teenage proportions, no text.
```


## STYLE v3 (escalável): traço fixo, anatomia livre (2026-12-03)

Pedido do Tlum: o estilo precisa aguentar olhos muito pequenos ou muito grandes, olhos com desenhos, rostos sem olhos, olho de ponto preto, rosto cartoon, anatomia perfeita, chibi e aberrações.
Solução: o STYLE passa a definir só o **traço** (linha, cor, sombra, cabelo, fundo). Rosto, olhos e proporções saem do STYLE e vão para um bloco ANATOMY, que muda por personagem. Se o ANATOMY não for escrito, vale o padrão.
As Referências 02 e 03 acima foram geradas com o STYLE v2; ficam como registro.

```
Create a 2D anime illustration that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (rendering only, fixed for every character, no matter how realistic, cartoonish or monstrous the character's anatomy is):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: NONE. No shadows, no gradients, no highlights, no rim light on skin, hair and clothes. Only flat solid color fills inside the lines.
- Hair: read mainly as a strong silhouette shape. One single flat color, no highlight band, no shine. Very few strand lines, only 3 to 5 decisive ones. A different color only if it is a real dyed streak.
- Detail: minimal. Only the lines that matter: few folds on clothes, few lines on the face. If the character has eyes, they are the most detailed part of the face.
- Palette: bright, clean, saturated flat colors.
- Background: simple and soft, painted with gentle color and little detail, never photorealistic or heavily textured.
- Face, eyes and body proportions follow the ANATOMY section exactly, even if they are extreme. The rendering rules above never change.

ANATOMY:
[cole aqui um dos modelos abaixo, ou descreva o personagem]

CHARACTER:
[quem é, roupa, expressão, pose]

SCENE:
[enquadramento, cenário, 16:9]

DO NOT:
No generic isekai or light novel look, no shading, no gradients, no bloom, no glossy shine, no clean perfect vector lines, no painterly or realistic rendering, no 3D look, no text.
```

### Modelos de ANATOMY (copiar um e ajustar)

**Padrão (humano realista):**
```
Realistic adult proportions, head not oversized, natural arm length. Stylized, slightly long face, narrow chin, small nose drawn with one or two short lines, thin mouth. Eyes: almond-shaped, thick solid black upper eyelid line, thin lower lid line, colored iris with a darker outer ring, black pupil, one sharp white highlight dot.
```

**Olhos grandes e expressivos:**
```
Eyes very large, wide open and expressive, taking a big part of the face: colored iris with a darker outer ring, black pupil, one big white highlight dot and one small one, thick black upper lashline.
```

**Olhos pequenos:**
```
Small, narrow eyes: a short thick black upper lid line and a small dark iris, almost no white visible, no highlight.
```

**Olho de ponto (cartoon):**
```
Round white eyes with a single small solid black dot as the pupil, no iris, no eyelid line, no highlight.
```

**Olhos com desenho:**
```
Eyes with a symbol drawn inside the iris: [descrever o símbolo, ex.: a thin black cross / a spiral / concentric rings]. The symbol is drawn with the same rough ink line.
```

**Sem olhos:**
```
No eyes at all: the upper face is smooth and blank [ou: covered by hair / a mask / a bandage]. Expression is shown only by the mouth and body language.
```

**Rosto cartoon:**
```
Simple cartoon face: a round head, dot eyes, a single curved line for the mouth, no nose. Body can be simplified to basic shapes.
```

**Chibi:**
```
Chibi proportions: head about one third of the total height, short limbs, small hands, large simple eyes.
```

**Aberração:**
```
Monstrous, unsettling anatomy: [descrever, ex.: an elongated neck, too many teeth, mismatched eye sizes, an extra arm]. Drawn with the same flat colors and rough ink lines, not realistic horror rendering.
```

### Olho estilo ToG 1 (estudo da imagem do Khun enviada pelo Tlum, 2026-12-03)
Observações do Tlum: olho maior, brilho pequeno e na parte de baixo da íris, espaço para "pintura" dentro do olho, cores vivas e poucas, sombreado muito leve.
```
Eyes: large, tall almond shape, with plenty of room inside the iris. Thick solid black upper eyelid line that extends slightly outward at the outer corner like a small wing; short, thin, broken lower lid line. The iris is painted in only 2 or 3 flat vivid tones of the same color: a darker band at the top under the eyelid, a vivid middle, a lighter area at the bottom. Small dark pupil. Highlights are small: one or two tiny white marks placed on the LOWER part of the iris, not a big dot at the top. Thin, simple eyebrows. The only soft shading allowed in the whole face is a very faint flat shadow under the upper eyelid inside the eye.
```

### Olho padrão v2 — "feijão com arroz", base Khun (crítica do Tlum, 2026-12-04)
Erros do teste de rosto anterior: contorno da íris fino; íris em 3 faixas e escura demais; brilho grande; branco do olho sem a sombra; sobrancelha fina.
Regras: íris = uma bola de uma cor clara e viva com contorno preto grosso; dentro, uma bola menor mais escura da mesma cor com a pupila preta; a sombra da pálpebra é uma faixa chapada única que escurece o topo da íris E do branco; brilho minúsculo; sobrancelha mais grossa por padrão (fina só como traço de design). Variações (ex.: íris em anéis concêntricos, tipo Bam) ficam para depois, como traço de personagem.
```
Eyes: large almond shape. The iris is big: it fills about 62% of the eye's width and touches both the upper and lower eyelids (its top is cut off by the upper lid), so only small slivers of white are visible at the sides. The iris is a simple circle with a THICK solid black outline. Inside it, only two flat colors: one light, vivid main color for the iris, and a smaller darker circle of the same color in the center with a solid black pupil inside it. The upper eyelid casts ONE flat shadow band across the top of the whole eye: it darkens the top of the iris and also the top of the white of the eye. No other gradients or color bands. Highlight: one tiny white shape sitting on the edge of the iris, outlined with a medium-weight black line drawn as an open "C": the outline does not close, and its opening is narrow and sharp, facing the white of the eye, so the white of the highlight flows into the white of the eye. Thick solid black upper eyelid line, short thin lower lid line. Eyebrows: medium-thick, drawn as solid flat shapes, clearly thicker than a thin line.
```

Proporção da íris (2026-12-04): ~62% da largura do olho (proporção áurea, ~62/38), encostando nas duas pálpebras; observação do Tlum no Bam olhando para o Khun.
Brilho (Tlum, 2026-12-04): minúsculo, com contorno médio em forma de "C" aberto, abertura estreita e afiada virada para o branco do olho, que se soma ao brilho.

### Rosto padrão v3 (crítica do Tlum ao teste de rosto 2, 2026-12-04)
Correções: sombra da pálpebra opaca (corta o olho, não é transparente); sobrancelha ~60% da grossura do teste, menos reta, pontas afinadas/arredondadas; cabelo e sobrancelha nunca tão escuros quanto a linha (precisam se distinguir do contorno); linha de cima do olho tão rabiscada quanto o resto; contorno da íris um pouco mais grosso; brilho em "C" mais para baixo, na diagonal; íris quase encostando na pálpebra de baixo (~5% de branco), encostar só em algumas expressões/ângulos; leve brilho no topo do nariz; furinho de narina; linha da boca levemente cortada no meio.
```
ANATOMY:
Realistic young adult proportions, stylized and slightly long face, narrow chin.
Nose: small, drawn with one or two short rough lines, a tiny nostril mark, and one small flat light highlight on the top of the nose bridge.
Mouth: a thin line that is slightly broken in the middle, drawn as two short strokes with a tiny gap, not one continuous line.
Eyes: large almond shape. The iris is big: it fills about 62% of the eye's width, its top is cut off by the upper eyelid, and its bottom almost touches the lower lid, leaving only a very thin sliver of white (about 5%) below it. The iris is a simple circle with a THICK solid black outline, slightly thicker than the face lines. Inside it, only two flat colors: one light, vivid main color, and a smaller darker circle of the same color in the center with a solid black pupil inside it. The upper eyelid casts ONE fully OPAQUE flat shadow band across the top of the whole eye: a solid darker color that completely covers and cuts off the top of the iris and the top of the white, not semi-transparent. Highlight: one tiny white shape at the LOWER edge of the iris, placed diagonally (around the 4 to 5 o'clock position), outlined with a medium-weight black line drawn as an open "C" whose narrow, sharp opening faces the white of the eye, so the highlight's white flows into it. Upper eyelid line: thick, but drawn as rough and sketchy as the rest of the lineart, uneven and slightly broken, not a sleek clean shape. Short, thin, broken lower lid line.
Eyebrows: medium thickness (thinner than a heavy bar), slightly curved, not straight, with tapered or rounded ends, filled with a flat color that is clearly lighter than the black lineart and outlined.
Hair and eyebrows must never be as dark as the black lineart: use a distinctly lighter flat color so the outline stays readable.
```

### Rosto padrão v4 (crítica do Tlum ao teste de rosto 3, 2026-12-04)
Avanços do v3: cabelo castanho distinguível da linha, boca cortada, brilho no nariz, sobrancelha melhor.
Correções: pescoço fino (estava grosso demais); sombra do queixo horizontal, espalhando até o contorno do lado para onde o rosto vira (frontal: dos dois lados); íris NÃO encosta embaixo, sempre com faixa de branco por baixo (o "C" só existe se há branco embaixo; íris encostando = círculo cortado sem brilho em C; encostar só em olho tenso/semicerrado ou certos ângulos); pupila em mais um tom: um círculo mais escuro que a sombra da íris, com uma bolinha preta dentro.
```
Neck: slim and natural for a young adult, clearly narrower than the jaw, not thick or muscular.
Chin shadow: one flat, mostly horizontal shadow shape under the jaw on the neck; it spreads sideways and merges into the neck outline on the side the face is turned toward (in a fully frontal view, it reaches both sides). Not a vertical triangle.
Eyes: the iris must NOT touch the lower lid. There is always a clear band of white below the iris, so the whole circle of the iris is visible at the bottom. (The iris only touches the lower lid when the eye is tense or half-closed.)
Iris colors, in this order from outside to inside: a THICK black outline; the light, vivid main iris color; a flat darker band at the top where the upper eyelid's opaque shadow falls (the same shadow also darkens the top of the white); in the center, a pupil area that is a circle of an even darker shade of the iris color, darker than the eyelid shadow; and inside that, a small solid black dot.
Highlight: the open "C" sits on the lower edge of the iris, diagonally (around 4 to 5 o'clock), with its narrow, sharp opening facing the white band below, so its white flows into the white of the eye. Never cut in half by the eyelid.
```
