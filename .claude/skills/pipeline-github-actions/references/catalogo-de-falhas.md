# Catálogo de falhas comuns

Procure pelo sintoma. Cada linha traz a causa provável e como confirmar antes de corrigir.

| Sintoma no log | Causa provável | Como confirmar |
|---|---|---|
| `Resource not accessible by integration` | `permissions` insuficientes para o token | Veja o bloco `permissions` do workflow e do job |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Política de confiança do papel não aceita este repositório ou branch, ou falta `id-token: write` | Compare o `sub` esperado na política com `repo:<org>/<repo>:ref:refs/heads/<branch>` |
| `Could not load credentials from any providers` | Passo de credenciais da nuvem ausente ou em outro job | Credenciais valem só no job onde foram configuradas |
| `denied: requested access to the resource is denied` (push de imagem) | Sem login no registro, nome do repositório errado ou sem permissão de escrita | Confira o nome completo da imagem e o passo de login |
| `unauthorized` no GHCR | Falta `packages: write` ou o pacote pertence a outro dono | Veja `permissions` e as configurações do pacote |
| Secret vazio no job | Nome diferente, escopo de ambiente não declarado ou PR vindo de fork | `gh secret list`, o campo `environment` do job e a origem do PR |
| `No space left on device` | Runner sem espaço (imagens grandes, cache) | Limpe camadas no Dockerfile ou libere espaço no início do job |
| Job preso em `Waiting` | Ambiente com aprovação obrigatória ou runner indisponível | Veja a aba do run e as regras do environment |
| Workflow não dispara | Gatilho não casa (branch, `paths`), arquivo fora de `.github/workflows/` ou YAML inválido | `gh workflow list`, filtros do `on:` e validação do YAML |
| `workflow_dispatch` sem botão | Workflow não está no branch padrão | O arquivo precisa existir no branch padrão |
| Dispatch para outro repositório falha | Token padrão não acessa outros repositórios | Use um token com escopo no repositório alvo, guardado como secret |
| Teste passa local e falha no CI | Diferença de versão, fuso horário, variável de ambiente ou ordem de execução | Compare versões do setup e variáveis do job |
| Cache nunca é usado | Chave muda a cada run ou caminho errado | Veja a chave calculada no log do passo de cache |
| `terraform` com lock preso | Run anterior cancelado no meio do `apply` | Veja o lock no backend; destravar exige confirmação |

## Método

1. Ache a primeira linha de erro real do passo que falhou.
2. Formule uma hipótese e diga qual evidência a confirma.
3. Corrija uma coisa só e rode de novo pela etapa certa do ciclo.
4. Se a falha for nova, descreva o sintoma, a causa e a correção no relatório: é candidata a entrar neste catálogo.
