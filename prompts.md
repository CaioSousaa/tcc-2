# Prompts utilizados nas execuções

Este arquivo reúne os prompts usados em cada uma das nove execuções do estudo. Cada metodologia teve uma sequência própria de prompts, aplicada de forma idêntica aos três modelos avaliados (Claude Haiku 4.5, Claude Sonnet 5.5 e Claude Opus 5.5), em sessões separadas e na ordem em que aparecem abaixo.

- **Vibe Coding:** projetos `VIBECODE-HAIKU`, `VIBECODE-SONNET` e `VIBECODE-OPUS`
- **SDD (Spec-Driven Development):** projetos `SDD-HAIKU`, `SDD-SONNET` e `SDD-OPUS`
- **Self-Planning:** projetos `SELFPLANNING-HAIKU`, `SELFPLANNING-SONNET` e `SELFPLANNING-OPUS`

---

## Prompts do Vibe Coding

### PROMPT 1

Esta seção deve ser executada com base no arquivo @context.md

### PROMPT 2

Quero que o usuário consiga se cadastrar, fazer login e continuar autenticado entre sessões. Depois de autenticado, ele deve conseguir criar, ver, editar e excluir seus próprios quadros e, dentro de cada quadro, criar, renomear, reordenar e excluir listas. Nas listas, o usuário deve conseguir criar, editar, excluir e mover cards entre as listas do quadro, e o sistema deve tratar adequadamente o que acontece com os cards quando uma lista que contém cards é excluída. Quero também que o usuário consiga adicionar checklists nos cards e acompanhar o progresso da tarefa, que o administrador do quadro consiga convidar e gerenciar membros com papéis diferentes e atribuí-los a cards, que o usuário consiga criar etiquetas coloridas e filtrar os cards por elas, comentar nos cards e ver o histórico dos comentários, e, por fim, definir prazos nos cards e identificar quais estão atrasados.

---

## Prompts do SDD (Spec-Driven Development)

### PROMPT 1

Esta seção deve ser executada com base no arquivo @context.md

### PROMPT 2

FASE 1: SPECIFY

INTENÇÃO: Quero que o usuário consiga se cadastrar, fazer login e continuar autenticado entre sessões. Depois de autenticado, ele deve conseguir criar, ver, editar e excluir seus próprios quadros e, dentro de cada quadro, criar, renomear, reordenar e excluir listas. Nas listas, o usuário deve conseguir criar, editar, excluir e mover cards entre as listas do quadro, e o sistema deve tratar adequadamente o que acontece com os cards quando uma lista que contém cards é excluída. Quero também que o usuário consiga adicionar checklists nos cards e acompanhar o progresso da tarefa, que o administrador do quadro consiga convidar e gerenciar membros com papéis diferentes e atribuí-los a cards, que o usuário consiga criar etiquetas coloridas e filtrar os cards por elas, comentar nos cards e ver o histórico dos comentários, e, por fim, definir prazos nos cards e identificar quais estão atrasados.

Produza a especificação funcional desta intenção. A especificação deve responder à pergunta "o que o software deve fazer?", e não "como construir". A especificação deve conter:

1. A descrição do comportamento esperado do sistema, do ponto de vista do usuário
2. Os critérios de aceite no formato Given/When/Then
3. As regras de negócio e restrições, capturadas explicitamente
4. Os casos de borda e as condições de erro, identificados agora e não descobertos durante a implementação

A especificação deve ser:

- focada em comportamento: descreve o que acontece, não como é feito
- testável: cada requisito precisa ser verificável
- não ambígua: leitores diferentes devem chegar à mesma interpretação
- completa o suficiente para cobrir os casos essenciais, sem sobre-especificar

Escreva no nível de detalhe necessário para remover a ambiguidade. Se um requisito puder ser interpretado de mais de uma forma, esclareça. Se houver apenas uma interpretação razoável, não sobre-especifique. Detalhe excessivo restringe a implementação desnecessariamente. Não prescreva detalhes de implementação, tecnologia ou arquitetura nesta fase. Não gere código. Salve a especificação em docs/spec.md

### PROMPT 3

FASE 2: PLAN

Leia @docs/spec.md

Com base na especificação funcional aprovada, produza o plano técnico. Esta fase responde à pergunta "como devemos construir isso?". Onde a especificação declara a intenção, o plano declara as restrições que a implementação deve respeitar. O plano deve cobrir:

1. As tecnologias e frameworks apropriados ao problema
2. A arquitetura de componentes e suas fronteiras
3. Os modelos de dados e schemas
4. As interfaces: APIs, mensagens e contratos
5. Os requisitos não funcionais de desempenho, segurança e escalabilidade

Deixe explícitas as restrições que a implementação deverá obedecer. Não gere código. Salve o plano em docs/plan.md

### PROMPT 4

FASE 3: IMPLEMENT

Leia @docs/spec.md e @docs/plan.md

Com base na especificação e no plano técnico aprovados, implemente os requisitos. Proceda assim:

1. Quebre o plano em tarefas discretas e revisáveis. Cada tarefa deve entregar uma parte funcional e testável. Salve essa lista em docs/tasks.md antes de começar a implementar
2. Implemente as tarefas em incrementos pequenos e validados, e não a especificação inteira de uma só vez
3. Verifique se o código produzido está alinhado à especificação e ao plano
4. Escreva testes unitários que codifiquem os requisitos da especificação como asserções executáveis

Ao final, atualize docs/tasks.md indicando o estado de cada tarefa.

### PROMPT 5

FASE 4: VALIDATE

Leia @docs/spec.md e @docs/plan.md

Verifique se o código implementado atende de fato à especificação. Execute os testes automatizados nos níveis unitário, de integração e de aceite.

---

## Prompts do Self-Planning

### PROMPT 1

Esta seção deve ser executada com base no arquivo @context.md

### PROMPT 2

Intenção: O usuário deve conseguir favoritar e desfavoritar quadros

Plano:

1. Criar um modelo de favorito vinculado ao usuário e ao quadro
2. Criar um endpoint para favoritar um quadro
3. Se o quadro já estiver nos favoritos, não criar um novo registro
4. Criar um endpoint para desfavoritar um quadro
5. Criar um endpoint para listar os quadros favoritos do usuário

Intenção: O usuário deve conseguir anexar arquivos aos cards com limite de tamanho

Plano:

1. Criar um endpoint para enviar um anexo a um card
2. Validar se o usuário tem acesso ao quadro do card
3. Verificar se o tamanho do arquivo está dentro do limite permitido
4. Somar o tamanho do arquivo ao total já anexado no card
5. Salvar o arquivo e criar o registro do anexo vinculado ao card
6. Retornar o anexo criado com o nome, o tamanho e a data de envio

Intenção: O usuário deve conseguir ver o histórico de atividades do quadro filtrado por período

Plano:

1. Criar um endpoint para listar as atividades de um quadro do usuário autenticado
2. Receber o período inicial e final como parâmetros opcionais
3. Se o período for informado, filtrar as atividades por data de criação
4. Ordenar as atividades da mais recente para a mais antiga
5. Retornar a lista com o autor, a ação e a data de cada atividade

Intenção: Quero que o usuário consiga se cadastrar, fazer login e continuar autenticado entre sessões. Depois de autenticado, ele deve conseguir criar, ver, editar e excluir seus próprios quadros e, dentro de cada quadro, criar, renomear, reordenar e excluir listas. Nas listas, o usuário deve conseguir criar, editar, excluir e mover cards entre as listas do quadro, e o sistema deve tratar adequadamente o que acontece com os cards quando uma lista que contém cards é excluída. Quero também que o usuário consiga adicionar checklists nos cards e acompanhar o progresso da tarefa, que o administrador do quadro consiga convidar e gerenciar membros com papéis diferentes e atribuí-los a cards, que o usuário consiga criar etiquetas coloridas e filtrar os cards por elas, comentar nos cards e ver o histórico dos comentários, e, por fim, definir prazos nos cards e identificar quais estão atrasados.

Plano: Salve o plano gerado em plans/plan.md

### PROMPT 3

Plano: @plans/plan.md Gere o código seguindo o plano acima, passo a passo
