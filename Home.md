# Plataforma interna de ideias

Aplicação web interna onde qualquer pessoa da área de TI e produto propõe uma ideia e
vota nas dos outros. O resultado é uma lista pública ordenada por apoio real.

O propósito é promover iniciativa e colaboração. As ideias mais votadas servem para a
equipa aprender e explorar em conjunto, não para alimentar um backlog de entrega.
Ninguém se compromete a construir o que ganha, e isso é intencional.

## Estado

Fase de planeamento. Ainda não existe código. O briefing está fechado e a arquitetura
está decidida e documentada.

O nome de produto ainda não foi escolhido. `IdeaBoard` é um nome de trabalho usado
apenas como identificador de código, em namespaces, caminhos e no nome do site do IIS.

## Por onde começar

Comece pelo [Briefing](Briefing), que define o porquê e o âmbito. As páginas seguintes
assumem que ele já foi lido.

| Página | Para quê |
|---|---|
| [Briefing](Briefing) | Problema, objetivo, produto mínimo, o que fica de fora, riscos assumidos |
| [01. Arquitetura](01-Arquitetura) | Visão geral do sistema, estrutura da solução, fluxo de um pedido |
| [02. Especificação funcional](02-Especificacao-Funcional) | As quatro funcionalidades em detalhe, ecrãs, regras e validações |
| [03. Modelo de dados](03-Modelo-de-Dados) | Entidades, índices, configuração EF Core, migrações |
| [04. Requisitos não funcionais e segurança](04-Requisitos-Nao-Funcionais-e-Seguranca) | Carga, desempenho, segurança, privacidade, retenção |
| [05. Plano de entrega](05-Plano-de-Entrega) | Fases, pré requisitos e dependências externas |
| [06. Operação e publicação](06-Operacao-e-Publicacao) | Entra ID, IIS, backup, métricas, correções manuais |
| [07. Plano de verificação](07-Plano-de-Verificacao) | Estratégia de testes e verificação manual antes do lançamento |
| [Registos de decisão](ADR) | Uma decisão por página, com alternativas e consequências |

## Resumo técnico

| | |
|---|---|
| Plataforma | .NET 10 (LTS) |
| Aplicação | ASP.NET Core Razor Pages, renderização no servidor |
| Dados | EF Core sobre SQLite |
| Autenticação | Microsoft Entra ID por OpenID Connect |
| Publicação | IIS num servidor interno, hosting in-process |
| Testes | xUnit, mais Playwright para os testes ponta a ponta |

## Decisões ainda em aberto

Registadas aqui para não desaparecerem. Nenhuma delas bloqueia o arranque da Fase 1,
com exceção da primeira.

* **Nome de produto e identificador de código.** Tem de ficar decidido antes de criar
  a solução, porque depois fica espalhado por namespaces e caminhos.
* **Valores alvo dos critérios de sucesso.** O briefing pede que sejam fixados pela
  equipa antes do lançamento.
* **Necessidade de client secret no registo do Entra ID.** A confirmar num spike
  curto, conforme [ADR-003](ADR-003-autenticacao-entra-id).
