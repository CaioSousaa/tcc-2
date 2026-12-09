# Estudo Comparativo de Metodologias de Desenvolvimento Assistidas por IA

Repositório do Trabalho de Conclusão de Curso de Caio Sousa da Rocha (Sistemas de Informação, UFC Campus Quixadá, 2026), com orientação do Prof. Dr. Regis Pires Magalhães.

O trabalho compara três metodologias de desenvolvimento assistido por IA (Vibe Coding, Spec-Driven Development e Self-Planning) usando três modelos da família Claude (Haiku 4.5, Sonnet 5.5 e Opus 5.5). A mesma aplicação web full-stack, um gerenciador de tarefas no estilo Kanban com dez requisitos funcionais, foi implementada nove vezes com o Claude Code, uma vez para cada combinação de metodologia e modelo. Todas as execuções partiram do mesmo projeto inicial, do mesmo arquivo de contexto e do mesmo protótipo de interface.

Este repositório guarda os insumos comuns do experimento e o que cada uma das nove execuções produziu. O que há em cada pasta e arquivo está descrito abaixo.

## Arquivos da raiz

| Arquivo | Conteúdo |
|---|---|
| [`prompts.md`](prompts.md) | **Comece por aqui.** Todos os prompts usados nas nove execuções, separados por metodologia e na ordem em que foram enviados. A mesma sequência foi aplicada aos três modelos. |
| [`context.md`](context.md) | Arquivo de contexto comum a todas as execuções: regras da sessão, stack, banco de dados, referência ao protótipo e limites do que o agente podia fazer. |
| [`RF.md`](RF.md) | Os dez requisitos funcionais (RF01 a RF10) da aplicação Kanban. |
| [`protoripo.pen`](protoripo.pen) | Protótipo de referência da interface, feito no Pencil. Tem 4 páginas e 6 modais. |
| [`prototipo/`](prototipo/) | As dez telas do protótipo exportadas em PNG (1920 × 980), uma imagem por página ou modal. |

## Protótipo de referência

O protótipo em `protoripo.pen` foi a referência visual das nove execuções. As imagens abaixo estão na pasta [`prototipo/`](prototipo/).

### Páginas

| Login | Criar conta |
|---|---|
| ![Tela de login](prototipo/01-tela-login.png) | ![Criar conta](prototipo/02-criar-conta.png) |
| **Meus quadros** | **Quadro** |
| ![Meus quadros](prototipo/03-meus-quadros.png) | ![Quadro](prototipo/04-quadro.png) |

### Modais

| Novo quadro | Criar nova lista |
|---|---|
| ![Modal de novo quadro](prototipo/05-modal-novo-quadro.png) | ![Modal de criar nova lista](prototipo/06-modal-criar-lista.png) |
| **Excluir lista** | **Detalhe do card** |
| ![Modal de excluir lista](prototipo/07-modal-excluir-lista.png) | ![Modal de detalhe do card](prototipo/08-modal-detalhe-card.png) |
| **Etiquetas** | **Membros** |
| ![Modal de etiquetas](prototipo/09-modal-etiquetas.png) | ![Modal de membros](prototipo/10-modal-membros.png) |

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
