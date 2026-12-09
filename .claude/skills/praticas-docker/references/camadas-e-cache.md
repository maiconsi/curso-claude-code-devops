# Camadas, cache e multi-stage

## Por que a ordem das instruções importa

Cada instrução do Dockerfile gera uma camada. O Docker reaproveita uma camada do cache enquanto nada antes dela mudou. Quando uma instrução muda, ela e todas as seguintes são refeitas.

Por isso, o que muda raramente vem primeiro:

```dockerfile
# Ruim: qualquer mudança no código reinstala todas as dependências
COPY . .
RUN go mod download

# Bom: as dependências só são baixadas de novo quando go.mod ou go.sum mudam
COPY go.mod go.sum ./
RUN go mod download
COPY . .
```

O mesmo vale para `package.json` e `package-lock.json`, `requirements.txt`, `pom.xml`, `Gemfile.lock` e equivalentes.

## Multi-stage em uma frase

O estágio de build tem compilador, dependências de desenvolvimento e cache; o estágio final recebe só o resultado com `COPY --from=build`. O que não foi copiado não existe na imagem final, nem como camada escondida.

```dockerfile
FROM golang:1.23-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER 65532:65532
ENTRYPOINT ["/app"]
```

## Armadilhas comuns

- **Apagar arquivos numa camada posterior não reduz a imagem:** o arquivo continua na camada anterior. Instale e limpe na mesma instrução `RUN`, ou use multi-stage.
- **`apt-get update` sozinho numa camada:** o cache fica velho. Junte com o `install` e limpe as listas no mesmo `RUN`.
- **`COPY . .` sem `.dockerignore`:** leva `.git`, `.env` e `node_modules` para o contexto e para a imagem.
- **Cache de dependências no build:** `RUN --mount=type=cache,target=...` acelera builds repetidos sem guardar o cache na imagem.

## Como medir

```sh
docker history --no-trunc <imagem>
docker image inspect <imagem> --format '{{.Size}}'
```

Compare antes e depois de cada mudança. Informe números, não impressões.
