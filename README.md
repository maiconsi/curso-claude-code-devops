# Portfólio com Claude Code e CI/CD

Repositório inicial do curso **Claude Code para DevOps**, da Sessão de Mentoria.

Ao longo do curso, você usa o Claude Code para criar o seu site de portfólio, rodá-lo num container Docker e publicá-lo no GitHub Pages com uma pipeline do GitHub Actions.

## Como começar

1. Clique em **Use this template** > **Create a new repository**.
2. Dê o nome `portfolio` e deixe o repositório como **Public**. O GitHub Pages é gratuito só em repositórios públicos.
3. Clone a sua cópia:
   ```bash
   git clone https://github.com/<seu-usuario>/portfolio.git
   cd portfolio
   ```
4. Preencha o arquivo [perfil.md](perfil.md) com os seus dados.
5. Siga as aulas do curso.

## O que tem aqui

| Arquivo | Para quê |
|---|---|
| `perfil.md` | Seus dados. O agente usa para criar o site. |
| `.env.example` | Segredo de mentira para a aula de segurança. |
| `.gitignore` | Impede que o `.env` e arquivos locais sejam commitados. |
| `.claude/skills/` | Skills da Duali Tech (Apache 2.0) que o agente usa nas aulas de Docker e CI/CD. |

Todo o resto (site, Dockerfile, pipeline e `CLAUDE.md`) você cria com o agente durante o curso.

## Pré-requisitos

- Conta no GitHub e Git instalado.
- Acesso ao Claude Code. O plano gratuito do claude.ai **não** inclui o Claude Code: é preciso um plano Pro, Max, Team ou Enterprise, ou créditos na API. Veja a [documentação oficial](https://code.claude.com/docs/en/setup#authenticate).
- Docker (opcional, só para a aula sobre containers).
- GitHub CLI, o `gh` (opcional): com ele logado, o agente lê sozinho o log da pipeline na aula 8. Sem ele, você copia e cola o log.
