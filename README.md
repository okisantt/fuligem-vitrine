<div align="center">

<p>
<a href="https://fuligem-rpg.pages.dev/"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="midia/inicio.webp">
<img src="midia/previa.webp" width="100%" alt="Prévia do Fuligem: cenas do trailer, tela inicial, NPCs, ficha de personagem e mapa 3D da cidade">
</picture></a>
</p>

# FULIGEM

**RPG de interpretação por texto em uma cidade-catedral,<br>com NPCs que têm ficha, segredos e memória própria.**

[**Visitar a cidade**](https://fuligem-rpg.pages.dev/) &nbsp;|&nbsp; [Trailer com som (51 s)](https://cdn.jsdelivr.net/gh/okisantt/fuligem-vitrine@main/midia/trailer.mp4) &nbsp;|&nbsp; [Passeio pelo site (19 s)](https://cdn.jsdelivr.net/gh/okisantt/fuligem-vitrine@main/midia/passeio.mp4) &nbsp;|&nbsp; [In English](#in-english)

</div>

> Esta é a página pública do projeto, com prints, vídeos e a explicação técnica. O código fica em um repositório privado, porque o jogo ainda não abriu. **O site no ar é a vitrine:** história, NPCs, mapa, cenários, facções e regras já podem ser visitados. Contas, fichas e conversas dependem do servidor do jogo e abrem depois.

## A cidade em números

| NPCs com ficha | Cenários | Salas | Distritos | Facções | Regras |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **56** | **37** | **120** | **11** | **15** | **20 capítulos** |

## Telas

<table>
<tr>
<td colspan="2"><img src="midia/mapa.webp" alt="Mapa 3D de Vésper com os distritos e os covis marcados"><br><sub><b>Mapa de Vésper.</b> A cidade inteira em 3D no navegador. Dá para arrastar, girar e aproximar, e uma ronda automática voa de covil em covil.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="midia/npcs.webp" alt="Carrossel de NPCs em painéis inclinados"><br><sub><b>NPCs.</b> Cada painel abre com o mouse e leva à ficha.</sub></td>
<td width="50%" valign="top"><img src="midia/ficha.webp" alt="Ficha do Barão Lucien Aldebrandt"><br><sub><b>Ficha.</b> Voz, frases, retratos por emoção e nível de ameaça.</sub></td>
</tr>
<tr>
<td valign="top"><img src="midia/cenarios.webp" alt="Página de cenários"><br><sub><b>Cenários.</b> Onde as conversas acontecem, cada um com as suas salas.</sub></td>
<td valign="top"><img src="midia/faccoes.webp" alt="Página de facções"><br><sub><b>Facções.</b> Quinze bandeiras, com cargos e prestígio.</sub></td>
</tr>
<tr>
<td valign="top"><img src="midia/sistema.webp" alt="Página do sistema de regras Ignição"><br><sub><b>Sistema Ignição.</b> As regras de mesa, com teste em 1d20.</sub></td>
<td valign="top"><img src="midia/historia.webp" alt="Página da história de Vésper"><br><sub><b>História.</b> O Monólito, a Nafta e a Fuligem.</sub></td>
</tr>
</table>

<div align="center">
<img src="midia/celular-inicio.webp" width="260" alt="Tela inicial no celular"> &nbsp; <img src="midia/celular-ficha.webp" width="260" alt="Ficha de NPC no celular">
</div>

## Como funciona por dentro

```mermaid
flowchart LR
    N["Navegador<br>React 19, Three.js, Motion"]
    W["Cloudflare Worker<br>API em Hono"]
    S["Durable Objects<br>salas em tempo real"]
    D[("D1<br>dados do jogo")]
    K[("KV<br>mídia")]
    A["Firebase Auth"]
    L["Modelo de linguagem<br>interpreta o NPC pela ficha"]

    N -->|HTTPS| W
    S -->|mensagens ao vivo| N
    N -->|login| A
    W -->|confere o token| A
    W --> D
    W --> K
    W --> S
    W --> L
```

- **Um Worker só.** A API, as salas e o site do jogo cabem no mesmo deploy da Cloudflare, sem servidor para manter ligado. A vitrine de hoje é o mesmo site, montado sem as partes que dependem da API.
- **Uma sala, um Durable Object.** As mensagens entram pela API, com login, e a sala só repassa. Pelo WebSocket ninguém escreve, e a sala dorme quando ninguém fala.
- **Mapa desenhado na hora.** Relevo, prédios, luzes e fumaça são geometria em Three.js, não um vídeo.
- **O NPC segue a ficha.** Personalidade, segredos e limites ficam na ficha, e a memória guarda, em frases curtas, o que aconteceu com cada personagem.
- **Entrada desconfiada.** Cada campo que chega à API é lido com tipo e tamanho limitados, e imagem só entra se estiver hospedada no próprio jogo. O Markdown dos jogadores passa pelo DOMPurify antes de aparecer.
- **Teste com banco de verdade.** Os testes da API rodam em Vitest sobre um D1 em memória, com todas as migrações aplicadas. O projeto tem quase mil casos de teste.

**Tecnologias:** TypeScript, React 19, Vite 8, Tailwind CSS 4, Three.js, Motion, React Query, React Router, Hono, Cloudflare Workers, D1, KV, Durable Objects, Firebase Auth e Vitest.

## In English

FULIGEM is a text role-playing game set in a cathedral city, with 56 NPCs that have their own sheets, secrets and memory. The city is drawn in 3D in the browser with Three.js, and the back end runs on a single Cloudflare Worker with D1, KV and Durable Objects for real-time rooms. The game has not opened yet, so the source code is private. The [live site](https://fuligem-rpg.pages.dev/) is a showcase: the story, NPCs, map, settings, factions and rules are open, while accounts and conversations come later. Everything is in Brazilian Portuguese.

---

<div align="center">

Um projeto de [Isaac Santt](https://github.com/okisantt)

</div>
