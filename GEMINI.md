# Instruções para o Gemini

## Contexto do Projeto

Este é um **Sistema de Ingestão Assíncrona e Processamento de Filas** desenvolvido em **Node.js (TypeScript)**.
O foco do projeto é uma API baseada em **Express** que serve de porta de entrada para Webhooks. Os dados são rapidamente validados via **Zod** e imediatamente enviados a uma fila no **RabbitMQ** (via `amqplib`). Em background, um worker consome a fila e faz os tratamentos de dados e as eventuais persistências em um banco de dados.

## Padrões Adotados (Ao Sugerir e Gerar Código)

- **Tipagem Severa:** O projeto roda sob o TypeScript Strict Mode (`strict: true`). Jamais gere códigos contendo `any`. Use interfaces TypeScript ou extraia tipos através do `z.infer` (Zod).
- **Semântica e Composição:** Prefira a composição e módulos isolados sobre a herança de classes. Use injeção de dependências e isole a lógica da regra de negócios em camadas `Service`.
- **Fail-Fast (Controller):** No momento em que criar um controller para o webhook, **sempre adicione** a validação do Zod nas primeiras linhas. Não permita envios desformatados para a fila.
- **Não bloqueante:** A rota do webhook deve responder à requisição (ex: HTTP 202) tão logo o produtor deposite a mensagem no RabbitMQ, não permitindo espera síncrona pelo fim da tarefa.

## Foco de Infraestrutura e Resiliência

- Preocupe-se sempre em considerar cenários de queda (ex: RabbitMQ inativo deve lançar HTTP 503 na API).
- Para o Consumer do banco de dados/worker, traga sempre mecanismos que reforcem a **Idempotência**. Mensagens repetidas não devem duplicar registros.
- Caso sugerir tratamento de falha no MQ, aponte uso do fluxo do NACK em DLX/DLQ (Dead Letter Queues).

## Arquivos de Contexto Guias

Sempre leia essas referências para garantir coesão arquitetural:

- Arquitetura, bibliotecas, stack e pastas -> **`@.ai/context/arquiterura.md`**
- Regras chaves, tolerância a falhas e Idempotência -> **`@.ai/context/regras-de-negocio.md`**
- Convenções de nome, validação e bibliotecas obrigatórias -> **`@.ai/context/regras-de-codigo.md`**
