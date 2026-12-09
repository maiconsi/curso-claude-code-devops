# Validação em seis níveis

Rode na ordem e pare no primeiro que falhar. Substitua `<imagem>`, `<servico>` e `<porta>` pelos valores do projeto. Use um nome de projeto exclusivo para o Compose, para não tocar no ambiente do usuário:

```sh
P=validacao-$(date +%s)
```

## 1. Lint

```sh
hadolint Dockerfile
```

Aprovado: nenhum erro. Avisos são listados com a linha e a decisão (corrigir ou justificar). Sem hadolint instalado, marque como pulado; se houver Docker, `docker run --rm -i hadolint/hadolint < Dockerfile` é uma alternativa.

## 2. Build

```sh
docker build -t <imagem>:validacao .
```

Aprovado: build concluído. Rode duas vezes seguidas: na segunda, as camadas de dependência devem vir do cache (`CACHED`). Se não vierem, a ordem das camadas está errada.

## 3. Inspeção da imagem

```sh
docker image inspect <imagem>:validacao --format '{{.Size}} {{.Config.User}} {{json .Config.ExposedPorts}}'
docker history <imagem>:validacao
```

Confira:

- usuário diferente de vazio, `root` e `0`;
- tamanho compatível com a base escolhida (informe o número, não "pequena");
- nenhuma camada com segredo, `.git` ou dependências de build no estágio final;
- porta exposta igual à da aplicação.

## 4. Subida no Compose

```sh
docker compose -p "$P" up -d --build
docker compose -p "$P" ps
```

Aprovado: todos os serviços em `running` (e `healthy`, se tiverem healthcheck). Se o `compose.yaml` publicar portas que já estão em uso na máquina, avise e pule este nível em vez de editar o arquivo.

## 5. Estabilidade

Espere de 30 a 60 segundos e confira de novo:

```sh
docker compose -p "$P" ps
docker inspect --format '{{.RestartCount}}' $(docker compose -p "$P" ps -q <servico>)
docker compose -p "$P" logs --tail=50 <servico>
```

Aprovado: nenhum reinício e nenhum erro recorrente no log.

## 6. Resposta HTTP

```sh
curl -fsS -o /dev/null -w '%{http_code} %{time_total}s\n' http://localhost:<porta>/<rota-de-saude>
```

Aprovado: código 2xx. Se a aplicação não for HTTP, use o teste equivalente (conexão TCP, comando de saúde) e diga qual foi.

## Limpeza

Sempre, inclusive quando um nível falhar:

```sh
docker compose -p "$P" down -v --remove-orphans
docker image rm <imagem>:validacao
```

## Relatório

| Nível | Resultado | Evidência |
|---|---|---|
| 1. Lint | aprovado / falhou / pulado | resumo da saída |
| ... | | |
