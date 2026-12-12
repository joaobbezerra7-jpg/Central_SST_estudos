
Termo: Monólito Modular
Definição curta: Arquitetura de software que mantém o sistema em um unica unidade de implantação,mas mantém o código interno separado por módulos,que se comunicam através de contratos internos(interfaces de memória) 
Onde aparece: Aparece na integração entre os módulos da Central SST, como ocorrência,risco,dashboard,etc
Como eu explicaria em reunião: Sistema dividido em módulos mas implantados como uma unidade

Termo: Cliente - Servidor
Definição curta: Modelo de comunicação onde clientes fazem requisições em servidores,que  processam e retornam a reposta por mensagens,usando protocolos
Onde aparece: Busca de dados dos funcionários, solicitação de análise de uma inspeção
Como eu explicaria em reunião: Comunicção em que um lado pede e outro responde

Termo: API REST
Definição curta: Estilo arquiitetural para expor recursos via enpoints com protocolos,geralmente sobre HTTP  e JSON
No projeto, temos duas API´s Rest: a principal e a de IA
Onde aparece: API´S de IA que serão implantadas
Como eu explicaria em reunião: Contrato onde  frontend conversa com o backend,usando http,mas com estilo padronizado

Termo: ADR (Architecture Decision Record)
Definição curta: Registro de decisões relevantes sobre arquitetura do software,incluindo contexto,alternativas,decisões,justificativas e consequências
Onde aparece: Decisões sobre stacks, requisitos
Documento que explica o motivo deas decisões técnicas,evitamos esquecimento dessas decisões

Termo: Débito (política de recuperação)
Definição curta: Registro dividas acumuladas,com custo crescente proporcional ao tempo que se passa. Isso existe para saber quais módulos ainda precisam ser fechados
Onde aparece: Nos meus estudos
Divids acumuladas do projeto,com "juros" acumulativos,ode fica cada vez mais caro para pagar

Termo: Glossário Técnico do lider
Definição curta: Documento que explica em campos os termos técnicos que aparecem, servindo como isntruções de lidernça para oritentações e comprensão sobre esss terminologias

Onde aparece: Nos estudos
Como eu explicaria em reunião: Um documento com o significado dos termos técnicos

Decisões técnicas do Central SST

1: Porque usar monolito modular?
--> Pois assim reduzimos a complexidade de integração e implantaão no MVP,mantendo fronteiras claras entre os módulos.
A aletrnativa de usar microsserviços foi descartada pela compexidade imcompativel considerando o time e o prazo
O custo é separar bem cada funcionalidade dos modulos, para evitar que ele vire um monolito bagunçado
Quando Revisitar?
--> Vou revisitar se o MVP exigir escalabilidade independente de módulos

2: Qual a diferença entre o uso de C# e de Pythonno backend?
--> O C# é o núcleo do sistema,onde deve ter as  regras de negócio do sistema (autenticação,API,autorização,etc), enquanto pythn será usado para os recursos de IA via REST/JSON,onde não é uma segunda aplicaçã de negócio
Custo: a integração adiciona ponto de falha (se Python cair, IA fica indisponível) e exige contrato REST bem definido.
Quando revisitar?
--> Vou revisitar se a IA crescer a ponto de justificar um serviço independente

3: Por que não usar docker no MVP?
--> Para permitir reduzir complexidade e ter mais foco no desenvolvimento do sistema,onde eles serão isntaaldos localmente. Docker é uma evolução natural e posterior
Alternativa descartada: usar Docker desde o início — rejeitada por adicionar complexidade incompatível com o prazo e o tamanho da equipe.
Quando revisitar?
--> Docker entra quando a equipe precisar padronizar ambientes ou preparar implantação — provavelmente após o MVP.
