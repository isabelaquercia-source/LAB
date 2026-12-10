# ⚡ Arcana Arena — Jogos Vorazes dos Bruxos

Jogo 3D em **terceira pessoa** feito com Three.js (HTML único, sem build). Inspirado em:

- **Jogos Vorazes** — arena battle royale contra 7 tributos com IA, cúpula de fogo que encolhe e coroa para o vencedor;
- **Dragon Quest** — mundo aberto para andar livremente (Vale de Arcadia), vilarejo, mercador, baú, slimes, XP e níveis;
- **Harry Potter** — bruxo com chapéu e varinha, magias clássicas: Incendio, Glacius, Protego e Episkey.

## 🎮 Como jogar

O jogo é um único arquivo (`index.html`). Escolha uma opção:

```bash
# Opção 1 — servidor local (recomendado)
cd ArcanaArena
python3 -m http.server 8080
# abra http://localhost:8080

# Opção 2 — abrir direto
# dê dois cliques em index.html (funciona no Chrome/Edge/Firefox)
```

> Requer conexão com a internet na primeira carga (Three.js vem de CDN).

## 🕹️ Controles

| Tecla | Ação |
|---|---|
| `W A S D` | Mover |
| `Mouse` | Girar câmera |
| `Shift` | Correr |
| `Espaço` | Pular |
| `F` / Clique esq. | Ataque físico |
| `1` | 🔥 Incendio — bola de fogo (15 MP) |
| `2` | ❄️ Glacius — congela o alvo (20 MP) |
| `3` | 🛡️ Protego — escudo por 6s (30 MP) |
| `4` | 💚 Episkey — cura 40 HP (25 MP) |
| `Q` | Beber poção (+50 HP) |
| `E` | Interagir (portal / mercador / baú) |

## 🗺️ O que fazer

1. **Mundo aberto**: ande pelo vale, cace slimes (XP + ouro + poções), visite o castelo, compre poções com o mercador e abra o baú do vilarejo.
2. **Suba de nível**: cada nível aumenta HP, MP e dano.
3. **Arena (Jogos Vorazes)**: entre no portal roxo. Você + 7 tributos com IA; a cúpula de fogo encolhe e queima quem ficar fora. Elimine todos (ou deixe que se eliminem) para vencer.

## 🛠️ Tecnologia

- [Three.js r152](https://threejs.org/) via CDN (sem build, sem dependências locais)
- Terreno procedural, sombras dinâmicas, partículas, IA com máquina de estados
- Áudio procedural com WebAudio (sem arquivos de áudio)
