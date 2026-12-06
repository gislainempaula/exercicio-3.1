# Relatório v2 — Operação AS-IS do atendimento telefônico ao Seguro-Desemprego (URA Caixa 0800 726 0207 + Alô Trabalho 158)

> **Assistente 1:** Claude (Anthropic), via Claude Code, com busca na web.
> **Data:** 2026-12-06.
> **Base:** `B_relatorio_assistente_v1.md`, revisado a partir de `B_relatorio_auditoria_v1.md` (auditor: Gemini).
>
> **Tratamento de cada falha da auditoria:** **(a)** corrigida com texto novo; **(b)** defendida com argumento e evidência; **(c)** marcada como pendente. O resumo por ponto está no **Log de Respostas à Auditoria #1** (seção 9).
>
> **Rótulos:**
> - **[fato-oficial]:** fonte de órgão público, norma ou contrato.
> - **[fato-secundário]:** imprensa, fórum, blog ou trabalho acadêmico.
> - **[inferência]:** dedução sem fonte direta.
> - **[lacuna]:** dado não público.
>
> **Escopo:** somente o estado atual (AS-IS), sem nenhuma proposta de redesenho.

## 1. O serviço e quem opera cada parte

O Seguro-Desemprego do trabalhador formal é custeado pelo FAT e regido pela Lei 7.998/1990 e pela Resolução CODEFAT 957/2022 **[fato-oficial]**. As funções se dividem assim:

- **MTE:** gere o programa e é o único órgão com alçada sobre habilitação, bloqueios B6 e recursos.
- **Dataprev:** processa os requerimentos a partir dos dados do eSocial e do CNIS **[fato-oficial, TCU]**.
- **Caixa:** é o **agente pagador**, contratada pelo MTE (seção 4.3), e opera o canal **Caixa Cidadão, 0800 726 0207**, 24 horas por dia, 7 dias por semana **[fato-oficial]**.
- **Central Alô Trabalho 158:** é operada pelo MTE. O atendimento eletrônico funciona 24 horas; o humano, em horário restrito, que diverge entre as fontes **[fato-oficial, com divergência]**.

### 1.1 Origem e limites das métricas operacionais (resposta aos pontos 1.1 e 5.2)

Na v1, os números do 0800 apareciam como **[fato]**. Agora cada número traz a sua origem e o grau de verificação:

| Métrica | Valor | Origem | Verificação independente |
|---|---|---|---|
| Chamadas ao 0800 (out–dez/2025) | 670.685; pico de 46.826 em 15/10 | Trabalho final IDP-TD 2026/1, com extração da base interna da URA da Caixa | **Nenhuma.** Base não pública; método de extração não descrito |
| Recontato do mesmo CPF no mesmo dia | 12,11% (cerca de 81 mil) | Idem | **Nenhuma.** Não informa se exclui quedas técnicas |
| Duração média agregada | 49,4 s | Idem | **Nenhuma.** A métrica não é definida |
| Espera para atendente humano | 30–180 s | Idem (tabela de jornada, "estimativa") | **Nenhuma.** É faixa estimada, não medida |
| Capacidade do canal | 250 mil ligações/dia | Idem | **Nenhuma** |
| Atendimentos do 158 | 1.726.914 (jan–jun/2025) | MTE, via imprensa especializada | Parcial: número oficial, mas sem tempo de espera nem abandono |
| Tempo de espera, abandono e SLA do 0800 e do 158 | — | — | **[lacuna]:** não há publicação do TCU, da CGU ou do MTE |

**Como ler os dados do trabalho acadêmico:** eles servem de **indício de ordem de grandeza** e **não de medida oficial**. Nenhum relatório do TCU, do MTE ou da Caixa localizado publica indicadores da URA do Seguro-Desemprego. O TCU (TC 008.443/2024-6) auditou a cadeia de dados eSocial → pagamento, e não o atendimento telefônico.

**A "contradição" 49,4 s × 30–180 s (ponto 1.1), tratamento (b) + (a):** os dois números não são incompatíveis. A fonte chama 49,4 s de "duração média total **agregada**", isto é, a média de **todas** as chamadas, inclusive as que terminam na URA sem transbordo. Já os 30–180 s valem só para o subconjunto transferido a um humano. Um exemplo:

- 90% das chamadas terminam na URA em cerca de 35 s;
- 10% são transferidas e duram cerca de 180 s no total;
- média: 0,9 × 35 + 0,1 × 180 = 31,5 + 18 = **49,5 s**.

Ainda assim, a auditoria tem razão num ponto: a fonte **não publica a taxa de transbordo nem a definição da métrica**. Sem isso, os 49,4 s não descrevem a experiência de quem fala com um humano. Na v2, o número é tratado como **média agregada de definição não publicada**.

## 2. Jornada AS-IS na ótica do cidadão (revisada)

### Etapa 0 — Antes de ligar: desligamento e documento em mãos

- **Evidências físicas:**
  - termo de rescisão;
  - **Requerimento do Seguro-Desemprego / Comunicação de Dispensa (RSD/CD)**, gerado pelo empregador no **Empregador Web** (portal do MTE), com o número do requerimento.

  Fóruns de departamento pessoal (2014–2015) registram que a geração exige **certificado digital** (e-CNPJ/e-CPF), que o RSD/CD é entregue impresso e que um requerimento errado **não pode ser alterado** **[fato-secundário]**.
- **Ação do cidadão:** procura "telefone do seguro-desemprego" e encontra três números de dois órgãos: 0800 726 0207 e 111 da Caixa; 158 do MTE.
- **Backstage:**
  1. O empregador transmite o desligamento ao **eSocial**.
  2. Os eventos são incorporados ao **CNIS**. O gov.br já registrou janelas de manutenção em que essa incorporação parou **[fato-oficial]**.
  3. A **Dataprev** usa essas bases na habilitação automática.
- **[lacuna]:** como o número do RSD/CD do Empregador Web se relaciona hoje com o evento de desligamento no eSocial.

### Etapa 0' — Tentativa no canal digital (gov.br / Carteira de Trabalho Digital), antes ou depois do telefone *(nova, ponto 2.2)*

- **Evidências físicas:** tela de login do gov.br, código por SMS ou e-mail, selo de nível da conta (bronze, prata ou ouro).
- **Ação do cidadão:** tenta entrar no app para consultar o requerimento ou ler a notificação.
- **Frontstage:** a tela de autenticação do gov.br.
- **Backstage:** a autenticação federada da plataforma gov.br, sob gestão do MGI, valida a conta e o nível de confiabilidade. Fontes secundárias indicam que o **nível bronze já basta** para a Carteira de Trabalho Digital **[fato-secundário]**. O nível exigido para cada funcionalidade do Seguro-Desemprego fica como **[lacuna]**.
- **Fail point:** há quedas da plataforma gov.br registradas na imprensa, com indisponibilidade em cascata dos serviços que dependem do login **[fato-secundário]**. Quem esbarra em senha, nível ou queda migra para o telefone **[inferência]**.

### Etapa 1 — Liga para o 0800 726 0207

- **Evidências físicas:** gravação de boas-vindas.
- **Frontstage:** a URA.
- **Backstage:** distribuição da chamada **[inferência]**.
- **Suporte:**
  - infraestrutura de telefonia;
  - normativos internos FP128 e FP051 da Caixa, citados pelo trabalho acadêmico, cujo texto não é público **[fato-secundário]**.

### Etapa 2 — Navega no menu DTMF e se identifica

- **Evidências físicas:** menu falado de opções numeradas e pedido de CPF/NIS.
- **Ação do cidadão:** tecla opções e digita CPF ou NIS.
- **Frontstage:** a árvore de menus DTMF. Nenhuma fonte oficial confirma reconhecimento de voz.
- **Backstage:** a URA recupera o status pelo CPF/NIS.
- **Suporte:**
  - **SIISO**, a base do PIS/NIS na Caixa;
  - **SISDE**, sistema da Caixa cuja descrição é contraditória na fonte, por isso **[lacuna]**.

### Etapa 3 — Recebe a informação automática

- **Evidências físicas:** frase padronizada sobre status ou parcelas.
- **Frontstage:** a URA, sem informar motivo nem próximo passo **[fato-secundário]**.
- **Backstage:** a leitura do status vem de dados que a Caixa recebe do processamento do MTE e da Dataprev **[inferência]**.

### Etapa 4 — Pede atendente e espera na fila

- **Evidências físicas:** música ou mensagem de espera, sem posição na fila nem previsão.
- **Frontstage:** nenhum; é tempo morto.
- **Backstage:** distribuição automática de chamadas para o nível 1.
- **Suporte:** dimensionamento da equipe. A terceirização da operação continua como **[lacuna]**.

### Etapa 5 — Fala com o atendente nível 1 ou nível 2 *(corrigida, ponto 1.2)*

- **Evidências físicas:** voz do atendente e protocolo.
- **Ação do cidadão:** explica o caso e confirma a identidade (seção 5).
- **Frontstage:** o atendente de nível 1 faz a triagem; o analista de nível 2 trata as exceções.
- **Backstage (redação revista):** o atendente consulta **os sistemas da própria Caixa**, SISDE e SIISO, que recebem dados do processamento do MTE e da Dataprev. Por essas telas ele vê **se** existe bloqueio (B1 da Caixa, B5 judicial, B6 do MTE).
  - **Alterar ou desbloquear um B6 é atribuição exclusiva do MTE** **[inferência consistente com a fonte acadêmica e com a auditoria]**.
  - Se o atendente tem **leitura direta** de algum sistema do MTE ou só vê o espelho em sistemas da Caixa fica como **[lacuna]**. O trabalho acadêmico fala em "consulta aos sistemas do MTE"; a auditoria afirma que esse acesso é vedado. Nenhuma das duas traz fonte primária.
- **Suporte:** scripts, repositório "Chat CAIXA", treinamento e monitoramento **[fato-secundário]**.

### Etapa 6 — Desfecho

Há quatro desfechos possíveis:

- **6a, resolvido:** o cidadão sai com a resposta.
- **6b, encaminhado:** ouve "procure o MTE" e liga para o 158 (**"jogo de empurra"**). Fora do horário humano do 158, encontra só o atendimento eletrônico.
- **6c, saída do telefone:** vai para o app ou o gov.br, ou para o SINE ou a Superintendência Regional do Trabalho.
- **6d, recontato:** liga de novo.

### Etapa 7 — Recurso e pagamento *(backstage ampliado, ponto 2.1)*

- **Recurso:**
  - **prazo:** 120 dias contados da notificação, que pode ser exclusivamente digital **[fato-oficial]**;
  - **análise:** em regra cerca de 30 dias **[fato-oficial]**.
- **Pagamento (backstage em lote):**
  1. Após a habilitação, cada parcela é liberada **30 dias depois** do saque ou da solicitação da anterior.
  2. A parcela fica disponível por **67 dias**; depois disso, o valor **retorna ao FAT** **[fato-oficial, Caixa]**.
  3. A Caixa é remunerada **por parcela paga**: o Contrato MTE–Caixa nº 07/2026 prevê R$ 2,25 por parcela em 60 meses **[fato-oficial]**.
  4. O TCU descreve a cadeia eSocial → processamento → bancos que alimenta o pagamento **[fato-oficial]**.
  5. Sem conta indicada, o crédito vai para a **Poupança Social Digital**, movimentada pelo **Caixa Tem** **[fato-oficial]**.
- **Lacunas do pagamento:**
  - o **nome do sistema** de remessa usado no Seguro-Desemprego (a auditoria cita "SIB", e não encontrei fonte que confirme esse nome para este benefício);
  - o formato e a periodicidade dos arquivos.

## 3. Linhas divisórias

- **Linha de Interação:** separa as teclas e a fala do cidadão da URA e do atendente. Na etapa 4 nenhuma resposta do serviço cruza essa linha.
- **Linha de Visibilidade:** separa a voz da URA e do atendente das consultas a SISDE/SIISO e da leitura do status. O **motivo** do bloqueio, que fica no MTE, não cruza essa linha; o cidadão só ouve que "há um bloqueio".
- **Linha de Interação Interna:** separa a operação da central da Caixa dos órgãos e sistemas que decidem (MTE, Dataprev/CNIS, eSocial, Judiciário) e da cadeia de pagamento em lote. A v2 deixa claro que essa linha é **também uma fronteira de alçada**: abaixo dela, a Caixa só lê; a decisão é do MTE ou do Judiciário. Na prática, **quem cruza essa linha é o próprio cidadão**, ligando para o 158 **[inferência]**.

## 4. Normativos e instrumentos

### 4.1 Programa

- **Lei 7.998/1990** e **Lei 13.134/2015** **[fato-oficial]**.
- **Resolução CODEFAT 957/2022:** é a norma-base. Prevê revisão quando dados inconsistentes impedem a habilitação automática e admite notificação exclusivamente digital, com anuência do trabalhador **[fato-oficial]**.
- **Resolução CODEFAT 1031/2025:** altera a 957/2022 quanto à habilitação do **trabalhador resgatado** **[fato-oficial]**. Ela não muda o fluxo do trabalhador formal comum aqui mapeado.
- **Resolução CODEFAT/MTE 1027/2025:** trata do **pescador artesanal** (MP 1.323/2025) e está **fora do escopo** deste serviço. Fica mantida a correção feita na v1 sobre o 2.1.

### 4.2 Direitos do usuário e atendimento

- **Lei 13.460/2017 (Código de Defesa do Usuário de Serviço Público):** o art. 5º lista as diretrizes do atendimento; o **inciso XV veda exigir nova prova sobre fato já comprovado em documentação válida** **[fato-oficial]**.
- **Decreto 9.492/2018:** regulamenta a Lei 13.460 no Executivo federal e institui o Sistema de Ouvidoria. É o que ampara a Ouvidoria do MTE e o Fala.BR **[fato-oficial]**.
- **Decreto 11.034/2022 (SAC):** regula as relações de **consumo** dos serviços regulados. Para o canal de benefício público, prevalece o enquadramento da Lei 13.460 **[inferência, mantida da v1]**.
- **Lei 13.146/2015 (LBI):** fundamenta a exigência de acessibilidade nos canais **[fato-oficial]**.
- **LGPD:** se aplica ao CPF/NIS digitados e às gravações.

### 4.3 Instrumentos MTE–Caixa (resposta ao ponto 3.1)

- **Contrato MTE–Caixa nº 11/2021:** operacionalização do pagamento do Seguro-Desemprego. Os termos de apostilamento incluem o nº 8/2025, que aloca orçamento de 2026 **[fato-oficial]**.
- **Contrato nº 07/2026:** pagamento de parcelas, 60 meses, R$ 2,25 por parcela, cerca de R$ 383 milhões, contratado com fundamento na inviabilidade de competição **[fato-oficial]**.
- **Acordo de Cooperação Técnica MTE–Caixa:** há um plano de trabalho publicado na página de acordos do MTE **[fato-oficial]**. Não confirmei se ele trata do atendimento telefônico.
- **"MOSD" (Manual de Operação do Seguro-Desemprego):** citado pela auditoria, **não foi localizado em fonte pública** **[lacuna]**.
- **Ponto central:** os contratos localizados remuneram **o pagamento**, não o atendimento. Não encontrei cláusula pública que atribua à Caixa o dever de resolver dúvidas de habilitação. Isso **explica formalmente** por que o 0800 encaminha ao MTE **[inferência]**.

## 5. Once-only: requalificação (resposta ao ponto 5.1)

A auditoria tem razão: a v1 misturou duas coisas diferentes.

1. **Reconfirmar a identidade no canal telefônico não é violação de once-only.** O atendente pedir de novo o CPF, ou dados de confirmação, depois da URA é um **controle de segurança da autenticação**: evita que terceiros obtenham dados do benefício. Sua base é o dever de segurança da LGPD (art. 46), e não a interoperabilidade entre bases. A v2 **retira** essa repetição da lista de violações. O fato continua registrado como **fricção de experiência** (o cidadão sente que "repete tudo"), não como ilegalidade.

2. **Falha de interoperabilidade entre Caixa e MTE: aqui o princípio se aplica.** A Lei 14.129/2021, art. 3º, prevê:
   - **XII:** exigências feitas de uma única vez;
   - **XIII:** vedação de exigir prova de fato já comprovado;
   - **XIV:** interoperabilidade de sistemas.

   A Lei 13.460/2017, art. 5º, **XV**, traz regra equivalente **[fato-oficial]**. O "jogo de empurra" entra aqui: o cidadão leva à Caixa uma informação que está no MTE, e ao MTE uma que está na Caixa. O mesmo vale para quando é mandado ao SINE para corrigir um vínculo que o empregador já informou errado no eSocial.

   **Limite da afirmação:** isso só configura descumprimento se os dados estiverem disponíveis a quem atende. Como o grau de acesso do atendente da Caixa aos dados do MTE é **[lacuna]** (etapa 5), a v2 classifica o caso como **indício de déficit de interoperabilidade**, e não como violação comprovada.

## 6. Fail points (revisados e ampliados)

| # | Fail point | Etapa | Camada | Evidência |
|---|---|---|---|---|
| F1 | Três números de dois órgãos; ligação ao 111 por engano | 0 | Ação do cidadão | [fato-oficial quanto aos números] |
| F2 | Menu DTMF linear, sem saída para casos atípicos | 2 | Frontstage | [fato-secundário] |
| F3 | Resposta automática não acionável | 3 | Frontstage / Linha de Visibilidade | [fato-secundário] |
| F4 | Fila sem feedback; abandono não publicado | 4 | Linha de Interação | [fato-secundário; abandono é lacuna] |
| F5 | Consultas sequenciais e conciliação manual nos sistemas da Caixa | 5 | Backstage | [fato-secundário] |
| F6 | Bloqueio B1/B5/B6 visível, mas sem motivo explicável; alçada do B6 só no MTE | 5–6 | Linha de Visibilidade / Interação Interna | [fato-secundário + inferência] |
| F7 | "Jogo de empurra" 0800 ↔ 158 | 6b | Linha de Interação Interna | [fato-secundário: relatos] |
| F8 | Recontato no mesmo dia (12,11%, dado não auditado) | 6d | Sistêmico | [fato-secundário] |
| F9 | Indisponibilidade: pausa eSocial → CNIS, quedas de Dataprev e Caixa Tem | 0, 5, 7 | Suporte | [fato-oficial / secundário] |
| F10 | Notificação só digital; o prazo de 120 dias corre numa tela não aberta | 7 | Evidência física ausente | [fato-oficial + inferência] |
| F11 | Humano do 158 só em horário restrito | 6b | Frontstage | [fato-oficial] |
| **F12** *(novo, 4.1)* | **Acessibilidade não integrada.** A Caixa mantém o **0800 726 2492** (deficiência auditiva/fala, 24h) e atendimento em **Libras por videochamada** para o SAC **[fato-oficial]**, mas não há evidência de que a URA do 0800 726 0207 os anuncie ou de que tratem status do Seguro-Desemprego. Acessibilidade do 158 sem informação | 1–2 | Frontstage / Suporte | [fato-oficial + lacuna] |
| **F13** *(novo, 4.2)* | **Efeito represa.** Quem é mandado ao 158 à noite ou no fim de semana encontra só o eletrônico, volta ao 0800 ou espera o próximo dia útil, concentrando a demanda | 6b → 1 | Sistêmico | [inferência; coerente com o pico às 9h e com os picos datados da fonte acadêmica] |
| **F14** *(novo, 2.2)* | **Barreira de autenticação gov.br** (senha, nível, queda), que empurra o cidadão para o telefone | 0' | Frontstage digital / Suporte | [fato-secundário + inferência] |
| **F15** *(novo, 2.1)* | **Cadeia de pagamento em lote invisível.** O atraso no crédito nasce no lote ou no prazo de 30 dias entre parcelas, mas o 0800 só consegue repetir a data | 7 | Backstage / Suporte | [fato-oficial quanto às regras; inferência quanto ao efeito] |
| **F16** *(novo, 3.2)* | **RSD/CD errado sem retificação.** Um erro do empregador no Empregador Web/eSocial só se corrige com novo requerimento ou presencialmente, e o cidadão descobre isso ao ligar | 0 → 6c | Suporte | [fato-secundário] |

## 7. Tabela-síntese (revisada)

| Camada \ Etapa | 0. Documento / gov.br | 1. Liga 0800 | 2. DTMF + CPF | 3. Info automática | 4. Fila | 5. Atendente N1/N2 | 6. Desfecho | 7. Recurso / pagamento |
|---|---|---|---|---|---|---|---|---|
| **Evidências físicas** | RSD/CD, rescisão, tela de login | Gravação de boas-vindas | Menu falado | Frase padronizada | Música de espera | Voz + protocolo | "Procure o MTE" | Notificação no app, Caixa Tem |
| **Ações do cidadão** | Busca o número, tenta logar | Disca | Tecla, digita CPF | Escuta, repete | Espera ou desliga | Explica, confirma identidade | Liga para o 158 / app / SINE | Recorre, saca |
| — *Linha de Interação* — | | | | | | | | |
| **Frontstage** | Login gov.br | URA | Árvore DTMF | URA | — | Atendente N1 / N2 | Atendente / 158 eletrônico | App / gov.br |
| — *Linha de Visibilidade* — | | | | | | | | |
| **Backstage** | eSocial → CNIS; autenticação | Distribuição da chamada | Consulta de status | Leitura de espelho | Distribuição para N1 | Consulta SISDE / SIISO; vê o bloqueio | Sem *handoff* formal | Análise do recurso (MTE); lote de parcelas |
| — *Linha de Interação Interna* — | | | | | | | | |
| **Suporte** | Empregador Web, eSocial, gov.br | Telefonia, FP128 | SIISO (NIS) | Dataprev / MTE | Dimensionamento | MTE (alçada B6), Judiciário (B5) | Contratos MTE–Caixa | Contrato 07/2026, FAT |
| **⚠ Fail points** | F1, F14, F16 | F12 | F2, F12 | F3 | F4 | F5, F6 | F7, F8, F11, F13 | F10, F15 |

## 8. Lacunas que continuam abertas

- Menu DTMF exato do 0800 e do 158.
- Abandono, espera e SLA oficiais.
- Terceirização das centrais.
- Natureza do SISDE.
- Se o atendente da Caixa tem leitura direta de sistemas do MTE.
- Nome e periodicidade do sistema de remessa de pagamento.
- Existência do "MOSD".
- Relação entre o número do RSD/CD e o evento eSocial.
- Nível gov.br exigido em cada funcionalidade.
- Acessibilidade do 158.

## 9. Log de Respostas à Auditoria #1

| Ponto da auditoria | Tratamento | O que mudou na v2 | Seção |
|---|---|---|---|
| 1.1 Contradição 49,4 s × 30–180 s | **(b) defendido + (a) refinado** | Mostrado que média agregada e espera do subconjunto transferido são compatíveis (exemplo numérico). O número passa a ser rotulado como métrica de definição não publicada | 1.1 |
| 1.2 Acesso do atendente aos sistemas do MTE | **(a) corrigido + (c) pendente** | Backstage reescrito: consulta a SISDE/SIISO, que espelham dados do MTE e da Dataprev; alçada do B6 exclusiva do MTE. Acesso direto de leitura vira lacuna, porque nenhuma das fontes é primária | 2 (etapa 5), 3 |
| 2.1 Processamento em lote do pagamento | **(a) incorporado + (c) parcial** | Nova camada de backstage e suporte com regras de liberação (30 / 67 dias, retorno ao FAT), contrato por parcela e cadeia eSocial → bancos (TCU); novo fail point F15. O nome "SIB" não foi confirmado e virou lacuna | 2 (etapa 7), 6 |
| 2.2 Autenticação gov.br | **(a) incorporado** | Nova etapa 0' com frontstage e backstage de login e níveis de conta; novo fail point F14 | 2, 6 |
| 3.1 Convênios e manuais MTE–Caixa | **(a) incorporado + (c) parcial** | Contratos 11/2021 e 07/2026 e Acordo de Cooperação Técnica citados com fonte; constatado que remuneram o pagamento, não o atendimento. O "MOSD" não foi localizado | 4.3 |
| 3.2 RSD e notificações | **(a) incorporado + (c) parcial** | RSD/CD do Empregador Web como evidência física da etapa 0; novo fail point F16. Notificação por SMS "normatizada" sem fonte: só a notificação digital da CODEFAT 957 está confirmada | 2 (etapa 0), 6 |
| 4.1 Acessibilidade | **(a) incorporado + (b) refutação parcial** | A afirmação de "ausência" de canal acessível é **parcialmente refutada**: existem o 0800 726 2492 e o atendimento em Libras. O fail point real é a **não integração** desses canais à jornada (F12); LBI incluída | 4.2, 6 |
| 4.2 Efeito represa do 158 | **(a) incorporado como inferência** | Novo fail point F13, rotulado como inferência | 6 |
| 5.1 Once-only | **(a) corrigido** | Reconfirmação de identidade separada da falha de interoperabilidade; base legal precisa (Lei 14.129, art. 3º, XII–XIV; Lei 13.460, art. 5º, XV) | 5 |
| 5.2 Dados acadêmicos tratados como fato | **(a) corrigido** | Tabela de origem e verificação de cada métrica; novo rótulo [fato-secundário]; constatado que não há dado oficial do TCU ou do MTE sobre a URA | 1.1 |

## 10. Fontes

**Caixa:**
- Seguro-Desemprego (FAQ): https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- Atendimento: https://www.caixa.gov.br/atendimento/Paginas/default.aspx
- Acessibilidade: https://www.caixa.gov.br/acessibilidade/Paginas/default.aspx
- Libras: https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx
- Poupança Social Digital: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes-poupanca-social-digital/Paginas/default.aspx

**MTE e gov.br:**
- Contrato 07/2026: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
- Apostilamento nº 8 (Contrato 11/2021): https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/8Termo_de_Apostilamento.pdf
- Acordos de cooperação técnica: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acordos-de-cooperacao-tecnica
- Plano de trabalho Caixa: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acordos-de-cooperacao-tecnica/caixa_plano_de_trabalho.pdf
- Recurso do Seguro-Desemprego: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- Orientação trabalhista (158): https://www.gov.br/pt-br/servicos/buscar-orientacao-trabalhista
- Níveis da conta gov.br: https://www.gov.br/gestao/pt-br/assuntos/editoria-2013-defeso-eleitoral/aumente-os-niveis-de-sua-conta-gov-br-para-ter-mais-seguranca-e-acesso-a-todos-os-servicos
- eSocial, duplicidade no CNIS: https://www.gov.br/esocial/pt-br/noticias/duplicidade-no-cnis-de-trabalhadores-vinculados-a-pessoa-fisica

**TCU:**
- TC 008.443/2024-6: https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_

**Normas:**
- Lei 13.460/2017: https://planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm
- Decreto 9.492/2018: https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/decreto/d9492.htm
- Lei 14.129/2021: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/Lei/L14129.htm
- Decreto 11.034/2022: https://planalto.gov.br/ccivil_03/_Ato2019-2022/2022/Decreto/D11034.htm
- Resolução CODEFAT 957/2022: https://www.legisweb.com.br/legislacao/?id=436595
- Resolução CODEFAT 1031/2025: https://www.legisweb.com.br/legislacao/?id=488145
- Resolução CODEFAT/MTE 1027/2025: https://www.legisweb.com.br/legislacao/?id=486736

**Fontes secundárias:**
- Trabalho final IDP-TD 2026/1 (somente as seções AS-IS): https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf
- Contábeis, Alô Trabalho 1,7 mi: https://www.contabeis.com.br/noticias/72162/alo-trabalho-bate-1-7-mi-de-atendimentos/
- Contábeis, fórum Empregador Web: https://www.contabeis.com.br/forum/departamento-pessoal-e-rh/96646/empregador-web-seguro-desemprego-online/124
- Contábeis, gov.br fora do ar: https://www.contabeis.com.br/noticias/53466/site-do-gov-br-fica-fora-do-ar-e-impede-acessos-aos-servicos/
- Contábeis, falha da Dataprev: https://www.contabeis.com.br/noticias/57133/dataprev-falha-causa-instabilidade-em-sistema-do-inss/
