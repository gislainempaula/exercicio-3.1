# A — Meta-prompt: Service Blueprint AS-IS do atendimento telefônico ao Seguro-Desemprego

> Usado no **assistente 1** com Deep Research ativado. Insumos de contexto do exercício 2.1, copiados para `apoio/`: o mapa de atores (`apoio/2.1_C_mapa_atores.md`) e o relatório final (`apoio/2.1_B_relatorio_assistente_v3.md`). Use-os como ponto de partida, mas não como verdade: confirme cada fato em fonte própria.

---

Você vai atuar como **pesquisador sênior em design de serviços públicos**, especialista na metodologia de **Service Blueprint de G. Lynn Shostack (1984)**. Antes de pesquisar, **elabore você mesmo o melhor prompt de deep research** para a tarefa abaixo, mostre esse prompt e, em seguida, execute-o.

## 1. Serviço a ser mapeado (escopo fechado)

- **Serviço:** atendimento ao cidadão que busca o **Seguro-Desemprego** (trabalhador formal dispensado sem justa causa), da dúvida inicial até a consulta de parcelas e a resolução de pendências.
- **Canal principal:** **URA (Unidade de Resposta Audível) da Caixa Econômica Federal — 0800 726 0207**.
- **Canal de transbordo:** **Alô Trabalho — 158**, central do **Ministério do Trabalho e Emprego (MTE)**, para onde o cidadão é encaminhado quando o problema é de habilitação, e não de pagamento.
- **Órgãos:** MTE (gestor da política e da habilitação) e Caixa (agente pagador). Fundo: FAT/CODEFAT.
- **Recorte:** apenas a operação **atual (AS-IS)**. Não proponha redesenho nem soluções To-Be.

## 2. O que a pesquisa deve entregar

Organize o relatório nas camadas do blueprint, **sempre começando pela ótica do cidadão** (a jornada começa em casa, com o celular na mão, e não no balcão):

a) **Etapas da jornada do cidadão** (mínimo 5, em ordem cronológica): da descoberta do canal à resolução ou desistência. Inclua as idas e vindas entre o 0800 da Caixa, o 158, o app/portal (Carteira de Trabalho Digital, gov.br, Caixa Tem) e a agência ou o posto do SINE.

b) **Evidências físicas** de cada etapa: mensagens gravadas, menus de voz, música de espera, SMS, protocolos, telas do app, comprovantes e documentos exigidos.

c) **Frontstage:** o que o cidadão vê ou ouve. O IVR, os atendentes humanos (se houver), as mensagens automáticas.

d) **Backstage:** quem faz o quê fora da vista do cidadão. Roteamento de chamadas, operação terceirizada do contact center, retaguarda, análise de recursos, conferência de vínculos.

e) **Processos e sistemas de suporte:** bases e sistemas consultados (ex.: CNIS, eSocial/CAGED, sistema do Seguro-Desemprego/Empregador Web, cadastro do NIS/PIS e sistemas de pagamento da Caixa), integrações entre MTE e Caixa, contratos de telefonia e dimensionamento de fila.

f) **Linhas divisórias:** indique onde passam a **Linha de Interação**, a **Linha de Visibilidade** e a **Linha de Interação Interna** em cada etapa, com justificativa.

g) **Normativos aplicáveis:** Lei 7.998/1990, Lei 13.134/2015, resoluções do CODEFAT vigentes, normas de SAC (Decreto 11.034/2022, se aplicável a esse canal) e LGPD na autenticação por CPF/NIS.

h) **Fail points e gargalos conhecidos:** onde o cidadão desiste, quando a base cai, onde a fila estoura e onde ocorre o "jogo de empurra" entre Caixa e MTE. Inclua também as gambiarras que o cidadão inventa para contornar falhas, como ligar de madrugada, ir à agência ou recorrer a grupos de WhatsApp. Para cada fail point, diga em qual etapa e em qual camada ele ocorre.

## 3. Regras de rigor

- Cite **fonte verificável** (URL, norma, relatório do TCU/CGU, Reclame Aqui, notícia datada) para cada afirmação factual.
- Separe explicitamente **fato documentado**, **inferência** e **lacuna** (o que não é público e exigiria entrevista com servidores).
- Não invente números de menu, tempos de espera ou nomes de sistemas. Se não encontrar, marque como lacuna.
- Feche o relatório com uma **tabela-síntese** (camadas × etapas) e uma lista numerada de fail points.
