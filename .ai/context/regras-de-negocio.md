# Regras de Negócio

## Domínio Principal

O sistema é um estudo de caso desenhado focado em **Ingestão Assíncrona e Processamento de Filas**.
Sua finalidade é criar uma porta de entrada HTTP eficiente (uma rota de Webhook) que consiga absorver grandes picos de chamadas, convertendo as requisições em mensagens a serem hospedadas numa fila RabbitMQ para, então, um Serviço Worker poder ler, processar calmamente, e enviar os resultados resultantes ao banco de dados.

## Entidades Principais

- **WebhookPayload:** Objeto inicial disparado pelo cliente. Representa o evento do negócio recebido.
- **MessageQueue (Mensagem Fila):** O invólucro (Header + Payload estruturado) que o sistema gerou antes de jogar a requisição para a plataforma do RabbitMQ.
- **Entidade Processada:** O dado concreto final gravado pelo Consumer após toda a regra de negócio ter sido validada (o tipo exato depende da finalidade do Payload em banco de dados).

## Regras Críticas

### RN001 - Ingestão, Validação e Resposta Imediata

- **Não bloqueante:** A rota na API Express responsável por receder o Webhook **jamais** pode criar locks ou fazer tarefas síncronas pesadas (como ir ao banco de dados).
- **Delegação Imediata:** A requisição deve ser validada (estrutura básica exigida usando os Schemas do Zod) em milissegundos. Se correta, deve ser imediatamente enviada ao RabbitMQ.
- **Resposta Assegurada:** A chamada HTTP deve responder `202 Accepted` garantindo apenas que o RabbitMQ aglutinou a request, avisando quem ligou o hook que "Os dados foram recebidos e estão na fila de processamento".

### RN002 - Tolerância e Recuperação em Mensageria

- Se o broker de mensagem (RabbitMQ) estiver offline durante o webhook, a API não deve simular sucesso. Ela precisa estourar HTTP `503 Service Unavailable`, sinalizando que a falha de infraestrutura impossibilita a absorção do webhook momentaneamente.
- Em caso de mensagens mal formadas que miraculosamente entrem na fila (ou se o banco de dados cair no exato momento que o Consumer tentar ler a fila), o sistema tem que tomar decisão entre recolocar na fila para tentar novamente (`nack requeue`) ou mover a mensagem defeituosa para as **Dead Letter Queues (DLQ)**.

### RN003 - Idempotência do Processamento de Fundo

- O serviço encarregado do Consumer precisará processar a regra. Como regras de mensagerias acentuadas podem originar "entregas duplicadas" pontuais pelo Broker, operações sensíveis devem ser avaliadas usando Idempotência (verificações ou chaves únicas na persistência para garantir que um webhook nunca seja tratado ou cadastrado duas vezes).
