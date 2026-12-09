# Boas práticas no YAML do GitHub Actions

## Esqueleto de CI

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  testes:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<sha> # v4.x
      - uses: actions/setup-go@<sha> # v5.x
        with:
          go-version-file: go.mod
          cache: true
      - run: go test ./...
```

Substitua `<sha>` pelo SHA do commit da versão escolhida (na página de releases da action).

## Permissions

- O padrão do token pode ser amplo, dependendo da configuração do repositório ou da organização. Declare `permissions` no topo com o mínimo e amplie por job.
- Permissões comuns: `packages: write` para publicar no GHCR, `id-token: write` para OIDC, `pull-requests: write` para comentar em PR.

## OIDC com a AWS

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@<sha> # v4.x
    with:
      role-to-assume: arn:aws:iam::<conta>:role/<papel>
      aws-region: us-east-1
```

Na AWS, a política de confiança do papel restringe `token.actions.githubusercontent.com:sub` ao repositório e ao branch (por exemplo, `repo:org/repo:ref:refs/heads/main`). Sem essa restrição, qualquer repositório poderia assumir o papel.

## Injeção de comandos

Dados do evento (título de PR, nome de branch, corpo de issue) são controlados por quem abre o PR. Nunca interpole direto no `run:`:

```yaml
# Ruim
- run: echo "${{ github.event.pull_request.title }}"

# Bom
- env:
    TITULO: ${{ github.event.pull_request.title }}
  run: echo "$TITULO"
```

## Reuso

- **Workflow reutilizável** (`on: workflow_call`): para jobs inteiros repetidos entre repositórios ou workflows.
- **Action composta**: para sequências de passos repetidas dentro de jobs.
- **Matriz** (`strategy.matrix`): para a mesma tarefa em versões ou sistemas diferentes.

## Publicação de imagens

- Tag imutável pelo SHA do commit (e, se quiser, a versão semântica). `latest` só como apelido, nunca como única tag.
- Varredura de vulnerabilidades antes do push, com regra clara de bloqueio (por exemplo, críticas com correção disponível).
- Build com cache do Buildx (`cache-from` e `cache-to` do tipo `gha`).

## Checklist de revisão

- [ ] `permissions` mínimas declaradas
- [ ] Actions fixadas por SHA
- [ ] `timeout-minutes` em todos os jobs
- [ ] `concurrency` definido
- [ ] Nenhum dado do evento interpolado em `run:`
- [ ] Nenhum `pull_request_target` com checkout do código do PR
- [ ] Nuvem por OIDC, sem chave estática
- [ ] Cache configurado
