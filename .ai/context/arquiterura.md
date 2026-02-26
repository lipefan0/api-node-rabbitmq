# Arquitetura do Sistema

## Visão Geral

Este projeto segue a arquitetura [Hexagonal/Clean/MVC/etc.] com separação clara de responsabilidades.

## Estrutura de Pastas

- `src/domain/` - Entidades e regras de negócio
- `src/application/` - Casos de uso e serviços
- `src/infrastructure/` - Implementações técnicas (banco, APIs externas)
- `src/presentation/` - Controllers e DTOs

## Stack Tecnológica

- **Linguagem:** Java 21 / TypeScript / Python
- **Framework:** Spring Boot / NestJS / FastAPI
- **Banco de Dados:** PostgreSQL
- **Mensageria:** RabbitMQ / Kafka
- **Cache:** Redis

## Padrões Arquiteturais

- Repository Pattern para acesso a dados
- Factory Pattern para criação de objetos complexos
- Strategy Pattern para lógicas intercambiáveis
