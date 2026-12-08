# Governança de Repositórios — PIXEL Lab (`pixelunemat`)

Esta organização é a casa oficial do código-fonte dos projetos de pesquisa, ensino, extensão, TCC e desenvolvimento tecnológico nascidos no **PIXEL Lab (UNEMAT)**.

## 1. Soberania e Autoria

- **Titularidade institucional do laboratório:** a organização `pixelunemat` é administrada pela coordenação do PIXEL Lab (`Owner`), garantindo continuidade dos projetos mesmo após a formatura dos estudantes.
- **Crédito integral aos autores:** discentes e pesquisadores atuam como `Maintainer` ou `Write` em seus respectivos repositórios. Em transferências de repositório, todo o histórico de commits e contribuições permanece vinculado ao perfil GitHub original de cada autor.
- **Vitrine e produção técnica:** projetos ativos e concluídos recebem crédito oficial na vitrine do PIXEL ([ialxnder.fly.dev/pixel](https://ialxnder.fly.dev/pixel)) e podem compor registros de propriedade intelectual (ex.: Registro de Programa de Computador no INPI) com autoria compartilhada.

## 2. Padrão Mínimo de Cada Repositório

Todo projeto publicado ou transferido para `pixelunemat` deve conter:

1. `README.md` claro com objetivo, autores, orientador, stack, como rodar localmente e link de produção (quando houver);
2. `.env.example` documentando as variáveis de ambiente necessárias (**nunca** o arquivo `.env` real);
3. `.gitignore` adequado à linguagem/stack do projeto;
4. Licença de software definida em alinhamento com a coordenação do laboratório (`LICENSE`).

## 3. Higiene de Credenciais e Infraestrutura

- **Zero segredos no Git:** chaves de API, senhas, `DATABASE_URL`, tokens OAuth e arquivos `client_secret*.json` nunca devem ser versionados.
- **Infraestrutura sob conta do laboratório:** deploys de produção (Fly.io, bancos de dados e contas OAuth) devem ficar sob conta controlada pela coordenação do PIXEL Lab, com permissões de manutenção concedidas aos desenvolvedores ativos.
