# Arquitetura do Sistema (Estudo de Caso: Express + RabbitMQ)

## Visão Geral

Este projeto é um estudo de caso focado na integração entre uma API Node.js utilizando **Express** e um sistema de mensageria utilizando **RabbitMQ**. O objetivo principal é criar um fluxo assíncrono onde a API recebe dados via Webhook e os enfileira, enquanto um serviço (worker/consumer) processa essas mensagens em background para tratamento ou persistência.

## Estrutura de Pastas

A arquitetura foi desenhada com separação de responsabilidades claras para facilitar o entendimento do fluxo de mensageria e do caso de uso da API:

- `src/server.ts` - Ponto de entrada da API Express.
- `src/worker.ts` - Ponto de entrada do serviço consumidor do RabbitMQ.
- `src/routes/` - Definição das rotas da API (ex: rotas de Webhook).
- `src/controllers/` - Manipulação das requisições e respostas HTTP (validação de payload).
- `src/services/` - Casos de uso e regras de negócio da aplicação.
- `src/rabbitmq/` - Toda a lógica relacionada à mensageria:
  - `connection.ts` - Configuração e gerenciamento da conexão com o RabbitMQ.
  - `producers/` - Funções ou classes responsáveis por publicar/enviar mensagens para as filas.
  - `consumers/` - Funções ou classes que assinam as filas para processar mensagens recebidas.
- `src/infra/` - Implementações técnicas, como conexões de banco de dados e APIs externas.
- `src/config/` - Configurações do sistema e mapeamento de variáveis de ambiente.
- `src/utils/` - Utilitários compartilhados.

## Stack Tecnológica

- **Linguagem:** TypeScript (Node.js configurado em strict mode)
- **Framework Web:** Express
- **Mensageria:** RabbitMQ (utilizando bibliotecas como `amqplib`)
- **Banco de Dados:** A definir (SQLite recomendado para simplificar o estudo de caso)

## Padrões Arquiteturais e de Design

- **Composição sobre Herança:** Favorecemos a injeção e uso de dependências sobre hierarquias complexas de classes.
- **Fail-Fast:** Validação de inputs na camada do Controller antes de passar as mensagens adiante para a fila.
- **Separação API x Worker:** Desacoplamento do recebimento da requisição e do seu processamento.

## Fluxo da Aplicação (Webhook -> Fila -> Banco)

1. **Recepção:** Um sistema externo envia um payload para a rota `POST /api/webhook`.
2. **Validação & Produção:** O `WebhookController` recebe a requisição, realiza validações básicas e repassa os dados para o `RabbitMQ Producer`. O Producer coloca a mensagem em uma fila (ex: `webhook_queue`).
3. **Resposta Imediata:** A API retorna imediatamente uma resposta HTTP (ex: `202 Accepted`), liberando o sistema externo enquanto o processamento continua em background.
4. **Consumo:** Em background, o `worker.ts` inicializa o `Consumer`, que escuta a `webhook_queue`.
5. **Processamento:** Ao ler a mensagem da fila, o `Consumer` a entrega a um `Service` que aplica as regras de negócio ou tratamentos necessários.
6. **Persistência e Conclusão:** O `Service` envia os dados tratados para a camada de `infra` (Banco de Dados). Em caso de sucesso, o Consumer envia um `ACK` para o RabbitMQ (confirmando o processamento). Em caso de falha, gerencia `NACK` ou usa Dead Letter Exchanges (DLX).
