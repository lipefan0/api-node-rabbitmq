# Exemplos de configuração por stack

Esta pasta contém arquivos de referência para configurações específicas de stack.
**Eles não fazem parte do template base** — use-os como ponto de partida ao criar
um template derivado para sua stack específica.

| Arquivo | Stack |
|---|---|
| `Dockerfile.spring-boot` | Java + Spring Boot + Maven |
| `docker-compose.spring-boot.yml` | Java + Spring Boot + Docker Compose |
| `Makefile.spring-boot` | Java + Maven (targets locais) |

## Como usar

1. Copie os arquivos relevantes para a raiz do seu repositório derivado.
2. Renomeie conforme necessário (ex.: `Dockerfile.spring-boot` → `Dockerfile`).
3. Ajuste os valores (versões, portas, variáveis de ambiente) para o seu projeto.
4. Adicione o workflow de CI específico da sua stack em `.github/workflows/`.
