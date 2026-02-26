# Contribuindo

## Fluxo padrão

1. Crie ou pegue uma Issue existente.
2. Crie branch a partir de `main` seguindo as convenções abaixo.
3. Faça commits pequenos com mensagens claras ([Conventional Commits](https://www.conventionalcommits.org/) recomendado).
4. Abra o PR como **Draft** se ainda estiver em andamento.
5. Quando pronto, marque como **"Ready for review"** e solicite revisão.
6. Garanta os critérios de merge (veja abaixo).
7. Faça merge via **Squash** para manter o histórico limpo.

---

## Convenções de branch

| Prefixo | Uso |
|---|---|
| `feature/<id>-descricao-curta` | Nova funcionalidade |
| `bugfix/<id>-descricao-curta` | Correção de bug |
| `chore/<id>-descricao-curta` | Manutenção técnica (CI, deps, refactor, docs) |

- `<id>` é o número da Issue associada.
- Use letras minúsculas e hífens no lugar de espaços.
- Exemplos: `feature/42-cadastro-usuario`, `bugfix/87-corrigir-timeout`, `chore/15-atualizar-actions`.

---

## Política de Pull Request

- **Tamanho**: prefira PRs com menos de **300 linhas** alteradas. PRs maiores devem ser justificados.
- **Draft**: abra como Draft enquanto o trabalho estiver em andamento. Mova para "Ready for review" apenas quando estiver pronto.
- **Critérios de merge**:
  - [ ] Pelo menos **1 aprovação** de outro membro do time
  - [ ] **CI verde** (todos os checks obrigatórios passando)
  - [ ] Checklist do PR template preenchida
  - [ ] Issue referenciada no corpo do PR (`Closes #<id>`)
- **Merge**: use **Squash and merge** por padrão.

---

## Como usar Issues

- Mantenha **no máximo 1 Issue em progresso por pessoa** ao mesmo tempo.
- Atribua a Issue a si mesmo ao começar o trabalho.
- Use os templates disponíveis:
  - **Feature request**: para novas funcionalidades.
  - **Bug report**: para reportar problemas.
- Adicione labels relevantes (ex.: `feature`, `bug`, `chore`, `docs`).
- Atualize o status da Issue conforme o progresso (To Do → In Progress → Done).

---

## Boas práticas gerais

- Não commite segredos, tokens ou senhas. Consulte [`SECURITY.md`](./SECURITY.md).
- Não misture refactoring grande com uma feature nova no mesmo PR.
- Sempre inclua instruções de teste no PR para facilitar a revisão.
- Responda a comentários de revisão em até **2 dias úteis**.
