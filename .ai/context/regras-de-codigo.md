# Regras de Código

## Bibliotecas Principais

- **Framework Web:** Express (para rotas e Webhooks).
- **Validação de Dados:** Zod (para assegurar Schemas e estruturas de Payloads na entrada e na saída).
- **Integração de Mensageria:** amqplib (lib padronizada do Node.js para interfacear com RabbitMQ).
- **Linguagem Base:** TypeScript em modo estrito (`strict: true`).

## Tipagem e Interfaces

- **Uso Obrigatório de Interfaces:** Em um sistema desacoplado, todas as entidades, DTOs (Data Transfer Objects) e mensagens de filas devem ter suas definições de tipagem (`interface` ou `type` explícitas).
- **Inferência com Zod:** Sugere-se o ecossistema integrado: crie as validações no Zod e extraia um tipo com `z.infer<typeof meuSchema>` para usar nos Services.
- **Banimento do `any`:** O uso de `any` está estritamente proibido. Em caso de payloads completamente dinâmicos via webhook, tipar como `unknown` e construir funções de "type guard" ou usar o Zod para realizar o parsing da requisição.

## Convenções de Nomenclatura

- **Classes, Enums e Interfaces:** PascalCase (ex: `WebhookController`, `IWebhookPayload`).
- **Métodos, Instâncias de Serviço e Variáveis:** camelCase (ex: `publishToQueue`, `rabbitmqConnection`).
- **Constantes Fixas:** UPPER_SNAKE_CASE (ex: `MAX_RETRY_COUNT`, `RABBITMQ_URL`).
- **Arquivos e Diretórios:** kebab-case (ex: `webhook-controller.ts`, `rabbitmq-service.ts`, `usuario.schema.ts`).

## Estrutura de Código e Boas Práticas

- **Clean & Simples:** O código precisa ser direto e de fácil entendimento. Se a regra ficar gigante e a função tiver mais de 50 linhas, fatore-a em arquivos/helpers menores.
- **Validação Prematura (Fail-Fast):** Nunca deixe uma mensagem suja ou mal formatada chegar na fila do RabbitMQ. Valide imediatamente o `req.body` com schemas do Zod no arquivo da Rota ou no início do Controller.
- **Tratamento de Exceções Baseado em Camadas:**
  - Controllers devem focar em gerenciar o envio de Status Code (202 para aprovado, 400 para erro de validação do Zod, 500 para infraestrutura).
  - Workers devem apenas se importar em dar o `ack` da mensagem ou o `nack` sem misturar com retornos HTTP.

## Testes Automatizados

- **Nomenclatura:** Os arquivos de teste devem seguir a convenção de `*.spec.ts`.
- **Organização do Teste:** Utilize os padrões AAA (Arrange, Act, Assert).
- **O que priorizar:** Foque os testes na validação do Payload (Zod) e se o mock do Producer do RabbitMQ está executando a chamada (evite testes extremamente acoplados, construa abstrações da mensageria).
