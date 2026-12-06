# Relatório v3 (versão final) — Operação AS-IS do atendimento telefônico ao Seguro-Desemprego (URA Caixa 0800 726 0207 + Alô Trabalho 158)

> **Assistente 1:** Claude (Anthropic), via Claude Code, com busca na web.
> **Data:** 2026-12-06.
> **Base:** `B_relatorio_assistente_v2.md`, revisado a partir de `B_relatorio_auditoria_v2.md` (auditor: Gemini).
>
> **Rótulos:**
> - **[fato-oficial]:** órgão público, norma ou contrato.
> - **[fato-secundário]:** imprensa, fórum, blog, documentação de fornecedor ou trabalho acadêmico.
> - **[inferência]:** dedução sem fonte direta.
> - **[lacuna]:** dado não público.
>
> **Escopo:** somente o estado atual (AS-IS). Esta versão é a matéria-prima do Service Blueprint da Parte C e não contém proposta de redesenho.

## 1. O que mudou da v2 para a v3, e por quê

A auditoria #2 considerou sanados todos os 10 pontos da auditoria #1 e apontou **duas fragilidades remanescentes** (§2.1 e §2.2). Cada mudança abaixo cita o ponto que a motivou.

| # | Gatilho na auditoria #2 | Mudança na v3 | Seção |
|---|---|---|---|
| D1 | **§2.1:** fóruns de 2014–2015 usados para descrever o Empregador Web atual | **Correção de fundo:** os fóruns descreviam o regime **anterior** ao eSocial. Desde as regras de 2022 (Resolução CODEFAT 957/2022), o **evento de desligamento S-2299 do eSocial** é a fonte da habilitação. O RSD/CD do Empregador Web deixa de ser a evidência física central da etapa 0, e o número do requerimento passa a ser ponto de divergência entre fontes | 3 (etapa 0), 5 (F16) |
| D2 | **§2.1:** falta de fonte atual sobre a retificação | O fail point F16 é reescrito com base no fluxo eSocial: o erro do empregador no S-2299 gera pendência, e a correção exige retificação pelo empregador ou recurso do trabalhador. A página oficial do eSocial mostra recurso pelo app para um caso de vínculo duplicado | 5 (F16) |
| D3 | **§2.2:** escopo do 0800 726 2492 e da Central de Libras para o Seguro-Desemprego não comprovado | **Defesa parcial + refinamento.** A v2 não afirmou que esses canais resolveriam o caso; disse que não havia evidência. A afirmação da auditoria de que esses canais servem "primariamente a cartões, habitação e contas" também não traz fonte. O que a Caixa publica: o Libras por videochamada cobre o **SAC Caixa e as agências e lotéricas**, e as **agências** atendem o Seguro-Desemprego. Logo, **existe um caminho acessível, mas presencial**; o escopo remoto para o Seguro-Desemprego continua como lacuna. O F12 é reescrito nesses termos | 5 (F12) |
| D4 | **Conclusão da auditoria #2:** a estrutura está sólida | Consolidação final: tabela-síntese única, lista definitiva de fail points (F1–F16) e lacunas que dependem de entrevista ou de pedido via Lei de Acesso à Informação | 6, 7 |

## 2. O serviço e quem opera cada parte

O Seguro-Desemprego do trabalhador formal é custeado pelo FAT e regido pela Lei 7.998/1990, pela Lei 13.134/2015 e pela Resolução CODEFAT 957/2022 **[fato-oficial]**. Quatro atores institucionais dividem a operação:

| Ator | Papel no AS-IS | Toca o cidadão? |
|---|---|---|
| **MTE** | Gere o programa; tem alçada exclusiva sobre habilitação, bloqueio B6 e recurso; opera a **Central Alô Trabalho 158** (eletrônico 24h; humano em horário restrito, que diverge entre fontes) | Sim, pelo 158, app e gov.br |
| **Dataprev** | Processa os requerimentos com dados do eSocial e do CNIS | Não |
| **Caixa** | **Agente pagador**, remunerado por parcela (Contrato 07/2026: R$ 2,25 por parcela); opera o **0800 726 0207**, 24h por dia, 7 dias por semana | Sim, pelo 0800, agências e Caixa Tem |
| **Empregador** | Transmite o desligamento (S-2299) ao eSocial | Indiretamente |

**Métricas operacionais e seus limites (mantido da v2):**

- **Dados da URA da Caixa:** vêm de um trabalho acadêmico da disciplina (IDP-TD 2026/1), extraídos da base interna da Caixa, sem auditoria independente **[fato-secundário]**. Mostram, no trimestre out–dez/2025:
  - 670.685 chamadas;
  - 12,11% de recontato no mesmo dia;
  - média agregada de 49,4 s (definição não publicada);
  - espera estimada de 30–180 s para atendente humano.
- **Único número oficial:** 1.726.914 atendimentos do 158 no 1º semestre de 2025 **[fato-oficial, via imprensa]**.
- **Sem dado público:** espera, abandono e SLA dos dois canais não são publicados pelo TCU, pela CGU nem pelo MTE **[lacuna]**.

## 3. Jornada AS-IS na ótica do cidadão (versão final)

### Etapa 0 — Desligamento e "papel na mão" *(corrigida, D1)*

- **Evidências físicas:**
  - termo de rescisão;
  - extrato da Carteira de Trabalho Digital, que mostra o vínculo encerrado.
- **Divergência sobre o número do requerimento:** fontes de 2022 sobre as novas regras afirmam que o trabalhador **não precisa mais** do número gerado no Empregador Web, porque o S-2299 basta **[fato-secundário]**. Um guia jornalístico de 2026 ainda orienta a digitar o "número do requerimento de 10 dígitos entregue pelo empregador" **[fato-secundário]**. A coexistência dos dois regimes (eSocial e Empregador Web residual) é **[lacuna]**, e a divergência é ela própria um ruído de informação para o cidadão **[inferência]**.
- **Ação do cidadão:** busca "telefone do seguro-desemprego" e encontra três números de dois órgãos: 0800 726 0207 e 111 da Caixa; 158 do MTE.
- **Backstage:**
  1. O empregador transmite o **S-2299** ao eSocial; o motivo "sem justa causa" é o que libera o benefício **[fato-secundário, documentação de fornecedores]**.
  2. Os eventos são incorporados ao **CNIS**. O gov.br já registrou pausas de incorporação em janelas de manutenção **[fato-oficial]**.
  3. A **Dataprev** cruza os dados para a habilitação automática.

### Etapa 0' — Tentativa no app ou no gov.br

- **Evidências físicas:** tela de login, código por SMS ou e-mail, nível da conta.
- **Frontstage:** a autenticação gov.br.
- **Backstage:** a plataforma gov.br (MGI) valida a conta. Segundo fontes secundárias, o nível bronze basta para a Carteira de Trabalho Digital **[fato-secundário]**.
- **Fail point:** quedas da plataforma e problemas de senha ou nível empurram o cidadão para o telefone (F14).

### Etapa 1 — Liga para o 0800 726 0207

- **Evidências físicas:** gravação de boas-vindas.
- **Frontstage:** URA.
- **Backstage:** distribuição da chamada **[inferência]**.
- **Suporte:**
  - telefonia;
  - normativos internos da Caixa FP128 e FP051, não públicos **[fato-secundário]**.

### Etapa 2 — Navega no menu DTMF e se identifica

- **Evidências físicas:** menu falado; pedido de CPF/NIS.
- **Frontstage:** árvore DTMF. Não há reconhecimento de voz confirmado.
- **Backstage:** recuperação do status pelo CPF/NIS.
- **Suporte:**
  - SIISO (base PIS/NIS);
  - SISDE, cuja natureza é **[lacuna]**.

### Etapa 3 — Informação automática

- **Evidências físicas:** frase padronizada.
- **Frontstage:** URA, sem informar motivo nem próximo passo **[fato-secundário]**.
- **Backstage:** leitura de dados espelhados do processamento MTE/Dataprev **[inferência]**.

### Etapa 4 — Fila para atendente

- **Evidências físicas:** música de espera, sem posição nem previsão.
- **Frontstage:** nenhum.
- **Backstage:** distribuição para o nível 1.
- **Suporte:** dimensionamento; terceirização é **[lacuna]**.

### Etapa 5 — Atendente nível 1 ou nível 2

- **Evidências físicas:** voz do atendente e protocolo.
- **Ação do cidadão:** explica o caso e **reconfirma a identidade**, que é controle de segurança (LGPD, art. 46) e não violação de *once-only*.
- **Frontstage:** atendente de nível 1 na triagem; analista de nível 2 nas exceções.
- **Backstage:** consulta aos sistemas da Caixa (SISDE/SIISO), que espelham o MTE e a Dataprev. O atendente vê **que** há bloqueio (B1 Caixa, B5 judicial, B6 MTE), mas a alçada do B6 é só do MTE.
- **[lacuna]:** se o atendente tem leitura direta de algum sistema do MTE.

### Etapa 6 — Desfecho

- **6a:** resolvido.
- **6b:** encaminhado ao **158**, o "jogo de empurra". Fora do horário humano, o 158 oferece só o eletrônico.
- **6c:** saída do telefone para o app, o gov.br, o SINE ou a **agência da Caixa** (que atende o Seguro-Desemprego e oferece Libras por videochamada).
- **6d:** recontato.

### Etapa 7 — Recurso e pagamento

- **Recurso:**
  - **prazo:** 120 dias contados da notificação, que pode ser só digital **[fato-oficial]**;
  - **análise:** em regra cerca de 30 dias **[fato-oficial]**.
- **Pagamento em lote:**
  - cada parcela é liberada 30 dias após a anterior **[fato-oficial, Caixa]**;
  - fica disponível por 67 dias e depois retorna ao FAT **[fato-oficial, Caixa]**;
  - sem conta indicada, o crédito vai para a Poupança Social Digital, movimentada pelo Caixa Tem **[fato-oficial, Caixa]**.
- **[lacuna]:** o nome e a periodicidade do sistema de remessa.

## 4. Linhas divisórias (decisão final)

- **Linha de Interação:** separa as teclas e a fala do cidadão da URA e do atendente. Na etapa 4 a linha fica vazia: o cidadão espera e nada do serviço responde.
- **Linha de Visibilidade:** passa sob a voz da URA e do atendente. Ficam abaixo dela:
  - as consultas a SISDE/SIISO;
  - o motivo dos bloqueios;
  - a cadeia eSocial → CNIS → Dataprev;
  - o lote de pagamento.

  O cidadão só ouve "há um bloqueio" ou "aguarde a data".
- **Linha de Interação Interna:** separa a central da Caixa dos órgãos que decidem (MTE, Judiciário) e dos sistemas de dados (Dataprev, eSocial, CNIS). É também **fronteira de alçada e de contrato**: os contratos MTE–Caixa localizados remuneram **o pagamento**, não a resolução de dúvidas de habilitação. Como não há *handoff* formal documentado, **quem atravessa essa linha é o próprio cidadão**, ligando para o 158 **[inferência sustentada pelos contratos e pelos relatos]**.

## 5. Fail points — lista definitiva

| # | Fail point | Etapa | Camada | Evidência |
|---|---|---|---|---|
| F1 | Três números de dois órgãos; engano com o 111 | 0 | Ação do cidadão | [fato-oficial quanto aos números] |
| F2 | Menu DTMF linear, sem saída para casos atípicos | 2 | Frontstage | [fato-secundário] |
| F3 | Resposta automática sem motivo nem próximo passo | 3 | Frontstage / Linha de Visibilidade | [fato-secundário] |
| F4 | Fila sem feedback; abandono não publicado | 4 | Linha de Interação | [fato-secundário + lacuna] |
| F5 | Consultas sequenciais e conciliação manual | 5 | Backstage | [fato-secundário] |
| F6 | Bloqueio visível sem motivo; alçada B6 só no MTE | 5–6 | Linha de Visibilidade / Interação Interna | [fato-secundário + inferência] |
| F7 | "Jogo de empurra" 0800 ↔ 158 | 6b | Linha de Interação Interna | [fato-secundário: relatos] |
| F8 | Recontato no mesmo dia (12,11%, não auditado) | 6d | Sistêmico | [fato-secundário] |
| F9 | Indisponibilidade de sistemas (eSocial → CNIS, Dataprev, Caixa Tem) | 0, 5, 7 | Suporte | [fato-oficial / secundário] |
| F10 | Notificação só digital; o prazo de 120 dias corre sem leitura | 7 | Evidência física ausente | [fato-oficial + inferência] |
| F11 | Humano do 158 só em horário restrito | 6b | Frontstage | [fato-oficial] |
| **F12** *(reescrito, D3)* | **Acessibilidade sem rota remota declarada.** A Caixa oferece o 0800 726 2492 (deficiência auditiva/fala) e o Libras por videochamada para o SAC e as agências **[fato-oficial]**, mas não publica se esses canais remotos tratam o Seguro-Desemprego, e a URA do 0800 726 0207 não os anuncia **[lacuna]**. O único caminho acessível confirmado é **presencial** (agência + Libras). Isso obriga o cidadão surdo ou com deficiência de fala a se deslocar para uma consulta que os demais fazem por telefone **[inferência]** | 1–2, 6c | Frontstage / Suporte | [fato-oficial + lacuna + inferência] |
| F13 | Efeito represa do 158 fora do horário humano | 6b → 1 | Sistêmico | [inferência] |
| F14 | Barreira de autenticação gov.br | 0' | Frontstage digital / Suporte | [fato-secundário + inferência] |
| F15 | Lote de pagamento invisível ao 0800 | 7 | Backstage / Suporte | [fato-oficial + inferência] |
| **F16** *(reescrito, D1/D2)* | **Erro do empregador no S-2299 vira problema do cidadão.** Divergência de motivo, datas ou vínculo gera pendência automática, que o trabalhador não consegue editar. A correção depende de retificação pelo empregador no eSocial ou de recurso/atendimento presencial. O 0800 só informa que há pendência **[fato-secundário; recurso por vínculo duplicado: fato-oficial, eSocial]** | 0 → 5 → 6c | Suporte / Linha de Interação Interna | idem |

## 6. Tabela-síntese final

| Camada \ Etapa | 0. Desligamento / login | 1. Liga 0800 | 2. DTMF + CPF | 3. Info automática | 4. Fila | 5. Atendente N1/N2 | 6. Desfecho | 7. Recurso / pagamento |
|---|---|---|---|---|---|---|---|---|
| **Evidências físicas** | Rescisão, CTPS Digital, tela de login | Boas-vindas gravadas | Menu falado | Frase padronizada | Música de espera | Voz + protocolo | "Procure o MTE" | Notificação no app, Caixa Tem |
| **Ações do cidadão** | Procura o número, tenta logar | Disca | Tecla, digita CPF | Escuta, repete | Espera ou desliga | Explica, reconfirma identidade | Liga para o 158 / app / SINE / agência | Recorre, saca |
| — *Linha de Interação* — | | | | | | | | |
| **Frontstage** | Login gov.br | URA | Árvore DTMF | URA | — | Atendente N1 / N2 | Atendente; 158 eletrônico | App / gov.br |
| — *Linha de Visibilidade* — | | | | | | | | |
| **Backstage** | S-2299 → eSocial → CNIS; autenticação | Distribuição da chamada | Consulta de status | Leitura de espelho | Distribuição para N1 | SISDE / SIISO; vê o bloqueio | Sem *handoff* formal | Análise do recurso (MTE); lote de parcelas |
| — *Linha de Interação Interna* — | | | | | | | | |
| **Suporte** | eSocial, Dataprev, gov.br | Telefonia, FP128 | SIISO (NIS) | Dataprev / MTE | Dimensionamento | MTE (B6), Judiciário (B5) | Contratos MTE–Caixa | Contrato 07/2026, FAT |
| **⚠ Fail points** | F1, F14, F16 | F12 | F2, F12 | F3 | F4 | F5, F6, F16 | F7, F8, F11, F13 | F10, F15 |

## 7. Lacunas finais (exigem entrevista com servidores ou pedido via Lei de Acesso à Informação)

1. Árvore DTMF exata do 0800 e do 158.
2. Abandono, espera e SLA oficiais.
3. Terceirização das centrais.
4. Natureza do SISDE.
5. Se o atendente da Caixa tem leitura direta de sistemas do MTE.
6. Sistema e periodicidade da remessa de pagamento.
7. Coexistência entre o número do Empregador Web e o S-2299.
8. Escopo do 0800 726 2492 e do Libras remoto para o Seguro-Desemprego.
9. Acessibilidade do 158.

## 8. Log de Respostas à Auditoria #2

| Ponto da auditoria #2 | Tratamento | Resultado na v3 |
|---|---|---|
| §1 (1.1 a 5.2): verificação dos pontos da auditoria #1 | **Sem mudança.** Todos foram considerados sanados | Conteúdo mantido e consolidado (seções 2–6) |
| §2.1: fóruns de 2014–2015 sobre o Empregador Web | **(a) Corrigido**, com mudança de fundo | A nova pesquisa mostrou que o problema era maior que a data da fonte: o regime mudou. O S-2299 do eSocial passa a ser a origem da habilitação (regras de 2022); o RSD/CD sai da posição central; a divergência sobre o número do requerimento fica registrada como lacuna (D1). O F16 é refeito sobre o fluxo eSocial (D2) |
| §2.2: escopo do 0800 726 2492 e da Central de Libras | **(b) Defendido em parte + (a) refinado** | A v2 já marcava a falta de evidência; a afirmação contrária da auditoria também não tem fonte. A v3 registra o que a Caixa publica (Libras para o SAC e as agências; agências atendem o Seguro-Desemprego) e reescreve o F12: existe rota acessível presencial, a rota remota é lacuna (D3) |
| §3: conclusão | Acatada | Versão final consolidada para alimentar a Parte C (*grill-me*) |

## 9. Fontes

**Caixa:**
- Seguro-Desemprego (FAQ): https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- Atendimento: https://www.caixa.gov.br/atendimento/Paginas/default.aspx
- Acessibilidade: https://www.caixa.gov.br/acessibilidade/Paginas/default.aspx
- Libras por videochamada: https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx
- Poupança Social Digital: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes-poupanca-social-digital/Paginas/default.aspx

**MTE:**
- Contrato 07/2026: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
- Apostilamento nº 8 (Contrato 11/2021): https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/8Termo_de_Apostilamento.pdf

**gov.br e eSocial:**
- Recurso do Seguro-Desemprego: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- Orientação trabalhista (158): https://www.gov.br/pt-br/servicos/buscar-orientacao-trabalhista
- Níveis da conta gov.br: https://www.gov.br/gestao/pt-br/assuntos/editoria-2013-defeso-eleitoral/aumente-os-niveis-de-sua-conta-gov-br-para-ter-mais-seguranca-e-acesso-a-todos-os-servicos
- Duplicidade no CNIS (recurso pelo app): https://www.gov.br/esocial/pt-br/noticias/duplicidade-no-cnis-de-trabalhadores-vinculados-a-pessoa-fisica

**TCU:**
- TC 008.443/2024-6: https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_

**Normas:**
- Lei 13.460/2017: https://planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm
- Decreto 9.492/2018: https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/decreto/d9492.htm
- Lei 14.129/2021: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/Lei/L14129.htm
- Resolução CODEFAT 957/2022: https://www.legisweb.com.br/legislacao/?id=436595
- Resolução CODEFAT 1031/2025: https://www.legisweb.com.br/legislacao/?id=488145

**Fontes secundárias:**
- Jusbrasil, novas regras do Seguro-Desemprego (2022): https://www.jusbrasil.com.br/noticias/novas-regras-para-o-seguro-desemprego/1662356498
- Multicopan, novas regras (2022): https://www.multicopan.com.br/2022/11/10/publicado-novas-regras-do-seguro-desemprego/
- Senior, leiaute S-2299: https://documentacao.senior.com.br/gestao-de-pessoas-hcm/esocial/leiautes/nao-periodicos/s-2299.htm
- Band, prazo e número do requerimento (2026): https://www.band.com.br/noticias/seguro-desemprego-como-dar-entrada-prazo-202602241611
- Âmbito Jurídico, vínculo errado na CTPS Digital: https://ambitojuridico.com.br/carteira-de-trabalho-digital-com-vinculo-errado-como-corrigir/
- Trabalho final IDP-TD 2026/1 (somente as seções AS-IS): https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf
- Contábeis, Alô Trabalho 1,7 mi: https://www.contabeis.com.br/noticias/72162/alo-trabalho-bate-1-7-mi-de-atendimentos/
- Contábeis, gov.br fora do ar: https://www.contabeis.com.br/noticias/53466/site-do-gov-br-fica-fora-do-ar-e-impede-acessos-aos-servicos/
