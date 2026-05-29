# Technical Preferences — Game_Words

> Project-scoped technical choices. `@`-included by this project's
> [`CLAUDE.md`](CLAUDE.md) so every session sees the current configuration.
>
> **Filling this in:** run `/setup-engine` for engine + version + language,
> or edit by hand. Update sections as the project matures.

---

## Engine & Language

- **Engine**: [TO BE CONFIGURED — run `/setup-engine`]
- **Engine Version**: [TO BE CONFIGURED]
- **Language**: [TO BE CONFIGURED]
- **Rendering Pipeline**: [TO BE CONFIGURED]
- **Physics**: [TO BE CONFIGURED]
- **Input System**: [TO BE CONFIGURED]

## Naming Conventions

- **Classes / Types**: [TO BE CONFIGURED]
- **Variables / Fields**: [TO BE CONFIGURED]
- **Signals / Events**: [TO BE CONFIGURED]
- **Files**: [TO BE CONFIGURED]
- **Scenes / Prefabs / Components**: [TO BE CONFIGURED]
- **Constants**: [TO BE CONFIGURED]

## Performance Budgets

- **Target Framerate**: [TO BE CONFIGURED]
- **Frame Budget**: [TO BE CONFIGURED]
- **Draw Calls (per frame)**: [TO BE CONFIGURED]
- **Memory Ceiling**: [TO BE CONFIGURED]
- **Load Time Target**: [TO BE CONFIGURED]

## Testing

- **Framework**: [TO BE CONFIGURED]
- **Minimum Coverage**: [TO BE CONFIGURED]
- **Required Tests**: Balance formulas, gameplay systems, networking (if applicable)

## Architectural Principles

### Expansibilidade temática
O schema de conteúdo (banco de palavras, dicas, categorias) deve ser
agnóstico ao tema "Animais". Adicionar uma nova categoria (Países,
Filmes, Objetos) deve ser uma operação de dados — não uma refatoração
de código. Toda estrutura que acoplar lógica de jogo a uma categoria
específica viola este princípio.

**Origem**: rebaixado do conjunto de pillars criativos do projeto
porque é um princípio de arquitetura, não uma decisão criativa.
Ver `design/gdd/game-concept.md` para o conjunto vigente de pillars.

## Forbidden Patterns

> Add as architectural decisions are made. Cross-reference the ADR that
> established each rule.

- [None yet]

## Allowed Libraries / Addons

> Add as dependencies are approved. Cross-reference the ADR or sprint
> where the dependency was accepted.

- [None yet]

## Version Control Conventions

- **Branch naming**: [TO BE CONFIGURED — e.g., `feature/<area>-<short-desc>`]
- **Commit message format**: [TO BE CONFIGURED]
- **PR / merge policy**: [TO BE CONFIGURED]
