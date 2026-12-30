# ADR 0005: Identificação da raiz, tipos cadastráveis e vocabulário

- **Status:** Aceito
- **Data:** 29/12/2026

## Contexto

A raiz era identificada apenas pelo tipo "unidade". Os tipos eram listas fixas, sem permitir novos cadastros. A palavra "ativo" indicava o equipamento, o cadastro disponível e o estado de saúde.

## Decisões

- A raiz é o local sem pai e tem um código de unidade único (RN01, RN22).
- Tipos de local e de ativo são cadastrados pelo Administrador (RF24, RN21).
- "Ativo" nomeia só o equipamento. Cadastros são "habilitados" ou "inativados", e a saúde boa é "operacional".

## Alternativas consideradas

- **Classe separada para Unidade:** descartada, pois o código em Local resolve sem duplicar a hierarquia.
- **Tipos como enumeração:** descartada, pois não permite novos cadastros.

## Consequências

Os requisitos passam à versão 1.3. O diagrama de casos de uso ganha "Gerenciar tipos".
