
# Olá, sou o Yago!

Desenvolvedor Backend .NET com 10 anos de experiência em C# e .NET, sempre em sistemas regulados e críticos: saúde suplementar e previdência pública (RPPS).

### 🏥 Experiência
Saúde suplementar · Unimed FESP (squad de integração)
Integração no ecossistema Unimed: desenvolvi e mantive APIs REST multi-tenant em .NET 8 e .NET 10 que conectam os sistemas da Federação a cerca de 40 Unimeds singulares, publicadas e monitoradas no Sensedia API Management, com mais de 150 mil requisições por dia.
De monólito WCF para microsserviços: participei da migração de cerca de 28 módulos dos sistemas satélite, saindo de serviços WCF/SOAP acoplados para microsserviços REST independentes, conteinerizados e com deploy próprio. A migração preservou contratos, DTOs e regras de negócio, sem quebrar os consumidores.
Integração com legado Progress: conectei .NET ao Progress/OpenEdge via Open4GL, mapeando regras implícitas do legado para evitar regressões.
Mensageria e cache: usei RabbitMQ para comunicação assíncrona entre os serviços de integração e Redis como cache distribuído de dados de beneficiários, com TTL e chaves isoladas por tenant, reduzindo chamadas ao legado.
GraphQL: na agenda médica, permitindo que o frontend busque médico, especialidades, horários e unidades em uma única requisição.
Observabilidade: monitoramento das integrações no Datadog APM, com rastreamento distribuído entre serviços para encontrar gargalos e falhas.
DevOps: pipelines de CI/CD no Azure DevOps com Docker e Kubernetes, versionamento de APIs e fluxo de branches de feature, hotfix e release.
Qualidade e segurança: correção de incidentes em produção e de vulnerabilidades (CVE), testes com xUnit, validações com FluentValidation e documentação técnica.
Previdência pública · Vixprev (sistemas para RPPS)
Módulos de folha de pagamento de servidores ativos, aposentados e pensionistas em C# (.NET MVC) e MySQL.
Benefícios previdenciários, perícia médica, prova de vida e integração com o eSocial.
Entregas completas, do levantamento de requisitos à implantação em produção, e integração com APIs externas da gestão previdenciária pública.


### 🛠️ Stack
Backend:	C#, .NET 10, .NET 8, ASP.NET Core, Minimal API, EF Core, Dapper, MediatR, FluentValidation
Arquitetura:	DDD, CQRS, Clean Architecture, SOLID, Design Patterns, microsserviços, multi-tenancy
Integração:	REST, GraphQL, RabbitMQ, Sensedia API Management
Dados:	SQL Server, PostgreSQL, Oracle, MySQL, Redis
Cloud e DevOps:	Azure DevOps, Docker, Kubernetes, Terraform, AWS, Datadog
Segurança e testes:	OIDC, OAuth2, JWT, Entra ID, Keycloak, xUnit, TDD, SonarQube
IA:	Claude, Ollama, LLMs comerciais e locais, roteamento entre modelos

### Interesses atuais

Tenho dedicado parte dos meus estudos à engenharia de software, arquitetura de sistemas e aplicação de inteligência artificial no desenvolvimento de soluções reais, buscando aprimorar continuamente minhas decisões técnicas e práticas de desenvolvimento.



- [orders-event-driven-dotnet](https://github.com/yagogabrielfso/orders-event-driven-dotnet): pedidos entre dois serviços via Kafka, com outbox, consumidor idempotente e tracing distribuído
- [support-ai-assistant](https://github.com/yagogabrielfso/support-ai-assistant): assistente de atendimento com RAG e function calling usando Microsoft.Extensions.AI, front em Angular
- [high-performance-api](https://github.com/yagogabrielfso/high-performance-api): API de catálogo com cache em duas camadas, paginação por cursor, resiliência nas chamadas externas e duas réplicas atrás de um balanceador
- [async-import-pipeline](https://github.com/yagogabrielfso/async-import-pipeline): importador de CSV com Channels, IAsyncEnumerable, pipeline de etapas com delegates e relatórios em LINQ
- [ged-multitenant-api](https://github.com/yagogabrielfso/ged-multitenant-api): GED multi-tenant com isolamento por tenant via OIDC, concorrência otimista e CQRS leve (EF Core + Dapper)
- [csharp-design-patterns](https://github.com/yagogabrielfso/csharp-design-patterns): padrões GoF aplicados a casos de e-commerce, com testes

### Contato
yago.francaoliver@gmail.com
