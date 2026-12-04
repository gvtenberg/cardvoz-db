# CardVoz Banco — Guia de referência para pessoas e agentes de IA

Leia este arquivo inteiro antes de alterar o banco. Ele vale para qualquer pessoa do grupo e para qualquer ferramenta (Claude Code, Cursor, Copilot, Codex etc.). O `CLAUDE.md` só aponta para cá. Como aplicar as migrations e conectar a API está no [`README.md`](README.md).

O CardVoz é um app de **fichas de estudo (flashcards) para pessoas cegas e com baixa visão**, que estudam com o leitor de tela do aparelho (TalkBack, NVDA). Este repositório é a **fonte da verdade do banco** (PostgreSQL no Supabase): a `cardvoz-api` só se conecta e não cria tabelas.

---

## 1. Regras inegociáveis

1. **Toda mudança de esquema é uma migration nova** em `supabase/migrations/` (`npx supabase migration new nome_em_portugues`). Nunca edite uma migration já aplicada no Supabase: o CLI não a roda de novo.
2. **Não apague dados.** Migration nova adiciona ou ajusta sem perder o que existe (coluna nova nula ou com padrão; nada de `DROP TABLE` em tabela com dados). Diga no cabeçalho: "Não apaga dados".
3. **O esquema bate com o modelo do Entity Framework da `cardvoz-api`.** Nomes em PascalCase e entre aspas (`"Decks"`, `"QuestionLanguage"`), os mesmos tipos e tamanhos. Para ver o SQL que o modelo espera: README, seção "Criar uma nova migration".
4. **Tabela nova nasce fechada:** `ENABLE ROW LEVEL SECURITY` sem política e permissões revogadas de `anon` e `authenticated`, como as outras. Só a API (usuário `postgres`) acessa os dados. Desde `20261113000100_privilegios_padrao.sql`, o padrão do schema `public` já não dá acesso a esses papéis, mas escreva o `REVOKE` e o RLS mesmo assim.
9. **Data de migration nova depois da última** do repositório (hoje `20261116000000`). Uma data anterior a uma já aplicada faz o `db push` recusar a migration.
5. **IDs UUID v4**, nunca sequenciais.
6. **Valor que vai para a tela tem checagem** (`CHECK`). Ex.: o idioma das fichas vira atributo HTML, então só aceita código de idioma.
7. **Sem dados de exemplo e sem dados reais no repositório.** O `seed.sql` fica vazio: os baralhos são privados de cada pessoa.
8. **Commits sem atribuição a IA.** Sem `Co-Authored-By`, "Generated with…" ou menção a IA em commits e PRs.

---

## 2. O sistema (4 repositórios)

| Repositório | Papel |
|---|---|
| `cardvoz` | Site Next.js estático. Funciona sem conta (dados no aparelho); com conta, usa a API |
| `cardvoz-api` | API REST em C# (.NET 9); conecta neste banco pelo Session pooler do Supabase |
| **`cardvoz-db`** (este) | Esquema do banco, como migrations do Supabase CLI |
| `cardvoz-admin` | Painel da equipe: usuários e baralhos compartilhados |

- **Ordem de publicação** de mudança que mexe em tabela: migration aqui (`npx supabase db push`) → API → site. A API avisa no log se faltar migration.
- Tabelas: `"Users"`, `"RefreshTokens"`, `"PasswordResetTokens"`, `"EmailConfirmationTokens"`, `"Decks"`, `"Cards"`, `"StudySessions"`, `"StudyReviews"`. Baralho com `"UserId"` nulo é um baralho compartilhado (criado pelo painel); `"SourceDeckId"` diz de qual compartilhado uma cópia veio.

---

## 3. Formato de uma migration

- Nome: `AAAAMMDDhhmmss_assunto_em_portugues.sql` (ex.: `20261030000000_idioma_das_fichas.sql`).
- Cabeçalho em comentário, em português: o que muda, por quê, se apaga dados e qual tarefa da API acompanha.
- Atualize no `README.md` a estrutura de pastas e a tabela de tabelas.

---

## 4. Combinados da equipe

Estas regras vieram de conversas da equipe com assistentes de IA e valem para todo mundo, use ou não uma ferramenta de IA. Os `AGENTS.md` do `cardvoz` e da `cardvoz-api` têm a mesma seção, adaptada a cada repositório.

- **Português do Brasil** em respostas, comentários, commits, PRs e documentação. Quando a pessoa disser que entendeu, siga para o próximo passo sem repetir a explicação.
- **Documentação em toda mudança:** README e este arquivo atualizados junto com a migration.
- **Quem usa o CardVoz:** a cliente é cega e estuda com o TalkBack; o público inclui pessoas com baixa visão. O banco guarda o que permite isso (ex.: o idioma das fichas, para o leitor de tela trocar a voz).
- **Trabalho dividido:** cada repositório tem dono no grupo (`upstream` é o repositório do `fiuzaheitor`). Mudança de esquema só depois de combinar, porque a API precisa mudar junto; descreva a tarefa da API em `docs/tarefas/` da `cardvoz-api`.
- **Fluxo de branch e PR (vale para pessoas e para qualquer agente de IA):**
  - **Nunca faça push direto na `main`.** Commits numa branch (`feat/...`, `fix/...`, `docs/...`), push para o repositório de publicação e PR para a `main` dele. Quem faz o merge é uma pessoa da equipe, pelo PR.
  - **Repositórios de publicação (nov/2026):** site `gvtenberg/cardvoz` e API `gvtenberg/cardvoz-api` (o merge na `main` publica no Render); banco `gvtenberg/cardvoz-db` (a migration vai ao Supabase com `npx supabase db push --remote`, antes do merge da API que a usa); painel `gvtenberg/cardvoz-admin` (fork do `fiuzaheitor/cardvoz-admin`, criado em nov/2026 para publicar no Render). Os repositórios `fiuzaheitor/cardvoz-api` e `fiuzaheitor/cardvoz-db` são os originais: não abra PR neles sem combinar com o dono. Ao abrir PR a partir de um fork, confira o **base repository**: o GitHub sugere o original.
  - **Mudança que depende de outra:** um PR por repositório, na ordem **banco → API → site → painel**, e cada PR diz do que depende.
  - **Ao terminar** (resposta de um agente de IA, mensagem no grupo ou descrição do PR), informe sempre, no mesmo formato: (1) o que foi enviado, com repositório e branch; (2) os links dos PRs, numerados na ordem de merge; (3) o que cada merge publica; (4) o que precisa ser configurado ou feito à mão (migration, variáveis de ambiente, Google Cloud, Render). Sem a ferramenta `gh`, o link do PR é `https://github.com/<dono>/<repo>/compare/main...<branch>?expand=1` (dá para preencher `&title=` e `&body=`). A pessoa não deve precisar perguntar o que foi feito.
- **Problemas** viram issue no GitHub do repositório certo. O commit que corrige cita a issue (`Closes #10`).
- **Conferir já (dez/2026):** a API com a revisão no estilo do Anki foi publicada em 02/12/2026 e lê a coluna `"ReviewEase"` de `20261116000000_revisao_tipo_anki.sql`. Sem essa migration aplicada, toda leitura de fichas de quem está logado dá erro 500 (o `/api/health` não mostra, porque só lê `"Decks"`). `npx supabase migration list --linked` diz se ela está no Supabase; se não estiver, `npx supabase db push --remote`.
- **A aplicar (nov/2026):** `20261113000000_confirmar_email.sql` (se ainda não foi, antes da API 0.11) e `20261113000100_privilegios_padrao.sql` (reforço, sem pressa: não muda tabela nem dado). Confira com `npx supabase migration list --linked`.
- **Migrations aplicadas no Supabase (12/11/2026):** até `20261112000100_redefinir_senha.sql`, inclusive idioma das fichas, acertos e erros (`20261111000000`), revisão espaçada (`20261112000000`) e códigos de "Esqueci minha senha" (`20261112000100`). A API lê todas as colunas (tarefas em `cardvoz-api/docs/tarefas/`).
- **Aplicar:** `npx supabase db push --remote`. Sem `--remote`, o CLI (v3) tenta um banco local e falha com "connection refused".
- **Publicação:** a API é publicada a partir de `gvtenberg/cardvoz-api` (`main`). Aplique a migration antes do merge da API que usa as colunas novas.
