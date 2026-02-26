# Segurança

## Reportando vulnerabilidades

Se você encontrar uma vulnerabilidade de segurança neste repositório ou em projetos derivados dele,
**não abra uma Issue pública**. Siga o processo abaixo:

1. Envie um e-mail descrevendo a vulnerabilidade para o responsável do repositório (veja `CODEOWNERS`).
   - Inclua: descrição do problema, passos para reproduzir, impacto potencial e, se possível, sugestão de correção.
2. Aguarde a confirmação do recebimento em até **5 dias úteis**.
3. Trabalharemos em conjunto para corrigir e publicar um fix em prazo adequado ao nível de risco.
4. Após a correção, você poderá ser creditado na release note (se desejar).

## Boas práticas obrigatórias

- **Nunca** commite segredos, tokens, senhas ou chaves privadas no repositório.
- Use variáveis de ambiente ou secrets do GitHub Actions para dados sensíveis.
- Revise as dependências regularmente (o Dependabot está configurado para GitHub Actions).
- Em repositórios derivados, configure o Dependabot também para a stack utilizada.

## Escopo deste repositório

Este é um template base agnóstico de stack. Vulnerabilidades específicas de runtime
(Java, Node, Python, etc.) devem ser reportadas ao repositório derivado correspondente.
