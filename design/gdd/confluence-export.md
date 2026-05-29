# Game_Words — Game Concept + UX Flow

> Documento integrado de referência: conceito do jogo + detalhamento de fluxos de UX. Destinado a designers, programadores e produtores. Português (Brasil).

**Identidade rápida:**

| Campo | Valor |
|---|---|
| Gênero | Dedução paciente |
| Plataforma | Mobile (portrait) |
| Idioma | Português (Brasil) |
| Categorias | 9 temas sorteados a cada rodada (Animais, Cidades, Filmes, Séries, Atores/Atrizes, Corpo Humano, Animações, Personagens, Esportes) |
| Termos | Multi-palavra suportado (ex. HARRY POTTER, TOM HANKS) — espaços pré-revelados |
| Game feel | Zen, minimalista, sem som (apenas VFX) |

---

## 1. Visão Geral

Um jogo de forca em português onde o jogador recebe uma dica descritiva sobre um termo (animal, cidade, filme, ator, etc.) e tenta revelar o nome combinando raciocínio semântico com a produção tática de letras via merge. O orçamento de tentativas é escasso e diminui em breakpoints de nível; merges são livres. A tensão mora no momento de comprometer uma letra contra a palavra.

**Gênero:** Jogo de dedução paciente. Não é jogo de reflexo nem de risk-management — é raciocínio lógico com tempo livre para pensar.

> **Core Fantasy:** *"Sei qual é o termo. Mas para tentar uma letra, preciso construí-la — e tentativas são caras."*

---

## 2. Plataforma e Game Feel

- **Plataforma alvo:** Mobile
- **Orientação:** Portrait (vertical)
- O design deve assumir operação com polegar único como padrão; suporte a duas mãos é bônus, não premissa.
- **Estilo / Game Feel:** Zen e minimalista. Paciência é virtude, ritmo é tranquilo. Sem música, sem efeitos sonoros — apenas VFX.
- **Animações:** suaves, sem screen-shake exagerado, sem celebrações excessivas.
- **Erro / perda de tentativa:** feedback visual **inequívoco** (o jogador não pode confundir um erro com sucesso), mas dentro da paleta zen — não é hostil, é claro.
- **Vitória:** celebração mínima — o próximo nível é a recompensa.

Direção estética e detalhes de animação ficam abertos para os sub-agentes de arte e UI sob essa diretriz.

---

## 3. Mecânica Core

- O jogador vê a **categoria** ativa (sorteada entre 9) e uma dica textual descrevendo um termo dessa categoria.
- O nome do termo é exibido como **lacunas** (uma por letra), com o comprimento visível desde o início. Em termos multi-palavra (ex. *"HARRY POTTER"*, *"TOM HANKS"*), os espaços já aparecem **pré-revelados** como pausas visuais entre os grupos de lacunas — não são letras jogáveis.
- Um **board** exibe letras randomizadas que o jogador pode combinar por drag-and-drop.
- **Grid do board:** 5x5 em níveis iniciais, escalando até 8x8 em níveis avançados conforme as palavras ficam mais longas.
- **Regras de merge — duas regras simultâneas**, ambas com wrap circular Z↔A:
    - **Letras iguais** → resultado = próxima letra no alfabeto. Ex: `A+A=B`, `B+B=C`, `Z+Z=A` (wrap).
    - **Letras adjacentes no alfabeto** → direção do drag determina o resultado:
        - **Forward chain** (target = next(source)): resultado = next(target). Ex: `A+B=C`, `B+C=D`, `Y+Z=A` (wrap).
        - **Backward chain** (target = prev(source)): resultado = prev(target). Ex: `B+A=Z` (wrap), `A+Z=Y` (wrap), `C+B=A`.
    - **Qualquer outra combinação** (nem iguais nem adjacentes) → cancela, sem penalidade.
- O board se repõe por cascata quando letras são consumidas (estilo match-puzzle), com novas letras descendo do topo.
- Para tentar uma letra contra a palavra, o jogador **comete** a letra produzida (ver Fluxo de Interação).
- **Merges são livres** — sem custo, sem timer.
- **Letras erradas comprometidas contra a palavra custam tentativas.**
- Nenhuma letra é pré-revelada (espaços de termos multi-palavra são estrutura, não revelação).
- O jogo termina em vitória (palavra completa) ou derrota (tentativas esgotadas), seguido por novo nível.

### Decisão de merge — árvore

```mermaid
flowchart TD
    Drag[Jogador solta letra<br/>sobre outra letra] --> Q1{source == target?}
    Q1 -->|Sim<br/>letras iguais| R1[Resultado = next source<br/>wrap Z to A]
    Q1 -->|Não| Q2{target == next source?}
    Q2 -->|Sim<br/>forward chain| R2[Resultado = next target<br/>wrap Z to A]
    Q2 -->|Não| Q3{target == prev source?}
    Q3 -->|Sim<br/>backward chain| R3[Resultado = prev target<br/>wrap A to Z]
    Q3 -->|Não<br/>letras não iguais nem adjacentes| Cancel[Cancela merge<br/>snap-back, sem penalidade]
    R1 --> Cascade[VFX 320ms + cascade]
    R2 --> Cascade
    R3 --> Cascade
```

### Mock UI — wireframe mobile portrait

```
+----------------------------------------+
| [notch]                                |
|                                        |
| Nível 3   Categoria: Filmes   ♥♥♥○○    |
|                                        |
| +------------------------------------+ |
| | DICA                               | |
| | "Bruxo órfão de cicatriz na testa, | |
| |  estuda magia em uma escola        | |
| |  britânica."                       | |
| +------------------------------------+ |
|                                        |
| +- - - - - - - - - - - - - - - - - -+ |
| |   ZONA DE DROP (COMMIT)            | |
| |   arraste uma letra aqui e         | |
| |   mantenha para confirmar          | |
| +- - - - - - - - - - - - - - - - - -+ |
|                                        |
|  [H][_][_][_][Y]  ·  [P][_][_][_][E][R]|
|        ↑ "HARRY POTTER" — espaço       |
|          pré-revelado entre palavras   |
|                                        |
|  MERGE BOARD (5x5)                     |
|  +---+---+---+---+---+                 |
|  | A | C | A | B | D |                 |
|  +---+---+---+---+---+                 |
|  | F | B*| A | E | A |  *highlight    |
|  +---+---+---+---+---+                 |
|  | C | A | G | B | A |                 |
|  +---+---+---+---+---+                 |
|  | A | D | A | C | E |                 |
|  +---+---+---+---+---+                 |
|  | B | A | F | A | A |                 |
|  +---+---+---+---+---+                 |
|                                        |
|  LETRAS TENTADAS                       |
|  A B C D E F G H I J K L M             |
|  · · · · ✓ · ✓ · · ✗ · · ·             |
|  N O P Q R S T U V W X Y Z             |
|  · ✗ · · · · ✓ · · · · · ·             |
|                                        |
|  ✓ acertou   ✗ errou   · não tentada   |
+----------------------------------------+
```

> **Pontos críticos do layout:**
> - **Zona de drop (commit) é distinta das lacunas.** A letra arrastada NÃO entra nas lacunas durante o drag.
> - **Lacunas são display passivo:** não recebem drag, não acionam ações.
> - **Contador de tentativas** sempre visível no topo.

### Paleta cíclica das letras (v2)

Toda ocorrência da mesma letra renderiza com a mesma cor de fundo. **Adjacency cromática reforça adjacency alfabética** — o jogador identifica pares mergeáveis (alfabeticamente vizinhos) por scan de cor. A paleta percorre um único giro de 360° em 26 passos (~13.85° por letra), saturação baixa-média (HSL S entre 25–58), lightness média-alta (L entre 57–79). Fecha suavemente em Z(32°) → A(40°) com ΔH 8°, exatamente onde o wrap acontece.

| Letra | Hex | HSL | Nome |
|---|---|---|---|
| A | `#EAD9A8` | hsl(40, 56%, 79%) | creme baunilha |
| B | `#E6CA9A` | hsl(38, 56%, 75%) | amarelo trigo |
| C | `#E2B98D` | hsl(28, 56%, 72%) | âmbar suave |
| D | `#DCA787` | hsl(18, 52%, 70%) | pêssego fosco |
| E | `#D29586` | hsl(8, 47%, 68%) | terracota clara |
| F | `#C68588` | hsl(357, 38%, 65%) | rosa-tijolo |
| G | `#BC7A92` | hsl(343, 33%, 61%) | rosa-vinho |
| H | `#B47A9F` | hsl(323, 27%, 59%) | uva poeira |
| I | `#AC7FAA` | hsl(305, 22%, 58%) | malva pálido |
| J | `#A187AF` | hsl(285, 21%, 60%) | lavanda fosca |
| K | `#928FB3` | hsl(265, 23%, 63%) | violeta névoa |
| L | `#8597B6` | hsl(245, 22%, 65%) | azul-acinzentado |
| M | `#7DA1B7` | hsl(225, 24%, 67%) | azul-pedra |
| N | `#7CAEB5` | hsl(205, 27%, 65%) | aqua suave |
| O | `#82B6AB` | hsl(185, 24%, 61%) | verde-mar pálido |
| P | `#86B89E` | hsl(165, 24%, 62%) | sálvia clara |
| Q | `#8DB893` | hsl(145, 22%, 64%) | musgo aberto |
| R | `#98B98D` | hsl(125, 23%, 64%) | folhagem clara |
| S | `#A6B989` | hsl(105, 26%, 64%) | verde-feno |
| T | `#B4B889` | hsl(90, 28%, 63%) | oliva pálida |
| U | `#C0B68A` | hsl(75, 32%, 65%) | musgo dourado |
| V | `#CBB48C` | hsl(60, 36%, 67%) | trigo maduro |
| W | `#D2B08D` | hsl(45, 40%, 69%) | mostarda areia |
| X | `#DBB295` | hsl(28, 50%, 72%) | dourado fosco |
| Y | `#E2BAA1` | hsl(22, 54%, 76%) | nude quente |
| Z | `#E7C9A7` | hsl(32, 58%, 78%) | bege dourado |

- **Glyph universal das letras:** `#2E2418` (marrom-café muito escuro, quente; contraste WCAG ≥4.5:1 em todos os 26 backgrounds, maioria ≥7:1 — AAA).
- **Fundo da aplicação:** `#F4ECE0` (off-white quente, L=92%, fora do loop perceptual).

> Drag entre letras não-adjacentes faz snap-back sem penalidade — misperception cromática não tem custo de tentativa. O glyph da letra continua sendo a autoridade final.

### VFX de merge — timeline

Duração total **320ms**. Sistema aceita novo drag a partir do ms 180 (chain-merge fluido). A cor do bloom é a cor do **novo** cell — feedback é "você criou um B", não "destruiu dois A".

```mermaid
sequenceDiagram
    participant J as Jogador
    participant B as Board
    participant V as VFX
    J->>B: Drop sobre letra (merge válido)
    Note over V: ms 0 — source desaparece
    B->>V: Phase 1 — Impact
    Note over V: ms 0-80 — bloom sobe opacity 0 to 0.55<br/>(cor do novo cell, Gaussian blur 12px)<br/>anel expande 0.9x to 1.8x
    Note over V: ms 80-180 — bloom decai 0.55 to 0<br/>novo cell fade-in opacity 0 to 1 (ms 0-120)
    B->>V: Phase 2 — Settle
    Note over V: ms 180-220 — overshoot scale 1.0 to 1.08
    Note over V: ms 220-320 — relax scale 1.08 to 1.0
    V-->>J: ms 180 — aceita novo drag (chain)
    V-->>B: ms 320 — assentado
```

### Cascade — animação pós-merge

Substitui o refill instantâneo. O jogador precisa perceber o que mudou — sem animação, o board "salta" e a leitura quebra.

```mermaid
graph LR
    M[Merge consumido<br/>ms 320 do merge VFX] --> F[Falling letters<br/>180ms por célula<br/>ease-in-out<br/>stagger 35ms intra-coluna]
    F --> S[Spawn no topo<br/>220ms, opacity 0 to 1<br/>nos primeiros 90ms]
    S --> R[Board assentado<br/>~575ms 1-2 cells<br/>~785ms coluna inteira]
```

- **Stagger intra-coluna:** 35ms entre cells, menor distância inicia primeiro — cria cascata visual "de baixo para cima começando".
- **Múltiplas colunas:** start sincronizado, finish livre. Sem stagger entre colunas (evita onda lateral distrativa).
- **Sem bounce no pouso** — bounce evocaria match-3 candy, anti-zen.
- **Input durante a cascade:** aceito. A animação é comunicação, não gate.

### Loop de gameplay

```mermaid
flowchart TD
    A[Ler dica<br/>e analisar lacunas] --> B[Formar hipótese:<br/>qual letra tentar?]
    B --> C[Merge até a letra<br/>livre, sem custo]
    C --> D[Arrasta para<br/>zona de drop]
    D --> E[Pausa de detecção]
    E --> F[Highlight de<br/>confirmação]
    F --> G[Solta = COMMIT<br/>único momento que custa]
    G --> H{Resultado}
    H -->|Acerto| I[Preenche lacuna<br/>sem custo]
    H -->|Erro| J[-1 tentativa<br/>sem revelar nada]
    I --> K{Palavra completa?}
    J --> L{Tentativas = 0?}
    K -->|Sim| M[VITÓRIA]
    K -->|Não| B
    L -->|Sim| N[DERROTA]
    L -->|Não| B
```

---

## 4. Estrutura de Progressão

- **Modo endless:** níveis se sucedem indefinidamente com palavras randomizadas. Não há fim definido.
- **Escalas de dificuldade:**
  - Tamanho do board (5x5 → 8x8)
  - Tamanho/complexidade da palavra
  - Orçamento de tentativas (ver Pillar 2)
- Em caso de derrota, o jogador escolhe entre **recomeçar do nível 1** ou **refazer o nível atual** — sempre com nova palavra randomizada.

### Breakpoints de tentativas

```mermaid
gantt
    title Orçamento de Tentativas por Breakpoint
    dateFormat X
    axisFormat %s
    section Tentativas
    5 tentativas (Níveis 1-5)   :done, 0, 5
    4 tentativas (Níveis 6-10)  :active, 5, 10
    3 tentativas (Níveis 11+)   :crit, 10, 20
```

| Faixa de níveis | Tentativas | Transição |
|---|---|---|
| Níveis 1–5 | **5** | — |
| Níveis 6–10 | **4** | −1 ao entrar no nível 6 |
| Níveis 11+ | **3** | −1 ao entrar no nível 11 |

> A transição é **abrupta** (não interpolada) para criar momentos memoráveis de aumento de dificuldade. A redução é sinalizada claramente quando o jogador entra na nova faixa.

---

## 5. Os Três Pillars

```mermaid
mindmap
  root((Core Fantasy<br/>"Sei qual é o termo,<br/>mas preciso construir a letra"))
    Pillar 1<br/>Dedução antes da sorte
      Protege qualidade<br/>informativa da dica
      Teste: >=60% nomeia<br/>o termo sem lacunas
    Pillar 2<br/>Tensão por escassez de tentativas
      Protege orçamento<br/>como única alavanca
      5 -> 4 -> 3 tentativas
      Merge nunca custa
    Pillar 3<br/>Merge layer é a superfície de expansão
      Protege coerência<br/>de expansões futuras
      Power-ups ajudam<br/>não substituem dedução
```

### Pillar 1 — Dedução antes da sorte

A dica deve ser informativa o suficiente para que um jogador atento possa resolver sem depender de frequência estatística de letras.

> **Design test:** dada a dica *sem* as lacunas, **≥60% dos jogadores nomeiam o termo frio**. Se a dica falha esse teste, ela viola o pillar — reescreve ou descarta.

#### Rubrica de dicas — exemplos (tema Animais)

| Dica | Veredicto | Resposta esperada | Racional |
|---|---|---|---|
| "Mamífero felino, listrado em laranja e preto, vive em florestas asiáticas." | **BOA** | TIGRE | Espécie, padrão visual único e bioma. Convergência de pistas leva a uma resposta dominante. |
| "Mamífero aquático, o maior animal do planeta, vive nos oceanos." | **BOA** | BALEIA | Superlativo descritivo ("maior"), habitat e classe convergem para uma única resposta plausível. |
| "Animal de quatro patas." | **RUIM** | Ambíguo | Cardinalidade enorme (cachorro, gato, cavalo, vaca, leão...). Força frequência-testing. Viola Pillar 1. |
| "Animal que voa." | **RUIM** | Ambíguo | Inclui qualquer ave, morcegos, insetos. Sem distinção espécie/tamanho/habitat, falha o teste de ≥60% de nomeação cega. |

### Pillar 2 — Tensão por escassez de tentativas

O orçamento de tentativas é a **única** alavanca de pressão do jogo. Sem timer, sem custo de merge. Apenas letras erradas comprometidas contra a palavra custam −1 tentativa.

> **Função do orçamento:** o orçamento serve para **forçar disciplina de dedução**, não para constituir o desafio principal do jogo. O jogador tem tempo livre para pensar e planejar; o que ele NÃO pode fazer é frequência-testing (tentar A, E, O sem motivo). O orçamento é a alavanca que torna paciência uma virtude e chute uma penalidade.

> **Regra de balanceamento:** toda dificuldade adicional do jogo deve atravessar variações na **dica**, no **tamanho da palavra**, no **tamanho do board**, ou nas **transições de breakpoint** — nunca custos adicionais no merge.

### Pillar 3 — O merge layer é a superfície de expansão

Toda nova mecânica do jogo — power-ups, dicas adicionais, modificadores, especiais — deve nascer no board de merge ou ser produzida via merge. E toda nova mecânica deve servir o Pillar 1 (ajudar dedução), nunca atalhá-lo.

> **Importante:** power-ups operam na camada de **dedução da palavra**, não na camada de economia do merge. O merge é o canal de manifestação; a entrega de valor é ajuda à descoberta da palavra.

#### Validade de power-ups — fluxo de decisão

```mermaid
flowchart TD
    Start[Nova mecânica proposta] --> Q1{Aparece no board<br/>ou via merge?}
    Q1 -->|Não| R1[REJEITADO<br/>viola Pillar 3]
    Q1 -->|Sim| Q2{O que faz com<br/>a dedução da palavra?}
    Q2 -->|Ajuda<br/>revela letra do board,<br/>exclui letra, sinônimo,<br/>contexto, categoria| OK[VÁLIDO]
    Q2 -->|Substitui<br/>revela a palavra,<br/>preenche lacuna automaticamente| R2[REJEITADO<br/>viola Pillar 1]
```

| Cenário | Aparece no board? | Faz com dedução | Veredicto |
|---|---|---|---|
| Revela letra do board que está na palavra | Sim | Ajuda | **VÁLIDO** |
| Exclui letra que não está na palavra | Sim | Ajuda | **VÁLIDO** |
| Dá sinônimo, mostra contexto, narra categoria | Sim | Ajuda | **VÁLIDO** |
| Revela a palavra inteira | Sim | Substitui | REJEITADO |
| Preenche letra automaticamente nas lacunas | Sim | Substitui | REJEITADO |
| Ajuda dedução mas fora do merge layer | Não | Ajuda | REJEITADO |
| Substitui dedução e fora do merge | Não | Substitui | REJEITADO |

---

## 6. Anti-pillars (o que este jogo NÃO é)

- **Não é um jogo de progressão de longo prazo** — sem XP, sem unlocks, sem meta-níveis que gateiem conteúdo ou alterem mecânicas. Estatísticas pessoais comparativas (melhor desempenho no mesmo nível) são exibidas na tela de vitória como transparência narrativa, não como mecânica de progressão.
- **Não pressiona com timer** — nem dentro da rodada, nem entre rodadas. O jogador tem tempo livre para pensar e planejar merges.
- **Não pune com derrotas duras** — derrota mostra a palavra correta e oferece nova rodada imediata.
- **Não cobra recursos pelo merge** — o merge é livre. Qualquer proposta de custo de merge será rejeitada por conflito direto com Pillar 2.
- **Não usa power-ups que substituam a dedução** — power-ups que revelem a palavra ou preencham lacunas automaticamente serão rejeitados por conflito com Pillar 3.
- **Não é jogo de reflexo.** A paciência do jogador é virtude, não obstáculo.

---

## 7. Fluxo de Interação (UX)

### Hierarquia visual de prioridade

Em ordem decrescente de proeminência na tela:

1. **Board de merge** — elemento principal de interação
2. **Lacunas da palavra** — alvo da dedução
3. **Dica** — texto descritivo do termo
4. **Contador de tentativas** — feedback visual claro quando o jogador comete um erro (perda de tentativa precisa ser inequívoca)
5. **Letter Status Display** — estado de cada letra do alfabeto (não tentada / acertou / errou)

A hierarquia governa decisões de tamanho, posição e contraste visual. O board ocupa o centro de atenção; o status display é periférico mas sempre visível.

### Merge (letras iguais ou adjacentes)

Letras se combinam por **duas regras simultâneas**, ambas com wrap circular Z↔A (ver "Decisão de merge — árvore" na seção 3 acima).

1. Jogador toca em uma letra do board e inicia drag.
2. Durante o drag, a letra acompanha o dedo.
3. **Drop sobre letra igual** → merge (regra 1: `A+A=B`, ..., `Z+Z=A` com wrap), com VFX.
4. **Drop sobre letra adjacente no alfabeto** → merge (regra 2): forward (`A→B = C`, `Y→Z = A` wrap) ou backward (`B→A = Z` wrap, `C→B = A`) conforme a direção do drag.
5. **Drop sobre letra nem igual nem adjacente** → ação cancelada, snap-back para posição original.
6. **Drop fora do board** (e fora da área de commit) → ação cancelada, snap-back.

Em todos os cancelamentos: sem penalidade. Após qualquer merge bem-sucedido, o board executa cascata (ver §3 — Cascade).

### Commit (tentativa de letra contra a palavra)

Esta é a **única ação que custa** no jogo — precisa de proteção contra misdrag.

#### Máquina de estados do gesto de commit

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Dragging: jogador toca letra
    Dragging --> InDropZone: drag entra na zona de drop
    Dragging --> Idle: solta fora (snap-back)
    InDropZone: zona de drop\n(pausa de detecção em curso)
    InDropZone --> Highlighted: pausa completa
    InDropZone --> Dragging: sai da zona\nantes da pausa terminar
    InDropZone --> Idle: solta antes do highlight\n(snap-back)
    Highlighted: zona de drop\nem highlight de confirmação
    Highlighted --> Committed: solta na zona
    Highlighted --> Dragging: sai da zona
    Highlighted --> Idle: solta fora (snap-back)
    Committed --> Correct: letra está na palavra
    Committed --> Wrong: letra não está
    Correct: preenche todas as ocorrências\nnenhuma tentativa consumida
    Wrong: -1 tentativa\nfeedback VFX claro
    Correct --> Idle
    Wrong --> Idle
```

#### Etapas detalhadas

1. Jogador arrasta uma letra do board em direção à área da palavra.
2. Quando o drag entra na **zona de drop de commit** (uma região visualmente distinta acima/próxima das lacunas — **NÃO dentro das lacunas**), inicia uma pequena pausa de detecção (timing exato a ser definido pelos sub-agentes de UI/art-director).
3. Após a pausa, a zona de drop recebe **highlight visual de confirmação** — sinalizando que soltar ali confirmará a tentativa.
4. **Soltar na zona de drop = commit:**
   - **Letra correta:** as lacunas correspondentes são preenchidas com a letra (incluindo todas as ocorrências da letra na palavra, no padrão clássico de forca); VFX de acerto; nenhuma tentativa consumida.
   - **Letra errada:** feedback VFX claro de erro (com ênfase no contador de tentativas decrescendo); −1 tentativa; nenhuma lacuna preenchida.
5. Mover o drag para fora da zona de drop **antes da pausa terminar** = cancela o commit; soltar fora = snap-back.

> **Regra crítica:** letras **NÃO PODEM aparecer dentro das lacunas durante o drag**. Isso vazaria informação visual sobre encaixe e quebraria a integridade do Pillar 1. A letra arrastada só entra nas lacunas como **resultado** de um commit correto.

### Cancelamento

Drag pode ser cancelado de três formas:

- Soltar sobre letra diferente (no board)
- Soltar fora de qualquer zona ativa (board ou commit)
- Mover o drag para fora da zona de drop antes da confirmação

Em todos os casos: snap-back suave para a posição original. **Sem penalidade, sem mudança de estado.**

### Comportamentos especiais

#### Repetição de letras já tentadas (silent block)

Se uma letra já foi cometida (correta ou errada), tentar comprometê-la novamente:

- A letra **não recebe o highlight de confirmação** ao entrar na zona de drop.
- A confirmação não é possível — a letra "fica bloqueada" de encaixar na zona de drop.
- O jogador **não recebe penalidade adicional** (não perde nova tentativa).
- Sem mensagem de erro explícita — o silent block via no-highlight é o feedback.

> Essa decisão prioriza zen-feel sobre punição por desatenção.

#### Comprimento da palavra

As lacunas mostram o número de letras da palavra desde o início do nível. O jogador sabe imediatamente que está tentando uma palavra de 6 letras, por exemplo.

#### Letras pré-reveladas

**Nenhuma letra é pré-revelada em nenhum nível.** O jogador sempre parte de lacunas vazias.

#### Letras dentro das lacunas

Lacunas são **display passivo**, não interativas. Não recebem drag, não acionam ações. Servem apenas para mostrar progresso (letras corretas reveladas) e estrutura (número de letras da palavra).

---

## 8. Onboarding

### Sequência forçada no nível 1

O primeiro nível introduz mecânicas progressivamente:

1. O jogo desbloqueia apenas a ação de **merge** inicialmente — o jogador é guiado a combinar letras antes de poder comprometer.
2. Após o primeiro merge bem-sucedido, o jogo desbloqueia a ação de **commit** — o jogador é guiado a arrastar uma letra produzida para a zona de drop e confirmar.
3. A partir do segundo nível, todas as ações estão disponíveis sem restrição.

A escolha exata de pacing, micro-textos guia (se houver), e ritmo da sequência é decisão dos sub-agentes de UI sob a diretriz minimalista.

### Dica passiva (níveis 1–3)

Se o jogador permanecer sem interagir por **1 segundo**:

- Duas letras iguais no board se aproximam levemente e retornam à posição original — animação sutil sugerindo combinação.
- A dica passiva fica ativa nos **3 primeiros níveis**; a partir do nível 4 deixa de aparecer.

> **Edge case:** se não houver duas letras iguais no board no momento, a dica passiva simplesmente não dispara nessa rodada de espera. O trigger volta a operar quando duas letras iguais coexistirem no board.

---

## 9. Telas de Fim de Rodada

### Tela de Vitória

Exibida quando a palavra é completada.

**Conteúdo:**

- Indicação de vitória (mínima, zen)
- Estatísticas da rodada:
  - Número de merges realizados
  - Número de tentativas gastas
- **Comparativo de melhor desempenho do jogador no mesmo nível** — ex: *"Seu melhor: 8 merges, 1 tentativa"*
- Botão **"Próximo"** → carrega o próximo nível (com palavra randomizada)

> **Justificativa do comparativo:** registro local de bests não constitui meta-progressão mecânica (não gateia conteúdo, não altera o jogo); opera como transparência narrativa para que os números tenham peso. Coerente com os anti-pillars.

### Tela de Derrota

Exibida quando o orçamento de tentativas se esgota.

**Conteúdo:**

- Indicação de derrota (mínima, zen — sem dramatização punitiva)
- Revelação da palavra correta
- Estatísticas da rodada (merges realizados, tentativas usadas)
- Dois botões:
  - **"Começar do nível 1"** → reinicia a progressão endless com nova palavra randomizada no nível 1
  - **"Refazer este nível"** → mesmo nível, **nova palavra randomizada** (não a palavra que derrotou)

> Refazer não permite re-tentar a palavra específica que derrotou — o jogador aprende com a revelação na tela de derrota, mas não pode farmar a mesma palavra.

---

## 10. Sinalização de Dificuldade

O jogador deve perceber claramente quando os parâmetros do jogo mudam.

### Crescimento do board (5x5 → 8x8)

O aumento de grid é abrupto em níveis específicos. Quando ocorre, a transição deve ser visualmente notável — o jogador deve entender "agora o jogo tem mais espaço". Detalhe da transição animada fica para os sub-agentes de UI.

### Redução de tentativas (5 → 4 → 3)

A transição entre breakpoints (1–5 → 6–10 → 11+) deve ser **inequivocamente sinalizada**:

- No início do nível em que o orçamento muda (ex: nível 6), uma comunicação visual clara informa: "agora você tem 4 tentativas".
- O contador de tentativas reflete imediatamente o novo orçamento.
- A intenção é tornar o momento memorável — o jogador sente "ops, ficou mais difícil".

> Forma exata da comunicação (tela intermediária, animação de contador, texto efêmero, etc.) fica em aberto para os sub-agentes de UI.

---

## 11. MVP — Sistemas e Escopo

Escopo mínimo para validar o conceito completo:

| Sistema | Descrição |
|---|---|
| Banco de palavras | 9 categorias (Animais, Cidades, Filmes, Séries, Atores/Atrizes, Corpo Humano, Animações, Personagens, Esportes), português, schema agnóstico ao tema. Suporta termos multi-palavra (espaços pré-revelados). |
| Rubrica de dicas | Sistema de dicas com qualidade controlada pelo teste de ≥60% de nomeação cega. |
| Mecânica de forca | Lacunas (com espaços pré-revelados em termos multi-palavra), comprometimento de letra, orçamento de tentativas por breakpoint. |
| Merge Board System | Grid 5x5 → 8x8, drag-and-drop, **duas regras de merge (iguais + adjacentes, com wrap Z↔A)**, cascata (180ms falling + 220ms spawn), refill por novas letras descendo do topo. |
| Letter Generation Rules | Regras de spawn e refill; **paleta cíclica v2** (26 cores, glyph `#2E2418`, fundo `#F4ECE0`). |
| Letter Commitment Flow | Comprometer letra produzida contra a palavra (drag → drop zone → pausa → highlight → solta). |
| Difficulty Curve | Orçamento por breakpoint + complexidade da palavra + tamanho do board. |
| Feedback VFX | Animações de merge, acerto e erro (sem som). |
| Tela de vitória | Estatísticas da rodada + comparativo de melhor desempenho no nível. |
| Tela de derrota | Revela palavra + botões "Começar do nível 1" / "Refazer este nível". |
| Letter Status Display | Exibe estado de cada letra do alfabeto: não tentada / acertou / errou. |
| Onboarding mínimo | Sequência forçada no nível 1 (merge antes de commit) + dica passiva nos níveis 1–3. |

---

## 12. Roadmap (forward-looking)

Decisões já sinalizadas mas fora do escopo imediato. Registradas para que a evolução futura não seja feita no improviso.

### Expansão de categorias (pós-MVP)

O MVP já lança com 9 categorias. Categorias adicionais futuras (Comidas, Países, Música, Marcas, etc.) são triviais: o schema do Banco de Palavras é agnóstico ao tema (campo `categoria`); adicionar/remover categoria é operação de dados, não de código (ver `technical-preferences.md` → Expansibilidade temática).

### Dica como power-up — monetização (pós-MVP)

No estado MVP, a dica é exposta por default em todos os níveis. No estado futuro monetizado, o jogador inicia o nível vendo apenas a categoria (ex: *"Categoria: Filmes"*) e o board de lacunas. A dica em si vira power-up adquirível via Rewarded Video ou IAP.

> **Implicação para o Pillar 1:** quando essa transição ocorrer, o Pillar 1 ("Dedução antes da sorte") precisará de revisão. O design test atual (≥60% nomeação cega da dica) só faz sentido com a dica exposta. No estado sem dica, o que protege a dedução? Candidatos a investigar: cardinalidade pequena da categoria, dicas grátis em níveis iniciais como onboarding, sugestões visuais no board, ou letras pré-reveladas em níveis fáceis. Decisão a ser tomada quando o roadmap chegar a esse ponto.

### Power-ups de reshuffle (pós-MVP)

Para situações em que o board não está produzindo letras úteis, futuro power-up de reshuffle (re-randomização do board) pode ser introduzido. Mantido como ideia, fora do escopo MVP.

---

*Game_Words — Game Concept + UX Flow · Documento de referência interna · Português (Brasil)*
