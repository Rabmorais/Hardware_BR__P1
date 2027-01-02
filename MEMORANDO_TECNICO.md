# Memorando técnico: IA no atendimento de instituição de ensino

## Partes do memorando

| Parte | O que responde | Situação |
|---|---|---|
| 1. Contexto e fluxo atual | Qual é o problema e como funciona hoje? | pronta |
| 2. Visão geral | Quais são as 6 atividades e o que eu acho de cada uma? | pronta |
| 3. Análise | Por que usar ou não usar IA em 3 delas? | pronta |
| 4. Prompts e testes | A IA funciona mesmo? O que ela errou, e por quê? | em andamento |
| 5. Riscos | O que pode dar errado e como evitar? | em andamento |
| 6. Recomendação e piloto | O que a direção deve fazer com cada atividade? Vale testar em pequena escala? | em andamento |
| 7. Fechamento | Como o trabalho evoluiu, como usei IA e o que aprendi? | em andamento |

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

## 3. Análise das funcionalidades

### 3.1 Atividade 1: classificar mensagens por assunto

Uma parte do trabalho dos atendentes é receber as mensagens dos alunos, ler e direcionar essa mensagem para quem pode responder. Muitas vezes, o atendente que recebe a mensagem não pode responder sobre questões financeiras, então deve encaminhar para o setor pertinente. Esse trabalho de ler e classificar é um trabalho que podemos deixar com a IA. Isso tiraria bastante trabalho dos atendentes, que ficariam com situações mais complexas, que a IA não conseguiria resolver. Para os outros casos, a mensagem vem, a IA faz sua classificação e então ela é encaminhada ao setor responsável. Isso seria positivo, pois a IA pode classificar as mensagens mais rápido que uma pessoa, então o número de mensagens encaminhadas pode ser maior, logo mais mensagens podem ser respondidas. Uma regra por palavras-chave não bastaria, porque uma mensagem pode citar o pagamento e ser, na verdade, uma dúvida sobre férias. Dúvidas muito comuns e persistentes podem ser respondidas com mensagens automáticas, o que também elimina o trabalho dos atendentes em responder, reduz trabalho e mais questões são respondidas.

Existem questões que precisam de revisão humana. Como mencionado, os atendentes ficariam com casos mais complexos, como mensagens ambíguas, que podem tratar de vários assuntos e que a IA não conseguiria classificar de maneira adequada e encaminhar ao setor correto. Logo, essas dependeriam de revisão humana para avaliar e tomar a decisão.

A hipótese é que, para esse cenário, com ressalvas, a IA consegue resolver. Porém, precisamos testar se a IA consegue classificar bem as mensagens e se, nas mensagens ambíguas, ela marca a necessidade de revisão ou faz uma classificação errônea que não devia fazer.

| Ponto analisado | Resposta |
|---|---|
| Objetivo | Identificar o assunto da mensagem para que ela chegue ao setor certo. |
| Entrada | O texto da mensagem. Nome, curso e matrícula não são necessários para identificar o assunto, então ficam na ficha, que vai só para o setor. Se o estudante escrever esses dados na mensagem, eles devem ser removidos antes do envio à IA. |
| Resultado esperado | O assunto, um subtópico curto e se a mensagem precisa de revisão humana, com o motivo. Quando há mais de um assunto, a IA informa todos e pede revisão. Quando nenhum assunto da lista serve, responde "fora da lista" e pede revisão. Ela não responde ao estudante nem escolhe o setor. |
| Um LLM é adequado? | Sim, para mensagens de texto livre. A regra por palavra-chave falha quando a palavra não aparece ou aparece em outro sentido, e o LLM consegue considerar a frase inteira. O LLM também pode errar, por isso os casos ambíguos vão para revisão humana. |
| Erros possíveis | Interpretar ironia ao pé da letra, prender-se a uma palavra isolada, escolher só um assunto quando há dois ou chutar quando a mensagem é vaga. Também pode obedecer a uma instrução escrita pelo estudante ou responder de forma diferente à mesma mensagem. |
| Impacto dos erros | Depende da mensagem. Se houver prazo, um erro pode fazer o estudante perder uma prova. Em dúvidas simples, causa atraso e retrabalho, e o setor errado pode dar uma informação incorreta. Se a IA enviar quase tudo para revisão, a instituição terá o custo da ferramenta sem reduzir o tempo de atendimento. |
| Alternativa mais simples | Um menu com links, formulários e perguntas frequentes atende os pedidos comuns sem IA e deve vir primeiro. Ele não cobre bem textos livres, como e-mails e mensagens da opção "Outros". Nesses casos, a IA pode ajudar se o volume for alto. Como esse volume não é conhecido, ele deve ser medido antes de decidir. |
| Revisão humana | Necessária quando houver mais de um assunto, mensagem vaga ou tema fora da lista. O atendimento revisa o assunto e encaminha, e o setor responsável cuida do conteúdo. Mensagens com prazo próximo devem ser identificadas por regras e passar à frente na fila. |
| Recomendação inicial | Usar IA nos casos claros, com revisão humana nos ambíguos, se os testes confirmarem. |

### 3.2 Atividade 3: encaminhar ao setor responsável

Depois que o assunto é identificado, não é preciso usar IA para escolher o setor, porque uma tabela simples resolve. A IA classifica a mensagem com um assunto, como "pagamentos" ou "matrícula". Com base nesse resultado, uma tabela pronta indica o setor que deve recebê-la. Assim, o encaminhamento fica mais simples e mais barato.

Se a mensagem for classificada de forma errada, ela pode chegar ao setor errado. Nesse caso, o setor que a recebeu registra o erro e a encaminha ao setor certo.

Também deverá existir um protocolo para atualizar a tabela sempre que um setor mudar. Se ela não for atualizada e o destino não existir mais, o sistema deverá mostrar uma mensagem de erro para avisar o problema.

| Ponto analisado | Resposta |
|---|---|
| Objetivo | Fazer a mensagem chegar ao setor responsável pelo assunto. |
| Entrada | O assunto já identificado. A mensagem inteira não é necessária para escolher o setor. |
| Resultado esperado | O setor responsável, que recebe a mensagem, o assunto e a ficha do estudante. Se houver pedido de revisão, a mensagem vai para o atendimento, que define o destino. |
| Um LLM é adequado? | Não. A interpretação da mensagem acontece na classificação. Depois disso, cada assunto tem um setor definido, e uma tabela resolve de forma previsível e sem custo de modelo. |
| Erros possíveis | A tabela repete o erro se o assunto vier errado e falha se estiver desatualizada. Os erros registrados servem para uma pessoa ajustar o prompt ou a tabela. |
| Impacto dos erros | Atrasos podem causar perda de prazos, cobranças extras e desmotivação do estudante, além de retrabalho para a instituição. Um erro na tabela afeta todas as mensagens daquele assunto, mas é mais fácil de identificar e corrigir. |
| Alternativa mais simples | A tabela já é simples. O estudante também pode escolher o assunto em um menu, e a tabela define o setor sem usar IA. Pedir que ele escolha o setor é pior, porque ele pode não saber qual é o responsável. |
| Revisão humana | Não é necessária em cada encaminhamento, desde que os testes mostrem que funciona. Uma pessoa deve ser responsável por manter a tabela e acompanhar os erros registrados. |
| Recomendação inicial | Usar solução não baseada em IA: uma tabela de assunto e setor. |

### 3.3 Atividade 6: apoiar decisões sobre o estudante

A IA não deve sugerir nota, bolsa ou punição, mesmo que o professor ou responsável confira depois. Classificar uma mensagem é dizer do que ela trata, para que alguém resolva. Decidir sobre a vida acadêmica de uma pessoa é diferente, e isso cabe a quem pode responder pela decisão.

A IA pode seguir critérios à risca e desconsiderar questões sociais relevantes. Também pode tratar pior quem escreve com erros de português, o que nem sempre tem relação com a capacidade do estudante. Se ela errar uma nota, o estudante pode reprovar, atrasar o curso e ter mais custos. Se errar sobre uma bolsa, ele pode não conseguir continuar estudando. Uma punição injusta também pode prejudicar sua vida acadêmica.

A conferência do professor não resolve tudo, porque ele pode aceitar a sugestão sem analisar o caso. Além disso, a IA não assume a responsabilidade pelo erro. Quem responde é a instituição e a pessoa que decidiu.

Nesses casos, a IA pode ajudar apenas a identificar o assunto da mensagem, para que ela chegue à pessoa certa. Para os pedidos, um portal é mais adequado: o estudante consulta suas notas, envia documentos e contesta uma decisão, e uma pessoa analisa e responde.

| Ponto analisado | Resposta |
|---|---|
| Objetivo | Responder a pedidos de revisão de nota, benefício financeiro ou medidas acadêmicas de forma justa. |
| Entrada | A mensagem do estudante não basta. A decisão depende de documentos como a prova e os critérios de correção, os comprovantes do pedido de benefício ou o histórico e a defesa do estudante, além do regulamento. |
| Resultado esperado | Uma decisão justificada, tomada pelo professor ou responsável. Conferir questões de múltipla escolha pode ser feito por um programa simples, que só informa a diferença. |
| Um LLM é adequado? | Não. Decidir exige analisar provas, aplicar regras e assumir a responsabilidade pelo resultado, o que um LLM não pode fazer. |
| Erros possíveis | Aplicar critérios de forma rígida, ignorar questões sociais relevantes ou inventar uma justificativa. Também pode tratar pior quem escreve com erros de português, mesmo quando isso não tem relação com o pedido. |
| Impacto dos erros | Alto. Pode causar reprovação, atraso, mais custos, perda da bolsa ou punição injusta. A responsabilidade é da instituição e de quem decide. |
| Alternativa mais simples | Um portal com formulários próprios para cada pedido, campo para justificativa, envio de documentos e prazos definidos. O pedido vai direto ao responsável, e o estudante pode contestar a decisão. |
| Revisão humana | Aprovar uma sugestão da IA não é suficiente, porque o responsável pode aceitá-la sem conferir. A análise e a decisão devem ser feitas por uma pessoa, com justificativa registrada. |
| Recomendação inicial | Não implementar nas condições atuais. |
