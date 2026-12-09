# Escolhendo a imagem base

| Base | Quando usar | O que se perde |
|---|---|---|
| `scratch` | Binário estático (Go com `CGO_ENABLED=0`, Rust com musl) | Tudo: sem shell, sem certificados de CA, sem fuso horário. Copie `ca-certificates` e `zoneinfo` se a aplicação precisar |
| Distroless (`gcr.io/distroless/...`) | Produção, quando a linguagem tem uma variante (static, base, cc, java, nodejs, python) | Shell e gerenciador de pacotes; depuração com `kubectl debug` ou uma variante `:debug` |
| `alpine` | Imagem pequena que ainda precisa de shell ou de pacotes | Usa musl em vez de glibc: algumas bibliotecas nativas se comportam diferente |
| `*-slim` (Debian) | Dependências nativas que exigem glibc | Fica maior que alpine e distroless |
| Imagem completa (`python:3.12`, `node:22`) | Estágio de build ou ambiente de desenvolvimento | Tamanho e superfície de ataque no estágio final |

## Regras

- Fixe a versão (`node:22.11-alpine3.20`). Para reprodutibilidade total, fixe também o digest (`@sha256:...`) e atualize com uma ferramenta (Dependabot, Renovate).
- Use a mesma família de base no build e no final quando houver bibliotecas nativas, para não quebrar por diferença entre musl e glibc.
- Prefira imagens oficiais ou de fornecedores conhecidos. Confira de onde a imagem vem antes de adotar.
- Ao trocar de base, rode a validação completa: o problema costuma aparecer em execução, não no build.

## Perguntas para decidir

1. O artefato final é um binário estático? Então `scratch` ou distroless static.
2. Precisa de shell em produção para diagnóstico? Prefira não precisar; se precisar, alpine ou slim.
3. Há dependências nativas com glibc? Slim ou distroless base/cc.
