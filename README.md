# Exercício 3.1 — Service Blueprint AS-IS de um Serviço Público

**Aluna:** Gislaine Martins de Paula
**Disciplina:** IDP-TD 2026
**Serviço escolhido:** Atendimento ao Seguro-Desemprego pela URA da Caixa (0800 726 0207), com transbordo para a Central Alô Trabalho 158 do MTE

---

## Índice dos entregáveis

### Parte A — Meta-prompt
- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt usado para iniciar a deep research que subsidia o blueprint AS-IS

### Parte B — Deep research adversarial (v1 → audit_v1 → v2 → audit_v2 → v3)
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa original do assistente 1, Claude (como o serviço opera hoje)
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — auditoria da v1 pelo assistente 2, Gemini
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — revisão do assistente 1 após a audit_v1
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria (sobre a v2) pelo assistente 2
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final do assistente 1 após a audit_v2

### Parte C — Service Blueprint AS-IS via `/grill-me`
- [C_grill_transcript.md](C_grill_transcript.md) — transcript integral da sessão `/grill-me` (7 rodadas + confirmação)
- [C_blueprint_asis.md](C_blueprint_asis.md) — Service Blueprint **AS-IS** elaborado conceitualmente (camadas + linhas + fail points)

### Parte D — Diagrama
- [D_diagrama_asis.md](D_diagrama_asis.md) — diagrama da jornada a partir dos itens da Parte C (Mermaid)

### Material de apoio (fora da rubrica)
- [apoio/](apoio/) — prompt de pesquisa gerado na Parte A e insumos do exercício 2.1 (mapa de atores e relatório final)

---

## Configuração do autograder

- Marcador presente: [`.autograde-exercise`](.autograde-exercise) (conteúdo: `3.1`)

Para validar localmente:

```bash
autograde validar 3.1
```
