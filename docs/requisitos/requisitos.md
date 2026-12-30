# Inventário e Saúde de Rede — Etapa 1: Requisitos e Regras

Versão 1.3 (congelada) · 29/12/2026 · Projeto individual

## Visão e escopo da v1

O sistema responde a três perguntas sobre uma rede: **o que existe, onde está e como está se comportando**. O núcleo é genérico e serve a laboratórios, escritórios, clínicas, lojas e redes domésticas avançadas.

**Dentro da v1:** cadastro hierárquico de locais, ativos e interfaces; registro de saúde; ocorrências; perfis com mascaramento; trilha de auditoria; persistência simulada em JSON local.

**Fora da v1:** descoberta automática de rede, ping ou SNMP em tempo real, notificações, múltiplas organizações e autenticação real.

**Arquitetura local:** Node.js e React, com persistência em JSON por meio de um servidor ou adaptador de repositório. Scripts auxiliares em Python geram arquivos CSV ou JSON de medições para importação controlada. O ambiente de desenvolvimento das etapas de implementação é o VS Code. Antes da implementação, as telas são prototipadas no Figma.

O navegador não executa ping (ICMP) nem consultas SNMP. Por isso, na v1 as medições são **digitadas ou importadas de arquivos**, inclusive os gerados pelos scripts Python.

**Prioridades:** **E** = essencial (sem ele não há MVP) · **I** = importante · **D** = desejável (primeiro a ser cortado).

## Termos

- **Ativo:** equipamento de rede inventariado.
- **Raiz e unidade:** a raiz é o local sem pai; a unidade é a raiz com todos os seus sublocais.
- **Habilitado e inativado:** situação de um cadastro, disponível ou não para uso.
- **Desativado:** situação de um ativo retirado do inventário.
- **Operacional:** estado de saúde de quem responde dentro dos limites.

## Atores

- **Administrador:** responde pela base, pelos usuários e pelas configurações.
- **Técnico:** mantém ativos, interfaces, medições e ocorrências.
- **Leitor:** consulta a situação da rede, com dados sensíveis restritos.
- **Sistema:** executa ações automáticas, como calcular a saúde, mascarar e auditar.

Nas tabelas, **Todos** significa Administrador, Técnico e Leitor. As permissões detalhadas estão na Seção 4. Os scripts Python não são atores: geram arquivos que o Administrador ou o Técnico importam.

## 1. Requisitos Funcionais

### Locais

| ID | Requisito | Ator(es) | Prior. |
| --- | --- | --- | --- |
| RF01 | Cadastrar, editar e inativar locais com nome, tipo (escolhido entre os cadastrados, RF24), local pai (vazio na raiz) e, na raiz, código da unidade, respeitando o máximo de 3 níveis (RN01). | Administrador | E |
| RF02 | Exibir a hierarquia de locais e permitir navegar por ela, mostrando os ativos de um local e de seus sublocais. | Todos | E |
| RF24 | Cadastrar, editar, inativar e reativar tipos de local e de ativo, com nome e descrição opcional. Tipos iniciais de local: unidade, prédio, sala, setor, rack, bancada e outro. De ativo: estação, servidor, switch, roteador, access point, impressora, câmera, PDV e outro. | Administrador | E |

### Ativos e interfaces

| ID | Requisito | Ator(es) | Prior. |
| --- | --- | --- | --- |
| RF03 | Cadastrar e editar ativos com nome, tipo (escolhido entre os cadastrados, RF24), local, fabricante, modelo, patrimônio ou série, criticidade (baixa, média ou alta), situação e notas técnicas. O Técnico alterna a situação apenas entre em uso e em manutenção; desativar e reativar seguem o RF04. | Administrador, Técnico | E |
| RF04 | Desativar e reativar um ativo, preservando seu histórico. | Administrador | E |
| RF05 | Cadastrar, editar e inativar interfaces (uma ou mais por ativo): nome, meio (cabo, Wi-Fi, fibra), MAC, tipo de endereçamento (fixo ou DHCP), IP e prefixo (opcionais em DHCP), VLAN opcional e indicação de interface principal. | Administrador, Técnico | E |
| RF06 | Listar ativos com busca textual, filtros (local, tipo, saúde, situação, criticidade), ordenação e paginação. | Todos | E |
| RF07 | Exibir a ficha do ativo com dados, interfaces, saúde atual, medições e ocorrências. | Todos | E |

### Saúde

| ID | Requisito | Ator(es) | Prior. |
| --- | --- | --- | --- |
| RF08 | Registrar uma medição por interface: data e hora, alcançável (sim ou não), latência, perda de pacotes, origem (manual ou importada, preenchida pelo sistema) e observação. A medição é validada antes da gravação (RN14 e RN15); se inválida, é recusada com o motivo. | Administrador, Técnico | E |
| RF08b | Importar medições em lote de arquivo CSV ou JSON gerado por script Python, com prévia e confirmação. Arquivo ilegível ou com formato ou versão incompatível é rejeitado por inteiro. Nos demais, cada linha é validada (RN14 a RN17) e as aceitas são gravadas em lote (transação de lote das válidas: se a gravação falhar, nenhuma é gravada). Uma linha com a mesma interface e a mesma data e hora de uma medição existente, ou de outra linha do arquivo, é rejeitada. Um relatório lista linhas aceitas, rejeitadas e descartadas pelo limite de histórico, com o motivo. | Administrador, Técnico | I |
| RF09 | Calcular a saúde da interface e do ativo a partir da última medição, conforme RN06 a RN09. | Sistema | E |
| RF10 | Exibir um painel com totais por estado de saúde e por local, destacando ativos de criticidade alta com problema. | Todos | I |
| RF11 | Permitir configurar os limites de latência, perda e validade da medição. | Administrador | D |

### Ocorrências

| ID | Requisito | Ator(es) | Prior. |
| --- | --- | --- | --- |
| RF12 | Abrir ocorrência vinculada a um ativo, com título, descrição, tipo (incidente ou manutenção), severidade (baixa, média, alta ou crítica) e responsável opcional (usuário habilitado com perfil Técnico ou Administrador). A ocorrência nasce Aberta, com autor e data preenchidos pelo sistema. | Administrador, Técnico | E |
| RF13 | Atualizar a ocorrência e registrar comentários (com autor e data) e mudanças de estado, mantendo o histórico. Passar para Em andamento exige responsável. | Administrador, Técnico | E |
| RF14 | Listar ocorrências com filtros por estado, severidade, ativo, local e período. | Todos | I |

### Acesso, auditoria e dados

| ID | Requisito | Ator(es) | Prior. |
| --- | --- | --- | --- |
| RF15 | Selecionar um usuário fictício para entrar no sistema (login simulado) e aplicar seu perfil. | Todos | E |
| RF16 | Cadastrar e inativar usuários, com nome, identificador único, perfil e situação (habilitado ou inativado). | Administrador | I |
| RF17 | Mascarar dados sensíveis conforme o perfil e permitir revelação temporária a quem tiver permissão. | Sistema (mascara); Administrador, Técnico (revelam) | E |
| RF18 | Registrar e consultar a trilha de auditoria, com filtros por usuário, ação e período. | Sistema (registra); Administrador (consulta) | I |
| RF19 | Exportar e importar a base em JSON, validando o arquivo antes de substituir os dados. | Administrador | E |
| RF20 | Exportar o inventário filtrado em CSV, respeitando o mascaramento. | Administrador, Técnico | D |

### Topologia (incremento final da v1)

| ID | Requisito | Ator(es) | Prior. |
| --- | --- | --- | --- |
| RF21 | Cadastrar, editar e inativar ligações entre interfaces de ativos. Ligações por cabo ou fibra usam um cabo cadastrado (RF25). | Administrador, Técnico | I |
| RF22 | Visualizar a topologia de uma unidade como grafo, com a saúde de cada ativo indicada por cor e texto. | Todos | I |
| RF23 | Analisar a topologia: componentes conexos, pontos de articulação, pontes e simulação da falha de um ativo ou ligação, mostrando os grupos que ficam separados. | Administrador, Técnico | I |
| RF25 | Cadastrar, editar, inativar, reativar e consultar cabos (meio: cabo ou fibra), com código sugerido a partir do código da unidade (ex.: MTZ-ENL-0007) e editável, busca pelo código atual ou anterior e histórico de ligações e de códigos. | Administrador, Técnico | I |

### Decisões e adiamentos

- **Medições:** manter histórico com as 50 mais recentes por interface.
- **Ligações entre ativos** (porta do switch conectada a qual estação): incluídas na v1 como incremento final, com cadastro manual e registro em ADR.
- **Corte de emergência:** se as férias apertarem, saem primeiro os RF21 a RF23 e RF25 (incremento final), depois RF20 e RF11, e por fim RF10.

* **Monitor de recursos** (CPU, memória, disco e tráfego por script Python): evolução após o grafo, incluída se o andamento permitir. Mede equipamentos, não a atividade das pessoas.

## 2. Requisitos Não Funcionais

| ID | Categoria | Requisito verificável |
| --- | --- | --- |
| RNF01 | Desempenho | Com 500 ativos, 1.000 interfaces e 5.000 medições, listagens e filtros respondem em até 500 ms na máquina de desenvolvimento. |
| RNF02 | Usabilidade | A partir do painel, chegar à ficha de um ativo com problema em até 3 cliques. |
| RNF03 | Usabilidade | Formulários validam os campos e indicam o erro junto a cada um, sem perder o que foi digitado. |
| RNF04 | Acessibilidade | Saúde indicada por cor **e** texto ou ícone; navegação por teclado; contraste mínimo WCAG AA. |
| RNF05 | Responsividade | Utilizável a partir de 360 px de largura, para consulta junto ao rack. |
| RNF06 | Manutenibilidade | Separar interface, regras de domínio e acesso a dados. O acesso ocorre por um contrato de repositório, com adaptador JSON no Node.js e alternativa em memória para testes; a troca por outra persistência ou API não exige reescrever as telas. |
| RNF07 | Testabilidade | Regras de saúde, validações de rede e permissões têm testes automatizados. |
| RNF08 | Integridade | O JSON tem versão de esquema, chaves únicas e estáveis e referências verificadas na carga e na importação. |
| RNF09 | Integridade | Falha de importação (esquema incompatível, referência quebrada ou arquivo inválido) gera rejeição com mensagem clara, sem sobrescrever a base atual. Na importação em lote de medições, linhas rejeitadas não são gravadas (RF08b). |
| RNF10 | Redes | Validar IPv4, prefixo CIDR, MAC e VLAN (1 a 4094) e gravar o MAC em formato único. |
| RNF11 | Redes | Documentar a relação entre os dados e os conceitos das camadas 1 a 3, além do significado de latência e perda. |
| RNF12 | Portabilidade | Executar localmente com Node.js e React, nas versões atuais de Chrome e Firefox, sem internet após a instalação. |
| RNF13 | Privacidade | O repositório contém somente dados fictícios; nenhuma topologia real é versionada. |
| RNF14 | Documentação | Cada decisão relevante gera um ADR e cada requisito implementado é rastreável a tela ou teste. |

| ID | Categoria | Requisito verificável |
| --- | --- | --- |
| RNF15 | Manutenibilidade | Os algoritmos de grafos são implementados na camada de domínio, com testes; bibliotecas externas servem apenas para o desenho. |
| RNF16 | Desempenho | O grafo de uma unidade com 200 ativos é exibido em até 2 s na máquina de desenvolvimento. |
| RNF17 | Segurança | A API Node verifica as permissões de cada operação e mascara os dados sensíveis antes de enviá-los; revelar um dado é uma requisição própria e auditada. |
| RNF18 | Segurança | O servidor aceita conexões somente da própria máquina. |
| RNF19 | Segurança | A importação recusa arquivos acima do limite: medições, 5 MB e 10.000 linhas; base completa, 20 MB. |
| RNF20 | Segurança | Na exportação CSV, textos iniciados por =, +, -, @, tabulação ou quebra de linha são neutralizados para não serem executados como fórmula. |

### Decisões e adiamentos

- **Persistência:** JSON local acessado pela camada Node.js, por meio do adaptador de repositório.
- **IPv6:** adiado para uma versão futura do sistema, com o campo previsto no modelo.

## 3. Regras de Negócio

| ID | Regra |
| --- | --- |
| RN01 | A hierarquia de locais tem no máximo 3 níveis (ex.: Matriz → Sala → Rack) e não admite ciclos. O local sem pai é a raiz e representa uma unidade, identificada por um código obrigatório e único (2 a 10 caracteres de A a Z e 0 a 9, gravados em maiúsculas, ex.: MTZ ou FIL1), inclusive entre unidades inativadas. A unidade compreende a raiz e todos os seus sublocais. |
| RN02 | Local com sublocais habilitados ou com ativos não desativados não pode ser inativado. |
| RN03 | Todo ativo pertence a exatamente um local e tem no máximo uma interface principal. |
| RN04 | MAC é único entre interfaces habilitadas; interfaces inativadas preservam o histórico e não bloqueiam o reuso. IP fixo é único entre interfaces habilitadas **da mesma unidade**. Em interfaces DHCP, o IP é opcional. Reativar uma interface ou mudar o ativo de unidade exige nova verificação de unicidade. |
| RN05 | **Situação** (em uso, em manutenção, desativado) é informada por uma pessoa. **Saúde** (operacional, degradado, offline, desconhecido) é calculada. |
| RN06 | Interface offline: última medição não alcançável ou com 100% de perda. |
| RN07 | Interface degradada: alcançável, com latência acima de 100 ms ou perda acima de 2% (valores iniciais, ajustáveis). |
| RN08 | Saúde desconhecida: sem medição ou com a última há mais de 24 horas. Essa condição prevalece sobre RN06 e RN07. Se nenhuma das três se aplicar, a interface está operacional. |
| RN09 | Saúde do ativo, pela primeira condição verdadeira: (1) sem interface principal → desconhecido; (2) principal offline → offline; (3) principal desconhecida → desconhecido; (4) principal degradada → degradado; (5) principal operacional e alguma secundária degradada ou offline → degradado; (6) caso contrário → operacional. Interfaces inativadas não entram no cálculo. |
| RN10 | Ativo em manutenção não entra nos alertas do painel; ativo desativado não recebe novas medições. |
| RN11 | Estados da ocorrência: Aberta → Em andamento → Resolvida. Aberta ou Em andamento podem ser canceladas; Resolvida pode ser reaberta com justificativa e volta para Em andamento. Cancelada é um estado final. |
| RN12 | Resolver uma ocorrência exige a descrição da solução. |
| RN13 | Locais, ativos, interfaces, usuários e tipos são inativados, nunca excluídos fisicamente pela interface. Desativar um ativo inativa suas interfaces. Reativar o ativo não as reativa: cada uma é reativada manualmente, com nova verificação de unicidade (RN04), e não volta como principal se já houver outra. Na v1, locais e usuários inativados não são reativados. |
| RN14 | Não há duas medições da mesma interface com a mesma data e hora, sejam manuais ou importadas. A comparação considera o instante, independentemente do fuso informado. |
| RN15 | Medição válida: data e hora não futuras; perda entre 0 e 100%; latência maior ou igual a zero, obrigatória se alcançável e vazia se não alcançável. Alcançável exige perda menor que 100%; não alcançável implica perda de 100%. |
| RN16 | Cada interface mantém as 50 medições com data e hora mais recentes, independentemente da ordem de registro. As mais antigas são descartadas. |
| RN17 | Cada linha importada identifica a interface pelo identificador estável ou pelo MAC de uma interface habilitada. Interface inexistente ou inativada, ou ativo desativado, rejeita a linha. |

| ID | Regra de topologia |
| --- | --- |
| RN18 | Uma ligação une interfaces habilitadas de dois ativos diferentes da mesma unidade, sem repetir o mesmo par. Interface de cabo ou fibra tem no máximo uma ligação habilitada; interface Wi-Fi pode ter várias. Ligação por cabo ou fibra referencia um cabo habilitado da mesma unidade; ligação sem fio não tem cabo. Um cabo tem no máximo uma ligação habilitada. |
| RN19 | Inativar uma interface, ou mudar de unidade apenas uma das pontas de uma ligação, inativa as ligações afetadas, que não são reativadas automaticamente. |
| RN20 | No grafo, ativos não desativados são vértices e ligações habilitadas são arestas não direcionadas. Ciclos são permitidos, pois representam redundância. |
| RN21 | O nome do tipo é único entre os tipos de local e entre os tipos de ativo, comparado sem diferenciar maiúsculas, acentos e espaços extras. Tipo inativado não é oferecido em novos cadastros e permanece nos existentes. |
| RN22 | Mover um local respeita o limite de níveis. Se ele passar a outra unidade, o sistema verifica antes a unicidade de IP (RN04) e de códigos de cabo (RN23); havendo conflito, recusa a mudança inteira e lista os conflitos. Sem conflito, ligações com as duas pontas no trecho movido são preservadas e seus cabos passam à nova unidade; ligações com só uma ponta movida são inativadas (RN19). Um sublocal que vira raiz recebe um código; uma raiz que vira sublocal deixa de ter código. |
| RN23 | O código do cabo é único na unidade, considerando cabos inativados e códigos anteriores, sem diferenciar maiúsculas nem espaços extras, e nunca é reutilizado. Alterar o código guarda o anterior, com data e autor. Mudar o código da unidade não altera os códigos de cabo existentes. Cabo com ligação habilitada não pode ser inativado. |

### Decisões e adiamentos

- Situação é separada de saúde: um equipamento em manutenção continua podendo estar offline ou ativo.
- Limites de latência por tipo de ativo ficam para uma versão futura.

## 4. Confidencialidade e Acesso

### Perfis

- **Administrador:** responde pela base, pelos usuários e pelas configurações.
- **Técnico:** mantém ativos, interfaces, medições e ocorrências.
- **Leitor:** consulta a situação da rede sem ver detalhes técnicos sensíveis, como um gestor ou o responsável pela loja.

### Matriz de permissões

| Ação | Administrador | Técnico | Leitor |
| --- | --- | --- | --- |
| Ver painel, locais e ativos | Sim | Sim | Sim |
| Ver IP, MAC e série | Sim | Sim | Mascarado |
| Ver notas técnicas | Sim | Sim | Não |
| Ver medições | Sim | Sim | Sem o campo de observação |
| Gerenciar locais | Sim | Não | Não |
| Gerenciar tipos de local e de ativo | Sim | Não | Não |
| Cadastrar e editar ativos e interfaces | Sim | Sim | Não |
| Desativar ou reativar ativo | Sim | Não | Não |
| Registrar medição | Sim | Sim | Não |
| Importar medições em lote | Sim | Sim | Não |
| Gerenciar ligações | Sim | Sim | Não |
| Gerenciar cabos | Sim | Sim | Não |
| Ver grafo da topologia | Sim | Sim | Sim, sem IP, MAC ou série |
| Analisar falhas e pontos críticos | Sim | Sim | Não |
| Ver ocorrências | Tudo | Tudo | Título, estado e severidade |
| Criar e atualizar ocorrências | Sim | Sim | Não |
| Gerenciar usuários e limites | Sim | Não | Não |
| Consultar auditoria | Sim | Não | Não |
| Exportar ou importar a base completa | Sim | Não | Não |
| Exportar CSV | Sim | Sim | Não |

Para Administrador e Técnico, “Sim” em IP, MAC e série significa mascarado por padrão, com revelação permitida (RC02 e RC03).

### Regras

| ID | Regra |
| --- | --- |
| RC01 | Tudo que não for explicitamente permitido é negado. |
| RC02 | Dados sensíveis aparecem mascarados por padrão, inclusive em listagens. Exemplos: IP 192.168.•••.•••, MAC com apenas os 3 primeiros octetos. |
| RC03 | Revelar um dado sensível é uma ação explícita, temporária e auditada. |
| RC04 | Para o Leitor, busca, ordenação e exportação não usam IP, MAC nem série, e nada pode permitir deduzir um valor mascarado. A busca textual considera somente os campos visíveis ao perfil. |
| RC05 | A auditoria registra quem, quando, ação e registro afetado; também registra login, revelação, importação e exportação, além das falhas de importação de medições, com o motivo. |
| RC06 | A interface não permite editar nem apagar a auditoria, e os registros não copiam valores sensíveis. |
| RC07 | Senhas, chaves Wi-Fi, comunidades SNMP e outras credenciais **não são armazenadas**, inclusive em notas, e os formulários alertam contra isso. Tokens, chaves de API e segredos de scripts ou importadores não podem constar em arquivos JSON versionados no Git. |
| RC08 | Usuário inativado não entra no sistema. Deve existir sempre ao menos um Administrador habilitado. |

### Limite de segurança da v1

O controle de acesso da v1 é **uma simulação**: quem tiver acesso ao computador pode abrir o JSON ou as ferramentas do navegador e ver tudo, inclusive alterar a auditoria. Ele serve para modelar e demonstrar as regras. Proteção real exige que um backend autentique, filtre os dados antes de enviá-los e guarde a auditoria. Por isso, não use a v1 com dados de clientes.

**Nota para ADR:** a camada Node.js melhora a fronteira de validação e persistência. Ainda assim, a v1 continua sendo uma simulação local, sem autenticação real nem imutabilidade criptográfica da auditoria.

### Decisões e adiamentos

- **Perfil Auditor** (somente leitura, com acesso à trilha): útil para a futura consultoria, adiado para manter três perfis.
- **Acesso por unidade** (técnico que só vê a própria filial): importante em produção, mas fora da v1.
- **LGPD:** nomes de usuários e de responsáveis, além de identificadores ligados a uma pessoa, podem ser dados pessoais. Com dados fictícios o risco é mínimo; antes de um uso real, isso precisa ser reavaliado.

## Decisões para congelar a Etapa 1

| Nº | Decisão | Definição |
| --- | --- | --- |
| 1 | Arquitetura e persistência | Node.js e React, com JSON local via adaptador de repositório |
| 2 | Medições | Até 50 por interface, com importação CSV ou JSON (RF08b) |
| 3 | Ligações e grafos | Na v1, como incremento final (RF21 a RF23 e RF25) |
| 4 | Perfis | Administrador, Técnico e Leitor |
| 5 | IPv6 | Adiado para uma versão futura do sistema |
| 6 | Situação e saúde | Separadas |
| 7 | Monitor de recursos | Evolução após o grafo, incluída se o andamento permitir |

Com esta versão congelada, o projeto segue para a Etapa 2, o Diagrama de Casos de Uso.

## O que mudou da v0.1 para v1.0

- **Stack:** definidos Node.js, React, adaptador de repositório, scripts Python e VS Code (escopo, RNF06, RNF12).
- **Prioridades:** RF19 passou de I para E; RF10, RF14, RF16 e RF18 permanecem I.
- **Importação:** novo RF08b (I) e nova linha na matriz de permissões.
- **Locais:** hierarquia limitada a 3 níveis (RF01, RN01).
- **Interfaces:** inativação incluída; unicidade de MAC e IP fixo vale entre interfaces ativas; IP e prefixo opcionais em DHCP (RF05, RN04, RN13).
- **Saúde:** RN09 reescrita com ordem de precedência, incluindo principal desconhecida ou degradada.
- **Integridade:** RNF08 e RNF09 passam a cobrir a importação.
- **Acesso:** RC04 alinhada ao Leitor, RC07 ampliada para segredos no Git e nota sobre o significado de “Sim” na matriz.
- **Segurança:** nota para ADR sobre os limites da camada Node.js.
- **Fechamento:** pontos em aberto convertidos em decisões e adiamentos.

* **Medições:** duplicidade, validade, limite de 50 e identificação na importação viraram regras (RF08b, RN14 a RN17).
* **Ciclo de vida:** desativar um ativo inativa suas interfaces; reativação e mudança de unidade revalidam a unicidade; reativar um ativo não reativa suas interfaces (RN04, RN13).

- **Atores:** declarados antes da Seção 1 e indicados em cada RF; a matriz define que o Leitor vê medições sem o campo de observação.

* **Topologia:** grafos como incremento final da v1 (RF21 a RF23, RNF15, RNF16, RN18 a RN20 e matriz).
* **Evolução:** monitor de recursos registrado como possível inclusão posterior.

## O que mudou da v1.0 para v1.1

- **Medições:** validação explícita no RF08; alcançável exige perda menor que 100% (RN15).
- **Saúde:** desconhecido prevalece sobre offline e degradado (RN08).
- **Situação:** o Técnico alterna apenas entre em uso e em manutenção (RF03).
- **Ocorrências:** responsável é um usuário ativo (RF12); reabertura volta para Em andamento e Cancelada é final (RN11).
- **Auditoria:** falhas de importação passam a ser registradas (RC05).
- **Nomenclatura:** itens adiados citam versão futura do sistema.
- **Valores definidos:** tipos de local e de ativo, criticidade e severidade (RF01, RF03, RF10, RF12, RN01).
- **Ocorrências e usuários:** estado inicial, autoria, responsável e dados do usuário (RF12, RF13, RF16).
- **Processo:** protótipo no Figma antes da implementação; locais e usuários inativados não são reativados (RN13).

## O que mudou da v1.1 para v1.2

- **Ligações:** código de enlace para etiquetagem, com busca (RF21, RN18).

## O que mudou da v1.2 para v1.3

- **Raiz:** local sem pai, com código de unidade único; não depende mais do tipo (RF01, RN01, RN22).
- **Tipos:** local e ativo passam a ter tipos cadastráveis (RF24, RN21, RN13 e matriz).
- **Vocabulário:** "ativo" nomeia o equipamento; cadastros são "habilitados" e a saúde boa é "operacional" (seção Termos, RF12, RF16, RN02, RN04, RN05, RN08, RN09, RN17, RN18, RN20, RC08).
- **Cabos:** novo cadastro, dono do código de etiqueta, com histórico (RF21, RF25, RN18, RN23 e matriz).
- **Movimentação:** mudança com conflito é recusada por inteiro e ligações movidas juntas são preservadas (RN19, RN22).
- **Comparação:** regras para nomes de tipos e códigos de unidade e de cabo (RN01, RN21, RN23).
- **Segurança:** verificação na API, acesso só local, limite de importação e proteção do CSV (RNF17 a RNF20).
