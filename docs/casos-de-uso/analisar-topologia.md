# Caso de uso: Analisar topologia

- **Requisito:** RF23
- **Regras relacionadas:** RN18 a RN20
- **Ator:** Técnico (o Administrador herda)
- **Extensão:** Simular falha
- **Pré-condições:** o ator entrou no sistema com perfil Técnico ou Administrador e existe uma unidade com ativos não desativados.

## Fluxo principal

1. O ator solicita a análise e escolhe a unidade.
2. O sistema monta o grafo com os ativos e as ligações habilitadas (RN20).
3. O sistema calcula os componentes conexos, os pontos de articulação e as pontes.
4. O sistema apresenta o grafo com os resultados destacados e identificados por texto.

**Ponto de extensão (após o passo 4):** simulação de falha.

## Extensão: Simular falha

Ocorre somente se o ator quiser testar uma falha.

1. O ator escolhe um ativo ou uma ligação.
2. O sistema remove o item de uma cópia do grafo (no caso de um ativo, também suas ligações).
3. O sistema mostra os grupos que ficam separados.
4. O ator encerra a simulação e o sistema volta ao resultado original.

## Fluxos alternativos

**A1. Unidade sem ligações (passo 3):** o sistema informa que não há ligações e mostra cada ativo como um componente isolado.

## Exceções

**E1. Falha ao carregar os dados (passo 2):** o sistema informa o erro e encerra o caso.

## Pós-condições

O resultado é exibido. A análise e a simulação não alteram nenhum dado.
