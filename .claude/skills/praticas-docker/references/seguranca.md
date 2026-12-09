# Segurança em imagens e containers

## Na imagem

- **Usuário sem privilégio** com UID numérico no estágio final (`USER 10001` ou o `nonroot` da distroless). UID numérico permite que o orquestrador confira `runAsNonRoot`.
- **Sem segredos em camadas.** `ENV`, `ARG` e arquivos copiados ficam no histórico da imagem. Para segredos de build:

  ```dockerfile
  RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
  ```

  e `docker build --secret id=npmrc,src=$HOME/.npmrc .`
- **Superfície mínima:** só o que a aplicação usa. Menos pacotes, menos vulnerabilidades para corrigir.
- **Varredura de vulnerabilidades** com Trivy ou Grype antes de publicar:

  ```sh
  trivy image --severity HIGH,CRITICAL --ignore-unfixed <imagem>
  ```

  Ao triar o resultado, verifique se o pacote vulnerável é de fato usado pela aplicação antes de classificar como falso positivo, e registre o motivo.

## Na execução

- Sistema de arquivos somente leitura quando possível (`read_only: true` no Compose), com `tmpfs` para o que precisa de escrita.
- Remover capacidades do kernel (`cap_drop: [ALL]`) e adicionar só as necessárias.
- Não montar o socket do Docker (`/var/run/docker.sock`) em containers de aplicação: equivale a dar root na máquina.
- Não usar `privileged: true` sem motivo declarado e revisado.
- Limites de memória e CPU para que um container com problema não derrube os outros.

## Checklist de revisão

- [ ] `USER` não root no estágio final
- [ ] Nenhum segredo em `ENV`, `ARG`, `COPY` ou histórico
- [ ] `.dockerignore` exclui `.env*`, `.git` e chaves
- [ ] Base fixada por versão e de origem confiável
- [ ] Varredura sem vulnerabilidade crítica corrigível
- [ ] Sem `privileged` nem socket do Docker montado
