# Secrets e variables sem vazar valores

## Secret ou variable?

| Dado | Onde |
|---|---|
| Senha, token, chave privada | Secret (`secrets.*`) |
| Região, nome do registro, ARN de papel OIDC, URL pública | Variable (`vars.*`) |

ARN de papel não é segredo: deixá-lo como variable facilita a revisão.

## A partir de um `.env`

O usuário pode manter os valores num `.env` local (fora do Git). Para criar os secrets sem que o valor apareça na conversa, no histórico do shell ou nos argumentos do processo:

```sh
gh secret set -f .env            # cria um secret por linha CHAVE=valor
gh variable set -f .env.vars     # o mesmo para variables
```

Ou um por vez, lendo o valor da entrada padrão:

```sh
gh secret set NOME_DO_SECRET < arquivo-com-o-valor
```

Regras:

- ⚠ Confirme com o usuário a lista de **nomes** antes de criar.
- Nunca leia o `.env` em voz alta: para conferir, liste só as chaves (`cut -d= -f1 .env`).
- Nunca use `gh secret set NOME --body "<valor>"` com o valor escrito na linha.
- Confirme que `.env` está no `.gitignore` antes de qualquer commit.
- Depois de criar, confira só os nomes: `gh secret list`.

## Escopos

- **Repositório:** o padrão.
- **Ambiente (environment):** quando o deploy de produção precisa de aprovação ou de valores diferentes. O job declara `environment: producao`.
- **Organização:** para valores compartilhados entre repositórios, com acesso restrito aos repositórios que precisam.

## No workflow

- Secrets não ficam disponíveis em PRs de forks: a validação de PR não deve depender deles.
- O GitHub mascara secrets no log, mas não valores derivados (um secret em base64, por exemplo). Não transforme nem imprima secrets.
- Passe secrets para scripts por `env:`, nunca como argumento de linha de comando.
