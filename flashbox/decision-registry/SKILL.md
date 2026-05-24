---
name: decision-registry
description: "Manages Architectural Decision Records (ADRs) for FlashBox. Enables recording, retrieving, and reviewing significant architectural decisions to ensure consistency over time."
---

# Decision Registry (ADR System)

This skill manages Architectural Decision Records (ADRs) for FlashBox. It enables the engineering team to record, retrieve, and review significant architectural decisions to ensure consistency over time and prevent contradictory proposals from IAs.

## Purpose

- Record important architectural decisions with context, alternatives, and consequences
- Provide historical reference for future decisions
- Enable IAs and humans to understand why certain choices were made
- Prevent regression to previously rejected alternatives
- Support compliance and auditing requirements

## ADR Format

Each ADR follows this structure:

```markdown
# ADR-001: Título de la Decisión

## Status
{Proposed | Accepted | Superseded | Deprecated}

## Contexto
Descripción de la situación que motivó esta decisión. Incluye factores técnicos, de negocio, y restricciones.

## Decisión
Descripción clara de lo que se decidió. Debe ser una afirmación positiva.

## Alternativas Consideradas
Lista de otras opciones que fueron evaluadas, con breves pros y contras.

## Consecuencias
### Positivas
- Beneficios directos de esta decisión

### Negativas
- Costos, limitaciones, o compromisos adquiridos

## Fecha
YYYY-MM-DD

## Relacionados
- ADR-002: Relacionada decisión
- Tecnologías o estándares afectados
```

## Workflow

The Decision Registry supports these operations:

### 1. Create New ADR
```bash
/skill flashbox:decision-registry create "Título de la Decisión" --context "Descripción del contexto" --decision "Lo que se decidió"
```

### 2. List ADRs
```bash
/skill flashbox:decision-registry list
```

### 3. View Specific ADR
```bash
/skill flashbox:decision-registry view ADR-001
```

### 4. Update ADR Status
```bash
/skill flashbox:decision-registry update ADR-001 --status Accepted
```

### 5. Search ADRs
```bash
/skill flashbox:decision-registry search "firebase"
```

## Integration with Chief Engineer

The Chief Engineer Supreme Skill must:

1. **Consult ADRs** before making architectural recommendations
2. **Create new ADRs** for significant decisions made during operations
3. **Reference existing ADRs** when justifying choices
4. **Validate consistency** with past decisions

## Storage Location

ADRs are stored in:
`~/.flashbox/adr/`

Each ADR is a separate markdown file named `ADR-XXX-descripcion-corta.md`

## Example ADR

See `ADR-001: Selección de Firebase como backend primario` in the flashbox-adr directory for a complete example.

## Maintenance

- ADRs are immutable once Accepted (only status can be changed to Superseded/Deprecated)
- Quarterly review recommended to update based on new learnings
- Superseded ADRs should reference the new ADR that replaces them