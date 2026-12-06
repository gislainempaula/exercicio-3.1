# Relatório v3 (versão final) — Atores da jornada de atendimento telefônico ao Seguro-Desemprego

> **Assistente 1:** Claude (Anthropic), via Claude Code, com busca na web.
> **Data:** 2026-12-06. **Base:** `B_relatorio_assistente_v2.md` revisado a
> partir de `B_relatorio_auditoria_v2.md` (auditor: Gemini).
> Convenção: **[confirmado]** = fonte listada na seção 8; **[inferência]** =
> dedução sem fonte direta; **[pendente]** = ponto em aberto declarado.

## 1. O que mudou da v2 para a v3, e por quê

Cada mudança abaixo cita o ponto da auditoria v2 que a motivou.

| # | Gatilho na auditoria v2 | Mudança na v3 | Seção |
|---|---|---|---|
| D1 | **§3.1 (P1)** — falta analisar o transbordo URA → humano e o SLA, "especialmente no 158" | Nova análise do transbordo e da fila no 158, com o que há de dado e o que falta | 3 |
| D2 | **§3.2 (P2)** — prazos de recurso deixados como "pendentes"; auditoria afirma "via de regra 30 dias" | Prazo consolidado em **120 dias** pela fonte oficial; os "30 dias" da auditoria são **refutados** como prazo de recurso (são o tempo de análise) | 4 |
| D3 | **§2.3** — auditoria valida a troca do motor de fala por menus por teclas (DTMF) | O roteamento da URA da Caixa passa a ser descrito como **árvore de menus DTMF**; o motor de fala sai da versão final | 5 |
| D4 | **§2.1 e §2.2** — 111 × 0800 × 158 e papel da Dataprev dados como resolvidos | Mantidos sem mudança de conteúdo; consolidados na tabela final | 6 |

## 2. Resumo da jornada (versão final)

O cidadão demitido busca informação sobre o Seguro-Desemprego por **dois canais
telefônicos de órgãos diferentes**: a **URA da Caixa (0800 726 0207, Caixa
Cidadão)**, para status, pendências e pagamento, e a **Central Alô Trabalho
158, do MTE**, para orientação e solicitação **[confirmado]**. Um terceiro
número da Caixa, o **111**, é o canal do Bolsa Família e atrai por engano quem
já conhece a Caixa por programas sociais **[confirmado quanto ao 111;
inferência quanto ao engano]**.

A habilitação é automática: o **sistema do Seguro-Desemprego**, executado pela
**Dataprev**, cruza dados do eSocial/CNIS enviados pelo **empregador** e aplica
regras definidas pelo **CODEFAT** e geridas pelo **MTE** **[confirmado]**. O
canal telefônico só informa o resultado; negativa e recurso saem do telefone e
vão para o **gov.br / app Carteira de Trabalho Digital** ou para o **SINE**.

## 3. Transbordo para atendimento humano e SLA na Central 158 (D1)

**O que está confirmado:**

- O 158 tem **atendimento eletrônico 24 horas** e **atendimento humano em
  horário restrito** **[confirmado]**. O horário humano diverge entre fontes:
  segunda a sexta das 7h às 19h (notícia oficial de 2018), segunda a sábado
  das 7h às 19h, ou até as 22h em guias mais recentes **[confirmado, com
  divergência]**.
- Volume: **1.726.914 atendimentos** entre janeiro e junho de 2025
  **[confirmado]**.
- A orientação oficial prevê que, se não conseguir atendimento, o cidadão
  "poderá tentar novamente" **[confirmado]** — o próprio serviço admite
  ligações não completadas.
- Relatos de usuários registram tentativas frustradas no 158 e no site antes
  de buscar outro canal **[confirmado em fonte não oficial, caso isolado]**.

**Análise [inferência]:**

1. O transbordo do 158 tem **duas barreiras em série**: a árvore eletrônica
   (que precisa reconhecer que o caso exige humano) e o **horário humano**.
   Fora do horário, o transbordo simplesmente não existe.
2. Com ~290 mil atendimentos por mês, qualquer pico (ex.: demissões em massa,
   mudança de regra) vira fila. O cidadão que desiste migra para o **SINE
   presencial** ou para o **gov.br**, justamente os canais que exigem
   deslocamento ou letramento digital.
3. Na URA da Caixa (0800), o mesmo padrão vale para o transbordo após a árvore
   de menus DTMF.

**Pendente [pendente]:** não há dado oficial de **tempo médio de espera, taxa
de abandono ou SLA contratual** do 158 ou do 0800. Fontes para obtê-los:
relatórios da Ouvidoria do MTE, contratos da UASG 400045 do MTE e pedido via
Lei de Acesso à Informação (Fala.BR). A operação por empresa terceirizada
continua **não verificada**: nenhum contrato público foi encontrado ligando
uma empresa ao 158 ou ao 0800.

## 4. Prazos de recurso — Resolução CODEFAT 957/2022 (D2)

- **Prazo para pedir revisão: 120 dias contados da notificação** de
  indeferimento, segundo a página oficial do serviço no gov.br **[confirmado]**.
- **Tempo de análise do recurso: em regra cerca de 30 dias** **[confirmado]**.
- **Refutação (b):** a auditoria v2 afirma que a CODEFAT 957/2022 fixa recurso
  em "via de regra 30 dias a partir da ciência do indeferimento". A fonte
  oficial mostra que **30 dias é o tempo de análise**, não o prazo para
  recorrer. Também descarto a versão de "2 anos" da v1 (fonte secundária, sem
  respaldo oficial).
- A CODEFAT 957/2022 garante o **direito de revisão** quando há inconsistência
  de dados que impede a habilitação automática, e prevê que as **notificações
  podem ser feitas exclusivamente por meio digital**, com anuência do
  trabalhador **[confirmado]**.
- **Implicação [inferência]:** se a notificação é digital, o prazo de 120 dias
  começa a correr numa tela que o público de baixo letramento digital pode
  nunca abrir — e a URA telefônica não substitui essa notificação.
- **Pendente:** não localizei o número do artigo da 957/2022 que trata do
  recurso, e a Resolução CODEFAT/MTE nº 1027/2025 revogou dispositivos da
  957/2022 **[confirmado quanto à revogação parcial]**. É preciso conferir no
  texto consolidado se o artigo do recurso foi alterado.

## 5. Roteamento da URA da Caixa: árvore de menus DTMF (D3)

- A URA da Caixa funciona por **menus de teclas (DTMF)**: no 111 a fonte
  oficial descreve a sequência "tecle 1 e depois 3" e a digitação de NIS ou
  CPF; no 0800 726 0207 o cidadão "seleciona a opção desejada na gravação
  eletrônica" e informa NIS e CPF **[confirmado]**.
- Nenhuma fonte oficial confirma reconhecimento de fala ou IA de intenção
  nesses canais. O **motor de reconhecimento de fala**, hipótese da v1, **sai
  da versão final**.
- **Riscos da árvore DTMF [inferência]:** menus longos e pouco claros levam a
  escolhas erradas e repetição; exigir o NIS exclui quem não o tem à mão; não
  há como a árvore "entender" casos fora das opções, então o transbordo
  depende de o cidadão encontrar a opção certa.
- A **árvore de menus** é o ponto que decide a rota de todas as ligações. Quem
  define e acompanha suas métricas (taxa de resolução na URA, abandono por
  opção) não aparece em fonte pública **[pendente]**.

## 6. Tabela final de atores

| # | Ator | Tipo | Papel | Status |
|---|---|---|---|---|
| 1 | Cidadão requerente | Pessoa | Liga, digita NIS/CPF, busca status ou orientação | [confirmado] |
| 2 | URA da Caixa — 0800 726 0207 | Canal | Status, pendências e pagamento | [confirmado] |
| 3 | Árvore de menus DTMF da URA | Sistema | Roteia a ligação por teclas | [confirmado] |
| 4 | Central Alô Trabalho 158 (MTE) | Canal | Orientação e solicitação; eletrônico 24h, humano em horário restrito | [confirmado] |
| 5 | Sistema do Seguro-Desemprego (motor de regras, Dataprev) | Sistema | Cruza eSocial/CNIS e aplica as regras de habilitação | [confirmado] |
| 6 | Atendente humano N1 | Pessoa | Atende o transbordo nas centrais | [confirmado] |
| 7 | Supervisor da central | Pessoa | Escalonamentos | [inferência] |
| 8 | Empresa terceirizada das centrais | Organização | Operaria 0800/158 sob SLA | [pendente] |
| 9 | Caixa | Organização | Agente pagador; opera o 0800 e o 111 | [confirmado] |
| 10 | Ministério do Trabalho e Emprego (MTE) | Organização | Gere o programa e responde pela decisão; opera o 158 | [confirmado] |
| 11 | Ouvidoria Caixa / Fala.BR | Canal | Reclamações e pedidos de informação | [confirmado] |
| 12 | Posto SINE / Superintendência Regional do Trabalho | Canal | Recurso e correção de dados presencial | [confirmado] |
| 13 | App Carteira de Trabalho Digital / gov.br | Canal | Notificação, consulta e recurso (120 dias) | [confirmado] |
| 14 | Empregador | Organização | Envia os dados (eSocial) usados na habilitação | [confirmado] |
| 15 | CODEFAT | Organização | Normatiza (Res. 957/2022, alterada pela 1027/2025) | [confirmado] |
| 16 | TCU / CGU | Organização | Auditoria do programa e do contrato com a Dataprev | [confirmado] |
| 17 | Encarregado de Dados (DPO) da Caixa | Pessoa | Ponto de contato LGPD (NIS/CPF, gravações) | [confirmado] |
| 18 | URA 111 da Caixa (Bolsa Família) | Canal | Canal de engano frequente; não trata Seguro-Desemprego | [confirmado] |

## 7. Pendências que continuam abertas

- Tempo de espera, abandono e SLA do 158 e do 0800 (seção 3).
- Identidade da operadora das centrais (seção 3).
- Artigo da CODEFAT 957/2022 sobre recurso após a Resolução 1027/2025 (seção 4).
- Responsável pelas métricas da árvore DTMF (seção 5).

## 8. Fontes

- gov.br — Buscar orientação trabalhista (158): https://www.gov.br/pt-br/servicos/buscar-orientacao-trabalhista
- Legisweb — Central de Atendimento 158 recebe 21,6 milhões de ligações: https://www.legisweb.com.br/noticia/?id=21500
- Contábeis — Alô Trabalho bate 1,7 mi de atendimentos: https://www.contabeis.com.br/noticias/72162/alo-trabalho-bate-1-7-mi-de-atendimentos/
- Agência Gov — Canais de atendimento do MTE: https://agenciagov.ebc.com.br/noticias/202607/saiba-como-acessar-os-canais-de-atendimento-do-ministerio-do-trabalho-e-emprego
- Ouvidoria do MTE — Relatório semestral: https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-semestral_atualizado.pdf
- Reclame Aqui — relatos sobre canais do trabalhador (fonte não oficial): https://www.reclameaqui.com.br/empresa/central-de-apoio-ao-trabalhadorcat/lista-reclamacoes/
- gov.br — Cadastrar recurso relativo ao Seguro-Desemprego: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- Resolução CODEFAT nº 957/2022 (Legisweb, texto com alterações): https://www.legisweb.com.br/legislacao/?id=436595
- Resolução CODEFAT nº 957/2022 (Normas Legais): https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm
- Caixa — Bolsa Família, perguntas frequentes (111): https://www.caixa.gov.br/programas-sociais/bolsa-familia/perguntas-frequentes/Paginas/default.aspx
- Caixa — Seguro-Desemprego, perguntas frequentes (0800 726 0207): https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- TCU — TC 008.443/2024-6: https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_
- Câmara — Aviso 50/2024 do TCU: https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cssf/arquivos/12-02-2024-aviso-50-gp-tcu
- Caixa — Privacidade (encarregado de dados): https://www.caixa.gov.br/privacidade/Paginas/default.aspx
