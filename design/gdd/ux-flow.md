# UX Flow — Game_Words

> Detalhamento de fluxos de interação, layout, onboarding e
> comportamentos especiais da camada de experiência do jogador.
> Companion document do [`game-concept.md`](game-concept.md), que
> descreve a mecânica em nível conceitual; este aqui descreve **como
> o jogador interage** com essa mecânica.
>
> Documento criativo. Detalhes de execução visual (paleta, animação,
> tipografia, easings, durações exatas) ficam abertos para os
> sub-agentes de arte e UI sob a diretriz "zen e minimalista".

---

## 1. Plataforma e Orientação

- **Plataforma alvo**: Mobile
- **Orientação**: Portrait (vertical)
- O design deve assumir operação com polegar único como padrão; suporte
  a duas mãos é bônus, não premissa.

## 2. Hierarquia Visual de Prioridade

Em ordem decrescente de proeminência na tela:

1. **Board de merge** — elemento principal de interação
2. **Lacunas da palavra** — alvo da dedução
3. **Dica** — texto descritivo do animal
4. **Contador de tentativas** — feedback visual claro quando o jogador
   comete um erro (perda de tentativa precisa ser inequívoca)
5. **Letter Status Display** — estado de cada letra do alfabeto
   (não tentada / acertou na palavra / errou na palavra)

A hierarquia governa decisões de tamanho, posição e contraste visual.
O board ocupa o centro de atenção; o status display é periférico mas
sempre visível.

## 3. Fluxo de Interação Principal

### 3.1 Merge (combinação de letras iguais ou adjacentes)

Letras se combinam por **duas regras simultâneas**, ambas com wrap
circular (Z↔A):

- **Letras iguais** → resultado = próxima no alfabeto. Ex: A+A=B,
  B+B=C, Z+Z=A (wrap)
- **Letras adjacentes no alfabeto** → resultado depende da direção
  do drag:
  - **Forward chain** (target = próximo da source): resultado =
    próximo do target. Ex: A+B=C, B+C=D
  - **Backward chain** (target = anterior da source): resultado =
    anterior do target. Ex: B+A=Z (wrap), A+Z=Y (wrap)

Fluxo do drag:

1. Jogador toca em uma letra do board e inicia drag
2. Durante o drag, a letra acompanha o dedo
3. **Drop sobre letra igual** → merge (regra 1), VFX
4. **Drop sobre letra adjacente no alfabeto** → merge (regra 2),
   forward ou backward conforme a direção, VFX
5. **Drop sobre letra nem igual nem adjacente** → ação cancelada,
   snap-back para posição original
6. **Drop fora do board** (e fora da área de commit) → ação cancelada,
   snap-back

Após qualquer merge bem-sucedido, o board executa cascata: letras
acima da posição vazia descem, e novas letras randomizadas entram pelo
topo.

### 3.2 Commit (tentativa de letra contra a palavra)

Esta é a única ação que custa no jogo — precisa de proteção contra
misdrag.

1. Jogador arrasta uma letra do board em direção à área da palavra
2. Quando o drag entra na **zona de drop de commit** (uma região
   visualmente distinta acima/próxima das lacunas — **NÃO dentro das
   lacunas**), inicia uma pequena pausa de detecção (timing exato a
   ser definido pelos sub-agentes de UI/art-director sob diretriz
   minimalista)
3. Após a pausa, a zona de drop recebe **highlight visual de
   confirmação** — sinalizando que soltar ali confirmará a tentativa
4. Soltar na zona de drop = **commit**:
   - **Letra correta**: as lacunas correspondentes são preenchidas com
     a letra (incluindo todas as ocorrências da letra na palavra, no
     padrão clássico de forca); VFX de acerto; nenhuma tentativa
     consumida
   - **Letra errada**: feedback VFX claro de erro (com ênfase no
     contador de tentativas decrescendo); -1 tentativa; nenhuma
     lacuna preenchida
5. Mover o drag para fora da zona de drop **antes da pausa terminar** =
   cancela o commit; soltar fora = snap-back

**Regra crítica**: letras **NÃO PODEM aparecer dentro das lacunas
durante o drag**. Isso vazaria informação visual sobre encaixe e
quebraria a integridade do Pillar 1. A letra arrastada só entra nas
lacunas como **resultado** de um commit correto.

### 3.3 Cancelamento

Drag pode ser cancelado de três formas:
- Soltar sobre letra diferente (no board)
- Soltar fora de qualquer zona ativa (board ou commit)
- Mover o drag para fora da zona de drop antes da confirmação

Em todos os casos: snap-back suave para a posição original. Sem
penalidade, sem mudança de estado.

## 4. Comportamentos Especiais

### 4.1 Repetição de letras já tentadas
Se uma letra já foi cometida (correta ou errada), tentar comprometê-la
novamente:
- A letra **não recebe o highlight de confirmação** ao entrar na zona
  de drop
- A confirmação não é possível — a letra "fica bloqueada" de encaixar
  na zona de drop
- O jogador não recebe penalidade adicional (não perde nova tentativa)
- Sem mensagem de erro explícita — o silent block via no-highlight é
  o feedback

Essa decisão prioriza zen-feel sobre punição por desatenção.

### 4.2 Comprimento da palavra
As lacunas mostram o número de letras da palavra desde o início do
nível. O jogador sabe imediatamente que está tentando uma palavra de
6 letras, por exemplo.

### 4.3 Letras pré-reveladas
**Nenhuma letra é pré-revelada em nenhum nível.** O jogador sempre
parte de lacunas vazias.

### 4.4 Letras dentro das lacunas
Lacunas são **display passivo**, não interativas. Não recebem drag,
não acionam ações. Servem apenas para mostrar progresso (letras
corretas reveladas) e estrutura (número de letras da palavra).

## 5. Onboarding

### 5.1 Sequência forçada no nível 1
O primeiro nível introduz mecânicas progressivamente:
1. O jogo desbloqueia apenas a ação de **merge** inicialmente — o
   jogador é guiado a combinar letras antes de poder comprometer
2. Após o primeiro merge bem-sucedido, o jogo desbloqueia a ação de
   **commit** — o jogador é guiado a arrastar uma letra produzida
   para a zona de drop e confirmar
3. A partir do segundo nível, todas as ações estão disponíveis sem
   restrição

A escolha exata de pacing, micro-textos guia (se houver), e ritmo da
sequência é decisão dos sub-agentes de UI sob a diretriz minimalista.

### 5.2 Dica passiva (níveis 1–3)
Se o jogador permanecer sem interagir por **1 segundo**:
- Duas letras iguais no board se aproximam levemente e retornam à
  posição original — animação sutil sugerindo combinação
- A dica passiva fica ativa nos **3 primeiros níveis**; a partir do
  nível 4 deixa de aparecer

**Edge case**: se não houver duas letras iguais no board no momento,
a dica passiva simplesmente não dispara nessa rodada de espera. O
trigger volta a operar quando duas letras iguais coexistirem no board.

## 6. Sinalização de Dificuldade

O jogador deve perceber claramente quando os parâmetros do jogo mudam.

### 6.1 Crescimento do board (5x5 → 8x8)
O aumento de grid é abrupto em níveis específicos. Quando ocorre, a
transição deve ser visualmente notável — o jogador deve entender
"agora o jogo tem mais espaço". Detalhe da transição animada fica
para os sub-agentes de UI.

### 6.2 Redução de tentativas (5 → 4 → 3)
A transição entre breakpoints (1–5 → 6–10 → 11+) deve ser
**inequivocamente sinalizada**:
- No início do nível em que o orçamento muda (ex: nível 6), uma
  comunicação visual clara informa: "agora você tem 4 tentativas".
- O contador de tentativas reflete imediatamente o novo orçamento.
- A intenção é tornar o momento memorável — o jogador sente "ops,
  ficou mais difícil".

Forma exata da comunicação (tela intermediária, animação de contador,
texto efêmero, etc.) fica em aberto para os sub-agentes de UI.

## 7. Tela de Vitória

Exibida quando a palavra é completada.

**Conteúdo:**
- Indicação de vitória (mínima, zen)
- Estatísticas da rodada:
  - Número de merges realizados
  - Número de tentativas gastas
- **Comparativo de melhor desempenho do jogador no mesmo nível** —
  ex: "Seu melhor: 8 merges, 1 tentativa"
- Botão **"Próximo"** → carrega o próximo nível (com palavra
  randomizada)

**Justificativa do comparativo**: registro local de bests não constitui
meta-progressão mecânica (não gateia conteúdo, não altera o jogo);
opera como transparência narrativa para que os números tenham peso.
Coerente com os anti-pillars.

## 8. Tela de Derrota

Exibida quando o orçamento de tentativas se esgota.

**Conteúdo:**
- Indicação de derrota (mínima, zen — sem dramatização punitiva)
- Revelação da palavra correta
- Estatísticas da rodada (merges realizados, tentativas usadas)
- Dois botões:
  - **"Começar do nível 1"** → reinicia a progressão endless com nova
    palavra randomizada no nível 1
  - **"Refazer este nível"** → mesmo nível, **nova palavra
    randomizada** (não a palavra que derrotou)

Refazer não permite re-tentar a palavra específica que derrotou — o
jogador aprende com a revelação na tela de derrota, mas não pode
farmar a mesma palavra.

## 9. Game Feel

- **Estética geral**: zen, minimalista, calma
- **Som**: nenhum por enquanto — apenas VFX
- **Animações**: suaves, sem screen-shake exagerado, sem celebrações
  excessivas
- **Erro / perda de tentativa**: feedback visual **inequívoco** (o
  jogador não pode confundir um erro com sucesso), mas dentro da
  paleta zen — não é hostil, é claro
- **Vitória**: celebração mínima — o próximo nível é a recompensa

Paleta, animações principais (merge VFX) e timings de cascade estão
concretizados nas seções 9.1–9.3 abaixo. Tipografia, microcopy, ícones
e demais elementos decorativos ficam abertos para os sub-agentes de
**art-director** e **ui-designer** sob a diretriz acima.

### 9.1 Sistema de Cores das Letras

Toda ocorrência da mesma letra renderiza com a mesma cor de fundo.
**Adjacency cromática reforça adjacency alfabética**: o jogador
identifica pares mergeáveis (alfabeticamente vizinhos) por scan de cor.

**Paleta (26 letras)**: closed-loop em torno de toda a roda de cor,
um único giro de 360° em 26 passos (~13.85° por letra). Saturação
baixa-média (HSL S entre 25–58), lightness média-alta (L entre 57–79)
— aérea, relaxante, jamais pesada.

**Princípio de sequenciamento** (inversão da iteração anterior):
vizinhos alfabéticos têm **passo cromático suave e perceptível**, não
salto. A sequência percorre quente → frio → quente em loop completo:
creme baunilha (A) → âmbar (C) → terracota (D-E) → vinho (F-G) →
malva-lavanda (H-J) → azul-pedra (K-M) → musgo-sálvia (N-Q) → oliva
(R-T) → mostarda (U-W) → nude quente (X-Y) → bege dourado (Z),
fechando suavemente em A.

**Wrap Z↔A crítico**: porque a regra de merge permite Z+A=B (forward
via wrap) e A+Z=Y (backward via wrap), a paleta precisa fechar
suavemente nesse par. Z (bege dourado, hue 32°) está a ΔH 8° de A
(creme baunilha, hue 40°) — o par mais suave de toda a sequência,
exatamente onde o loop fecha.

**Tabela**:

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

**Cor universal do glyph (letra)**: `#2E2418` — marrom-café muito
escuro, quente. Contraste WCAG ≥4.5:1 sobre os 26 backgrounds (a
maioria ≥7:1, atingindo AAA). Coerente com a paleta: o texto é terra,
só mais profunda.

**Fundo da aplicação**: `#F4ECE0` — off-white quente, mais claro que
qualquer letra (L=92%), fica perceptualmente fora do loop. O conjunto
inteiro lê como letras flutuando sobre pergaminho.

**Nota de UX**: nesta iteração, adjacency cromática é o **sinal
intencional** — todos os pares vizinhos no alfabeto têm cores
próximas (esse é o ponto). O risco se inverte em relação à versão
anterior: letras não-adjacentes alfabeticamente podem ocasionalmente
parecer similares de relance (ex: distância grande no alfabeto +
acidente cromático). O glyph da letra continua sendo a autoridade
final. Drag entre letras não-adjacentes faz snap-back sem penalidade
(§3.1), então misperception não tem custo de tentativa.

### 9.2 VFX de Merge

Duração total **320ms** do início da fusão até cell totalmente
assentado. Sistema aceita novo drag a partir do ms 180 (chain-merge
fluido).

**Phase 1 — Impact (0–180ms)**:
- Bloom radial macio (Gaussian blur ~12px, sem borda dura) centrado no cell-alvo
- Cor do bloom: cor de fundo da **nova** letra (ex: A+A→B usa `#D9B79A`) — feedback é "você criou um B", não "você destruiu dois A"
- Escala do bloom: cresce de 0.8× → 1.6× do cell
- Opacity do bloom: sobe 0 → 0.55 nos primeiros 80ms (ease-out), decai 0.55 → 0 entre 80–180ms (ease-in)
- Anel sutil de expansão integrado ao bloom: stroke 1.5px, mesma cor, opacity peak 0.35, expande 0.9× → 1.8× ao longo dos 180ms — ancora o bloom geometricamente sem virar segundo elemento visual
- Novo cell aparece com opacity 0 → 1 nos primeiros 120ms
- Cell-source (o que estava sendo arrastado) desaparece instantaneamente em ms 0 — a fusão é narrada pelo bloom, não pelo apagamento

**Phase 2 — Settle (180–320ms)**:
- Novo cell respira: scale 1.0× → 1.08× (peak em ms 220) → 1.0× (ms 320)
- Easing: `cubic-bezier(0.34, 1.2, 0.64, 1)` — overshoot suave, sem rebote
- Sem screen shake, sem partículas adicionais

**Rationale**: peak de opacity 0.55 é forte em visão periférica mas
baixo o suficiente para não cansar após centenas de repetições por
sessão. O breath de 1.08× confirma "isto é um cell novo" sem invocar
match-3 candy-bounce.

### 9.3 Animação de Cascade

Substitui o refill instantâneo. O jogador precisa perceber o que
mudou — sem animação, o board "salta" e a leitura quebra.

**Letras descendo** (cells que caem para preencher vazios):
- Duração por célula percorrida: **180ms**
- Easing: `cubic-bezier(0.45, 0, 0.55, 1)` — ease-in-out limpo, sem bounce no pouso (bounce evocaria match-3 candy, anti-zen)
- Stagger: **35ms** entre cells da mesma coluna, com o cell de menor distância iniciando primeiro — cria cascata visual "de baixo para cima começando"

**Novo cell spawnando no topo**:
- Origem: 1 célula acima da borda superior visível, opacity 0
- Movimento: desliza para a posição final na coluna em **220ms** (mesma curva dos falling)
- Fade-in: opacity 0 → 1 nos primeiros 90ms do movimento, evitando "pop" sobre a borda
- Start time: junto com o último falling letter da coluna — a coluna inteira move como uma única onda

**Múltiplas colunas simultâneas**: start sincronizado (todas começam
logo após o fim do merge VFX, ms 320 do timestamp local); finish livre
— cada coluna pousa quando termina sua queda. Stagger entre colunas
criaria onda lateral distrativa.

**Duração total típica** (do fim do merge VFX ao board assentado):
~575ms para 1–2 cells descendo, ~785ms para coluna inteira (8 cells).

**Input durante a cascade**: aceito. A animação é comunicação, não
gate. Jogador que quer chain-merge sente fluidez; jogador que está
pensando vê tudo.

## 10. Em Aberto (para sub-agentes UI / art-director)

Lista de decisões que este documento explicitamente NÃO toma — são
delegadas aos sub-agentes responsáveis sob as diretrizes definidas:

- Tamanho exato de células do board nos diferentes níveis
- Comportamento de lacunas em palavras muito longas (wrap, fonte
  menor, scroll horizontal)
- Timing exato da pausa pré-highlight no commit
- Estilo visual exato do highlight de confirmação
- Animação exata da dica passiva (níveis 1–3)
- Animação exata da transição de breakpoint (redução de tentativas)
- Animação exata do crescimento de board
- Microcopy (textos curtos guia, mensagens de vitória/derrota,
  rótulos de botões)
- Estilo visual da comunicação de transição de breakpoint
- Tipografia, ícones, e elementos decorativos
- Acessibilidade (deferida para escopo futuro, não MVP)
