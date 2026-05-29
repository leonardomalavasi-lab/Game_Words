# Game Concept — Game_Words

## Visão
Um jogo de forca em português onde o jogador recebe uma dica descritiva
sobre um animal e tenta revelar o nome combinando raciocínio semântico
com a produção tática de letras via merge. O orçamento de tentativas é
escasso e diminui em breakpoints de nível; merges são livres. A tensão
mora no momento de comprometer uma letra contra a palavra.

**Gênero**: Jogo de dedução paciente. Não é jogo de reflexo nem de
risk-management — é raciocínio lógico com tempo livre para pensar.

**Plataforma alvo**: Mobile, orientação portrait.

**Estilo / Game Feel**: Zen e minimalista. Paciência é virtude, ritmo é
tranquilo. Sem música, sem efeitos sonoros — apenas VFX. A direção
estética e os detalhes de animação ficam abertos para os sub-agentes
de arte e UI sob essa diretriz.

**Core Fantasy**: *"Sei qual é o animal. Mas para tentar uma letra,
preciso construí-la — e tentativas são caras."*

## Mecânica Core
- O jogador vê a categoria do nível e uma dica textual descrevendo
  um termo dessa categoria
- O nome do termo é exibido como lacunas (uma por letra), com o
  comprimento da palavra visível desde o início. Em termos
  multi-palavra (ex: "HARRY POTTER"), os espaços são pré-revelados
  como pausas visuais
- Um board exibe letras randomizadas que o jogador pode combinar por
  drag-and-drop
- **Grid do board**: 5x5 em níveis iniciais, escalando até 8x8 em
  níveis avançados conforme as palavras ficam mais longas
- **Merges**: ocorrem por **duas regras simultâneas**, ambas com
  wrap circular (Z↔A):
  - **Letras iguais** → resultado = próxima no alfabeto. Ex: A+A=B,
    B+B=C, Z+Z=A (wrap)
  - **Letras adjacentes no alfabeto** → a direção do drag determina
    o resultado:
    - **Forward chain** (target = próximo da source): resultado =
      próximo do target. Ex: A+B=C, B+C=D, Y+Z=A (wrap)
    - **Backward chain** (target = anterior da source): resultado =
      anterior do target. Ex: B+A=Z (wrap), A+Z=Y (wrap), C+B=A
  - Qualquer outra combinação (letras nem iguais nem adjacentes) →
    cancela, sem penalidade
- O board se repõe por cascata quando letras são consumidas (estilo
  match-puzzle), com novas letras descendo do topo
- Para tentar uma letra contra a palavra, o jogador comete a letra
  produzida — detalhe completo do fluxo de commit em
  [`ux-flow.md`](ux-flow.md)
- Merges são livres — sem custo, sem timer
- Letras erradas comprometidas contra a palavra custam tentativas
- Nenhuma letra é pré-revelada
- O jogo termina em vitória (palavra completa) ou derrota (tentativas
  esgotadas), seguido por novo nível

## Estrutura de Progressão
- **Modo endless**: níveis se sucedem indefinidamente com palavras
  randomizadas. Não há fim definido.
- A dificuldade escala por:
  - Tamanho do board (5x5 → 8x8)
  - Tamanho/complexidade da palavra
  - Orçamento de tentativas (ver Pillar 2)
- Em caso de derrota, o jogador escolhe entre recomeçar do nível 1 ou
  refazer o nível atual — sempre com nova palavra randomizada.

## Idioma
Português (Brasil)

## Temas
O jogo opera sobre nove categorias temáticas, sorteadas a cada
rodada. O jogador vê a categoria ativa no HUD logo acima do nível,
e a dica imediatamente abaixo:

- **Animais** — fauna doméstica e selvagem
- **Cidades** — capitais e cidades icônicas do mundo
- **Filmes** — títulos cinematográficos consagrados
- **Séries** — séries de TV
- **Atores/Atrizes** — nomes de intérpretes (entradas multi-palavra)
- **Corpo Humano** — partes anatômicas e órgãos
- **Animações** — personagens de animação ocidental e oriental
- **Personagens** — figuras icônicas de filmes, séries e literatura
- **Esportes** — modalidades

O schema do Banco de Palavras suporta categoria via campo dedicado
(ver `technical-preferences.md` → Expansibilidade temática), então
adicionar/remover categorias é operação de dados, não de código.

## Pillars

1. **Dedução antes da sorte.** A dica deve ser informativa o suficiente
   para que um jogador atento possa resolver sem depender de frequência
   estatística de letras.

   **Design test**: dada a dica sem as lacunas, ≥60% dos jogadores
   nomeiam o animal frio. Se a dica falha esse teste, ela viola o pillar
   — reescreve ou descarta.

2. **Tensão por escassez de tentativas.** O orçamento de tentativas é a
   **única** alavanca de pressão do jogo. Sem timer, sem custo de merge.
   Apenas letras erradas comprometidas contra a palavra custam -1
   tentativa.

   **Orçamento por breakpoint**:
   - Níveis 1–5: **5 tentativas**
   - Níveis 6–10: **4 tentativas**
   - Níveis 11+: **3 tentativas**

   A transição é abrupta (não interpolada) para criar momentos
   memoráveis de aumento de dificuldade. A redução deve ser sinalizada
   claramente ao jogador quando entra na nova faixa.

   **Função do orçamento**: o orçamento serve para **forçar disciplina
   de dedução**, não para constituir o desafio principal do jogo. O
   jogador tem tempo livre para pensar e planejar; o que ele NÃO pode
   fazer é frequência-testing (tentar A, E, O sem motivo). O orçamento
   é a alavanca que torna paciência uma virtude e chute uma penalidade.

   **Regra de balanceamento**: toda dificuldade adicional do jogo deve
   atravessar variações na dica, no tamanho da palavra, no tamanho do
   board, ou nas transições de breakpoint — nunca custos adicionais no
   merge.

3. **O merge layer é a superfície de expansão.** Toda nova mecânica do
   jogo — power-ups, dicas adicionais, modificadores, especiais — deve
   nascer no board de merge ou ser produzida via merge. E toda nova
   mecânica deve servir o Pillar 1 (ajudar dedução), nunca atalhá-lo.

   **Importante**: power-ups operam na camada de **dedução da palavra**,
   não na camada de economia do merge. O merge é o canal de
   manifestação; a entrega de valor é ajuda à descoberta da palavra.

   **Design test para qualquer novo conteúdo futuro**:
   - Aparece no board ou via merge? Se não, viola o pillar.
   - Ajuda a deduzir (revela letra no board que está na palavra,
     exclui letra do board que não está na palavra, dá sinônimo,
     mostra contexto, narra categoria) — candidato válido.
   - Substitui a dedução (revela a palavra inteira, preenche letra
     automaticamente nas lacunas) — rejeitado.

## Anti-pillars (o que este jogo NÃO é)
- **Não é um jogo de progressão de longo prazo** — sem XP, sem unlocks,
  sem meta-níveis que gateiem conteúdo ou alterem mecânicas. Estatísticas
  pessoais comparativas (melhor desempenho no mesmo nível) são exibidas
  na tela de vitória como transparência narrativa, não como mecânica
  de progressão — não gateiam nada nem alteram o jogo.
- **Não pressiona com timer** — nem dentro da rodada, nem entre rodadas.
  O jogador tem tempo livre para pensar e planejar merges.
- **Não pune com derrotas duras** — derrota mostra a palavra correta e
  oferece nova rodada imediata.
- **Não cobra recursos pelo merge** — o merge é livre. Qualquer
  proposta de custo de merge será rejeitada por conflito direto com
  Pillar 2.
- **Não usa power-ups que substituam a dedução** — power-ups que
  revelem a palavra ou preencham lacunas automaticamente serão
  rejeitados por conflito com Pillar 3.
- **Não é jogo de reflexo**. A paciência do jogador é virtude, não
  obstáculo.

## MVP
- Banco de palavras (Animais, português) com schema completo
- Rubrica de qualidade de dicas + sistema de dicas
- Mecânica de forca: lacunas, comprometimento de letra, orçamento de
  tentativas por breakpoint
- Merge Board System: grid 5x5→8x8, drag-and-drop, cascata, refill
- Letter Generation Rules: progressão alfabética A→Z, spawn e refill
- Letter Commitment Flow: comprometer letra produzida contra a palavra
  (ver detalhe em [`ux-flow.md`](ux-flow.md))
- Difficulty Curve: orçamento por breakpoint + complexidade da palavra +
  tamanho do board
- Feedback VFX de merge, acerto e erro (sem som)
- Tela de vitória com comparativo de desempenho no nível
- Tela de derrota com opções de "começar do nível 1" ou "refazer este
  nível"
- Letter Status Display: exibe estado de cada letra do alfabeto
  (não tentada / acertou na palavra / errou na palavra)
- Onboarding mínimo: sequência forçada no nível 1 + dica passiva nos
  níveis 1–3 (detalhe em [`ux-flow.md`](ux-flow.md))

## Roadmap (forward-looking)

Decisões já sinalizadas mas fora do escopo imediato. Registradas aqui
para que a evolução futura não seja feita no improviso.

### Dica como power-up (monetização)
No estado MVP, a dica é exposta por default em todos os níveis. No
estado futuro monetizado, o jogador inicia o nível vendo apenas o tema
(ex: *"Tema: Animais"*) e o board de lacunas. A dica em si vira
power-up adquirível via Rewarded Video ou IAP.

**Implicação para o Pillar 1**: quando essa transição ocorrer, o
Pillar 1 ("Dedução antes da sorte") precisará de revisão. O design
test atual (≥60% nomeação cega da dica) só faz sentido com a dica
exposta. No estado sem dica, o que protege a dedução? Candidatos a
investigar: cardinalidade pequena do tema, dicas grátis em níveis
iniciais como onboarding, sugestões visuais no board, ou letras
pré-reveladas em níveis fáceis. Decisão a ser tomada quando o roadmap
chegar a esse ponto.

### Power-ups de reshuffle
Para situações em que o board não está produzindo letras úteis, futuro
power-up de reshuffle (re-randomização do board) pode ser introduzido.
Mantido como ideia, fora do escopo MVP.
