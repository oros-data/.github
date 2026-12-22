# Segurança

Esta política vale para todos os repositórios públicos da Oros que não têm um `SECURITY.md` próprio. Quando o repositório tem o seu, siga o dele.

## Como relatar uma vulnerabilidade

Relate **em particular**, nunca numa issue, discussão ou pull request público:

1. Abra a aba **Security** do repositório afetado e clique em **Report a vulnerability**.
2. Descreva o problema, como reproduzir e o impacto. **Não** inclua o valor de tokens ou senhas: diga só onde estão (arquivo, commit, linha).

A equipe da Oros responde pelo próprio relato. Não divulgue o problema antes da correção.

## Encontrou um segredo exposto

- **Num repositório da Oros** (arquivo, commit, issue ou PR): relate como acima, sem copiar o valor.
- **Seu próprio segredo**, publicado sem querer num fork ou issue: revogue e gere um novo no painel de origem. Apagar o arquivo ou o commit não basta, porque o valor continua no histórico, em forks e em caches.
