# Regras de Negócio

## Domínio Principal

[Descreva brevemente o domínio do sistema]

## Entidades Principais

- **Usuario** - Representa um usuário do sistema
- **Pedido** - Representa uma transação comercial
- **Produto** - Item disponível para venda

## Regras Críticas

### RN001 - Validação de Pedido

- Pedidos só podem ser criados por usuários ativos
- Valor mínimo de pedido: R$ 50,00
- Quantidade máxima por item: 100 unidades

### RN002 - Status de Pedido

- Fluxo: CRIADO → PAGO → EM_SEPARACAO → ENVIADO → ENTREGUE
- Cancelamento só é permitido até status PAGO

### RN003 - Cálculo de Frete

- Grátis para compras acima de R$ 200,00
- Baseado em CEP para demais casos
