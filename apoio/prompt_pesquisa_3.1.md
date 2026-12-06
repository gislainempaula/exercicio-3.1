# Prompt de pesquisa — gerado a partir de `A_meta_prompt.md`

> Etapa 1 do meta-prompt: o assistente 1 (Claude, via Claude Code) elaborou este prompt de deep research antes de executá-lo. O resultado da execução está em `B_relatorio_assistente_v1.md`.

---

**Papel.** Pesquisador sênior em design de serviços públicos, aplicando o Service Blueprint de G. Lynn Shostack (1984).

**Objeto (escopo fechado).** O atendimento telefônico ao cidadão que busca o **Seguro-Desemprego (trabalhador formal)**:

- **Canal principal:** a URA da Caixa no 0800 726 0207.
- **Canal de transbordo:** a Central Alô Trabalho 158, do MTE.
- **Órgãos:** MTE (gestor da política e da habilitação), Caixa (agente pagador), Dataprev (processamento) e CODEFAT (normatização).
- **Recorte:** somente o estado **AS-IS**. É proibido propor redesenho, melhorias ou cenário To-Be.

**Contexto prévio.** Use o mapa de atores e o relatório v3 do exercício 2.1 (`apoio/`) como hipóteses de partida, não como fonte. Revalide cada fato.

**Perguntas de pesquisa.**

1. **Jornada do cidadão.** Quais são as etapas, em ordem, da ótica de quem consome? Comece antes da ligação (o cidadão em casa, com o celular e a guia de demissão) e termine na resposta, no encaminhamento ou na desistência. Mínimo de 5 etapas.
2. **Evidências físicas.** O que o cidadão vê, ouve ou recebe em cada etapa? Considere gravação de boas-vindas, menus de teclas, pedido de NIS/CPF, música de espera, protocolo, SMS, notificação no app, comprovantes e requerimento.
3. **Frontstage.** Quem ou o que interage com o cidadão em cada etapa? Considere a URA, a árvore de menus DTMF, o atendente humano e as gravações do 158.
4. **Backstage.** O que acontece fora da vista do cidadão? Considere a consulta automática à base, o roteamento, a retaguarda, a análise de recurso, o processamento em lote e a triagem de notificações.
5. **Processos e sistemas de suporte.** Investigue:
   - o sistema do Seguro-Desemprego operado pela Dataprev;
   - o CNIS;
   - o eSocial (que substituiu CAGED e RAIS para essa finalidade);
   - o Empregador Web;
   - o gov.br e a Carteira de Trabalho Digital;
   - o cadastro NIS/PIS;
   - a cadeia de pagamento da Caixa (Caixa Tem e poupança social digital);
   - os contratos e o dimensionamento da telefonia.
6. **Linhas divisórias.** Por etapa, onde passam a Linha de Interação (cidadão ↔ frontstage), a Linha de Visibilidade (frontstage ↔ backstage) e a Linha de Interação Interna (backstage ↔ suporte)? Justifique cada uma.
7. **Normativos.** Levante, com o artigo pertinente quando possível:
   - a Lei 7.998/1990 e a Lei 13.134/2015;
   - a Resolução CODEFAT 957/2022 e a 1027/2025;
   - o Decreto 11.034/2022 (SAC), avaliando se ele se aplica ou não a esses canais;
   - a LGPD aplicada à identificação por NIS/CPF e à gravação de chamadas.
8. **Fail points.** Identifique, com etapa, camada e evidência:
   - menu DTMF (profundidade, ausência de opção para casos atípicos, exigência de NIS);
   - "jogo de empurra" 0800 ↔ 158;
   - confusão com o 111;
   - fila, desistência e horário humano restrito;
   - indisponibilidade de base;
   - notificação só digital;
   - gambiarras do cidadão.

**Regras de rigor.**

- Toda afirmação factual deve trazer a fonte, preferindo gov.br, caixa.gov.br, Planalto, TCU/CGU e Dataprev.
- Rotule cada afirmação como **[fato]**, **[inferência]** ou **[lacuna]**.
- Não invente números de menu, tempos de espera ou nomes de contrato.
- Fontes não oficiais (Reclame Aqui, imprensa) valem apenas como indício e devem ser marcadas como tal.

**Formato de saída.**

1. Resumo do serviço e dos órgãos.
2. Jornada passo a passo, com as cinco camadas por etapa.
3. Linhas divisórias.
4. Normativos.
5. Fail points numerados.
6. Tabela-síntese (camadas × etapas).
7. Lacunas.
8. Fontes com URL.
