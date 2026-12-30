# ADR 0007: Segurança mínima da v1

- **Status:** Aceito
- **Data:** 30/12/2026

## Contexto

Os requisitos cobriam perfis, mascaramento e auditoria, mas não onde as regras são aplicadas nem os riscos de importação e exportação.

## Decisões

- A API verifica permissões e mascara os dados antes de enviá-los (RNF17).
- O servidor aceita somente conexões da própria máquina (RNF18).
- Importações têm limite de tamanho (RNF19).
- A exportação CSV neutraliza fórmulas (RNF20).

## Consequências

O login continua simulado, pois a API confia no usuário escolhido. Autenticação real, criptografia e HTTPS são obrigatórios antes de qualquer uso com dados reais.
