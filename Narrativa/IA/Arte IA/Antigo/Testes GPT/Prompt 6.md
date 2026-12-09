
---

![[Referência de rosto 06 — teste v5.1.png]]

---

# Prompt de rosto v6 (oficial)

Versão oficial do prompt de rosto da webnovel no ChatGPT, aprovada pelo Tlum em 2026-12-04 como "a melhor versão que temos até o momento".
Estilo inspirado no anime de Tower of God, 1ª temporada (2020), descrito em traços, sem citar a obra nem subir imagens dela.
O histórico completo dos testes fica em `Prompt de estilo.md`.

## Como usar
- Sempre em **chat novo** do ChatGPT, colando o prompt **inteiro**. Isso evita delírio e prova que o prompt segura a consistência sozinho.
- Cada chat é uma rolagem de dado: se sair ruim, rodar de novo antes de mexer no texto.
- Mudar **um item por vez** e comparar com a Referência 07.
- Para outro personagem, trocar só **CHARACTER** (e **ANATOMY**/**EYES** se for um personagem que quebra as regras, como olho de ponto ou monocromático). O **STYLE** nunca muda.

## Referências
| Arquivo                                   | O que é                                        |
| ----------------------------------------- | ---------------------------------------------- |
| `Referência de rosto 07 — v6 oficial.png` | Resultado deste prompt, a referência principal |
| `Referência de rosto 06 — teste v5.1.png` | Primeira rolagem do mesmo texto                |
| `Referência de rosto 05 — teste v5.png`   | Versão anterior, base dos olhos                |

## O que este prompt acerta
Traço de tinta falho, cor chapada, cabelo silhueta com brilhos finos espalhados, sobrancelha e cabelo mais claros que a linha, íris grande com contorno grosso, branco limpo, sombra opaca da pálpebra, brilho do olho na mesma posição nos dois olhos, nariz com brilho, boca cortada, pescoço fino, sombra do queixo em tom de pele.

## Pendente (para depois, um item por vez)
- **Brilho do cabelo:** no ToG ele é uma linha clara colada na linha preta da mecha, acompanhando a curva; aqui ainda sai solto. Tentar descrever isso no texto piorou o traço (v5.2). Alternativa: retoque manual (Photopea) ou edição de área no ChatGPT.
- **Pupila:** mais escura que a sombra da íris; bolinha preta oval, ~40% da pupila, mais perto do topo.
- O brilho do olho às vezes sai fechado (sem o "C" aberto); o Tlum achou aceitável.

## Prompt v6

```
Create a 2D anime character face study that looks like a frame from a 2020 Japanese TV anime adapted from a Korean webtoon.

STYLE (rendering only, fixed):
- Overall: graphic and hand-made, intentionally rough and unfinished, like ink drawn quickly by hand and colored flat. Human and imperfect, never polished, synthetic or digital-looking.
- Lineart: black ink lines with uneven, varying thickness, slightly wobbly, inconsistent pressure, small gaps where lines do not fully close, a few lines that overshoot. Thicker on the outer silhouette, thinner inside. Like a brush pen, not a clean vector line.
- Shading: none on skin and hair, except the chin shadow described below. Only flat solid color fills inside the lines.
- Hair: a strong silhouette shape in one single flat color, no highlight band, only 3 to 5 decisive strand lines. Hair highlights: 6 to 8 THIN, pointed, sliver-shaped highlights in a flat color only slightly lighter than the hair. Each one sits inside a single strand, follows that strand's direction along its upper edge and tapers to a point toward the tip. Spread them out with clear space between them, across the WHOLE hair: some on the far left side, some on the far right side, some on the bangs, not clustered in the middle.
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
No generic isekai or light novel look, no mirrored highlights in the two eyes, no grayish white of the eye, no small iris surrounded by white, no lighter color at the bottom of the iris, no pupil in the same color as the iris shadow, no pupil without outline, no highlight without outline, no thin iris outline, no thick neck, no black hair or eyebrows that merge with the lineart, no highlight band in the hair, no wide or bright streaks like dyed hair, no highlights starting at the roots, no stray lines crossing the hair, no semi-transparent eyelid shadow, no gradients, no bloom, no glossy shine, no clean perfect vector lines, no painterly or realistic rendering, no 3D look, no text.
```
