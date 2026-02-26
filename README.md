# Template Node.js + TypeScript — Backend Contis

Template de repositório para backend Node.js com TypeScript em modo strict.
Inclui estrutura mínima de projeto, endpoint de health check, testes unitários e CI.

---

## Setup local

```bash
npm install        # instalar dependências
npm run dev        # iniciar em modo watch (tsx)
npm test           # rodar testes (vitest)
npm run lint       # verificar lint (eslint)
npm run typecheck  # verificar tipos sem compilar
npm run build      # compilar para dist/
npm start          # rodar build gerado
```

---

---

## Propósito

Centralizar os padrões de trabalho (branching, Issues, PRs, revisão de código) que são
comuns a todos os projetos, independentemente da linguagem ou framework utilizado.

---

## Como criar um repositório a partir deste template

1. Acesse o repositório no GitHub e clique em **"Use this template"** → **"Create a new repository"**.
2. Preencha o nome, visibilidade e organização do novo repositório.
3. Clone o repositório criado e adicione os arquivos específicos da sua stack:
   - Workflow de CI (ex.: `.github/workflows/ci.yml` com steps de `mvn`/`npm`/`pytest`)
   - Dockerfile e/ou docker-compose.yml (veja `examples/`)
   - Arquivo de configuração de pacotes (`pom.xml`, `package.json`, `pyproject.toml`, etc.)
4. Consulte a pasta [`examples/`](./examples/) para referências de configuração por stack.

---

## Regras do time

### Branches

| Prefixo | Quando usar |
|---|---|
| `feature/<id>-descricao` | Nova funcionalidade |
| `bugfix/<id>-descricao` | Correção de bug |
| `chore/<id>-descricao` | Tarefas técnicas (CI, deps, docs) |

- Sempre crie a branch a partir de `main`.
- `<id>` é o número da Issue relacionada.

### Issues

- Mantenha **no máximo 1 Issue em progresso por pessoa** ao mesmo tempo.
- Use os templates disponíveis: _Feature Request_ ou _Bug Report_.
- Atribua labels e responsável ao criar a Issue.

### Pull Requests

- Abra como **Draft** enquanto estiver em desenvolvimento.
- Referencie a Issue no corpo do PR: `Closes #<id>`.
- Mantenha o PR pequeno: preferencialmente **abaixo de 300 linhas** alteradas.
- Exige **pelo menos 1 aprovação** e **CI verde** antes do merge.
- Merge via **Squash** recomendado para manter o histórico limpo.

### Revisão de código

- Revise em até **2 dias úteis** após a solicitação.
- Comentários devem ser construtivos e objetivos.
- Resolva todos os comentários antes de fazer merge.

---

## Templates específicos por stack (abordagem recomendada)

Crie repositórios derivados deste template para cada stack utilizada no time:

| Stack | Repositório sugerido |
|---|---|
| Java + Spring Boot | `contis-backend-java-template` |
| Node.js + Express/NestJS | `contis-backend-node-template` |
| Python + FastAPI | `contis-backend-python-template` |
| Frontend React/Next.js | `contis-frontend-react-template` |

Cada template derivado deve incluir:
- [ ] Workflow de CI específico (build + testes)
- [ ] Dockerfile e/ou docker-compose.yml
- [ ] Arquivo de dependências (`pom.xml`, `package.json`, etc.)
- [ ] Instruções de setup local no README

---

## Convenções gerais

- **Commits**: [Conventional Commits](https://www.conventionalcommits.org/) recomendado.
- **Idioma**: português (pt-BR) em Issues, PRs e documentação interna.
- **Segredos**: nunca commitar tokens, senhas ou chaves no repositório. Veja [`SECURITY.md`](./SECURITY.md).
