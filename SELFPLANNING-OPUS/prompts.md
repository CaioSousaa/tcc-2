### PROMPT 1

Esta seção deve ser executada com base no arquivo @context.md

---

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

---

### PROMPT 3

Plano: @plans/plan.md Gere o código seguindo o plano acima, passo a passo
