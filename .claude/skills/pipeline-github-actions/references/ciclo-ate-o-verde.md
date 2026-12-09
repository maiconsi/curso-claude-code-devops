# Ciclo até o run verde

Cada etapa só começa quando a anterior foi concluída. As ações marcadas com ⚠ exigem confirmação do usuário.

## 1. Preflight

Antes de disparar qualquer coisa, confira o que a pipeline vai precisar:

```sh
gh auth status                              # logado, com acesso ao repositório
gh repo view --json nameWithOwner,defaultBranchRef
gh secret list                              # nomes dos secrets existentes (nunca valores)
gh variable list
git status && git log --oneline -3          # o que será enviado
```

Liste também as dependências externas do workflow e confirme cada uma: registro de imagens (existe? há permissão de push?), papel de OIDC na nuvem (existe? a política de confiança aceita este repositório e branch?), outros repositórios acionados por dispatch (o token tem acesso?), ambientes do GitHub com aprovação obrigatória.

Monte uma tabela "precisa / existe / falta". Só siga quando não faltar nada, ou quando o usuário decidir seguir sabendo o que falta.

## 2. Secrets e variables

Veja `secrets-e-variaveis.md`. ⚠ Criar ou atualizar.

## 3. Disparo em etapas

1. **Pull Request:** ⚠ push do branch e abertura do PR. A pipeline de validação roda sem publicar nada.
2. **Merge:** ⚠ só depois do PR verde.
3. **Main ou dispatch:** a publicação roda no `push` em `main` ou ⚠ com `gh workflow run`.

Pular etapas aumenta o custo do erro: uma falha na etapa 3 já pode ter publicado algo.

## 4. Acompanhamento

```sh
gh run list --limit 5
gh run watch <id> --exit-status
```

## 5. Leitura de falhas

```sh
gh run view <id> --log-failed
```

Identifique o job, o passo e a primeira linha de erro real (não a última, que costuma ser consequência). Procure a causa no `catalogo-de-falhas.md`.

## 6. Correção e nova execução

- Mude uma coisa por vez e explique a hipótese antes.
- Erro de código ou de YAML: nova versão pelo mesmo fluxo (⚠ push).
- Erro transitório (rede, limite de API): ⚠ `gh run rerun <id> --failed`.
- Três tentativas sem progresso: pare, resuma o que foi tentado e peça orientação.

## 7. Verificação de ponta a ponta

Run verde não basta. Confira o que a pipeline entregou:

- **Imagem:** existe no registro com a tag esperada (`docker manifest inspect` ou o console do registro).
- **Deploy:** a versão nova está no ar (`kubectl rollout status`, versão no endpoint de saúde, resposta HTTP).
- **Infraestrutura:** o `plan` seguinte não mostra mudanças pendentes.
- **Artefato:** disponível para download, com o conteúdo certo.

Registre a evidência de cada verificação no relatório final.
