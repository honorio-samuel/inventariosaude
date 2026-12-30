# Caso de uso: Importar medições

- **Requisito:** RF08b
- **Regras relacionadas:** RF09, RN08 a RN10, RN14 a RN17, RNF19, RC05
- **Ator:** Técnico (o Administrador herda)
- **Casos incluídos:** Validar arquivo, Validar medição
- **Pré-condições:** o ator entrou no sistema com perfil Técnico ou Administrador e possui um arquivo CSV ou JSON de medições.

## Fluxo principal

1. O ator solicita a importação e seleciona o arquivo.
2. O sistema executa o caso de uso Validar arquivo (tamanho, formato, versão e campos obrigatórios).
3. Para cada linha, o sistema executa o caso de uso Validar medição (RN14 e RN15) e confere a interface e o ativo (RN10, RN17).
4. O sistema exibe uma prévia com as linhas aceitas e rejeitadas, com os motivos.
5. O ator confirma a importação.
6. O sistema grava as linhas aceitas em um único lote.
7. O sistema mantém as 50 medições mais recentes por interface, recalcula a saúde e registra a importação na auditoria.
8. O sistema exibe o relatório de linhas aceitas, rejeitadas e descartadas.

## Fluxos alternativos

**A1. O ator cancela na prévia (passo 5):** o sistema encerra o caso sem gravar nada.

## Exceções

**E1. Arquivo ilegível, incompatível ou acima do limite (passo 2):** o sistema informa o motivo, registra a falha na auditoria e encerra sem alterar os dados.

**E2. Nenhuma linha aceita (passo 4):** o sistema exibe os motivos das rejeições, não oferece a confirmação, registra a falha na auditoria e encerra sem alterar os dados.

**E3. Falha na gravação (passo 6):** o sistema desfaz o lote, informa que nenhuma medição foi gravada, tenta registrar a falha na auditoria e encerra o caso.

## Pós-condições

**Em caso de sucesso:**
- As linhas aceitas estão gravadas com origem "importada".
- Cada interface mantém no máximo 50 medições, as de data mais recente (RN16).
- A saúde das interfaces e dos ativos afetados reflete a medição mais recente (RN08, RN09).
- A importação está registrada na auditoria, com quem, quando e o registro afetado (RC05).

**Em caso de cancelamento ou exceção:**
- Medições e saúde não são alteradas pela importação.
- Nas exceções E1 a E3, a falha e o motivo ficam na auditoria, quando a gravação for possível.
