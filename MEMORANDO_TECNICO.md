# Memorando técnico: IA no atendimento de instituição de ensino

## 1. Contexto e fluxo atual

Uma instituição de ensino digital recebe muitas mensagens de estudantes e quer saber se a inteligência artificial pode ajudar a reduzir o tempo de atendimento. Aqui, vamos analisar onde a IA pode ser utilizada, onde ela não deveria ser usada, onde ela não é necessária e as razões para isso.

O estudante envia sua dúvida ao setor de atendimento. Um atendente lê, identifica o assunto e encaminha ao setor específico. Em alguns casos, já prepara uma resposta inicial. No setor, uma pessoa responsável responde ao estudante. Suponho que a demora esteja na leitura e na triagem, porque os atendentes também têm outras tarefas.

## 2. Visão geral das atividades propostas

Para esse projeto, a fim de encontrar problemas que podem ser resolvidos usando IA, problemas que podem ser resolvidos com IA mas existe uma maneira mais simples e eficiente e problemas que a IA não resolve, optei por escolher as atividades 1 (classificar mensagens por assunto), 3 (encaminhar a mensagem ao setor responsável) e 6 (apoiar decisões sobre revisão de nota, concessão de benefício financeiro ou aplicação de medidas acadêmicas). Para algumas tarefas, a IA pode ser de grande valia por reduzir a necessidade de um trabalho que consome tempo e que ela pode fazer de maneira eficiente, por isso ela pode ser aplicada em algumas atividades. Para as atividades, temos nossas hipóteses, porém, algumas precisam de testes para serem confirmadas. Cada atividade tem um risco diferente, por isso a decisão é feita separadamente para cada uma.

| Atividade | Tipo de tarefa | Hipótese inicial |
|---|---|---|
| 1. Classificar por assunto | Interpretação de linguagem | Usar IA nos casos claros, com revisão humana nos ambíguos |
| 2. Identificar a prioridade | Aplicação de regra | Sem IA: regras definidas |
| 3. Encaminhar ao setor | Consulta a uma tabela | Sem IA: tabela de assunto e setor |
| 4. Produzir rascunho de resposta | Geração de texto | IA com revisão humana |
| 5. Enviar respostas simples | Aplicação de regra | Sem IA: textos prontos e aprovados |
| 6. Apoiar decisões sobre o estudante | Decisão | Não implementar nas condições atuais |
