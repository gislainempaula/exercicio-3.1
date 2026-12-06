# Transcript da sessão `/grill-me` — Service Blueprint AS-IS do Atendimento ao Seguro-Desemprego pela URA da Caixa (0800 726 0207)

> **Ferramenta:** Claude Code, skill **`/grill-me`** (entrevista adversarial, uma rodada de perguntas por vez). No ambiente local, a skill está instalada com o nome `grilling` e foi acionada pelo comando `/grill-me`.
> **Data:** 2026-12-06
> **Contexto fornecido:** `@B_relatorio_assistente_v3.md`
> **Participantes:** a aluna, que responde e decide, e o Claude, que pergunta e recomenda.
> **Rodadas:** 7 rodadas de decisão (14 perguntas) e 1 rodada de confirmação. As Rodadas 1–6 vieram antes da confirmação; a Rodada 7 continuou a sessão com novos eixos (persona e prioridade entre os fail points críticos), como o tutorial prevê.
>
> **Nota de anonimização:** a sessão não menciona nenhum servidor ou atendente real por nome.

---

## Prompt de abertura (aluna)

> /grill-me Leia @B_relatorio_assistente_v3.md e conduza comigo uma entrevista estruturada (mínimo de 6 rodadas reais de perguntas e respostas) para tomarmos todas as decisões do Service Blueprint AS-IS do Atendimento ao Seguro-Desemprego pela URA da Caixa (0800 726 0207). Faça uma ou duas perguntas objetivas por rodada, apresentando sempre opções concretas da Secção 6 do v3 para eu decidir:
> 1. Escopo das etapas da jornada do cidadão (mínimo 5 etapas, partindo das 8 etapas mapeadas).
> 2. Evidências físicas (tangíveis e digitais) visíveis ao cidadão em cada etapa.
> 3. Linha de Interação e ações do Frontstage (URA DTMF vs. atendente humano / transbordo 158).
> 4. Onde passa exatamente a Linha de Visibilidade e quais processos ficam no Backstage (Caixa, Dataprev, CNIS, eSocial, MTE).
> 5. Linha de Interação Interna e sistemas de apoio.
> 6. Quais Fail Points principais (dentre os 16 levantados, como F12 acessibilidade e F16 pendência S-2299) entram no blueprint final.
> Ao encerrarmos a entrevista, você salvará o transcript integral em C_grill_transcript.md e elaborará o Service Blueprint AS-IS completo em C_blueprint_asis.md.

---

## Claude (abertura)

Vamos montar o blueprint como uma árvore de decisões. A raiz é o **escopo das etapas**: evidências, linhas e fail points dependem dela. Cada rodada traz uma ou duas perguntas, cada uma com a minha recomendação. Responder "sim" aceita a recomendação; se discordar, diga qual opção prefere e por quê.

---

## Rodada 1 — Escopo da jornada

### Claude

❓ **Q1 — Onde a jornada começa e termina?** A Seção 6 do v3 tem 8 colunas: 0 (Desligamento/login), 1 (Liga 0800), 2 (DTMF + CPF), 3 (Info automática), 4 (Fila), 5 (Atendente N1/N2), 6 (Desfecho), 7 (Recurso/pagamento). Opções:

- **(A) Jornada telefônica pura, etapas 1 a 6 (6 etapas).** Começa quando o cidadão disca e termina no desfecho da ligação. É fiel ao nome do serviço ("URA da Caixa"), mas perde F1, F14 e F16, que acontecem antes da ligação.
- **(B) Etapas 0 a 6 (7 etapas).** Inclui o "antes de ligar": o cidadão em casa, com a rescisão na mão, sem saber qual número usar. Segue a dica do tutorial de começar no sofá, não no balcão. O recurso e o pagamento (etapa 7) ficam de fora como pós-serviço.
- **(C) Todas as 8 etapas (0 a 7).** É a mais completa, mas a etapa 7 é de outro canal (app e Caixa Tem) e dilui o foco na URA.

➡️ **Recomendo (B).** Com 7 etapas, a jornada passa do mínimo de 5 com folga, respeita a ótica de quem consome e mantém o foco no telefone. F10 e F15, da etapa 7, podem aparecer como consequência no desfecho, se você quiser.

❓ **Q2 — Como representar os desfechos 6a a 6d e a tentativa no app (0')?** O v3 trata a etapa 6 como uma bifurcação: resolvido, encaminhado ao 158, saída do telefone ou recontato. A etapa 0' (login no gov.br) corre em paralelo. Opções:

- **(A) Uma coluna "6. Desfecho" que lista as saídas dentro da célula.** O 0' entra na etapa 0 como "tentou o app antes e falhou".
- **(B) Colunas separadas para 6a, 6b, 6c e 6d,** e o 0' como coluna própria. A tabela fica larga, com 10 ou mais colunas.
- **(C) Uma coluna "6. Desfecho" mais uma coluna "7. Transbordo ao 158 (jogo de empurra)".** O "jogo de empurra" vira etapa visível, porque é a principal quebra do serviço. O 0' fica dentro da etapa 0.

➡️ **Recomendo (C).** O "jogo de empurra" (F7) é o fail point mais caro do serviço e merece uma coluna própria, onde dá para ver o cidadão cruzando a linha de interação interna. Os outros desfechos (resolvido, app/SINE, recontato) cabem na célula "Desfecho". Somando com a (B) da Q1, seriam 8 etapas: 0, 1, 2, 3, 4, 5, 6 (Desfecho) e 7 (Transbordo ao 158).

### Aluna

> Q1 sim, etapas 0 a 6; Q2 sim, opção C

### Claude (registro da decisão)

**Fechado na Rodada 1.** A jornada tem 8 etapas:

0. Desligamento e busca do número (a tentativa no app entra aqui)
1. Liga para o 0800
2. Menu DTMF + CPF
3. Informação automática
4. Fila
5. Atendente N1/N2
6. Desfecho (resolvido, ida ao app/SINE/agência ou recontato)
7. Transbordo ao 158, o "jogo de empurra"

A etapa de recurso e pagamento fica fora como coluna. F10 e F15 podem aparecer citados dentro do Desfecho.

> **Nota editorial (acrescentada depois da sessão, fora do diálogo):** a partir daqui, "etapa 7" significa **Transbordo ao 158**, criada na Q2. A antiga etapa 7 do v3 ("Recurso/pagamento") foi **excluída** na Q1 e não volta a ser usada como etapa. A correspondência completa está na seção 0 do `C_blueprint_asis.md`.

---

## Rodada 2 — Evidências físicas

### Claude

❓ **Q3 — Quais evidências entram nas etapas 0 a 3?** Proposta, com base na linha "Evidências físicas" do v3:

| Etapa | Evidência proposta |
|---|---|
| 0. Desligamento / busca | Termo de rescisão (papel), extrato da CTPS Digital (tela) e **resultado de busca com três números** (0800, 111, 158) |
| 1. Liga 0800 | Gravação de boas-vindas da Caixa |
| 2. DTMF + CPF | Menu falado de opções numeradas e pedido de "digite seu CPF" |
| 3. Info automática | Frase gravada e padronizada ("seu benefício encontra-se…") |

A alternativa é tirar o **número do requerimento do empregador** da etapa 0. As fontes divergem sobre se ele ainda é necessário (lacuna 7 do v3).

➡️ **Recomendo aceitar a tabela sem o número do requerimento.** Como ele é incerto, fica melhor como nota de rodapé do que como evidência confirmada.

❓ **Q4 — Quais evidências entram nas etapas 4 a 7 e como marcar a evidência ausente?**

| Etapa | Evidência proposta |
|---|---|
| 4. Fila | Música de espera, **sem** posição na fila nem previsão |
| 5. Atendente | Voz do atendente e número de protocolo falado |
| 6. Desfecho | A frase "a Caixa é só o agente pagador, procure o MTE"; notificação no app (para quem migra) |
| 7. Transbordo ao 158 | Gravação do 158 e, fora do horário humano, só o menu eletrônico |

Para a ausência, há duas formas:
- **(A)** Escrever na célula o que **falta**, por exemplo "sem posição na fila", "sem motivo do bloqueio" ou "nenhum comprovante escrito da ligação". Isso mostra que a evidência ausente também é um dado (F4, F10).
- **(B)** Listar só o que existe.

➡️ **Recomendo aceitar a tabela com a forma (A),** marcando a ausência com "∅". O ponto mais forte é que o cidadão sai da ligação sem nada por escrito: só o protocolo falado.

### Aluna

> Q3 sim; Q4 sim, opção A podemos precisar deste dado futuramente para fins de revisão de processo

### Claude (registro da decisão)

**Fechado na Rodada 2.** As evidências das 8 etapas estão aprovadas. Cada célula também registra a **evidência ausente**, marcada com ∅ (por exemplo: ∅ posição na fila, ∅ motivo do bloqueio, ∅ comprovante escrito). A aluna justificou essa escolha pela possível revisão de processo no futuro.

---

## Rodada 3 — Linha de Interação e Frontstage

### Claude

❓ **Q5 — Quem está no frontstage em cada etapa?** Proposta:

| Etapa | Ação do cidadão | Frontstage |
|---|---|---|
| 0 | Busca o número e tenta o app | **Login gov.br / app CTPS Digital** (canal digital do MTE) |
| 1 | Disca o 0800 | URA da Caixa (saudação) |
| 2 | Tecla as opções e digita o CPF | Árvore de menus DTMF |
| 3 | Escuta e repete o menu | URA (resposta padronizada) |
| 4 | Espera ou desliga | **∅ ninguém** |
| 5 | Explica o caso e reconfirma a identidade | Atendente N1 (triagem) → analista N2 (exceções) |
| 6 | Recebe o desfecho | Atendente N1/N2 (fala o encaminhamento) |
| 7 | Liga para o 158 | URA eletrônica do 158 (24h) → atendente do MTE (só no horário humano) |

Há duas alternativas pontuais:
- **Etapa 0:** deixar o frontstage vazio, porque o cidadão ainda não "entrou" no serviço da Caixa.
- **Etapa 4:** pôr a "URA de espera" como frontstage.

➡️ **Recomendo aceitar a tabela como está.**
- Na **etapa 0**, o login gov.br é a primeira interface do Estado que o cidadão toca, e é onde nasce o F14.
- Na **etapa 4**, deixar o frontstage vazio torna visível a linha de interação "vazia": o cidadão age e nada do serviço responde.

❓ **Q6 — O transbordo para o humano: quem decide e como desenhar?** No AS-IS, a passagem URA → atendente da etapa 3 para a 4 depende de o cidadão achar a opção certa no DTMF. Não há sinal de que a URA transfira por conta própria. Opções:

- **(A)** Desenhar o transbordo como **ação do cidadão** ("escolhe a opção 'falar com atendente'"), acima da Linha de Interação. O F2 fica atribuído a essa decisão que pesa sobre o cidadão.
- **(B)** Desenhar como ação da **URA**, no frontstage ("transfere para o N1"), como se o sistema roteasse sozinho.

➡️ **Recomendo (A).** É o que as fontes sustentam (o menu DTMF é linear e não há triagem inteligente), e mostra que o peso da navegação recai sobre o cidadão. A mesma lógica vale para a etapa 7: é o **cidadão** quem liga para o 158, não a Caixa que transfere.

### Aluna

> Q5 sim; Q6 prefiro a opção A

### Claude (registro da decisão)

**Fechado na Rodada 3.**
- **Frontstage:** as 8 etapas foram aprovadas, com a etapa 4 marcada como "∅ ninguém".
- **Navegação:** o transbordo para o atendente e a ida ao 158 são **ações do cidadão**, desenhadas acima da Linha de Interação. É o cidadão quem conduz a navegação.

---

## Rodada 4 — Linha de Visibilidade e Backstage

### Claude

❓ **Q7 — Que processos ficam no backstage de cada etapa?** Proposta:

| Etapa | Backstage (invisível ao cidadão) |
|---|---|
| 0 | Empregador envia o S-2299 ao eSocial → incorporação ao CNIS → Dataprev habilita automaticamente; gov.br valida o login |
| 1 | Plataforma de telefonia distribui a chamada |
| 2 | URA consulta o status pelo CPF/NIS nos sistemas da Caixa |
| 3 | URA lê o status espelhado do processamento MTE/Dataprev |
| 4 | Distribuição automática da chamada para o N1 |
| 5 | Atendente consulta SISDE e SIISO **um a um** e concilia os dados à mão |
| 6 | ∅ nenhum *handoff* formal Caixa → MTE (nada é enviado ao MTE) |
| 7 | Atendente do MTE consulta os sistemas de habilitação; só o MTE tem alçada sobre o B6 |

➡️ **Recomendo aceitar.** O "∅" na etapa 6 importa: o backstage **não faz nada** no encaminhamento. Esse vazio é o que transforma o "jogo de empurra" em responsabilidade do cidadão.

❓ **Q8 — Onde passa exatamente a Linha de Visibilidade no caso do bloqueio?** Esta é a decisão central. Na etapa 5 o atendente vê o bloqueio na tela. Opções:

- **(A)** A **existência** do bloqueio cruza a linha (o atendente diz "há um bloqueio"), mas o **motivo** e o **tipo** (B1 Caixa, B5 judicial, B6 MTE) ficam abaixo dela, no backstage.
- **(B)** Existência e tipo cruzam a linha (o atendente diz "bloqueio do MTE"); só o motivo fica abaixo.
- **(C)** Nada cruza: o atendente só diz "procure o MTE".

➡️ **Recomendo (A).** É o que o v3 registra (o cidadão só ouve "há um bloqueio") e o que dá sentido ao F6. Na prática a linha passa **entre o "que" e o "porquê"**: a existência é visível, a causa não. Se você tiver vivência de atendente dizendo "é bloqueio do MTE", a (B) também é defensável.

### Aluna

> Q7 sim; Q8 opção A

### Claude (registro da decisão)

**Fechado na Rodada 4.**
- **Backstage:** as 8 etapas foram aprovadas, com "∅ nenhum *handoff* formal" na etapa 6.
- **Linha de Visibilidade:** passa **entre o "que" e o "porquê"**. A existência do bloqueio é visível ao cidadão; o tipo (B1, B5 ou B6) e o motivo ficam no backstage.

---

## Rodada 5 — Linha de Interação Interna e Processos de Suporte

### Claude

❓ **Q9 — Que sistemas e processos de suporte entram em cada etapa?** Proposta:

| Etapa | Processos de suporte |
|---|---|
| 0 | eSocial, CNIS, Dataprev (motor de habilitação), plataforma gov.br |
| 1 | Infraestrutura de telefonia da Caixa; normativo interno FP128 |
| 2 | SIISO (base PIS/NIS) |
| 3 | Sistema do Seguro-Desemprego (Dataprev/MTE), lido por espelho |
| 4 | Dimensionamento de equipe (**operadora: lacuna**, terceirização não confirmada) |
| 5 | SISDE + SIISO; scripts e repositório "Chat CAIXA"; MTE (alçada B6) e Judiciário (B5) |
| 6 | Contratos MTE–Caixa 11/2021 e 07/2026 (remuneram o **pagamento**, não o atendimento) |
| 7 | Sistemas de habilitação do MTE; Central 158 (operação MTE) |

➡️ **Recomendo aceitar**, com "(lacuna)" marcado onde a fonte não confirma: operadora terceirizada e natureza do SISDE. Assim o blueprint não afirma o que a pesquisa não provou.

❓ **Q10 — O que a Linha de Interação Interna representa?** Opções:

- **(A)** Só uma **fronteira técnica**: a operação da central de um lado, os sistemas de dados do outro.
- **(B)** Uma fronteira **técnica, de alçada e de contrato**. Abaixo dela estão quem **decide** (MTE e Judiciário) e o que **remunera** (contratos de pagamento). Acima, a Caixa só **lê**. A linha registra ainda que **quem a atravessa, na prática, é o próprio cidadão**.

➡️ **Recomendo (B).** É a conclusão do v3, sustentada pelos contratos, e é ela que explica *por que* o "jogo de empurra" existe. Sem isso, o F7 parece falha de atendimento, quando na verdade é estrutural.

### Aluna

> Q9 sim; Q10 opção B

### Claude (registro da decisão)

**Fechado na Rodada 5.**
- **Processos de suporte:** aprovados nas 8 etapas, com as lacunas marcadas.
- **Linha de Interação Interna:** é uma fronteira **técnica, de alçada e de contrato**. Na prática, quem a atravessa é o próprio cidadão.

---

## Rodada 6 — Fail points

### Claude

❓ **Q11 — Quais fail points entram e em que etapa?** Proposta para encaixar os 16 do v3 nas 8 etapas:

| Etapa | Fail points |
|---|---|
| 0. Desligamento / busca | F1 (três números, engano com o 111), F14 (barreira gov.br), F16 (erro do empregador no S-2299), F9 (pausa eSocial → CNIS) |
| 1. Liga 0800 | F12 (canais acessíveis não anunciados) |
| 2. DTMF + CPF | F2 (menu linear, sem saída para casos atípicos), F12 |
| 3. Info automática | F3 (sem motivo nem próximo passo) |
| 4. Fila | F4 (sem feedback; abandono não publicado) |
| 5. Atendente | F5 (consultas manuais sequenciais), F6 (bloqueio sem motivo), F9 (sistema fora do ar) |
| 6. Desfecho | F8 (recontato de 12,11%, dado não auditado), mais F10 (notificação só digital) e F15 (lote de pagamento invisível), citados como consequência pós-ligação |
| 7. Transbordo ao 158 | F7 ("jogo de empurra"), F11 (humano só em horário restrito), F13 (efeito represa) |

A alternativa é cortar os fail points de evidência mais fraca, só inferência: F13 e F15.

➡️ **Recomendo manter os 16 e rotular a força da evidência** (fato oficial, fato secundário, inferência) numa tabela de detalhamento abaixo do blueprint. Cortar F13 apagaria a ligação entre o horário do 158 e o pico de recontato.

❓ **Q12 — Quais são os fail points críticos, com destaque visual (⚠ em negrito)?** Proposta de 4 críticos:

- **F7, "jogo de empurra":** é a falha estrutural central, que atravessa a linha de interação interna.
- **F6, bloqueio sem motivo:** é o ponto exato onde a linha de visibilidade bloqueia a informação.
- **F2, menu DTMF:** é a porta de entrada, e a falha atinge todos os usuários.
- **F12, acessibilidade:** exclui um grupo inteiro de cidadãos.

A alternativa é trocar o F12 pelo **F16 (pendência no S-2299)**, que nasce fora do canal mas é a causa-raiz de muitas ligações.

➡️ **Recomendo os 4 propostos (F7, F6, F2, F12), com o F16 como "causa-raiz a montante"** marcada à parte. Ele não é falha da URA, mas explica por que o cidadão liga.

### Aluna

> Q11 sim; Q12 sim

### Claude (registro da decisão)

**Fechado na Rodada 6.**
- **Fail points:** entram todos os 16, distribuídos pelas 8 etapas, cada um com a força da evidência rotulada.
- **Críticos (⚠):** F7, F6, F2 e F12.
- **Causa-raiz a montante:** F16, marcado à parte.

---

## Rodada final — Confirmação do entendimento compartilhado

### Claude

| Eixo | Decisão |
|---|---|
| Etapas | 8 etapas: 0. Desligamento/busca · 1. Liga 0800 · 2. DTMF + CPF · 3. Info automática · 4. Fila · 5. Atendente N1/N2 · 6. Desfecho · 7. Transbordo ao 158 |
| Evidências físicas | Tabelas Q3 e Q4. A evidência ausente fica marcada com ∅, para servir a uma futura revisão de processo |
| Linha de Interação / Frontstage | Tabela Q5. A etapa 4 não tem ninguém no frontstage. Transbordo e ida ao 158 são **ações do cidadão** |
| Linha de Visibilidade / Backstage | Tabela Q7. A linha passa entre o **"que"** e o **"porquê"** do bloqueio. Na etapa 6, nenhum *handoff* formal |
| Linha de Interação Interna / Suporte | Tabela Q9, com as lacunas marcadas. A linha é **técnica, de alçada e de contrato**, e na prática quem a atravessa é o cidadão |
| Fail points | Os 16 nas etapas, conforme Q11. Críticos: F7, F6, F2 e F12; F16 como causa-raiz a montante |

A árvore de decisões está fechada: não há pergunta pendente.

❓ **Confirma que chegamos a um entendimento comum?** Se sim, salvo o transcript e gero o `C_blueprint_asis.md`.

### Aluna

> sim, pode salvar os arquivos

### Claude

Entendimento confirmado. Gerando o `C_grill_transcript.md` (este arquivo) e o `C_blueprint_asis.md`.

---

## Rodada 7 — Continuação com novos eixos: persona de referência e prioridade entre os críticos

### Aluna

> sim, pode começar a Rodada 7

### Claude

Desta vez, responda cada pergunta com **uma ou duas frases de justificativa** (o "porquê"), não só "sim".

❓ **Q13 — Qual persona deve guiar a leitura do blueprint?** As seis rodadas anteriores trataram o cidadão como "médio". Mas, como o v3 registra, a mesma jornada dói de formas diferentes conforme quem liga. Opções:

- **(A) Trabalhador de baixo letramento digital.** Não consegue usar o app ou o gov.br (F14), depende só do telefone e repete ligações. É quem sofre mais com F2 (menu DTMF), F3 (resposta genérica) e F8 (recontato). É provavelmente o perfil mais numeroso entre quem liga para o 0800.
- **(B) Pessoa com deficiência auditiva ou de fala.** Não consegue usar a URA por voz e, segundo o v3, o único caminho acessível confirmado é presencial (F12). É a exclusão mais radical: para essa pessoa, a jornada sequer começa no telefone.
- **(C) Trabalhador com pendência no S-2299, por erro do empregador (F16).** Liga porque o benefício travou por um problema que ele não criou e não consegue corrigir. É quem mais roda o "jogo de empurra" (F7) e mais precisa saber o motivo do bloqueio (F6).

➡️ **Recomendo (A) como persona principal, com (B) e (C) como personas de contraste.** A (A) cobre o maior número de fail points e de pessoas. A (B) e a (C) aparecem numa nota do blueprint, mostrando onde a jornada delas diverge.

❓ **Q14 — Entre os quatro críticos (F2, F6, F7, F12), qual é o mais grave para o cidadão no AS-IS?** A pergunta não é "qual consertar primeiro", que seria redesenho (To-Be). É qual causa mais dano hoje, para ordenar a leitura do blueprint. Opções:

- **(A) F7, o "jogo de empurra" 0800 ↔ 158.** Multiplica o esforço do cidadão, que vira o próprio handoff entre órgãos, e alimenta o recontato (F8) e o efeito represa (F13). É estrutural: nasce na Linha de Interação Interna.
- **(B) F6, o bloqueio sem motivo.** Sem saber o "porquê", o cidadão não sabe a quem recorrer. É a causa imediata do F7.
- **(C) F2, o menu DTMF.** Atinge 100% das ligações; é a porta de entrada.
- **(D) F12, a acessibilidade.** Atinge menos gente, mas exclui por completo.

➡️ **Recomendo (A), F7.** A ordem de leitura sugerida no blueprint seria **F7 → F6 → F2 → F12**.

### Aluna

> q13 opto pela A, q14 vamos com a opão A

### Claude

Registrei as duas escolhas. Antes de salvar, peço **uma ou duas frases de "porquê"** em cada uma, porque o transcript precisa registrar a sua justificativa real. Por exemplo: o que você observou sobre quem mais liga para o 0800, e por que o empurrão entre Caixa e MTE causa mais dano que o bloqueio sem motivo ou o menu DTMF.

### Aluna

> Q13 opto pela opção A porque sabemos que quem mais utiliza o 0800 são as pessoas mais simples com baixo letramento digital. Os que tem ja uma familiaridade com o digital maior ja buscam a opcao digital como a 1a opcao

### Claude

A justificativa é coerente com a pesquisa: o v3 registra que quem esbarra no login do gov.br migra para o telefone (F14). Falta a **Q14**: por que o F7 é o mais grave para o cidadão hoje, mais que F6, F2 ou F12?

### Aluna

> Q14 a opção A. O empurrão entre a empresa CAIXA e o MTE é muito desgastante para o usuário, causando um dano superior ao que seria um bloqueio sem motivo ou o menu DTMF

### Claude (registro da decisão)

**Fechado na Rodada 7.**
- **Persona de referência (Q13):** trabalhador de **baixo letramento digital**. Justificativa da aluna: quem mais usa o 0800 são as pessoas mais simples, com baixo letramento digital, e quem tem familiaridade com o digital busca primeiro a opção digital. A pessoa com deficiência auditiva ou de fala (F12) e o trabalhador com pendência no S-2299 (F16) entram como **personas de contraste**.
- **Prioridade entre os críticos (Q14):** o **F7, "jogo de empurra" Caixa ↔ MTE**, é o mais grave. Justificativa da aluna: o empurrão entre Caixa e MTE é muito desgastante para o usuário e causa dano superior ao bloqueio sem motivo (F6) e ao menu DTMF (F2). A ordem de leitura do blueprint fica **F7 → F6 → F2 → F12**.

As duas decisões serão incorporadas ao `C_blueprint_asis.md` (persona de referência e ordem de leitura dos críticos) sem alterar as camadas, as linhas nem a lista de fail points já confirmadas.
