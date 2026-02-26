# Instruções de Contexto para Github Copilot

## Contexto do Projeto

Este projeto consiste em uma arquitetura de recepção de **Webhooks via Node.js e Express**, com processamento assíncrono repassado via mensageria para o **RabbitMQ**.

## Regras de Geração de Código

O Copilot deve gerar snippets seguindo estritamente as restrições abaixo:

1. **TypeScript Restrito:** Todo código gerado deve obedecer aos padrões do `tsconfig` no modo estrito (`strict: true`). É veementemente proibida a inclusão de `any`.
2. **Validação na Borda (Fail-Fast):** Ao auto-completar ou sugerir códigos para controladores (`controllers`), presuma que as validações de payload (DTS) sejam implementadas utilizando o motor do **Zod**, validando os dados na entrada da função.
3. **Respostas Express:** Um webhook tem por finalidade receber, repassar e confirmar. O Controller em Express deve processar a validação Zod, mandar a mensagem pela lib `amqplib` pro broker e encerrar prematuramente com `res.status(202).send()`.
4. **Mensageria Segura:** Serviços do tipo `consumer/worker` precisam atuar com **Idempotência**. Sugestões de registro de banco de dados devem verificar chaves exclusivas para evitar processamento em duplicidade gerado pela fila.
5. **Legibilidade:** Dê suporte de JSDoc em métodos complexos, porém escreva lógicas modulares (use Single Responsibility Principle, com funções e classes coesas), e use Convenção de nomenclatura: `camelCase` nas variáveis/funções, `PascalCase` nas Classes, e `kebab-case` nos arquivos.

## Arquivos de Base para Indexação (Contextos Adicionais)

- `@.ai/context/arquiterura.md` -> Mapeamento hierárquico das pastas e stack técnica (Express + amqplib + Zod).
- `@.ai/context/regras-de-codigo.md` -> Sintaxe, testes (AAA), banimento do `any`.
- `@.ai/context/regras-de-negocio.md` -> Comportamento fundamental da API vs Worker, Resiliência e DLX.
