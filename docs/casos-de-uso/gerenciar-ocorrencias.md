# Caso de uso: Gerenciar ocorrências

- **Requisitos:** RF12, RF13
- **Regras relacionadas:** RN11, RN12, RC05, RC07
- **Ator:** Técnico (o Administrador herda)
- **Pré-condições:** o ator entrou no sistema com perfil Técnico ou Administrador e existe um ativo cadastrado.

## Fluxo principal

1. O ator solicita o gerenciamento de ocorrências.
2. O sistema apresenta as ocorrências e as ações disponíveis.
3. O ator escolhe uma ação: abrir (S1), atualizar (S2) ou mudar o estado (S3).
4. O sistema executa o subfluxo, registra a ação na auditoria e confirma ao ator.

## Subfluxos

### S1. Abrir ocorrência

1. O ator escolhe o ativo e informa título, descrição, tipo, severidade e, se desejar, o responsável.
2. O sistema valida os dados.
3. O sistema grava a ocorrência como Aberta, com autor e data.

### S2. Atualizar ou comentar

1. O ator escolhe uma ocorrência não cancelada.
2. O ator altera os dados ou escreve um comentário.
3. O sistema valida e grava no histórico, com autor e data.

### S3. Mudar o estado

1. O ator escolhe a ocorrência e o novo estado.
2. O sistema confere se a mudança é permitida e se os dados exigidos foram informados.
3. O sistema grava o novo estado no histórico.

| De | Para | Exigência |
|---|---|---|
| Aberta | Em andamento | Responsável habilitado |
| Em andamento | Resolvida | Descrição da solução |
| Aberta ou Em andamento | Cancelada | Nenhuma |
| Resolvida | Em andamento (reabertura) | Justificativa e responsável habilitado |

## Fluxos alternativos

**A1. O ator desiste antes de confirmar (S1 a S3):** nada é gravado.

## Exceções

**E1. Dados inválidos ou exigência não atendida (passo 2 de S1 ou S3, passo 3 de S2):** o sistema indica o que falta, preserva o que foi digitado e retorna ao preenchimento.

**E2. Mudança de estado não permitida (S3, passo 2):** o sistema recusa e mantém o estado atual.

**E3. Falha na gravação:** o sistema informa o erro e não altera a ocorrência.

## Pós-condições

**Em caso de sucesso:** a ocorrência e seu histórico estão atualizados e a ação está na auditoria.

**Em caso de desistência ou exceção:** a ocorrência não muda.
