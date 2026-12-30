# Caso de uso: Registrar medição

- **Requisito:** RF08
- **Regras relacionadas:** RF09, RN10, RN14 a RN16
- **Ator:** Técnico (o Administrador herda)
- **Caso Incluído:** Validar medição
- **Pré-condições:** o ator entrou no sistema com perfil Técnico ou Administrador; existe uma interface habilitada em um ativo não desativado.

## Fluxo principal
1. O ator solicita o registro de uma medição e escolhe a interface.
2. O sistema solicita os dados da medição.
3. O ator informa data e hora, se a interface foi alcançada, latência, perda de pacotes e, se desejar, uma observação.
4. O sistema execut ocaso de uso Validar Medição (RN 14 e RN15).
5. O sistema mantém as 50 medições mais recentes da interface e recalcula a saúde da interface e do ativo.
6. O sistema registra a ação na auditoria e confirma o registro ao ator.

## Fluxos alternativos

**A1. O ator cancela o registro (passo 3):** o sistema encerra o caso sem gravar nada.

**A2. Medição mais antiga que as 50 mantidas (passo 6):** o sistema descarta a medição, informa o motivo ao ator e encerra sem alterar a saúde.

## Exceções

**E1. Dados inválidos (passo 4):** o sistema indica o erro junto a cada campo, preserva o que foi digitado e retorna ao passo 3.

**E2. Medição duplicada (passo 4):** o sistema informa que já existe uma medição dessa interface na mesma data e hora e retorna ao passo 3.

**E3. Falha na gravação (passo 5):** o sistema informa que a medição não foi gravada e encerra sem alterar a saúde.

## Pós-condições

Em caso de sucesso:

A medição está gravada com origem "manual".
A interface mantém no máximo 50 medições (RN16).
A saúde da interface e do ativo está recalculada (RN08, RN09).
O registro está na auditoria (RC05).

Em caso de cancelamento, descarte ou exceção:

Nenhuma medição é adicionada e a saúde não muda.