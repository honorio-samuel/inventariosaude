# ADR 0002: Auditar falhas de importação

- **Status:** Aceito
- **Data:** 25/12/2026

## Contexto
A RC05 não diz se importações que falham são auditadas.

## Decisão
Registrar as falhas de importação de medições, com o motivo e sem o conteúdo do arquivo.

## Consequências
Há mais rastreabilidade, com um pouco mais de código e testes. Cancelamentos não são registrados.