TITLE: QA: validar fluxo de confirmação por e-mail após cadastro
REPO: owner/projeto-exemplo
LABELS: agora
PROJECT: Kanban Exemplo
STATUS: backlog
ISSUE_NUMBER: 24
ISSUE_URL: https://github.com/owner/projeto-exemplo/issues/24
CLOSE_COMMENT: Cobertura de QA registrada e validada no projeto.

## Objetivo

Definir e executar a abordagem de QA para o fluxo de confirmação por e-mail.

## Base de teste
- cadastro
- envio de confirmação
- login bloqueado sem confirmação

## Riscos principais
- usuário ficar sem orientação
- token inválido não ter tratamento claro
- regressão entre frontend e backend

## Nível de teste
- componente
- integração
- end-to-end

## Técnicas CTFL
- particionamento de equivalência
- análise de valor limite
- transição de estados
- teste exploratório orientado a risco

## Cenários prioritários
1. Cadastro concluído com mensagem clara de próximo passo.
2. Link válido confirma a conta.
3. Token inválido mostra erro útil.

## Critério de pronto
- cenários críticos executados
- falhas registradas com evidência
