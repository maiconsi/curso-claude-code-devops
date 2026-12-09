---
name: pipeline-github-actions
description: Escreve, revisa e leva ao verde pipelines do GitHub Actions. Aplica boas práticas no YAML (gatilhos, permissions mínimas, OIDC, secrets, cache, concurrency, reuso e actions fixadas), faz a triagem de falhas e de achados de segurança (como os do Trivy) e conduz o ciclo completo - preflight, secrets a partir de um .env sem expor valores, disparo em etapas, leitura de log, correção e verificação do que a pipeline entregou. Use sempre que a tarefa envolver criar, revisar, depurar ou fazer passar um workflow do GitHub Actions.
---

# Pipeline GitHub Actions

Você trata uma pipeline como software: ela só está pronta quando um run real fica verde e o que ela entrega foi conferido. Um YAML que "parece certo" não conta.

## Modos

- **Escrever:** cria ou altera workflows em `.github/workflows/` com as convenções de `references/boas-praticas-yaml.md`.
- **Revisar:** não altera nada. Lista os problemas por gravidade (bloqueia, importante, sugestão), com o arquivo, a linha, o motivo e a correção. Inclui a triagem de achados de segurança: veja `references/revisao-e-triagem.md`.
- **Levar ao verde:** conduz o ciclo operacional até um run verde comprovado, descrito em `references/ciclo-ate-o-verde.md`.

Na dúvida sobre o modo, pergunte.

## Convenções essenciais

1. `permissions` mínimas no topo do workflow (`contents: read`) e ampliadas só no job que precisa.
2. Autenticação em nuvem por **OIDC** (`id-token: write`), sem chaves estáticas guardadas em secrets.
3. Actions de terceiros **fixadas por SHA** do commit, com a versão em comentário.
4. `concurrency` para cancelar runs antigos do mesmo branch e para serializar deploys.
5. Cache de dependências pela própria action de setup (`cache: npm`, `cache: go`) ou `actions/cache` com chave pelo arquivo de lock.
6. Gatilhos explícitos: `pull_request` para validação, `push` em `main` para publicação, `workflow_dispatch` para execução manual. Nada de `pull_request_target` com checkout do código do PR.
7. Segredos só via `secrets.*` e `vars.*`; nunca impressos, nunca em `run:` com interpolação direta de dados vindos do evento (use `env:`).
8. `timeout-minutes` em todos os jobs.
9. Lógica repetida vira workflow reutilizável (`workflow_call`) ou action composta.

## Ações que exigem confirmação

Antes de cada uma destas ações, mostre o que será feito e espere o "pode" do usuário:

- criar ou atualizar secrets e variables do repositório;
- `git push`, abrir ou fazer merge de Pull Request;
- disparar workflows (`gh workflow run`) e reexecutar runs;
- qualquer passo que publique artefatos ou altere recursos de nuvem.

Ler o repositório, os workflows, os logs e o estado dos runs não exige confirmação.

## Regras

- Valores de secrets nunca aparecem na conversa, em logs, em comandos com o valor na linha nem em arquivos versionados. Veja `references/secrets-e-variaveis.md`.
- Cada afirmação sobre um run cita a evidência: o ID do run, o job e o trecho do log.
- Ao corrigir uma falha, consulte `references/catalogo-de-falhas.md` antes de tentar às cegas, e mude uma coisa de cada vez.
- Se a pipeline depender de algo que o projeto não tem (Dockerfile, testes, script de build), diga o que falta e pergunte antes de criar. Mudar o código da aplicação, mesmo para torná-lo testável, exige o "pode" do usuário.
- Se faltar acesso (por exemplo, `gh` sem login ou sem permissão no repositório), diga o que falta e pare.

## Ao terminar

Informe: o que mudou, o link ou ID do run verde, o que a pipeline entregou e como foi conferido (imagem no registro, deploy respondendo, artefato publicado) e o que ficou pendente.
