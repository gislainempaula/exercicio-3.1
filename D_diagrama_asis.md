# Diagrama AS-IS — Atendimento ao Seguro-Desemprego pela URA da Caixa (0800 726 0207)

> **Base:** `C_blueprint_asis.md`, com as decisões da sessão `/grill-me` registradas em `C_grill_transcript.md` (Rodadas 1–6).
> **Conteúdo:** dois diagramas Mermaid complementares e uma tabela de handoffs.
> - **Diagrama 1:** a matriz do blueprint (5 camadas × 8 etapas × 3 linhas). As relações são verticais: o que o cidadão percebe, quem responde, o que acontece por trás e o que sustenta.
> - **Diagrama 2:** o fluxo da jornada. As relações são horizontais: a sequência das etapas, as bifurcações, o loop do "jogo de empurra" e os fail points críticos ligados ao ponto onde ocorrem.
>
> **Convenções:**
> - **∅** = ausente.
> - **⚠** e fundo vermelho = fail point crítico (F2, F6, F7, F12).
> - Fundo laranja = F16, causa-raiz a montante.
> - Linhas tracejadas = consulta, espelho ou relação indireta.
> - No Diagrama 1, cada linha divisória aparece no título da camada logo abaixo dela (▲ LINHA DE …).

## Diagrama 1 — Blueprint em camadas (etapas 0–7)

```mermaid
flowchart TB
  subgraph EV["① EVIDÊNCIAS FÍSICAS"]
    E0["0 · Termo de rescisão, CTPS Digital<br/>busca mostra 3 números: 0800 · 111 · 158"]
    E1["1 · Boas-vindas gravadas da Caixa"]
    E2["2 · Menu falado numerado<br/>'digite seu CPF'"]
    E3["3 · Frase padronizada<br/>∅ motivo · ∅ próximo passo"]
    E4["4 · Música de espera<br/>∅ posição · ∅ previsão"]
    E5["5 · Voz do atendente<br/>protocolo só falado"]
    E6["6 · 'A Caixa é só agente pagador,<br/>procure o MTE' · ∅ comprovante escrito"]
    E7["7 · Gravação do 158<br/>fora do horário: só menu eletrônico"]
  end

  subgraph AC["② AÇÕES DO CIDADÃO"]
    A0["0 · Procura o número;<br/>tenta app/gov.br e desiste"]
    A1["1 · Disca 0800 726 0207"]
    A2["2 · Tecla opções e digita CPF"]
    A3["3 · Escuta, repete o menu;<br/>escolhe 'falar com atendente'"]
    A4["4 · Espera ou desliga"]
    A5["5 · Explica o caso;<br/>reconfirma identidade"]
    A6["6 · Sai encaminhado,<br/>migra ou religa"]
    A7["⚠ F7 · 7 · Liga ELE MESMO<br/>para o 158 e repete o caso"]
  end


  subgraph FS["▲ LINHA DE INTERAÇÃO ▲ — transbordo e ida ao 158 são ações do cidadão<br/>③ FRONTSTAGE · visível"]
    FS0["0 · Login gov.br / app CTPS Digital"]
    FS1["⚠ F12 · 1 · URA da Caixa · saudação<br/>não anuncia canais acessíveis"]
    FS2["⚠ F2 · 2 · Árvore de menus DTMF<br/>linear, sem saída para casos atípicos"]
    FS3["3 · URA · resposta padronizada"]
    FS4["4 · ∅ ninguém"]
    FS5["⚠ F6 · 5 · Atendente N1 → analista N2<br/>diz só que HÁ um bloqueio"]
    FS6["6 · Atendente fala o encaminhamento"]
    FS7["7 · URA do 158 24h →<br/>atendente MTE só no horário humano"]
  end


  subgraph BS["▲ LINHA DE VISIBILIDADE ▲ — acima: existência do bloqueio · abaixo: tipo B1/B5/B6 e motivo<br/>④ BACKSTAGE · invisível"]
    B0["0 · S-2299 → eSocial → CNIS →<br/>Dataprev habilita; gov.br valida login"]
    B1["1 · Telefonia distribui a chamada"]
    B2["2 · URA consulta status por CPF/NIS"]
    B3["3 · URA lê status espelhado<br/>do processamento MTE/Dataprev"]
    B4["4 · Distribuição para o N1"]
    B5["5 · Consulta SISDE e SIISO um a um;<br/>conciliação manual; vê tipo do bloqueio"]
    B6["6 · ∅ nenhum handoff formal<br/>Caixa → MTE"]
    B7["7 · Atendente MTE consulta habilitação;<br/>só o MTE tem alçada sobre B6"]
  end


  subgraph SP["▲ LINHA DE INTERAÇÃO INTERNA ▲ — fronteira técnica, de alçada e de contrato · quem a atravessa é o cidadão<br/>⑤ PROCESSOS DE SUPORTE"]
    S0["F16 · 0 · eSocial · CNIS · Dataprev · gov.br<br/>causa-raiz: erro do empregador no S-2299"]
    S1["1 · Telefonia Caixa · normativo FP128"]
    S2["2 · SIISO · base PIS/NIS"]
    S3["3 · Sistema do Seguro-Desemprego<br/>Dataprev/MTE, lido por espelho"]
    S4["4 · Dimensionamento<br/>operadora: lacuna"]
    S5["5 · SISDE lacuna + SIISO · Chat CAIXA<br/>MTE alçada B6 · Judiciário B5"]
    S6["6 · Contratos MTE–Caixa 11/2021 e 07/2026<br/>remuneram o pagamento, não o atendimento"]
    S7["7 · Sistemas de habilitação do MTE<br/>Central 158 · operação MTE"]
  end

  %% Evidência percebida → ação do cidadão
  E0 -.-> A0
  E1 -.-> A1
  E2 -.-> A2
  E3 -.-> A3
  E4 -.-> A4
  E5 -.-> A5
  E6 -.-> A6
  E7 -.-> A7

  %% Ação do cidadão → frontstage, cruzando a Linha de Interação
  A0 --> FS0
  A1 --> FS1
  A2 --> FS2
  A3 --> FS3
  A4 --> FS4
  A5 --> FS5
  A6 --> FS6
  A7 --> FS7

  %% Frontstage → backstage, cruzando a Linha de Visibilidade
  FS0 --> B0
  FS1 --> B1
  FS2 --> B2
  FS3 --> B3
  FS4 --> B4
  FS5 --> B5
  FS6 --> B6
  FS7 --> B7

  %% Backstage → suporte, cruzando a Linha de Interação Interna
  B0 --> S0
  B1 --> S1
  B2 --> S2
  B3 --> S3
  B4 --> S4
  B5 --> S5
  B6 -.-> S6
  B7 --> S7

  classDef fail fill:#fde2e2,stroke:#c00000,stroke-width:3px,color:#000
  classDef root fill:#fff0d9,stroke:#d97706,stroke-width:3px,color:#000
  classDef empty fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3,color:#000
  classDef divider fill:#ffffff,stroke:#000000,stroke-width:2px,stroke-dasharray:8 4,color:#000
  class FS1,FS2,FS5,A7 fail
  class S0 root
  class FS4,B6 empty```

## Diagrama 2 — Fluxo da jornada, handoffs e fail points críticos

> **Cores por camada:** roxo = Ações do Cidadão (acima da Linha de Interação) · verde = Frontstage · laranja-claro = Backstage (abaixo da Linha de Visibilidade) · azul = Processos de Suporte (abaixo da Linha de Interação Interna). As linhas divisórias aparecem explicitamente no Diagrama 1.

```mermaid
flowchart LR
  Cidadao(["Cidadão dispensado<br/>sem justa causa"])
  Busca["0 · Busca o número<br/>acha 0800 · 111 · 158"]
  Recontato(("6d · Recontato<br/>religa"))
  Saida["6c · Migra para app,<br/>SINE ou agência"]
  Resolvido(["6a · Resolvido"])

  App["0 · Login gov.br /<br/>app CTPS Digital"]
  URA["1 · URA da Caixa<br/>0800 726 0207"]
  DTMF{"2 · Árvore DTMF<br/>+ CPF"}
  Info["3 · Info automática<br/>padronizada"]
  Fila["4 · Fila<br/>∅ ninguém"]
  N1["5 · Atendente N1 → N2"]
  Desfecho{"6 · Desfecho"}
  C158["7 · Central Alô Trabalho 158<br/>URA eletrônica 24h"]
  AtMTE["7 · Atendente do MTE<br/>só no horário humano"]

  StatusCaixa[("Status espelhado<br/>nos sistemas da Caixa")]
  Consulta["Consulta SISDE e SIISO<br/>um a um · vê B1/B5/B6"]
  SemHandoff["∅ nenhum handoff<br/>formal Caixa → MTE"]
  HabMTE["Consulta de habilitação<br/>alçada B6 só do MTE"]

  Empregador["Empregador"]
  eSocial[("eSocial")]
  CNIS[("CNIS")]
  Dataprev[("Dataprev<br/>habilitação automática")]
  SIISO[("SIISO · PIS/NIS")]
  SISDE[("SISDE · lacuna")]
  SisMTE[("Sistemas de<br/>habilitação do MTE")]
  Judiciario["Judiciário · B5"]
  Contratos["Contratos MTE–Caixa<br/>remuneram o pagamento"]

  FP2{{"⚠ F2 · Menu DTMF linear,<br/>sem saída para casos atípicos"}}
  FP6{{"⚠ F6 · Bloqueio visível<br/>sem tipo nem motivo"}}
  FP7{{"⚠ F7 · Jogo de empurra<br/>0800 ↔ 158"}}
  FP12{{"⚠ F12 · Canais acessíveis<br/>não anunciados na URA"}}
  FP16{{"F16 · Causa-raiz a montante<br/>erro do empregador no S-2299"}}

  %% Cadeia de dados a montante
  Empregador -->|"envia desligamento S-2299"| eSocial
  eSocial -->|"incorpora eventos"| CNIS
  CNIS -->|"cruza vínculos"| Dataprev
  Dataprev -.->|"espelha status"| StatusCaixa

  %% Jornada principal
  Cidadao --> Busca
  Busca -.->|"tenta antes"| App
  App -.->|"login falha · F14"| Busca
  Busca -->|"disca 0800"| URA
  URA --> DTMF
  DTMF -->|"consulta por CPF/NIS"| StatusCaixa
  StatusCaixa --> SIISO
  DTMF --> Info
  Info -->|"cidadão escolhe 'atendente'"| Fila
  Info -->|"desliga sem resposta"| Recontato
  Fila -->|"abandona"| Recontato
  Fila --> N1
  N1 -->|"consulta"| Consulta
  Consulta --> SISDE
  Consulta --> SIISO
  Judiciario -.->|"determina B5"| SISDE
  N1 -->|"diz só: há um bloqueio"| Desfecho
  Desfecho --> Resolvido
  Desfecho --> Saida
  Desfecho --> Recontato
  Recontato -->|"religa"| URA

  %% O jogo de empurra
  Desfecho -->|"procure o MTE"| SemHandoff
  SemHandoff -->|"o cidadão liga ele mesmo"| C158
  C158 -->|"horário humano"| AtMTE
  C158 -.->|"fora do horário: volta no dia útil · F13"| URA
  AtMTE --> HabMTE
  HabMTE --> SisMTE
  AtMTE -->|"volte à Caixa"| URA
  Contratos -.->|"delimitam a alçada da Caixa"| N1

  %% Fail points críticos ancorados onde ocorrem
  FP12 -.- URA
  FP2 -.- DTMF
  FP6 -.- N1
  FP7 -.- SemHandoff
  FP16 -.- eSocial

  classDef ac fill:#fdf2ff,stroke:#a21caf,color:#000
  classDef fs fill:#ecfdf5,stroke:#059669,color:#000
  classDef bs fill:#fff7ed,stroke:#c2410c,color:#000
  classDef sp fill:#eff6ff,stroke:#1d4ed8,color:#000
  class Cidadao,Busca,Recontato,Saida,Resolvido ac
  class App,URA,DTMF,Info,Fila,N1,Desfecho,C158,AtMTE fs
  class StatusCaixa,Consulta,SemHandoff,HabMTE bs
  class Empregador,eSocial,CNIS,Dataprev,SIISO,SISDE,SisMTE,Judiciario,Contratos sp
  classDef fail fill:#fde2e2,stroke:#c00000,stroke-width:3px,color:#000
  classDef root fill:#fff0d9,stroke:#d97706,stroke-width:3px,color:#000
  classDef empty fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3,color:#000
  class FP2,FP6,FP7,FP12 fail
  class FP16 root
  class Fila,SemHandoff empty```

## Handoffs explícitos (leitura dos diagramas)

| # | De → Para | O que passa | Linha cruzada | Fail point |
|---|---|---|---|---|
| H1 | Empregador → eSocial → CNIS → Dataprev | Evento S-2299 e vínculos | — (só suporte) | F16 |
| H2 | Dataprev → sistemas da Caixa | Status do benefício, por espelho | Interação Interna | — |
| H3 | Cidadão → URA → árvore DTMF | Teclas e CPF | Interação | ⚠ F2, ⚠ F12 |
| H4 | Cidadão → fila → atendente N1/N2 | Pedido de atendente (escolha do cidadão) | Interação | F4 |
| H5 | Atendente → SISDE/SIISO | Consulta manual, um sistema por vez | Visibilidade | F5 |
| H6 | Atendente → cidadão | Só a existência do bloqueio; tipo e motivo ficam abaixo | Visibilidade | ⚠ F6 |
| H7 | Caixa → MTE | **∅ nenhum.** O handoff não existe | Interação Interna | ⚠ F7 |
| H8 | Cidadão → Central 158 → atendente MTE | O próprio cidadão leva o caso | Interação Interna, atravessada pelo cidadão | ⚠ F7, F11 |
| H9 | Atendente MTE → cidadão → URA Caixa | "Volte à Caixa": fecha o loop | Interação | ⚠ F7, F8, F13 |
