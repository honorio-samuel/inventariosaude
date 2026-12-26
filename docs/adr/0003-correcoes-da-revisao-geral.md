# ADR 0003: Correções da revisão geral dos requisitos

- **Status:** Aceito
- **Data:** 25/12/2026
- **Relacionado:** ADR 0001 e ADR 0002

## Contexto

A revisão dos requisitos, do diagrama e dos casos de uso encontrou regras ambíguas e valores não definidos, que afetariam o diagrama de classes, o protótipo e o código.

## Decisões

| Item | Decisão |
|---|---|
| RN08 | Medição ausente ou com mais de 24 horas torna a saúde desconhecida |
| RF03 | O Técnico alterna a situação apenas entre em uso e em manutenção |
| RN15 | Alcançável exige perda menor que 100% |
| RN11 | Ocorrência reaberta volta para Em andamento; Cancelada é final |
| RF12, RF13 | Nasce Aberta; responsável opcional na abertura e obrigatório em Em andamento |
| RF01, RF03, RF12 | Tipos, criticidade e severidade com valores definidos |
| RF16 | Usuário tem nome, identificador único, perfil e situação |
| RN13 | Na v1, locais e usuários inativados não são reativados |
| RC05 | Falhas de importação de medições são auditadas |
| Nomenclatura | Itens adiados citam "versão futura do sistema" |

## Consequências

Os requisitos passam à versão 1.1. As regras devem ter testes automatizados na implementação.
