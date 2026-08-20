
<img width="442" height="144" alt="01_configuracoes" src="https://github.com/user-attachments/assets/54243747-6588-4d46-9304-836583324254" />
<img width="931" height="451" alt="01_directional_light" src="https://github.com/user-attachments/assets/4bc96a3f-7d5d-4bc8-8755-8190382a2117" />
<img width="430" height="655" alt="02_configuracoes" src="https://github.com/user-attachments/assets/09a69ff0-5e63-4468-ae15-06804ec98868" />
<img width="958" height="456" alt="02_spot_light" src="https://github.com/user-attachments/assets/1dd3859c-ae98-4ca4-b391-8e856e5889ef" />
<img width="444" height="556" alt="03_configuracoes" src="https://github.com/user-attachments/assets/67c46dec-4e6d-4eec-88c8-d20c11069863" />
<img width="962" height="512" alt="03_point_light" src="https://github.com/user-attachments/assets/0b6217cf-7a08-4756-a9de-f32156258678" />
<img width="442" height="588" alt="04_configuracoes" src="https://github.com/user-attachments/assets/4ac04b82-f961-4096-b349-5b18f88f6cd4" />
<img width="954" height="528" alt="04_spot_light" src="https://github.com/user-attachments/assets/8f67fd3c-1471-4ddf-a5fa-56b25da4e1ed" />
<img width="439" height="715" alt="05_configuracoes" src="https://github.com/user-attachments/assets/2d52d8ed-57b2-4e85-9df3-454157fb9a0c" />
<img width="948" height="519" alt="05_directional_light" src="https://github.com/user-attachments/assets/f64629b3-1c3b-4919-8e0c-1d7dd74d2ca4" />
# Wiki — Iluminação da Cena

## Visão geral

A cena utiliza diferentes tipos de iluminação do Unity para criar efeitos distintos no ambiente nevado, nas casas, nas árvores, no boneco de neve e na área interna da caverna.

Foram utilizadas cinco configurações principais:

1. **Directional Light**
2. **Spot Light vermelha**
3. **Point Light azul**
4. **Spot Light amarela/quente**
5. **Directional Light com temperatura de cor e sombras suaves**

---

## 1. `01 - directional light.png`

### Tipo: Directional Light

A **Directional Light** funciona como uma fonte de luz muito distante, semelhante ao Sol. Sua posição não determina a direção dos raios; a **rotação** é o principal fator que define como a luz incide na cena.

### Configurações

- **Posição:** X = 0, Y = 3, Z = 0
- **Rotação:** X = -20,6°, Y = -30°, Z = 0°
- **Escala:** X = 1, Y = 1, Z = 1

### Alteração na cena

Essa luz fornece uma **iluminação geral do ambiente externo**, atingindo uma grande parte da cena de forma uniforme.

A rotação determina a direção da iluminação e, consequentemente, a direção das sombras projetadas pelos objetos.

---

## 2. `2- spot light.png`

### Tipo: Spot Light

A **Spot Light** emite luz em uma direção específica, formando um cone de iluminação, semelhante a um holofote.

### Configurações

- **Modo:** Realtime
- **Cor:** Vermelha
- **Intensidade:** 1140,3
- **Indirect Multiplier:** 47,1
- **Range:** 21,56
- **Inner Spot Angle:** 30°
- **Shadow Type:** No Shadows

### Alteração na cena

Essa configuração adiciona uma **iluminação vermelha direcionada** à região para a qual a Spot Light está apontada.

O efeito vermelho é percebido principalmente no **boneco de neve e nas árvores próximas**, criando um destaque visual.

Como o **Shadow Type** está configurado como **No Shadows**, a luz não produz sombras próprias, sendo utilizada principalmente para adicionar o efeito de cor e iluminação localizada.

---

## 3. `3 - point light_.png`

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

Como o **Range** é pequeno, sua influência fica concentrada nas proximidades da fonte. O efeito é utilizado principalmente na área da **caverna**, contribuindo para a atmosfera fria e azulada.

A ausência de sombras faz com que a Point Light funcione principalmente como uma fonte de iluminação colorida.

---

## 4. `04 - spot light 2.png`

### Tipo: Spot Light

Essa segunda Spot Light possui uma função diferente da iluminação vermelha. Ela foi utilizada para criar uma iluminação **quente e localizada**, principalmente na área interna da construção.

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

Essa iluminação cria o efeito de **luz quente proveniente da janela/interior da construção**.

A tonalidade amarelada contrasta com a iluminação fria do ambiente externo, deixando o interior visualmente mais aconchegante.

Diferentemente da Spot Light vermelha, esta utiliza **Soft Shadows**, produzindo sombras com bordas mais suaves.

O modo **Baked** permite que a contribuição dessa iluminação seja pré-calculada pelo sistema de iluminação do Unity.

---

## 5. `05 - directional light 2.png`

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

A temperatura de **5000 K** produz uma iluminação próxima do branco, com aparência relativamente neutra/fria.

A utilização de **Soft Shadows** faz com que as bordas das sombras sejam mais suaves, contribuindo para uma aparência mais natural na iluminação das casas, árvores e demais objetos.

---

# Diferenças entre os tipos de luz

## Directional Light

Representa uma fonte de luz muito distante, como o Sol.

- Ilumina a cena de maneira ampla.
- A posição da luz não influencia a direção dos raios.
- A rotação determina a direção da iluminação.
- É adequada para iluminação geral.

## Spot Light

Produz um feixe de luz direcionado.

- Possui formato de cone.
- A direção depende da rotação.
- **Inner Spot Angle** e **Outer Spot Angle** controlam a abertura.
- **Range** determina a distância máxima da iluminação.
- É adequada para holofotes, lanternas e efeitos localizados.

## Point Light

Emite luz a partir de um ponto em todas as direções.

- Iluminação radial.
- A intensidade diminui com a distância.
- **Range** limita a área afetada.
- É adequada para lâmpadas e fontes luminosas pequenas.
