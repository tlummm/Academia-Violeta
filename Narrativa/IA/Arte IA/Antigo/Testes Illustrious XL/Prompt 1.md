
---

# Rascunho do Fred no Stable Diffusion

Rascunho de testes (não é versão oficial). Forge Neo + Illustrious-XL v0.1.

## Base: seed 1597161127 (2026-12-07)
Imagem 4 do lote; Tlum: "o mais próximo do primeiro", traço e jeito certos. Falta: argolas grandes, dedo de "shhh", piercings demais no rosto.

Configurações: txt2img, Euler a, Schedule Automatic, 28 passos, 832 × 1216, CFG 6, RNG: CPU, modelo Illustrious-XL-v0.1 (hash 3e15ba0038), Forge neo-2.33.1. Tempo: ~1,5 min por lote de 4.

Prompt:
```
masterpiece, best quality, very aesthetic, absurdres, anime coloring, flat color, cel shading, thick outlines, rough lineart, limited palette, simple background, white background, 1boy, solo, adult, full body, standing, tall, slim, lean, dark-skinned male, brown skin, purple eyes, half-closed eyes, black hair, very short hair, buzz cut, eyebrow piercing, lip piercing, lip ring, ear piercing, hoop earrings, silver earrings, black suit, black jacket, white shirt, black necktie, boutonniere, hand in pocket, index finger to mouth, closed mouth, smirk, looking at viewer
```

Negative:
```
lowres, worst quality, bad quality, bad anatomy, bad hands, extra fingers, missing fingers, extra limbs, text, watermark, signature, 3d, realistic, photorealistic, gradient, heavy shading, glossy skin, blush, light skin, long hair, female, multiple boys, multiple views, crowd
```

## Configuração Completa

```
masterpiece, best quality, very aesthetic, absurdres, anime coloring, flat color, cel shading, thick outlines, rough lineart, limited palette, simple background, white background, 1boy, solo, adult, full body, standing, tall, slim, lean, dark-skinned male, brown skin, purple eyes, half-closed eyes, black hair, very short hair, buzz cut, eyebrow piercing, lip piercing, lip ring, ear piercing, hoop earrings, silver earrings, black suit, black jacket, white shirt, black necktie, boutonniere, hand in pocket, index finger to mouth, closed mouth, smirk, looking at viewer  
Negative prompt: lowres, worst quality, bad quality, bad anatomy, bad hands, extra fingers, missing fingers, extra limbs, text, watermark, signature, 3d, realistic, photorealistic, gradient, heavy shading, glossy skin, blush, light skin, long hair, female, multiple boys, multiple views, crowd  
Steps: 28, Sampler: Euler a, Schedule type: Automatic, CFG scale: 6, Seed: 1597161127, Size: 832x1216, Model: Illustrious-XL-v0.1, Model hash: 3e15ba0038, RNG: CPU, Version: neo-2.33.1
```

## Ajustes (uma tag por rodada, mesma seed)
