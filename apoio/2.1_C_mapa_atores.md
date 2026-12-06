# Mapa de Atores — Atendimento ao Seguro-Desemprego pela URA da Caixa (0800 726 0207) e Central 158 do MTE

> **Status: VERSÃO FINAL** — decidida na sessão `/grill-me` (rodadas 1–5,
> Q1–Q18) e revisada contra `B_relatorio_assistente_v3.md` (ver "Revisão pós-v3"
> em `C_grill_transcript.md`). Cada ator e relação abaixo corresponde à tabela
> final (seção 6) e às seções 2–5 da v3.

**Serviço:** Atendimento ao Seguro-Desemprego · **Canais:** URA da Caixa,
0800 726 0207 (Caixa Cidadão), e Central Alô Trabalho 158, do MTE ·
**Órgãos:** MTE (gestor do programa, opera o 158) e Caixa (agente pagador,
opera o 0800).

**Fronteira da jornada (Q4):** do momento em que o cidadão liga para o
0800 726 0207 (Caixa) ou para o 158 (MTE) até obter uma resposta (status,
orientação ou encaminhamento). Empregador e pagamento ficam como atores
**indiretos**, sem etapa própria.

**Taxonomia (v3, §6):** cada ator tem um único tipo — **Pessoa**,
**Organização**, **Sistema** ou **Canal**.

## Diagrama de relações

```mermaid
flowchart LR
  Cidadao([Cidadão requerente]) -->|liga 0800 726 0207| URA[URA da Caixa - 0800 726 0207]
  Cidadao -->|liga 158| C158[Central Alô Trabalho 158 - MTE]
  Cidadao -.->|liga por engano| URA111[URA 111 da Caixa - Bolsa Família]
  URA -->|teclas digitadas| DTMF[Árvore de menus DTMF da URA]
  DTMF -->|opção escolhida / rota| URA
  URA -->|consulta status por NIS/CPF| SisSD[(Sistema do Seguro-Desemprego - motor de regras, Dataprev)]
  SisSD -->|status do requerimento| URA
  URA -->|informa status| Cidadao
  URA -->|transbordo: caso fora das opções| Atendente[Atendente humano N1]
  C158 -->|transbordo só no horário humano| Atendente
  Atendente -->|consulta| SisSD
  Atendente -->|escala caso/reclamação| Supervisor[Supervisor da central]
  Cidadao -.->|desiste na fila ou fora do horário| Desistencia{{Desistência}}
  Desistencia -.->|migra para canal alternativo| SINE
  URA -->|encaminha p/ canal digital| App[App Carteira de Trabalho Digital / gov.br]
  Atendente -.->|benefício negado: só informa e encaminha recurso| SINE[Posto SINE / Superintendência Regional do Trabalho]
  SisSD -->|notificação digital do indeferimento| App
  App -->|recurso em até 120 dias da notificação| SisSD
  Cidadao -->|reclama do atendimento| Ouvidoria[Ouvidoria Caixa / Fala.BR]
  Ouvidoria -->|demanda resposta| Caixa
  Terceirizada[Empresa terceirizada das centrais - pendente] -.->|operaria sob SLA| URA
  Terceirizada -.->|emprega e gere metas| Atendente
  Caixa -->|opera| URA
  Caixa -->|opera| URA111
  Caixa -->|define e acompanha métricas de resolução e abandono| DTMF
  MTE[Ministério do Trabalho e Emprego] -->|opera| C158
  MTE -->|gere o programa e responde pela decisão| SisSD
  CODEFAT[CODEFAT] -->|normatiza - Res. 957/2022 e 1027/2025| SisSD
  MTE -->|delega pagamento| Caixa
  Empregador[Empregador - indireto] -.->|envia dados via eSocial/CNIS| SisSD
```

## Pontos críticos da jornada

| Ponto | O que acontece | Quem responde | Decisão / fonte |
|---|---|---|---|
| **Árvore de menus DTMF (ator mais crítico)** | Decide a rota de todas as ligações por teclas. Menus confusos, exigência do NIS e falta de opção para casos atípicos geram repetição, transbordo e desistência | **Proposta (Q18):** a Caixa é dona das métricas (resolução na URA, abandono por opção), por seu know-how e equipe; a operação diária fica com quem opera a central (terceirização **pendente**) | Q16, Q18; v3 §5 |
| Transbordo para humano | Na URA da Caixa, ocorre quando o caso não cabe nas opções da árvore. No 158, só existe no horário humano (horário diverge entre fontes) | Caixa (0800); MTE (158); terceirizada, se confirmada | Q11; v3 §3 |
| Fila e desistência | Principal ponto de ruptura; o próprio 158 orienta "tentar novamente". Quem desiste migra para o SINE ou o gov.br | Operadora da central; Caixa e MTE na fiscalização. SLA, espera e abandono **sem dado público** | Q12; v3 §3 |
| Identificação do cidadão | Por NIS/CPF **digitados** no menu, sem ator próprio de autenticação. A conta gov.br vale só no canal digital, porque exige letramento digital | URA da Caixa + Sistema do Seguro-Desemprego | Q14; v3 §5 |
| **"Não é comigo" Caixa × MTE** | Três números de dois órgãos (0800 e 111 da Caixa; 158 do MTE). A negativa é decisão do MTE, executada pelo motor de regras; a Caixa só informa | MTE (decisão); Caixa (canal sem poder de resolução) | Q13; v3 §2 |
| Recurso | 120 dias a partir da notificação, que pode ser **só digital**; análise em cerca de 30 dias. Pelo gov.br/app ou no SINE | MTE; cidadão | v3 §4 |

## Tabela de atores

| # | Ator | Tipo | Papel na jornada | RACI | Entra | Sai | Decisão |
|---|------|------|------------------|------|-------|-----|---------|
| 1 | Cidadão requerente | Pessoa | Liga, digita NIS/CPF, busca status ou orientação | R (iniciar contato) | t=0 (ligação) | resposta ou desistência | Q5 |
| 2 | URA da Caixa — 0800 726 0207 | Canal | Status, pendências e pagamento; transborda ao atendente | R (triagem) | t=0 | transbordo/fim da ligação | Q5, revisão pós-v3 |
| 3 | Árvore de menus DTMF da URA | Sistema | Roteia a ligação por teclas (**ator mais crítico**) | R (roteamento) | após a saudação | rota definida | Q6(a), Q16, Q18, revisão pós-v3 |
| 4 | Central Alô Trabalho 158 (MTE) | Canal | Orientação e solicitação; eletrônico 24h, humano em horário restrito | R (orientação) | t=0 | transbordo/fim da ligação | revisão pós-v3 |
| 5 | Sistema do Seguro-Desemprego (motor de regras, Dataprev) | Sistema | Cruza eSocial/CNIS e aplica as regras de habilitação; emite notificações | C (fonte de dados e resultado) | consulta de status | resposta à consulta | Q6(b), revisão pós-v3 |
| 6 | Atendente humano N1 | Pessoa | Atende o transbordo nas centrais | R (resolver/encaminhar) | transbordo | resolução/encaminhamento | Q5 |
| 7 | Supervisor da central | Pessoa | Trata escalonamentos e reclamações | A (escalonamento) | escalonamento | caso fechado | Q5 |
| 8 | Empresa terceirizada das centrais (pendente) | Organização | Operaria 0800/158 sob SLA — **não verificada** | R (execução operacional, se confirmada) | invisível | — | Q8, revisão pós-v3 |
| 9 | Caixa | Organização | Agente pagador; opera o 0800 e o 111; dona das métricas da árvore DTMF | A (canal) | invisível | — | Q7, Q18 |
| 10 | Ministério do Trabalho e Emprego (MTE) | Organização | Gere o programa, responde pela decisão, opera o 158 | A (regras e decisão) | invisível | — | Q7 |
| 11 | Ouvidoria Caixa / Fala.BR | Canal | Reclamações e pedidos de informação | I/C | reclamação | resposta ao cidadão | Q9 |
| 12 | Posto SINE / Superintendência Regional do Trabalho | Canal | Recurso e correção de dados presencial; destino de quem desiste | R (fora do telefone) | encaminhamento | sai da jornada telefônica | Q10(a) |
| 13 | App Carteira de Trabalho Digital / gov.br | Canal | Notificação, consulta e recurso (120 dias) | R (fora do telefone) | encaminhamento | sai da jornada telefônica | Q10(b) |
| 14 | Empregador | Organização | Envia os dados (eSocial) usados na habilitação | I | antes de t=0 | — | Q4 |
| 15 | CODEFAT | Organização | Normatiza (Res. 957/2022, alterada pela 1027/2025) | C | invisível | — | Q7 |
| 16 | TCU / CGU | Organização | Auditoria do programa e do contrato com a Dataprev | I (só tabela) | invisível | — | Q9 |
| 17 | Encarregado de Dados (DPO) da Caixa | Pessoa | Ponto de contato LGPD pelo NIS/CPF e pelas gravações. A Caixa só opera o produto, mas é corresponsável pelo tratamento dos dados | C (só tabela) | invisível | — | Q15 |
| 18 | URA 111 da Caixa (Bolsa Família) | Canal | Canal de engano frequente; não trata o Seguro-Desemprego | — | ligação por engano | sem resposta sobre o benefício | revisão pós-v3 |

## Pendências (as mesmas da v3, §7)

- [ ] Tempo de espera, abandono e SLA do 158 e do 0800.
- [ ] Identidade da operadora das centrais (ator 8).
- [ ] Artigo da CODEFAT 957/2022 sobre recurso após a Resolução 1027/2025.
- [ ] Confirmar com a Caixa a proposta da Q18 (dona das métricas da árvore DTMF).
