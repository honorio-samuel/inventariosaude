# ADR 0001: Requisitos e escopo da v1

- **Status:** Aceito
- **Data:** 23/12/2026
- **Projeto:** Inventário e Saúde de Rede
- **Documento de referência:** [Etapa 1: Requisitos e Regras, versão 1.0](https://claude.ai/artifact/4o6o4ZGwvi2vxd67Hv2oxu)

## Contexto

Projeto individual de férias para consolidar o processo de engenharia de software, com foco em frontend e integração com Redes de Computadores. O sistema deve responder o que existe na rede, onde está e como está se comportando, em contextos variados (laboratórios, pequenos escritórios, clínicas, lojas e redes domésticas).

## Decisões

| Nº | Decisão | Motivo |
|---|---|---|
| D1 | Node.js e React, com JSON local acessado por um contrato de repositório | Permite trocar a persistência sem reescrever as telas |
| D2 | Medições manuais ou importadas (CSV/JSON gerado por Python), com até 50 por interface | O navegador não executa ping nem SNMP |
| D3 | Importação parcial: linhas válidas gravadas em uma transação; inválidas relatadas | Um erro isolado não descarta o lote inteiro |
| D4 | Situação (informada) separada de saúde (calculada) | Um ativo em manutenção também pode estar offline |
| D5 | Hierarquia de locais com no máximo 3 níveis | Reduz a complexidade da árvore |
| D6 | Três perfis: Administrador, Técnico e Leitor, com dados sensíveis mascarados | Menor conjunto que cobre gestão, operação e consulta |
| D7 | Inativação em vez de exclusão; reativação manual de interfaces | Preserva o histórico e evita conflito de MAC ou IP |
| D8 | Grafos na v1 como incremento final | Une Teoria de Grafos e Redes sem bloquear o inventário |

## Alternativas consideradas

- **Persistência no navegador ou em memória:** mais simples, mas não simula bem o contrato de um backend.
- **Perfil Auditor:** adiado para manter três perfis.
- **Monitor de recursos na v1:** adiado pelo risco de escopo.

## Consequências

- O controle de acesso da v1 é uma **simulação**, sem autenticação real nem auditoria imutável. A camada Node.js melhora a validação e a persistência, mas não muda isso.
- O repositório deve conter apenas dados fictícios, sem credenciais, tokens ou topologias reais.
- Se o prazo apertar, os primeiros cortes são RF21 a RF23, depois RF20 e RF11, e por fim RF10.

## Adiado

- IPv6 (v1.1).
- Acesso restrito por unidade e enlaces entre unidades.
- Limites de latência por tipo de ativo.
- Monitor de recursos: depois do grafo, se o andamento permitir.

## Nota para a Etapa 2

Os requisitos citam "Sistema" como ator. No Diagrama de Casos de Uso, o sistema é a fronteira e não será desenhado como ator. Os requisitos não mudam.
