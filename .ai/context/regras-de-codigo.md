# Regras de Código

## Convenções de Nomenclatura

- Classes: PascalCase (`UsuarioService`)
- Métodos/Variáveis: camelCase (`calcularTotal`)
- Constantes: UPPER_SNAKE_CASE (`MAX_TENTATIVAS`)
- Arquivos: kebab-case (`usuario-service.ts`)

## Estrutura de Código

### Services

- Prefixo: nenhum sufixo obrigatório, mas usar `Service` quando apropriado
- Injeção de dependência via construtor
- Um serviço por arquivo

### Testes

- Nomenclatura: `*.spec.ts` ou `*Test.java`
- Estrutura: Arrange-Act-Assert
- Cobertura mínima: 80%

## Boas Práticas

- Não usar `any` em TypeScript
- Sempre validar inputs em endpoints públicos
- Usar DTOs para requests/responses
- Logs estruturados com contexto

## Proibições

- Commits diretos na `main`
- Código comentado em produção
- Secrets hardcoded
