TITLE: Bug: exportação CSV não respeita filtro por período
REPO: owner/projeto-exemplo
LABELS: bug,agora
PROJECT: Kanban Exemplo
STATUS: backlog
ISSUE_NUMBER: 12
ISSUE_URL: https://github.com/owner/projeto-exemplo/issues/12
CLOSE_COMMENT: Corrigido e validado no projeto.

## Sintoma

Ao exportar o relatório, o arquivo ignora o filtro aplicado na interface.

## Comportamento esperado

O CSV deve conter apenas os registros visíveis dentro do período selecionado.

## Como reproduzir
1. Abrir a tela de relatórios.
2. Filtrar por um intervalo curto.
3. Exportar CSV.

## Impacto
- dados inconsistentes para análise
- retrabalho operacional

## Critério de pronto
- exportação respeita período ativo
- cenário coberto por teste
