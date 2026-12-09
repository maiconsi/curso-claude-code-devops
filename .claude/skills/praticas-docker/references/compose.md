# Docker Compose para desenvolvimento e testes locais

## Estrutura recomendada

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app?sslmode=disable
    depends_on:
      db:
        condition: service_healthy
    networks: [borda, dados]
    healthcheck:
      test: ["CMD", "/app", "healthcheck"]   # exemplo: a aplicação precisa ter um comando de saúde
      interval: 10s
      timeout: 3s
      retries: 3
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - dados-db:/var/lib/postgresql/data
    networks: [dados]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

networks:
  borda: {}
  dados:
    internal: true

volumes:
  dados-db: {}
```

## Decisões e porquês

- **`depends_on` com `service_healthy`:** sem a condição, o Compose só espera o container iniciar, não o serviço ficar pronto. O healthcheck precisa estar no serviço do qual se depende.
- **Rede `internal`:** o banco não fica acessível de fora; só os serviços na mesma rede o alcançam pelo nome (`db`).
- **Volume nomeado:** sobrevive a `down` (sem `-v`) e não depende do caminho da máquina.
- **`${VARIAVEL}`:** lida de um `.env` ao lado do `compose.yaml`. O `.env` fica fora do Git; versione um `.env.example` sem valores reais.
- **Portas:** publique só o que precisa ser acessado da máquina. Serviços internos não precisam de `ports`.

## Perfis

Use `profiles` para serviços opcionais (observabilidade, ferramentas de depuração), ligados com `docker compose --profile observabilidade up`.

## Comandos úteis

```sh
docker compose config          # mostra o arquivo final, com variáveis resolvidas
docker compose ps              # estado e saúde
docker compose logs -f api     # logs de um serviço
docker compose down -v         # remove tudo, inclusive volumes
```
