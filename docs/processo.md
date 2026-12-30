# Processo do projeto

## Ordem das etapas

| Etapa | Entrega | Previsão |
|---|---|---|
| 1. Requisitos | Requisitos e regras (v1.3) | Concluída |
| 2. Casos de uso | Diagramas, 4 especificações e rastreabilidade | Concluída |
| 3. Classes | Diagrama de classes | 28 a 31/12 |
| 4. Protótipo | Telas no Figma | 02 a 05/01 |
| 5. JSON fake e base | Dados, contrato de repositório e estrutura Node.js + React | 06 e 07/01 |
| 6. Implementação | Incrementos até os grafos | 08 a 29/01 |
| Fechamento | Revisão e apresentação | 30 e 31/01 |

## Fonte de cada informação

- **Comportamento e regras:** `requisitos/requisitos.md`. Os demais documentos citam os IDs, sem copiar o texto da regra quando possível.
- **Motivo de uma decisão:** `adr/`. ADR aceito não é reescrito; cria-se outro.

## Mudanças

1. Ajustes são esperados. Cada um deve nascer de uma dúvida ou erro concreto.
2. Mudança de comportamento: criar ADR, atualizar os requisitos e revisar os documentos que citam o ID.
3. Antes de fechar cada etapa, conferir a etapa contra os requisitos.

## Nomes padronizados

Local, Tipo de local, Ativo, Tipo de ativo, Interface, Medição, Ocorrência, Comentário, Ligação, Cabo, Usuário, Registro de auditoria e Limites de saúde.

## Protótipo (Figma)

Uma tela ou fluxo para cada caso de uso acionado por ator, com os estados de erro e a visão de cada perfil (inclusive dados mascarados). Cada tela indica os RFs que atende.
