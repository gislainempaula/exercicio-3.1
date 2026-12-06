# Relatório de Auditoria Rigorosa — Relatório v1 (Operação AS-IS do Atendimento Seguro-Desemprego)

Este documento apresenta uma auditoria rigorosa, crítica e estruturada do arquivo `B_relatorio_assistente_v1.md`, que descreve a operação do atendimento telefônico ao Seguro-Desemprego (URA Caixa 0800 726 0207 + Alô Trabalho 158). A análise examina estritamente o texto do relatório e a arquitetura institucional do serviço público federal, identificando erros factuais, etapas de bastidor omitidas, normativos/evidências ausentes, fail points não mapeados e inferências frágeis.

---

## 1. Erros Factuais

### 1.1. Incompatibilidade Métrica entre Duração Média e Tempo de Fila
- **Trecho auditado:** *"duração média de 49,4 segundos; espera de 30 a 180 segundos para falar com humano"* (Seção 1).
- **Justificativa:** Trata-se de uma contradição matemática insanável. Se o tempo de espera na fila para falar com um atendente humano varia de 30 a 180 segundos, a duração total da ligação (que compreende obrigatoriamente a saudação da URA, a navegação pelos menus DTMF, a digitação do CPF, o tempo de espera na fila e a conversa com o atendente) seria forçosamente superior ao piso de espera. É estatisticamente impossível que a duração média de uma ligação inteira seja de 49,4 segundos quando apenas a espera na fila atinge 30 segundos em seu ponto mínimo. O dado reflete confusão entre métricas parciais (ex: tempo médio de permanência na URA versus tempo de atendimento humano) tratadas incorretamente como média global agregada.

### 1.2. Equívoco sobre o Acesso Operacional Direto aos Sistemas do MTE
- **Trecho auditado:** *"o atendente consulta os sistemas um a um (SISDE, SIISO, sistemas do MTE para habilitação e bloqueio B6, Dataprev/CNIS para vínculos)"* (Seção 2, Etapa 5).
- **Justificativa:** Erro de arquitetura institucional. Os operadores da central de atendimento terceirizada ou própria da Caixa (agente pagador) não possuem permissão técnica nem acesso direto aos sistemas de concessão, habilitação e governança do MTE (como o Empregador Web ou módulos exclusivos de processamento do MTE). A Caixa consulta seus próprios sistemas legados e operacionais (como SISDE e SIISO) que recebem espelhos e arquivos de retorno da Dataprev, mas a gestão e alteração de bloqueios como o B6 (motivos atribuídos ao MTE) pertencem exclusivamente à alçada do Ministério, sendo vedada a intervenção direta ou consulta nativa por atendentes bancários.

---

## 2. Etapas de Bastidor (Backstage) Omitidas

### 2.1. O Ciclo de Batimento de Arquivos de Remessa e Pagamento (SIB / Dataprev / Caixa)
- **Justificativa:** O relatório restringe o backstage às consultas pontuais de status (SISDE/SIISO), omitindo por completo a infraestrutura crítica de lote (batch processing) entre a Dataprev e a Caixa. O pagamento do Seguro-Desemprego depende da geração de arquivos de remessa pelo SIB (Sistema de Informações de Benefícios) e da consolidação da folha de pagamento bancária. O cidadão que liga reclamando de atraso no depósito está enfrentando falhas nessa engrenagem de processamento em lote interinstitucional, e não apenas uma falha na URA ou no atendimento de nível 1.

### 2.2. A Camada de Identificação e Autenticação Cidadã via Gov.br / Serpro
- **Justificativa:** Ao tratar do canal digital (Etapa 0 e Etapa 7), o relatório ignora o backstage de autenticação federada (OAuth / OpenID Connect) via gov.br. Inúmeras falhas de atendimento telefônico ocorrem porque o cidadão tenta acessar o aplicativo Carteira de Trabalho Digital ou o portal gov.br e esbarra em bloqueios de confiabilidade de conta (níveis prata/ouro), expurgo de senhas ou instabilidades na API do Serpro/Secretaria de Governo Digital, canalizando o fluxo de frustração diretamente para o 0800 da Caixa.

---

## 3. Evidências Físicas e Normativos Relevantes Omitidos

### 3.1. Manuais Operacionais e Convênios entre MTE, Dataprev e Caixa
- **Justificativa:** O serviço do 0800 da Caixa opera sob regência de convênios administrativos específicos de repasse e custeio do FAT, além de Manuais de Operação do Seguro-Desemprego (MOSD) que normatizam as obrigações da Caixa como agente pagador versus as atribuições do MTE. A ausência de menção a esses instrumentos normativos institucionais deixa sem sustentação formal a divisão exata de responsabilidades operacionais descrita na Linha de Interação Interna.

### 3.2. Comprovante de Requerimento do Seguro-Desemprego (RSD) e Notificações Eletrônicas
- **Justificativa:** Embora cite vagamente o "número de 10 dígitos" (Etapa 0), o relatório negligencia a evidência física/digital oficial: o Requerimento do Seguro-Desemprego (RSD) gerado pelo empregador no Empregador Web, que contém a chave de acesso obrigatória para qualquer consulta qualificada, bem como o canal oficial de notificação por SMS/e-mail normatizado pelo MTE.

---

## 4. Fail Points Não Identificados

### 4.1. Falta de Acessibilidade Certificada para Usuários com Deficiência Auditiva ou Fala na URA
- **Justificativa:** Embora o relatório mencione superficialmente na tabela de fail points (F2) a "exclusão de pessoas com deficiência auditiva ou baixo letramento" no menu DTMF, ele falha em não identificar a ausência de canais alternativos síncronos acessíveis (como Central de Intermediação de Libras - CIL ou atendimento em chat integrado acessível) para o Seguro-Desemprego na URA da Caixa, violando normas de acessibilidade digital e a LBI (Lei Brasileira de Inclusão).

### 4.2. O Efeito Represa Causado pela Indisponibilidade Noturna/Fim de Semana do Atendimento Humano do 158
- **Justificativa:** Embora o relatório aponte que o 158 tem horário restrito (F11), ele não mapeia o *fail point* sistêmico decorrente dessa restrição: quando o trabalhador é orientado pelo 0800 da Caixa a ligar para o Alô Trabalho 158 fora do horário útil (noites e finais de semana), ele encontra apenas atendimento eletrônico limitado, acumulando insatisfação e gerando um pico artificial e recontatos maciços no 0800 da Caixa no primeiro dia útil subsequente.

---

## 5. Inferências Mal-suportadas e Fontes Fracas

### 5.1. Distorção da Aplicação do Princípio *Once-Only* (Lei 14.129/2021)
- **Trecho auditado:** *"Lei 14.129/2021 (Governo Digital): traz o princípio once-only, violado quando o cidadão repete na etapa 5 os dados já digitados na etapa 2"* (Seção 4).
- **Justificativa:** Inferência fraca e juridicamente imprecisa. O princípio *once-only* (evitar a exigência repetida de dados já constantes em bases públicas de governo) diz respeito à interoperabilidade de cadastros entre órgãos públicos (evitar que o Estado peça ao cidadão um documento que o próprio Estado já possui). A repetição do CPF digitado na URA (Etapa 2) para o atendente humano (Etapa 5) decorre de um protocolo de segurança de confirmação de identidade (autenticação de canal de atendimento por voz), e não de uma violação do princípio *once-only* de bases governamentais.

### 5.2. Tratamento Acrítico de Dados de Trabalho Acadêmico sem Auditoria Independente
- **Trecho auditado:** *"trabalho final da própria disciplina (IDP-TD 2026/1)... [fato, fonte secundária sem auditoria independente]"* (Seção 1).
- **Justificativa:** O relatório classifica métricas operacionais complexas (como volume de chamadas, tempos de espera e percentual de recontato) repetidamente sob o rótulo de **[fato]** (qualificado apenas como fonte secundária), conferindo uma aura de precisão estatística a dados de origem acadêmica interna cuja robustez metodológica não foi validada por auditoria pública oficial (como TCU ou relatórios de transparência da própria Caixa). Isso enfraquece a base empírica do diagnóstico AS-IS.
