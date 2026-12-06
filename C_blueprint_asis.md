# Service Blueprint AS-IS — Atendimento ao Seguro-Desemprego pela URA da Caixa (0800 726 0207)

> **Serviço:** atendimento telefônico ao cidadão que busca informação sobre o Seguro-Desemprego (trabalhador formal).
> **Canal principal:** URA da Caixa, 0800 726 0207. **Canal de transbordo:** Central Alô Trabalho 158, do MTE.
> **Órgãos:** Caixa (agente pagador; opera o 0800), MTE (gestor; opera o 158; alçada sobre habilitação e bloqueio B6) e Dataprev (processamento).
> **Metodologia:** Service Blueprint de Shostack. Cinco camadas e três linhas divisórias.
> **Fontes:** decisões tomadas na sessão `/grill-me` (`C_grill_transcript.md`, Rodadas 1–7, Q1–Q14) sobre a pesquisa `B_relatorio_assistente_v3.md`.
> **Escopo:** somente o estado atual (AS-IS), sem nenhuma proposta de redesenho.
>
> **Convenções:**
> - **∅** marca evidência ou ação **ausente**. Foi mantida de propósito, para uma futura revisão de processo (Q4).
> - **⚠** marca os fail points críticos (Q12).
> - **(lacuna)** marca o que a pesquisa não confirmou.

## 0. Numeração das etapas: correspondência com o v3

O blueprint **renumera** as etapas da Seção 6 do `B_relatorio_assistente_v3.md`, conforme as decisões da Rodada 1 do transcript. **A "etapa 7" do v3 e a "etapa 7" do blueprint são etapas diferentes.**

| Etapa no v3 (Seção 6) | Etapa no blueprint | Decisão |
|---|---|---|
| 0. Desligamento / login | 0. Desligamento e busca do número (a tentativa no app/gov.br fica dentro dela) | Q1 (B) + Q2 (C) |
| 1. Liga 0800 | 1. Liga para o 0800 | Q1 |
| 2. DTMF + CPF | 2. Menu DTMF + CPF | Q1 |
| 3. Info automática | 3. Informação automática | Q1 |
| 4. Fila | 4. Fila | Q1 |
| 5. Atendente N1/N2 | 5. Atendente N1/N2 | Q1 |
| 6. Desfecho (6a–6d) | 6. Desfecho (resolvido, migração para app/SINE/agência, recontato) | Q2 (C) |
| 6b. Encaminhado ao 158 (dentro do desfecho no v3) | **7. Transbordo ao 158 ("jogo de empurra")**, etapa nova e própria | Q2 (C) |
| **7. Recurso / pagamento** | **Excluída como etapa.** Fica fora do escopo da ligação; F10 e F15 aparecem só como consequência pós-ligação na etapa 6 | Q1 (B) |

## 1. Blueprint

| Camada \ Etapa | 0. Desligamento e busca do número | 1. Liga para o 0800 | 2. Menu DTMF + CPF | 3. Informação automática | 4. Fila | 5. Atendente N1/N2 | 6. Desfecho | 7. Transbordo ao 158 ("jogo de empurra") |
|---|---|---|---|---|---|---|---|---|
| **Evidências Físicas** | Termo de rescisão (papel); extrato da CTPS Digital (tela); resultado de busca com **três números** (0800, 111, 158) | Gravação de boas-vindas da Caixa | Menu falado de opções numeradas; pedido "digite seu CPF" | Frase gravada e padronizada ("seu benefício encontra-se…"); ∅ motivo; ∅ próximo passo | Música de espera; ∅ posição na fila; ∅ previsão | Voz do atendente; protocolo **falado**; ∅ motivo do bloqueio | "A Caixa é só o agente pagador, procure o MTE"; notificação no app (para quem migra); ∅ comprovante escrito da ligação | Gravação do 158; fora do horário humano, só o menu eletrônico |
| **Ações do Cidadão** | Procura "telefone do seguro-desemprego"; tenta o app ou o gov.br e desiste | Disca o 0800 726 0207 | Tecla as opções e digita o CPF | Escuta; repete o menu; **escolhe a opção "falar com atendente"** | Espera ou desliga | Explica o caso; reconfirma a identidade | Sai com encaminhamento, migra para app/SINE/agência ou religa (recontato) | **Liga ele mesmo** para o 158 e repete o caso |
| — *Linha de Interação* — | | | | | | | | |
| **Frontstage** (visível) | Login gov.br / app CTPS Digital (canal digital do MTE) | URA da Caixa (saudação) | Árvore de menus DTMF | URA (resposta padronizada) | **∅ ninguém** | Atendente N1 (triagem) → analista N2 (exceções); diz que **há** um bloqueio | Atendente N1/N2 fala o encaminhamento | URA eletrônica do 158 (24h) → atendente do MTE (só no horário humano) |
| — *Linha de Visibilidade* — | | | | | | | | |
| **Backstage** (invisível) | Empregador envia o S-2299 ao eSocial → incorporação ao CNIS → Dataprev habilita automaticamente; gov.br valida o login | Plataforma de telefonia distribui a chamada | URA consulta o status pelo CPF/NIS nos sistemas da Caixa | URA lê o status espelhado do processamento MTE/Dataprev | Distribuição automática da chamada para o N1 | Consulta SISDE e SIISO **um a um**; conciliação manual; vê o **tipo** do bloqueio (B1 Caixa, B5 judicial, B6 MTE) | **∅ nenhum *handoff* formal Caixa → MTE** | Atendente do MTE consulta os sistemas de habilitação; só o MTE tem alçada sobre o B6 |
| — *Linha de Interação Interna* — | | | | | | | | |
| **Processos de Suporte** | eSocial; CNIS; Dataprev (motor de habilitação); plataforma gov.br | Infraestrutura de telefonia da Caixa; normativo interno FP128 | SIISO (base PIS/NIS) | Sistema do Seguro-Desemprego (Dataprev/MTE), lido por espelho | Dimensionamento de equipe (operadora: **lacuna**) | SISDE (natureza: **lacuna**) + SIISO; scripts e repositório "Chat CAIXA"; MTE (alçada B6); Judiciário (B5) | Contratos MTE–Caixa 11/2021 e 07/2026 (remuneram o **pagamento**, não o atendimento) | Sistemas de habilitação do MTE; Central 158 (operação MTE) |
| **Fail points** | F1 · F14 · F9 · *F16 (causa-raiz a montante)* | **⚠ F12** | **⚠ F2** · **⚠ F12** | F3 | F4 | F5 · **⚠ F6** · F9 | F8 · (F10, F15 como consequência pós-ligação) | **⚠ F7** · F11 · F13 |

## 2. Linhas divisórias (decisões da sessão)

| Linha | Onde passa | Decisão | Ref. |
|---|---|---|---|
| **Linha de Interação** | Entre as teclas e a fala do cidadão e a URA ou o atendente. Na **etapa 4** ela fica **vazia**: o cidadão espera e nada do serviço responde | O transbordo para o atendente (etapa 3) e a ida ao 158 (etapa 7) são **ações do cidadão**, não roteamento do sistema. O peso da navegação recai sobre quem consome | Q5, Q6 |
| **Linha de Visibilidade** | Entre o **"que"** e o **"porquê"**. A **existência** do bloqueio cruza a linha (o atendente diz "há um bloqueio"); o **tipo** (B1, B5, B6) e o **motivo** ficam no backstage | É a decisão central do blueprint e dá sentido ao F6 | Q7, Q8 |
| **Linha de Interação Interna** | Entre a central da Caixa, que só **lê** os dados, e quem **decide** (MTE, Judiciário), quem **processa** (Dataprev, eSocial, CNIS) e o que **remunera** (contratos de pagamento) | É uma fronteira **técnica, de alçada e de contrato**. Como não há *handoff* formal (etapa 6 = ∅), **quem a atravessa na prática é o próprio cidadão**, ligando para o 158 | Q9, Q10 |

## 3. Fail points (detalhamento)

| # | Fail point | Etapa | Camada | Força da evidência |
|---|---|---|---|---|
| F1 | Três números de dois órgãos (0800 e 111 da Caixa, 158 do MTE); engano com o 111 (Bolsa Família) | 0 | Ações do Cidadão | Fato oficial (números) + inferência (frequência do engano) |
| **⚠ F2** | **Menu DTMF linear, sem saída para casos atípicos.** O transbordo depende de o cidadão achar a opção | 2 | Frontstage | Fato secundário |
| F3 | Resposta automática sem motivo nem próximo passo | 3 | Frontstage / Linha de Visibilidade | Fato secundário |
| F4 | Fila sem feedback; taxa de abandono não publicada | 4 | Linha de Interação | Fato secundário + lacuna |
| F5 | Consultas manuais sequenciais (SISDE, SIISO) e conciliação manual | 5 | Backstage | Fato secundário |
| **⚠ F6** | **Bloqueio visível sem motivo.** O atendente vê o tipo, mas só diz que "há bloqueio"; a alçada do B6 é só do MTE | 5 | Linha de Visibilidade | Fato secundário + inferência |
| **⚠ F7** | **"Jogo de empurra" 0800 ↔ 158.** A Caixa manda procurar o MTE, e o MTE devolve à Caixa | 7 | Linha de Interação Interna | Fato secundário (relatos de usuários) |
| F8 | Recontato no mesmo dia: 12,11% (dado acadêmico, não auditado) | 6 | Sistêmico | Fato secundário |
| F9 | Indisponibilidade de sistemas (pausa eSocial → CNIS, quedas Dataprev) | 0, 5 | Processos de Suporte | Fato oficial / secundário |
| F10 | Notificação só digital: o prazo de recurso de 120 dias corre numa tela que o cidadão pode nunca abrir | 6 (pós-ligação) | Evidência física ausente | Fato oficial + inferência |
| F11 | Atendimento humano do 158 só em horário restrito | 7 | Frontstage | Fato oficial |
| **⚠ F12** | **Acessibilidade sem rota remota declarada.** O 0800 726 2492 e o Libras por videochamada existem, mas a URA não os anuncia e o escopo para o Seguro-Desemprego não é público. O único caminho acessível confirmado é presencial | 1–2 | Frontstage / Suporte | Fato oficial + lacuna + inferência |
| F13 | Efeito represa: quem é mandado ao 158 à noite ou no fim de semana volta ao 0800 no dia útil seguinte | 7 → 1 | Sistêmico | Inferência |
| F14 | Barreira de autenticação gov.br (senha, nível, queda) empurra o cidadão para o telefone | 0 | Frontstage digital / Suporte | Fato secundário + inferência |
| F15 | Lote de pagamento invisível ao 0800: o atendente só repete a data | 6 (pós-ligação) | Backstage / Suporte | Fato oficial + inferência |
| *F16* | *Causa-raiz a montante.* Erro do empregador no S-2299 gera pendência que o cidadão não consegue editar; a correção depende de retificação pelo empregador ou de recurso | 0 | Processos de Suporte | Fato secundário + fato oficial (recurso por vínculo duplicado) |

**Os 4 críticos (Q12):**
- **F2:** porta de entrada, atinge todos os usuários.
- **F6:** ponto exato onde a Linha de Visibilidade bloqueia a informação.
- **F7:** falha estrutural que atravessa a Linha de Interação Interna.
- **F12:** exclui um grupo inteiro de cidadãos.

O **F16** fica à parte: não é falha da URA, mas explica por que o cidadão liga.

## 4. Persona de referência e ordem de leitura dos críticos (Rodada 7)

**Persona principal (Q13):** trabalhador dispensado sem justa causa, com **baixo letramento digital**. Depende do telefone porque não consegue usar o app ou o gov.br (F14), e é quem mais sofre com F2, F3 e F8. A escolha segue o argumento da aluna: quem mais usa o 0800 são as pessoas mais simples, com baixo letramento digital; quem tem familiaridade com o digital busca primeiro a opção digital.

| Persona | Papel na leitura | Onde a jornada dela diverge |
|---|---|---|
| **Baixo letramento digital** | Principal | Percorre todas as 8 etapas; desiste do app na etapa 0 e volta ao 0800 a cada recontato (F14 → F8) |
| Pessoa com deficiência auditiva ou de fala | Contraste | A jornada sequer começa no telefone: trava nas etapas 1–2 (F12) e só tem rota acessível presencial |
| Trabalhador com pendência no S-2299 | Contraste | Liga por um erro que não criou (F16) e é quem mais roda o loop das etapas 5 → 6 → 7 (F6, F7) |

**Ordem de leitura dos fail points críticos (Q14):** **F7 → F6 → F2 → F12.** O F7 ("jogo de empurra" Caixa ↔ MTE) vem primeiro porque, segundo a decisão da aluna, o empurrão entre os órgãos é muito desgastante para o usuário e causa dano superior ao bloqueio sem motivo (F6) e ao menu DTMF (F2). A ordem é de **gravidade no AS-IS**, não de prioridade de correção.

## 5. Leitura do blueprint (o que ele torna visível)

1. **Quem atende não decide, e quem decide não atende.** Acima da Linha de Interação Interna, a Caixa só lê os dados. Abaixo dela, o MTE e o Judiciário decidem. Os contratos MTE–Caixa remuneram o pagamento, não a resolução de dúvidas.
2. **O cidadão faz o papel do *handoff* que não existe.** A célula de backstage da etapa 6 está vazia, e a ação "liga ele mesmo para o 158" ocupa esse lugar na camada de ações do cidadão.
3. **Duas linhas ficam "vazias" em pontos-chave.** O frontstage da etapa 4 não tem ninguém, e o backstage da etapa 6 não faz nada. O cidadão ainda sai sem nada por escrito, só com o protocolo falado.

## 6. Lacunas que afetam o blueprint

- Árvore DTMF exata do 0800 e do 158.
- Taxa de abandono e SLA.
- Operadora das centrais (terceirização).
- Natureza do SISDE.
- Se o atendente da Caixa tem leitura direta dos sistemas do MTE.
- Escopo dos canais acessíveis para o Seguro-Desemprego.
- Coexistência do número de requerimento do Empregador Web com o S-2299 (nota da Q3).

Fechar essas lacunas exige entrevista com servidores ou pedido via Lei de Acesso à Informação.

## 7. Rastreabilidade com o transcript

| Elemento do blueprint | Decidido em |
|---|---|
| 8 etapas; coluna própria para o transbordo ao 158 | Rodada 1 (Q1, Q2) |
| Evidências físicas e marcação ∅ | Rodada 2 (Q3, Q4) |
| Frontstage; transbordo como ação do cidadão | Rodada 3 (Q5, Q6) |
| Backstage; Linha de Visibilidade entre o "que" e o "porquê" | Rodada 4 (Q7, Q8) |
| Processos de suporte; Linha de Interação Interna técnica, de alçada e de contrato | Rodada 5 (Q9, Q10) |
| 16 fail points; críticos F2, F6, F7, F12; F16 como causa-raiz | Rodada 6 (Q11, Q12) |
| Persona de referência (baixo letramento digital) e personas de contraste; ordem de leitura F7 → F6 → F2 → F12 | Rodada 7 (Q13, Q14) |
