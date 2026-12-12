O que aprendi:
- HTTP, métodos, status codes, JSON, API REST, CORS
- Os dois pares cliente-servidor no Central SST
- Como diagnosticar problemas de integração

O que decidi:
- Contratos de API decididos com o time
- A modelagem do Central SST mudou: 5 módulos (Chamados, Ocorrências, Riscos, Medidas, Indicadores)
- O fluxo principal é Chamado → Avaliação → Ocorrência → Risco → Medida
- Os 29 ADRs são a referência das decisões do projeto

Onde aparece no Central SST:
- Conexão Angular → ASP.NET Core → Python
- Fluxo Chamado → Ocorrência → Risco → Medida
- Permissões no código (3 perfis)
- IA efêmera (sem persistência)

O que ficou em aberto:
Nada