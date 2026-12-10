# ⚡ ARCANA ARENA — Documentação Completa
### Jogos Vorazes dos Bruxos — Documento de Design e Técnico (v1.0)

---

## 1. Visão Geral

**Arcana Arena** é um jogo de ação/aventura 3D em **terceira pessoa**, feito para navegador em um
único arquivo (`index.html`) usando **Three.js**. O jogador vive um jovem bruxo escolhido como
**tributo** dos *Jogos Vorazes Arcanos* e tem duas formas de jogar:

1. **Exploração livre (mundo aberto)** — andar pelo Vale de Arcadia, caçar criaturas, subir de
   nível, comprar poções e explorar (inspiração *Dragon Quest*);
2. **Battle Royale mágico** — entrar pela Arena pelo portal e enfrentar 7 tributos controlados por
   IA em uma arena que encolhe (inspiração *Jogos Vorazes*), usando feitiços clássicos de magia
   (inspiração *Harry Potter*).

| Ficha técnica | |
|---|---|
| Gênero | Ação/Aventura 3D + Battle Royale + RPG leve |
| Câmera | Terceira pessoa orbital (pointer lock) |
| Plataforma | Navegador (Chrome/Edge/Firefox), desktop |
| Tecnologia | Three.js r152, WebAudio, HTML5/CSS3 — zero build, zero dependências locais |
| Tamanho | 1 arquivo (`index.html`), ~57 KB |
| Idioma | Português (BR) |

---

## 2. História e Universo

### 2.1 O Caldeirão de Arcadia

Há trezentos anos, as sete Casas Mágicas selaram uma trégua após a *Guerra das Varinhas*
criando os **Jogos Vorazes Arcanos**: um torneio em que cada Casa envia um tributo para a
**Arena**, um anfiteatro selado por uma cúpula de fogo encantada. O vencedor recebe o título de
**Victor**, a Coroa de Arcadia e o direito de governar o Conselho das Casas por uma década.

Você é **Kael Ember**, um aprendiz do Vale de Arcadia — uma região rural onde bruxos e criaturas
mágicas vivem em paz. No dia da Colheita, seu nome foi sorteado.

### 2.2 O Vale de Arcadia (tutorial vivo)

Antes do torneio, o Vale serve como campo de treinamento:

- **Vilarejo de Arcadia** — o ponto seguro. Casas de camponeses, um **mercador** viajante
  (quer 20 moedas por poção) e um **baú antigo** escondido com suprimentos;
- **Florestas** — lar dos *slimes*, criaturas de magia residual. Caçá-los treina seus reflexos
  (e rende XP, ouro e, às vezes, poções);
- **Torre do Arquimago** — o castelo ao norte, onde os Vigias observam os tributos. Dizem que
  a bandeira roxa acena para quem está pronto.

### 2.3 A Arena

Um coliseu de areia e pedra com a **Cornucópia Dourada** no centro, onde ficam suprimentos.
Ao entrar, 8 tributos (você + 7) são selados pela **Cúpula de Fogo** — uma parede encantada que
encolhe com o tempo e queima quem ficar do lado de fora. O último de pé é coroado **Victor**.

### 2.4 Personagens

| Personagem | Papel | Descrição |
|---|---|---|
| **Kael Ember** (você) | Tributo | Bruxo de manto roxo, chapéu pontudo e varinha |
| **Mercador** | NPC | Vende poções por 20 moedas. "Boa sorte, jovem bruxo!" |
| **Slimes** | Inimigos do vale | Criaturas saltitantes em 4 variantes de cor |
| **Kael, Mira, Thorn, Lyra, Dax, Vera, Orin** | Tributos rivais | IA que caça, caça entre si e foge da cúpula |

---

## 3. Controles

| Tecla | Ação |
|---|---|
| `W A S D` / setas | Mover |
| Mouse | Girar a câmera (clique para capturar o mouse) |
| `Shift` | Correr (7.5 → 13 de velocidade) |
| `Espaço` | Pular |
| `F` / Clique esquerdo | Ataque físico com a varinha (15 + 3×nível de dano) |
| `1` | 🔥 **Incendio** — bola de fogo (35 de dano, 15 MP) |
| `2` | ❄️ **Glacius** — congela o alvo por 3s (15 de dano, 20 MP) |
| `3` | 🛡️ **Protego** — escudo por 6s (imune a dano, 30 MP) |
| `4` | 💚 **Episkey** — cura 40 HP (25 MP) |
| `Q` | Beber poção (+50 HP) |
| `E` | Interagir (portal, mercador, baú) |
| `ESC` | Liberar o mouse |

---

## 4. Sistemas de Jogo

### 4.1 Personagem e Progressão (RPG)

| Atributo | Valor inicial | Por nível |
|---|---|---|
| HP | 100 | +20 (e cura total ao subir) |
| MP | 100 | +10 (e cura total ao subir) |
| Dano físico | 15 | +3 |
| Regeneração de MP | 4/s | — |

- **XP necessário por nível**: `100 × nível`
- Ao subir de nível: explosão de partículas douradas, fanfarra e cura completa.

### 4.2 Fontes de XP e Recompensas

| Ação | Recompensa |
|---|---|
| Derrotar um slime | 40 XP + 5–15 moedas + 35% de chance de poção |
| Eliminar um tributo | 120 XP |
| Vencer os Jogos (Victor) | 300 XP + 100 moedas + 3 poções |
| Abrir o baú do vilarejo | 50 moedas + 2 poções (único) |

Slimes renascem após 20 segundos em novo ponto do vale, e ficam mais fortes com o seu nível
(`30 + 6×nível` de HP) — o mundo escala com você.

### 4.3 Combate

- **Ataque físico** (`F`/clique): arco à frente (alcance 3.0), cooldown de 0.5 s, animação de
  golpe com o braço e a varinha;
- **Projéteis mágicos**: seguem a direção da câmera, com rastro de partículas e explosão no
  impacto. Acertar um **Glacius** deixa o alvo lento por 3 s;
- **Números de dano flutuantes** amarelos (você) e vermelhos (inimigos) sobre os alvos;
- **Knockback**: levar um golpe empurra você para trás;
- **Morte**: tela "Você caiu" e renascimento no vilarejo com metade do HP (na arena, mostra sua
  colocação final entre os tributos).

### 4.4 A Arena (Jogos Vorazes)

| Parâmetro | Valor |
|---|---|
| Tributos | 8 (você + 7 com IA) |
| Vida dos tributos | 90 HP, dano de 7–14 por golpe |
| Cúpula inicial | raio 95 m |
| Tolerância inicial | 20 s antes de começar a fechar |
| Fechamento | até raio 12 m em 150 s |
| Dano fora da cúpula | 5 + 2 a cada 30 s, por segundo |

**IA dos tributos** (máquina de estados):
1. **Caçar** — escolhe o alvo vivo mais próximo (outro tributo ou você);
2. **Atacar** — alcance 2.2 m, cadência de ~1.1–1.6 s;
3. **Vagar** — se não há alvo perto (45 m), vagueia pela arena;
4. **Sobreviver** — foge para dentro da cúpula quando ela se aproxima.

Os tributos brigam **entre si**: você pode vencer deixando que se eliminem — estratégia válida
e recomendada para personagens de nível baixo. Barra de vida e nome flutuam sobre cada tributo.

### 4.5 Mundo Aberto

- Mundo circular com **raio de 200 m**, terreno procedural (ondas senoidais sobrepostas) com
  colinas suaves e uma área plana no centro para o vilarejo;
- ~130 árvores e 30 pedras com colisão circular;
- **Céu dinâmico** com nuvens que atravessam o mapa;
- **Portal da Arena**: anel roxo pulsante com partículas; interaja com `E` para entrar/sair
  (a volta acontece ao vencer ou ser derrotado).

### 4.6 Interações

| Alvo | Ação | Efeito |
|---|---|---|
| Portal da Arena | `E` | Entrar nos Jogos Vorazes |
| Mercador | `E` | Comprar poção (20 moedas) |
| Baú antigo | `E` | Abrir (uma vez): +50 moedas, +2 poções |

---

## 5. Interface (HUD)

- **Barras de HP (vermelha), MP (azul) e XP (dourada)** no canto inferior esquerdo;
- **Painel de status**: nível, ouro 🪙 e poções 🧪;
- **Hotbar** com as 6 ações (esmaece quando falta mana);
- **Log de eventos** no canto superior esquerdo (mensagens de loot, level up, diálogos, avisos);
- **Painel da Arena**: contador de vivos e tamanho da zona;
- **Prompt contextual** `[E]` quando perto de algo interativo;
- **Telas de abertura, morte e vitória** em fullscreen.

---

## 6. Áudio

Todo o áudio é **procedural (WebAudio)** — nenhum arquivo externo:

| Evento | Som |
|---|---|
| Lançar magia | Varredura descendente (sawtooth) |
| Acertar um golpe | Impacto grave (square) |
| Sofrer dano | Zumbido áspero |
| Pegar item | Dois bipes ascendentes |
| Subir de nível | Arpejo maior (do–mi–sol–dó) |
| Curar | Dois tons suaves |

---

## 7. Arquitetura Técnica

### 7.1 Estrutura

```
LAB/
├── index.html        ← jogo completo (HTML + CSS + JS)
├── DOCUMENTACAO.md   ← este documento
├── README.md         ← instruções rápidas
└── screenshots/      ← imagens de preview
```

### 7.2 Módulos internos (no `index.html`)

| Módulo | Responsabilidade |
|---|---|
| Renderer/Cena | WebGL com antialias, sombras PCFSoft, névoa e câmera perspectiva |
| Mundo | Terreno procedural com cores por vértice, colisores circulares, decoração |
| Player | Estado (HP/MP/XP/ouro), física (gravidade/pulo), modelo articulado do bruxo |
| Câmera | Órbita em terceira pessoa com pitch limitado e colisão com o solo |
| IA — Slimes | Patrulha por ponto-alvo, perseguição a 12 m, ataque por contato |
| IA — Tributos | Seleção de alvo, perseguição, combate, fuga da cúpula |
| Combate | Melee em arco, dano, knockback, morte e recompensas |
| Magias | Projetéteis (fogo/gelo), escudo (invulnerabilidade), cura |
| Arena | Mapa separado (offset +1000 em X), cúpula que encolhe, regras de vitória |
| HUD | Barras, hotbar, log de eventos, prompts e telas de estado |
| Áudio | Sintetizador WebAudio (osciladores + envelopes) |

### 7.3 Decisões de design técnico

- **Arquivo único**: zero build, roda offline* e é fácil de distribuir (*o Three.js vem de CDN);
- **Colisão por círculos**: simples, barata e suficiente para mundo aberto;
- **Altura do terreno analítica**: personagens "grudam" no chão via função matemática, sem raycast;
- **Arena como "segundo mundo"** deslocado 1000 unidades no eixo X, ligada por teleporte;
- **IA econômica**: máquinas de estados simples com temporizadores, sem pathfinding caro;
- **Partículas e números de dano com pool limitado** para manter o FPS estável.

### 7.4 Como executar

```bash
# opção 1 — servidor local
python3 -m http.server 8080   # abra http://localhost:8080

# opção 2 — abrir o index.html direto no navegador
```

---

## 8. Roadmap (ideias para versões futuras)

- [ ] Mais magias: *Wingardium Leviosa* (empurrar), *Serpensortia* (invocar cobra aliada)
- [ ] Patrocinadores dos Jogos: caixas de presente caem na arena com itens
- [ ] Chefe do vale: o **Slime Rei** atrás do castelo, com drop raro
- [ ] Missões do mercador ("traga 5 gelatinas de slime...")
- [ ] Ciclo dia/noite com inimigos noturnos mais fortes
- [ ] Salvamento do progresso em `localStorage`
- [ ] Suporte a gamepad e controles touch para celular
- [ ] Multijogador local (2 jogadores, tela dividida)

---

## 9. Créditos e Inspirações

- **Jogos Vorazes** (Suzanne Collins) — a arena, a cúpula, os tributos e a Cornucópia;
- **Dragon Quest** — exploração de mundo aberto, vilarejo, loja, slimes e progressão por níveis;
- **Harry Potter** (J.K. Rowling) — o bruxo, a varinha e os feitiços Incendio, Glacius, Protego e Episkey;
- **Three.js** — engine 3D (r152) por via CDN.

*Projeto de demonstração criado para estudo — sem fins comerciais.*
