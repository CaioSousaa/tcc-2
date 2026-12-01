# Estudo Comparativo de Metodologias de Desenvolvimento Assistidas por IA

Repositório do Trabalho de Conclusão de Curso de Caio Sousa da Rocha (Sistemas de Informação, UFC Campus Quixadá, 2026), com orientação do Prof. Dr. Regis Pires Magalhães.

O trabalho compara três metodologias de desenvolvimento assistido por IA (Vibe Coding, Spec-Driven Development e Self-Planning) usando três modelos da família Claude (Haiku 4.5, Sonnet 5.5 e Opus 5.5). A mesma aplicação web full-stack, um gerenciador de tarefas no estilo Kanban com dez requisitos funcionais, foi implementada nove vezes com o Claude Code, uma vez para cada combinação de metodologia e modelo. Todas as execuções partiram do mesmo projeto inicial, do mesmo arquivo de contexto e do mesmo protótipo de interface.

Este repositório guarda todo o material do experimento. O que há em cada pasta e arquivo está descrito abaixo.

## Arquivos da raiz

| Arquivo | Conteúdo |
|---|---|
| [`prompts.md`](prompts.md) | **Comece por aqui.** Todos os prompts usados nas nove execuções, separados por metodologia e na ordem em que foram enviados. A mesma sequência foi aplicada aos três modelos. |
| [`context.md`](context.md) | Arquivo de contexto comum a todas as execuções: regras da sessão, stack, banco de dados, referência ao protótipo e limites do que o agente podia fazer. |
| [`RF.md`](RF.md) | Os dez requisitos funcionais (RF01 a RF10) da aplicação Kanban. |
| [`protoripo.pen`](protoripo.pen) | Protótipo de referência da interface, feito no Pencil. Tem 4 páginas e 6 modais. |
| [`coleta.md`](coleta.md) | Registro da coleta de dados: grade de execuções, critérios de avaliação e, para cada execução, a auditoria funcional por requisito, a complexidade ciclomática e as notas de fidelidade por tela. Termina com o quadro-resumo consolidado. |

## Pastas das execuções

Cada pasta é uma execução, nomeada como `METODOLOGIA-MODELO`:

| | Claude Haiku 4.5 | Claude Sonnet 5.5 | Claude Opus 5.5 |
|---|---|---|---|
| **Vibe Coding** | `VIBECODE-HAIKU` | `VIBECODE-SONNET` | `VIBECODE-OPUS` |
| **SDD** | `SDD-HAIKU` | `SDD-SONNET` | `SDD-OPUS` |
| **Self-Planning** | `SELFPLANNING-HAIKU` | `SELFPLANNING-SONNET` | `SELFPLANNING-OPUS` |

Todas têm a mesma estrutura básica:

- `prompts.md`: os prompts enviados naquela execução.
- `back-end/`: API em Node.js com TypeScript, Express e TypeORM, usando PostgreSQL. O banco sobe pelo `docker-compose.yml` e as variáveis ficam no `.env`.
- `front-end/`: aplicação Next.js com TypeScript.

Cada metodologia também deixa seus próprios artefatos intermediários:

- **Vibe Coding** (`VIBECODE-*`): nenhum artefato além do código. O agente recebe o contexto e uma descrição em linguagem natural do que deve ser construído.
- **SDD** (`SDD-*`): a pasta `docs/` guarda `spec.md` (especificação), `plan.md` (plano técnico) e `tasks.md` (lista de tarefas), gerados nessa ordem antes da implementação.
- **Self-Planning** (`SELFPLANNING-*`): a pasta `plans/` guarda os planos que o próprio modelo escreveu antes de implementar.

## `avaliacao-externa/`

Dados da avaliação em que três pessoas que não participaram do trabalho deram notas à fidelidade das telas de cada execução ao protótipo. Tem as respostas dos avaliadores, a chave que liga cada código de tela à sua execução, as imagens mostradas no formulário e o script `analise.py`, que recalcula a concordância entre avaliadores e as tabelas. O [`README`](avaliacao-externa/README.md) da pasta explica o procedimento e como reproduzir a análise.

## Como rodar uma execução

Dentro da pasta de uma execução:

```bash
# back-end
cd back-end
docker compose up -d   # sobe o PostgreSQL
npm install
npm run dev

# front-end (em outro terminal)
cd front-end
npm install
npm run dev
```

Os scripts disponíveis podem variar um pouco entre execuções, porque cada agente montou o próprio projeto. Confira o `package.json` de cada pasta.
