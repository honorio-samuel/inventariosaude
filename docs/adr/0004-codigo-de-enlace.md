# ADR 0004: Código de enlace para etiquetagem de cabos

- **Status:** Aceito
- **Data:** 27/12/2026

## Contexto

Cabos sem identificação dificultam a manutenção, pois não se sabe onde está a outra ponta.

## Decisão

Cada ligação tem um código de enlace, sugerido pelo sistema e editável, único entre as ligações ativas da unidade, com busca por código (RF21, RN18).

## Consequências

Pequeno acréscimo ao incremento de grafos, sem novo caso de uso. A identificação física das pontas continua sendo feita pelo técnico. Impressão de etiquetas e QR code ficam para depois.