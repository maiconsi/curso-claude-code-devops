# Revisão e triagem de achados

## Revisão de workflow

Use o checklist de `boas-praticas-yaml.md` e classifique cada achado:

- **Bloqueia:** risco de segurança ou pipeline que não cumpre o objetivo (segredo exposto, OIDC sem restrição de `sub`, `pull_request_target` com checkout do PR, publicação sem testes).
- **Importante:** custo, lentidão ou fragilidade (sem cache, sem timeout, actions por tag móvel, sem concurrency).
- **Sugestão:** legibilidade e reuso.

Para cada achado: arquivo e linha, o que está errado, por que importa e a correção proposta em YAML.

## Triagem de vulnerabilidades (Trivy, Grype)

O scanner lista vulnerabilidades de pacotes; nem todas afetam a aplicação. Para cada achado crítico ou alto:

1. **O pacote está na imagem final?** Achados de estágios de build não importam se o pacote não foi copiado.
2. **A aplicação usa o código vulnerável?** Procure o import, a função ou o recurso citado no aviso. Uma biblioteca presente mas não chamada naquele caminho tem risco menor.
3. **Existe correção?** Versão corrigida disponível, atualização da base ou troca de dependência.
4. **Decisão:** corrigir agora; aceitar com justificativa e data de revisão (`.trivyignore` com comentário); ou falso positivo, com a evidência.

Regras:

- Nunca classifique como falso positivo sem a evidência do passo 2.
- Toda exceção no `.trivyignore` tem motivo, responsável e data de revisão em comentário.
- A regra de bloqueio da pipeline (por exemplo, críticas com correção disponível) fica no workflow, não em decisões caso a caso.

Formato do relatório de triagem:

| CVE | Pacote | Severidade | Na imagem final? | Usado? (evidência) | Correção | Decisão |
|---|---|---|---|---|---|---|

## Falhas de teste

Ao revisar um run com testes quebrados: agrupe as falhas por causa provável, aponte o teste e a linha, diga se parece falha real, teste instável ou diferença de ambiente, e sugira o próximo passo. Não reexecute em loop esperando passar.
