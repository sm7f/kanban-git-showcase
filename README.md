# Kanban Git Showcase

Modelo público do meu fluxo de trabalho para transformar escopo local em issues, cards de kanban e registro técnico no GitHub.

<img width="960" src="./docs/images/kanban-flow.svg" alt="Fluxo do kanban com cards locais, issue, board e conclusão" />
<img width="960" src="./docs/images/issue-lifecycle.svg" alt="Ciclo de vida do card do backlog até done" />

---

## O que este repositório mostra

Este repositório apresenta a forma como eu organizo demandas técnicas antes e depois da publicação no GitHub.

O objetivo do fluxo é:

- estruturar o problema antes de abrir uma issue
- escolher o tipo correto de card
- registrar contexto, escopo, risco e critério de pronto
- publicar no GitHub já com labels e projeto
- concluir a entrega com rastreabilidade

---

## Estrutura do processo

```txt
escopo/
  README.md
  COMANDOS-TERMINAL.md
  modelo-card-bug.md
  modelo-card-melhoria.md
  modelo-card-requisito.md
  modelo-card-qa-ctfl.md
  modelo-card-spike.md
  requisitos/
    card-em-edicao.md
```

No fluxo real, o card nasce primeiro no ambiente local. Depois disso ele é enviado para o GitHub como issue e segue o board.

---

## Tipos de card

### Bug

Usado quando existe falha reproduzível, impacto claro e necessidade de correção.

### Melhoria

Usado para ajustes de fluxo, refinamentos de produto e evolução funcional.

### Requisito

Usado para módulo futuro, nova capacidade ou escopo ainda não implementado.

### QA / CTFL

Usado para planejar abordagem de teste, riscos, cenários, base de teste e critério de aprovação.

### Spike

Usado para investigação técnica antes da implementação.

---

## Fluxo prático

### 1. Criar o card local

O card nasce com um template padronizado.

```bash
./escopo.sh templates
./escopo.sh novo relatorios melhoria
./escopo.sh novo login-quebrado bug
./escopo.sh novo regressao-financeiro qa-ctfl
```

### 2. Preencher o contexto

Antes da issue existir, eu registro:

- objetivo
- problema atual
- comportamento esperado
- riscos
- escopo
- critério de pronto

### 3. Publicar como issue

Quando o card está pronto, ele é enviado para o GitHub.

```bash
./escopo.sh enviar escopo/requisitos/relatorios.md
```

O arquivo já carrega metadados como:

- `TITLE`
- `REPO`
- `LABELS`
- `PROJECT`
- `STATUS`

Depois do envio, o próprio card local recebe:

- `ISSUE_NUMBER`
- `ISSUE_URL`

### 4. Acompanhar no kanban

No board, a issue segue o fluxo normal de priorização, execução, validação e conclusão.

Colunas típicas:

- Backlog
- Agora
- Em andamento
- Em validação
- Done

### 5. Fechar com registro

Quando a entrega termina:

```bash
./escopo.sh concluir escopo/requisitos/relatorios.md
```

Esse passo mantém rastreabilidade entre o card local, a issue e a conclusão técnica.

---

## Por que eu uso esse modelo

Esse processo me ajuda a:

- evitar abrir issue vaga
- separar bug, melhoria, requisito, QA e spike
- documentar melhor decisões e critérios
- manter contexto técnico antes da implementação
- usar GitHub Projects com mais consistência
- transformar execução em histórico reutilizável

---

## Exemplos incluídos

Este showcase inclui exemplos sanitizados em:

- [`docs/examples/exemplo-card-bug.md`](./docs/examples/exemplo-card-bug.md)
- [`docs/examples/exemplo-card-melhoria.md`](./docs/examples/exemplo-card-melhoria.md)
- [`docs/examples/exemplo-card-qa-ctfl.md`](./docs/examples/exemplo-card-qa-ctfl.md)
- [`docs/examples/exemplo-card-spike.md`](./docs/examples/exemplo-card-spike.md)

Também há versões públicas dos templates em:

- [`docs/templates/modelo-card-bug.md`](./docs/templates/modelo-card-bug.md)
- [`docs/templates/modelo-card-melhoria.md`](./docs/templates/modelo-card-melhoria.md)
- [`docs/templates/modelo-card-requisito.md`](./docs/templates/modelo-card-requisito.md)
- [`docs/templates/modelo-card-qa-ctfl.md`](./docs/templates/modelo-card-qa-ctfl.md)
- [`docs/templates/modelo-card-spike.md`](./docs/templates/modelo-card-spike.md)

---

## Resumo

Este repositório não é um projeto de produto. Ele é uma vitrine do meu processo técnico para:

- criar cards localmente
- organizar trabalho em kanban
- publicar com contexto no GitHub
- registrar conclusão com rastreabilidade

Desenvolvido por **Herberth Amorim**  
GitHub: [sm7f](https://github.com/sm7f)
