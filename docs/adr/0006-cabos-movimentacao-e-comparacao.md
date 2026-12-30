# ADR 0006: Cabo como cadastro, movimentação de locais e comparação de identificadores

- **Status:** Aceito
- **Data:** 29/12/2026
- **Substitui em parte:** ADR 0004 (o código deixa de pertencer à ligação)

## Contexto

O código na ligação podia ser reutilizado e se perdia quando o cabo mudava de porta. Faltava definir o que fazer em conflitos ao mover locais e como comparar identificadores.

## Decisões

- O cabo é um cadastro próprio, dono do código; a ligação aponta para ele (RF25, RN18).
- Códigos nunca são reutilizados, e os anteriores ficam no histórico (RN23).
- Mover um local com conflito é recusado por inteiro, com a lista dos conflitos (RN22).
- Ligações com as duas pontas movidas juntas são preservadas (RN19, RN22).
- Nomes de tipos ignoram maiúsculas, acentos e espaços extras; códigos de unidade usam A a Z e 0 a 9, em maiúsculas.

## Alternativas consideradas

- **Código na ligação, com reutilização confirmada:** mais simples, mas não representa o cabo.
- **Mover inativando o que conflita:** descartado por alterar registros sem o usuário perceber.

## Consequências

Uma classe, um requisito e um caso de uso a mais no incremento de grafos.
