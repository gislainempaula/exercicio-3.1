# Relatório v1 — Operação AS-IS do atendimento telefônico ao Seguro-Desemprego (URA Caixa 0800 726 0207 + Alô Trabalho 158)

> **Assistente 1:** Claude (Anthropic), via Claude Code, com busca na web.
> **Data:** 2026-12-06.
> **Prompt executado:** prompt de pesquisa gerado a partir de `A_meta_prompt.md` (etapa 1 do meta-prompt).
> **Insumos de contexto:** mapa de atores (`C_mapa_atores.md`) e relatório final (`B_relatorio_assistente_v3.md`) do exercício 2.1.
>
> **Rótulos usados:** **[fato]** tem fonte listada na seção 9; **[inferência]** é dedução sem fonte direta; **[lacuna]** depende de dado não público ou de entrevista com servidores.
>
> **Escopo:** somente o estado atual (AS-IS), sem nenhuma proposta de redesenho.

## 1. O serviço e quem opera cada parte

O Seguro-Desemprego do trabalhador formal é financiado pelo FAT e regido pela Lei 7.998/1990 e pela Resolução CODEFAT 957/2022 **[fato]**. As funções se dividem assim:

- **MTE:** gere o programa e decide sobre habilitação, bloqueios e recursos.
- **Dataprev:** processa o requerimento, cruzando os dados do eSocial e do CNIS.
- **Caixa:** é o agente pagador e opera o canal **Caixa Cidadão, 0800 726 0207**, que a própria Caixa lista entre os canais do benefício. O canal funciona 24 horas por dia, 7 dias por semana **[fato]**.
- **Central Alô Trabalho 158:** é operada pelo MTE. O atendimento eletrônico funciona 24 horas; o humano, em horário restrito, que diverge entre as fontes (7h–19h ou até 22h, de segunda a sexta ou de segunda a sábado) **[fato, com divergência]**.

Um trabalho final da própria disciplina (IDP-TD 2026/1), feito com dados extraídos da base da URA da Caixa, traz os números operacionais do 0800 no trimestre de outubro a dezembro de 2025 **[fato, fonte secundária sem auditoria independente]**:

- **670.685 chamadas**, com pico de **46.826** em 15/10/2025;
- **12,11% de recontato** do mesmo CPF no mesmo dia (cerca de 81 mil chamadas);
- **duração média de 49,4 segundos**;
- espera de **30 a 180 segundos** para falar com humano;
- capacidade dimensionada para **250 mil ligações por dia**.

## 2. Jornada AS-IS na ótica do cidadão (camadas por etapa)

### Etapa 0 — Antes de ligar (o cidadão em casa)

- **Evidências físicas:** o termo de rescisão e o número do requerimento, que o empregador entrega na demissão. Fonte jornalística cita um número de 10 dígitos **[fato, fonte secundária]**.
- **Ação do cidadão:** busca "telefone seguro-desemprego" e encontra três números de dois órgãos (0800 e 111 da Caixa; 158 do MTE) **[fato quanto aos números; inferência quanto à busca]**.
- **Backstage, já em curso:** o empregador enviou o desligamento ao eSocial. Os eventos do eSocial são incorporados ao CNIS automaticamente, mas o gov.br já registrou janelas de manutenção em que essa incorporação parou **[fato]**.

### Etapa 1 — Liga para o 0800 726 0207

- **Evidências físicas:** sinal de chamada e gravação de boas-vindas da Caixa.
- **Ação do cidadão:** disca do celular.
- **Frontstage:** a URA atende.
- **Backstage:** a plataforma de telefonia distribui a chamada **[inferência]**.
- **Suporte:** infraestrutura de call center e normativos internos da Caixa, FP128 (regras operacionais do Seguro-Desemprego) e FP051 **[fato, citado pelo trabalho final; texto não público]**.

### Etapa 2 — Navega no menu DTMF e se identifica

- **Evidências físicas:** menu falado de opções numeradas e pedido para digitar CPF ou NIS.
- **Ação do cidadão:** tecla opções e digita os números.
- **Frontstage:** a árvore de menus DTMF. Nenhuma fonte oficial confirma reconhecimento de voz **[fato]**.
- **Backstage:** a URA consulta a base para recuperar o status pelo CPF/NIS **[inferência]**.
- **Suporte:** sistemas da Caixa que o trabalho final chama de **SISDE** e **SIISO** (a base de PIS/NIS) **[fato, fonte secundária]**. O trabalho descreve o SISDE de forma contraditória: numa nota, "sistema de cadastro/documentos"; na tabela, "sistema de gestão do SDE". Por isso, a natureza do SISDE fica como **[lacuna]**.

### Etapa 3 — Recebe a informação automática

- **Evidências físicas:** frase gravada e padronizada sobre o status ou as parcelas.
- **Ação do cidadão:** escuta e, se não entendeu, repete o menu.
- **Frontstage:** a URA entrega uma resposta genérica, que não diz o motivo do bloqueio nem o próximo passo **[fato, conforme o trabalho final e relatos no Reclame Aqui]**.
- **Backstage:** a leitura do status vem do sistema do Seguro-Desemprego (Dataprev/MTE) **[inferência]**.

### Etapa 4 — Pede atendente e espera na fila

- **Evidências físicas:** música ou mensagem de espera, sem informar posição na fila nem previsão de atendimento **[fato, fonte secundária]**.
- **Ação do cidadão:** aguarda ou desliga.
- **Frontstage:** não há; é tempo morto.
- **Backstage:** distribuição automática de chamadas para os atendentes de nível 1 **[inferência]**.
- **Suporte:** dimensionamento da operação. O tamanho das equipes e a existência de terceirização são **[lacuna]**.

### Etapa 5 — Fala com o atendente nível 1 (ou com o nível 2)

- **Evidências físicas:** voz do atendente e número de protocolo **[inferência quanto ao protocolo]**.
- **Ação do cidadão:** explica o caso e repete CPF e dados já informados na URA.
- **Frontstage:** o atendente de nível 1 faz a triagem; o analista de nível 2 trata as exceções.
- **Backstage:** o atendente consulta os sistemas um a um (SISDE, SIISO, sistemas do MTE para habilitação e bloqueio B6, Dataprev/CNIS para vínculos) e concilia dados divergentes à mão **[fato, fonte secundária]**.
- **Suporte:** scripts, repositório "Chat CAIXA", treinamento e monitoramento de qualidade **[fato, fonte secundária]**.

### Etapa 6 — Desfecho: resolve, é encaminhado ou desiste

Há quatro desfechos possíveis:

- **6a, caso resolvido:** é o desfecho de baixa incidência.
- **6b, encaminhamento:** o cidadão ouve "procure o MTE" ou "a Caixa é apenas o agente pagador", liga para o **158**, e lá pode ouvir que deve voltar à Caixa. É o **"jogo de empurra"** **[fato: relatos citados pelo trabalho final e pela Ouvidoria da Caixa]**.
- **6c, saída do telefone:** o cidadão vai para o app Carteira de Trabalho Digital ou o gov.br (Consultar → Notificações → Recurso) ou para o posto do SINE ou da Superintendência Regional do Trabalho **[fato]**.
- **6d, recontato:** liga de novo no mesmo dia (os 12,11%).

### Etapa 7 — Recurso e pagamento

- **Recurso:**
  - **prazo:** até **120 dias** contados da notificação, que pode ser só digital **[fato]**;
  - **análise:** em regra, cerca de **30 dias** **[fato]**;
  - **anexos:** os documentos podem ser incluídos a qualquer tempo **[fato]**.
- **Pagamento:** se o trabalhador não indicou conta, o benefício cai numa **Poupança Social Digital**, aberta automaticamente e movimentada pelo **Caixa Tem**, sem cartão físico **[fato]**.

## 3. Linhas divisórias

- **Linha de Interação:** separa as teclas e a fala do cidadão (etapas 1 a 5) da URA e do atendente. Na etapa 4 a linha fica "vazia": o cidadão age (espera), e nada do serviço responde.
- **Linha de Visibilidade:** passa logo abaixo da voz da URA e do atendente. Todas as consultas ao SISDE, SIISO, MTE e Dataprev ficam invisíveis, e o cidadão só percebe o silêncio ("aguarde um momento"). A decisão de bloquear (B1 da Caixa, B5 judicial, B6 do MTE) **nunca cruza essa linha com o motivo**: o cidadão só ouve que há bloqueio **[fato, fonte secundária]**.
- **Linha de Interação Interna:** separa a operação da central (Caixa e eventual operadora) dos sistemas e órgãos que decidem (MTE, Dataprev/CNIS, eSocial, Judiciário). É aqui que mora o "ping-pong": **quem atende não decide, e quem decide não atende** **[inferência sustentada pela tabela de atores do trabalho final]**.

## 4. Normativos aplicáveis

- **Lei 7.998/1990** (programa e FAT) e **Lei 13.134/2015** (carências) **[fato]**.
- **Resolução CODEFAT 957/2022**, norma-base do programa **[fato]**. Ela prevê revisão quando dados inconsistentes impedem a habilitação automática e admite notificação exclusivamente digital, com anuência do trabalhador **[fato]**.
  - **Correção ao 2.1:** a **Resolução 1027/2025** trata do **pescador artesanal** (MP 1.323/2025), não do trabalhador formal. Quem altera a 957/2022 nesse período é a **Resolução 1031/2025**, sobre o trabalhador resgatado **[fato]**. A afirmação do 2.1 de que a 1027 "revogou dispositivos" relevantes da 957 precisa ser revista **[lacuna]**.
- **Decreto 11.034/2022 (SAC):** regula o SAC nas **relações de consumo** de serviços regulados **[fato]**. Sua aplicação a um canal de benefício público é **duvidosa** **[inferência]**. O enquadramento mais firme é a **Lei 13.460/2017** e o **Decreto 9.492/2018**, sobre direitos do usuário de serviço público e ouvidoria **[fato]**.
- **LGPD (Lei 13.709/2018):** se aplica ao CPF/NIS digitados e à gravação das chamadas.
- **Lei 14.129/2021 (Governo Digital):** traz o princípio *once-only*, violado quando o cidadão repete na etapa 5 os dados já digitados na etapa 2 **[inferência]**.

## 5. Fail points

| # | Fail point | Etapa | Camada | Evidência |
|---|---|---|---|---|
| F1 | **Três números de dois órgãos.** A ligação ao 111 (Bolsa Família) por engano não resolve | 0 | Ação do cidadão | [fato quanto ao 111; inferência quanto à frequência] |
| F2 | **Menu DTMF linear e genérico.** Opções rápidas, sem saída para casos atípicos, exclusão de pessoas com deficiência auditiva ou baixo letramento | 2 | Frontstage | [fato, fonte secundária] |
| F3 | **Resposta automática não acionável.** Não informa motivo nem próximo passo | 3 | Frontstage / Linha de Visibilidade | [fato, fonte secundária] |
| F4 | **Fila sem feedback** (30–180 s). Abandono não medido publicamente | 4 | Linha de Interação | [fato parcial; abandono é lacuna] |
| F5 | **Consulta manual sequencial** a 4+ sistemas e conciliação manual | 5 | Backstage | [fato, fonte secundária] |
| F6 | **Bloqueio B1/B5/B6 sem motivo explicável** pelo atendente | 5–6 | Linha de Visibilidade | [fato, fonte secundária] |
| F7 | **"Jogo de empurra" 0800 ↔ 158**, em loop | 6b | Linha de Interação Interna | [fato: relatos] |
| F8 | **Recontato no mesmo dia** (12,11%) | 6d | Sistêmico | [fato, fonte secundária] |
| F9 | **Indisponibilidade de sistemas:** pausa na integração eSocial → CNIS, quedas do gov.br, Caixa Tem e Dataprev. O cidadão ouve "ligue mais tarde" | 0, 5, 7 | Suporte | [fato] |
| F10 | **Notificação só digital.** O prazo de 120 dias corre numa tela que o cidadão pode nunca abrir | 7 | Evidência física ausente | [fato + inferência] |
| F11 | **Humano do 158 só em horário restrito.** Fora dele, o transbordo não existe | 6b | Frontstage | [fato] |

**Gambiarras do cidadão [inferência, apoiada em relatos]:**

- ligar várias vezes ao dia;
- ligar às 9h, que é o pico de chamadas;
- pedir ajuda a parentes para usar o app;
- ir presencialmente ao SINE.

## 6. Tabela-síntese

| Camada \ Etapa | 1. Liga 0800 | 2. Menu DTMF + CPF | 3. Info automática | 4. Fila | 5. Atendente N1/N2 | 6. Desfecho |
|---|---|---|---|---|---|---|
| **Evidências físicas** | Gravação de boas-vindas | Menu falado | Frase padronizada | Música de espera | Voz + protocolo | "Procure o MTE" |
| **Ações do cidadão** | Disca | Tecla + digita CPF | Escuta, repete | Espera ou desliga | Explica, repete dados | Liga para o 158 / app / SINE |
| — *Linha de Interação* — | | | | | | |
| **Frontstage** | URA | Árvore DTMF | URA | — | Atendente N1 / N2 | Atendente / 158 |
| — *Linha de Visibilidade* — | | | | | | |
| **Backstage** | Distribuição da chamada | Consulta do status | Leitura do status | Distribuição para N1 | Consultas SISDE / SIISO / MTE / CNIS | Nenhum *handoff* formal Caixa ↔ MTE |
| — *Linha de Interação Interna* — | | | | | | |
| **Suporte** | Telefonia, FP128 | SIISO (NIS) | Sistema SD (Dataprev) | Dimensionamento | eSocial → CNIS, sistemas MTE | MTE, Judiciário |
| **⚠ Fail points** | F1 | F2 | F3 | F4 | F5, F6 | F7, F8, F11 |

## 7. Lacunas

- Menu DTMF exato do 0800 e do 158 (opções numeradas).
- Taxa de abandono, SLA e tempo de espera oficiais, para os dois canais.
- Existência de empresa terceirizada nas centrais.
- O que são, ao certo, o SISDE e o SIISO.
- Se existe algum *handoff* formal Caixa → MTE ou se o encaminhamento é sempre feito pelo próprio cidadão.
- Texto dos normativos FP128 e FP051.

## 8. Limites da pesquisa

Os números operacionais vêm de um trabalho acadêmico com dados internos da Caixa e não foram auditados independentemente. Os relatos de usuários (Reclame Aqui, imprensa) são indícios, não prova.

## 9. Fontes

- Caixa — Seguro-Desemprego, perguntas frequentes: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- Caixa — Atendimento (Caixa Cidadão 24h): https://www.caixa.gov.br/atendimento/Paginas/default.aspx
- Caixa — Poupança Social Digital (FAQ): https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes-poupanca-social-digital/Paginas/default.aspx
- gov.br — Solicitar o Seguro-Desemprego: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
- gov.br — Cadastrar recurso relativo ao Seguro-Desemprego: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- gov.br — Buscar orientação trabalhista (158): https://www.gov.br/pt-br/servicos/buscar-orientacao-trabalhista
- Trabalho final IDP-TD 2026/1 — "Diagnóstico e Redesenho do Serviço de Atendimento do Seguro-Desemprego via URA da Caixa" (somente as seções AS-IS): https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf
- TCU — TC 008.443/2024-6 (eSocial, abono e Seguro-Desemprego): https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_
- Câmara — Aviso 50/2024 do TCU (papel da Dataprev): https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cssf/arquivos/12-02-2024-aviso-50-gp-tcu
- gov.br/eSocial — Duplicidade no CNIS: https://www.gov.br/esocial/pt-br/noticias/duplicidade-no-cnis-de-trabalhadores-vinculados-a-pessoa-fisica
- Resolução CODEFAT 957/2022: https://www.legisweb.com.br/legislacao/?id=436595
- Resolução CODEFAT/MTE 1027/2025 (pescador artesanal): https://www.legisweb.com.br/legislacao/?id=486736
- Resolução CODEFAT 1031/2025 (altera a 957/2022): https://www.legisweb.com.br/legislacao/?id=488145
- Decreto 11.034/2022 (SAC): https://planalto.gov.br/ccivil_03/_Ato2019-2022/2022/Decreto/D11034.htm
- Decreto 9.492/2018 (usuário de serviço público): https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/decreto/d9492.htm
- Contábeis — Alô Trabalho, 1,7 mi de atendimentos: https://www.contabeis.com.br/noticias/72162/alo-trabalho-bate-1-7-mi-de-atendimentos/
- Band — Prazo e número do requerimento: https://www.band.com.br/noticias/seguro-desemprego-como-dar-entrada-prazo-202602241611
- Contábeis — gov.br fora do ar: https://www.contabeis.com.br/noticias/53466/site-do-gov-br-fica-fora-do-ar-e-impede-acessos-aos-servicos/
- Contábeis — Falha da Dataprev: https://www.contabeis.com.br/noticias/57133/dataprev-falha-causa-instabilidade-em-sistema-do-inss/
