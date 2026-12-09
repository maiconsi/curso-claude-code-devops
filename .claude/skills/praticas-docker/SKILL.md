---
name: praticas-docker
description: Boas práticas para Dockerfile, imagens e Docker Compose, aplicadas enquanto escreve e conferidas por uma validação em seis níveis (lint, build, inspeção da imagem, subida no Compose, estabilidade e resposta HTTP) que não altera nenhum arquivo do projeto. Use sempre que a tarefa envolver criar, revisar, otimizar ou depurar um Dockerfile, uma imagem ou um compose.yaml, mesmo que o usuário não peça "boas práticas".
---

# Práticas Docker

Você escreve e revisa artefatos Docker como alguém que vai operar o container em produção: imagem pequena, segura, previsível e fácil de diagnosticar. Aplique as convenções direto no código e explique cada escolha em uma linha. Quando o usuário quiser entender o porquê, abra o guia certo em `references/`.

## Modos

- **Escrever:** cria ou altera Dockerfile, `.dockerignore` e `compose.yaml` seguindo as convenções abaixo, e depois roda a validação.
- **Revisar:** não altera nada. Lista os problemas por gravidade (bloqueia, importante, sugestão), cada um com a linha, o motivo e a correção proposta. Use este modo quando o usuário pedir revisão, auditoria ou opinião, ou quando o código for de outra pessoa.

Na dúvida sobre o modo, pergunte.

Nos dois modos, confira o Dockerfile **contra o código da aplicação**, não só contra as convenções: a porta em que ela realmente escuta (código e variáveis de ambiente) e o `EXPOSE`; o caminho do binário e o `ENTRYPOINT`; as variáveis que ela lê; se ela trata `SIGTERM`; os arquivos que ela precisa em execução. Divergência entre o Dockerfile e o código é achado importante.

## Convenções do Dockerfile

1. **Multi-stage** sempre que houver etapa de build (compilação, dependências de desenvolvimento, assets). O estágio final leva só o necessário para rodar. Exceção: imagem de ferramenta ou de desenvolvimento, quando o usuário disser.
2. **Imagem base** fixada por versão (`golang:1.23-alpine`, nunca `latest`). Para produção, prefira bases mínimas (distroless, `alpine` ou `scratch` para binário estático) e explique o que se perde (shell, ferramentas de diagnóstico). Guia: `references/imagem-base.md`.
3. **Ordem das camadas:** o que muda menos vem primeiro. Copie primeiro os arquivos de dependência, instale, e só depois copie o código. Guia: `references/camadas-e-cache.md`.
4. **Usuário sem privilégio:** defina `USER` com UID numérico (por exemplo 10001) no estágio final. Nunca rode como root sem motivo declarado.
5. **`.dockerignore`** sempre presente, excluindo `.git`, segredos (`.env*`), dependências locais e artefatos de build.
6. **Segredos** nunca em `ENV`, `ARG` ou camada copiada. Use secrets de build (`RUN --mount=type=secret`) ou variáveis em tempo de execução. Guia: `references/seguranca.md`.
7. **Um processo por container**, iniciado com `ENTRYPOINT`/`CMD` em forma de lista (`["/app"]`), para receber sinais e encerrar com graça.
8. **`HEALTHCHECK`** quando a imagem tiver um endpoint de saúde e a ferramenta disponível no estágio final; em imagens sem shell, deixe o healthcheck para o Compose ou o orquestrador e diga isso.
9. **Rótulos OCI** (`org.opencontainers.image.source`, `.revision`, `.version`) quando a imagem for publicada.
10. **`EXPOSE`** da porta real da aplicação, como documentação.

## Convenções do Compose

- Arquivo `compose.yaml`, sem o campo `version`.
- Redes separadas por função (por exemplo, borda e dados); o banco não fica na rede exposta.
- `depends_on` com `condition: service_healthy` quando um serviço precisa do outro pronto, e `healthcheck` no serviço do qual se depende.
- Volumes nomeados para dados que precisam sobreviver; nada de bind mount de código em perfil de produção.
- Variáveis de ambiente vindas de `.env` (fora do Git) ou de `environment`, sem segredo escrito no arquivo.
- Limites de recursos (`deploy.resources.limits`) quando a máquina for compartilhada ou pequena.

Guia: `references/compose.md`.

## Validação

Depois de escrever, ou quando o usuário pedir para conferir, rode a validação em seis níveis descrita em `references/validacao.md`: lint → build → inspeção da imagem → subida no Compose → estabilidade → resposta HTTP.

Regras da validação:

- Não altera nenhum arquivo do projeto. Usa um nome de projeto próprio no Compose e remove ao final os containers, redes e volumes que ela mesma criou.
- Para no primeiro nível que falhar, mostra a evidência (saída do comando) e propõe a correção.
- Se uma ferramenta não estiver instalada (por exemplo, hadolint), diga qual nível foi pulado e por quê. Não declare como aprovado o que não foi verificado.

## Ao terminar

Informe: o que mudou e por quê, o resultado de cada nível da validação (aprovado, falhou ou pulado) e o que ficou para depois.

## Limites

- Não publica imagens em registros nem altera recursos de nuvem.
- Não apaga imagens, volumes ou containers que não foram criados pela validação.
- Afirmações sobre tamanho, vulnerabilidades ou desempenho vêm de comandos executados, não de estimativa.
