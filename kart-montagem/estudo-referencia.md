# Estudo das referências visuais

Quatro vídeos do Dribbble (ping-pong, ventilador, velocímetro, cofrinho), todos do mesmo estúdio.
Medições feitas quadro a quadro com ffmpeg: energia de movimento por quadro (diferença entre quadros), detecção de cortes, enquadramento do objeto e cor do fundo, amostrados a cada 0,2 s.

## 1. Estrutura

| | Ping-pong | Velocímetro | Cofrinho | Ventilador |
|---|---|---|---|---|
| Formato | 2160×2160 (1:1) | 2160×2160 | 2160×2160 | 2160×2160 |
| Quadros por segundo | 25 | 25 | 25 | 25 |
| Duração | 9,60 s | 11,44 s | 8,88 s | 6,04 s |
| Ciclo que se repete | 4,8 s (×2) | 5,72 s (×2) | 4,44 s (×2) | 6,0 s (×1) |
| Cortes de câmera | 0 | 0 | 0 | 0 |
| Áudio | não | não | não | não |

- Plano único e contínuo, sem nenhum corte (pontuação de cena sempre < 0,3).
- Todos fazem **loop perfeito**: o último quadro emenda no primeiro. O cofrinho e o velocímetro começam e terminam com o quadro vazio ou quase vazio.

## 2. Design

- **Fundo:** cinza chapado `#e6e6e6` (RGB 230,230,230), igual nos quatro. Não há piso, horizonte nem cenário.
- **Objeto:** um único produto no centro. O maior lado do objeto ocupa de **50 a 64 %** do lado do quadro. Centro horizontal entre 0,48 e 0,52; centro vertical entre 0,43 e 0,62.
- **Material:** plástico fosco e macio, cantos bem arredondados, **gradientes pastel** dentro de cada peça (azul → lilás → rosa → pêssego → amarelo). Um único elemento escuro dá contraste (ponteiro do velocímetro).
- **Luz:** estúdio difuso, sem sombras duras. Há só uma sombra de contato muito suave e desfocada abaixo do objeto.
- **Tipografia:** texto mínimo em sans-serif, muito pequeno (~1,5 % da altura), cinza, nos cantos inferiores. Nenhum título grande nem etiqueta sobre o objeto.

## 3. Movimento e ritmo

Os segmentos abaixo saem do limiar de 6 % da energia máxima de movimento.

**Velocímetro (encaixe pose a pose):**
- Movimentos curtos de **0,12 a 0,56 s** (o mais comum fica entre 0,2 e 0,5 s), separados por pausas de **0,16 a 0,72 s**.
- Os segmentos entram um de cada vez, com intervalo de ~0,2–0,3 s, cada um com overshoot (passa um pouco e volta).
- A sequência monta, segura e desmonta em ordem inversa.

**Cofrinho (entrada e saída):**
- Começa com **0,84 s de quadro vazio**.
- O objeto surge do zero girando. Medido a cada 0,2 s, o maior lado ocupa 6 %, 13 %, 18 %, 20 % e por fim ~50 % do quadro em ~1,2 s.
- Seguem pausas de 1,32 s e pequenos movimentos de 0,04–0,32 s (moedas caindo).
- Sai girando e encolhendo em ~0,8 s (60 % → 8 % do quadro).

**Ping-pong (viradas):**
- Movimento contínuo: a raquete troca de pose com "chicotadas" rápidas e **motion blur** forte.
- Entre uma virada e outra, desacelera até quase parar em cada pose.

**Ventilador (vitrine):**
- Giro contínuo com aceleração e desaceleração suaves (ease in-out).
- Energia alta no início e no fim, com um vale no meio (~3 s) onde o objeto quase para.

## 4. Câmera

- **Fixa** nos quatro vídeos. Quem se move é o objeto, nunca a câmera.
- Lente longa (pouca distorção de perspectiva), levemente de cima (~20–30°).

## O que foi aproveitado (e o que não foi)

Aproveitado: a linguagem.
- Fundo, luz, materiais pastel em gradiente e um único acento escuro.
- Câmera fixa e enquadramento central.
- Loop vazio → objeto → vazio.
- Movimentos de 0,3–0,45 s com overshoot e pausas de 0,4–0,9 s.
- Viradas rápidas com motion blur e giro lento de vitrine no final.
- 25 fps.

Não copiado:
- Nenhum objeto, personagem ou cena das referências (raquete, ventilador, velocímetro, cofrinho, moedas).
- Nenhum nome ou marca do estúdio. Os textos de canto são nossos ("Anatomia do kart" e o nome da peça).
