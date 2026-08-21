# Wiki — Iluminação da Cena

## Visão geral

A cena utiliza diferentes tipos de iluminação do Unity para criar efeitos no ambiente de neve, nas casas, nas árvores e no boneco de neve.

Foram utilizadas cinco configurações principais:

1. **Directional Light**
2. **Spot Light vermelha**
3. **Point Light azul**
4. **Spot Light amarela/quente**
5. **Directional Light com temperatura de cor e sombras suaves**

---

## 1. <img width="442" height="144" alt="01_configuracoes" src="https://github.com/user-attachments/assets/54243747-6588-4d46-9304-836583324254" /> <img width="931" height="451" alt="01_directional_light" src="https://github.com/user-attachments/assets/4bc96a3f-7d5d-4bc8-8755-8190382a2117" />

### Tipo: Directional Light

A **Directional Light** funciona como uma fonte de luz muito distante, semelhante ao Sol. Sua posição não determina a direção dos raios; a **rotação** é o principal fator que define como a luz incide na cena.

### Configurações

- **Posição:** X = 0, Y = 3, Z = 0
- **Rotação:** X = -20,6°, Y = -30°, Z = 0°
- **Escala:** X = 1, Y = 1, Z = 1

### Alteração na cena

Essa luz fornece uma **iluminação mais suave no ambiente**, atingindo uma grande parte da cena de forma uniforme, simulando um efeito de luz noturna.

A rotação determina a direção da iluminação e, consequentemente, a direção das sombras projetadas pelos objetos.

---

## 2. <img width="430" height="655" alt="02_configuracoes" src="https://github.com/user-attachments/assets/09a69ff0-5e63-4468-ae15-06804ec98868" />
<img width="958" height="456" alt="02_spot_light" src="https://github.com/user-attachments/assets/1dd3859c-ae98-4ca4-b391-8e856e5889ef" />

### Tipo: Spot Light

A **Spot Light** emite luz em uma direção específica, formando um cone de iluminação, igual um holofote.

### Configurações

- **Modo:** Realtime
- **Cor:** Vermelha

- **Intensidade:** 1140,3
- **Indirect Multiplier:** 47,1
- **Range:** 21,56
- **Inner Spot Angle:** 30°
- **Shadow Type:** No Shadows

### Alteração na cena

Essa configuração adiciona uma **iluminação vermelha direcionada** à região em que a Spot Light está apontada.

O efeito vermelho é percebido principalmente no boneco de neve, criando um destaque visual mais assustador.

Como o **Shadow Type** está configurado como **No Shadows**, a luz não produz sombras próprias, sendo utilizada principalmente para adicionar o efeito de cor e iluminação localizada.

---

## 3. <img width="444" height="556" alt="03_configuracoes" src="https://github.com/user-attachments/assets/67c46dec-4e6d-4eec-88c8-d20c11069863" />
<img width="962" height="512" alt="03_point_light" src="https://github.com/user-attachments/assets/0b6217cf-7a08-4756-a9de-f32156258678" />

### Tipo: Point Light

A **Point Light** funciona como uma fonte de luz localizada em um único ponto. Diferentemente da Spot Light, ela emite luz **em todas as direções**.

### Configurações

- **Modo:** Realtime
- **Cor:** Azul
- **Intensidade:** 121,19
- **Range:** aproximadamente 2,73
- **Shadow Type:** No Shadows

### Alteração na cena

Essa luz adiciona uma **iluminação azul localizada**.

Como o **Range** é pequeno, sua influência fica concentrada nas proximidades da fonte. O efeito é utilizado principalmente nos itens coletados pelo persinagem.

A ausência de sombras faz com que a Point Light funcione principalmente como uma fonte de iluminação colorida.

---

## 4. <img width="442" height="588" alt="04_configuracoes" src="https://github.com/user-attachments/assets/4ac04b82-f961-4096-b349-5b18f88f6cd4" />
<img width="954" height="528" alt="04_spot_light" src="https://github.com/user-attachments/assets/8f67fd3c-1471-4ddf-a5fa-56b25da4e1ed" />

### Tipo: Spot Light

Essa segunda Spot Light possui uma função diferente da iluminação vermelha. Ela foi utilizada para criar uma iluminação mais localizada, principalmente em volta do personagem.

### Configurações

- **Modo:** Baked
- **Cor:** Amarela/quente
- **Intensidade:** 1039
- **Indirect Multiplier:** 17
- **Range:** 30,3
- **Inner Spot Angle:** aproximadamente 21,8°
- **Outer Spot Angle:** 30°
- **Shadow Type:** Soft Shadows
- **Shape Radius:** 0,025

### Alteração na cena

Essa iluminação cria o efeito que simula um farol de policia.

Diferentemente da Spot Light vermelha, esta utiliza **Soft Shadows**, produzindo sombras com bordas mais suaves.

O modo **Baked** permite que a contribuição dessa iluminação seja pré-calculada pelo sistema de iluminação do Unity.

---

## 5. <img width="439" height="715" alt="05_configuracoes" src="https://github.com/user-attachments/assets/2d52d8ed-57b2-4e85-9df3-454157fb9a0c" />
<img width="948" height="519" alt="05_directional_light" src="https://github.com/user-attachments/assets/f64629b3-1c3b-4919-8e0c-1d7dd74d2ca4" />

### Tipo: Directional Light

Essa segunda Directional Light foi configurada para fornecer uma iluminação geral diferente da primeira, utilizando **temperatura de cor** e **sombras suaves**.

### Configurações

- **Modo:** Realtime
- **Rotação:** X = 30°, Y = -30°, Z = 0°
- **Temperatura:** 5000 K
- **Intensidade:** 2
- **Indirect Multiplier:** 1
- **Shadow Type:** Soft Shadows
- **Shadow Strength:** 1
- **Soft Shadow Quality:** Low

### Alteração na cena

A mudança na **rotação** altera a direção dos raios luminosos e, portanto, a posição das sombras.

A temperatura de **5000 K** produz uma iluminação próxima do branco, assim simulando um efeito de luz do dia.

A utilização de **Soft Shadows** faz com que as bordas das sombras sejam mais suaves, contribuindo para uma aparência mais natural na iluminação das casas, árvores e demais objetos.

---

## 6. <img width="901" height="545" alt="6-pointlight" src="https://github.com/user-attachments/assets/051179d7-a754-4355-8a15-04c542514c0d" />
<img width="451" height="594" alt="6  config" src="https://github.com/user-attachments/assets/d01b4f34-2d79-4fbc-8f55-4d9fbc5ce9fe" />

### Configurações

- **Modo:** Baked
- **Intensidade:** 1
- **Indirect Multiplier:** 1
- **Shadow Type:** No Shadows

### Alteração na cena
Ao colocar uma point light no interior da casa, sua cor suave e amarelada deixa o ambiente interno com uma vibe **cozy** e confortavel.