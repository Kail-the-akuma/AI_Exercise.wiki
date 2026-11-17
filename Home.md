# Plataforma interna de ideias

Aplicação web interna onde qualquer pessoa da área de TI e produto propõe uma ideia e
vota nas dos outros. O resultado é uma lista pública ordenada por apoio real.

O propósito é promover iniciativa e colaboração. As ideias mais votadas servem para a
equipa aprender e explorar em conjunto, não para alimentar um backlog de entrega.
Ninguém se compromete a construir o que ganha, e isso é intencional.

## Estado

**Em produção desde 17 de novembro de 2026.** A aplicação está publicada num servidor da
empresa, servida pelo IIS, com autenticação integrada do Windows, e foi usada por uma
pessoa real com identidade verdadeira.

Construída entre 4 e 17 de novembro de 2026. São 217 ficheiros C#, cerca de 21 600 linhas
contando testes, 282 testes de unidade e integração, 37 cenários ponta a ponta, e 27
registos de decisão.

`IdeaBoard` é o identificador de código, usado em namespaces, caminhos e no nome da
aplicação no IIS. O nome de produto em prosa continua por escolher.

> **Sobre os endereços e os nomes de máquina nesta documentação.** O servidor, o domínio e
> as aplicações vizinhas aparecem como marcadores, do género `SERVIDOR-APP` e
> `servidor-app.dominio.interno`, e não com os nomes verdadeiros. Onde a distinção entre a
> forma curta e a forma qualificada de um nome importa, os marcadores preservam-na, porque
> é a forma do nome que decide e não o nome.

## Por onde começar

Comece pelo [Briefing](Briefing), que define o porquê e o âmbito. As páginas seguintes
assumem que ele já foi lido.

| Página | Para quê |
|---|---|
| [Briefing](Briefing) | Problema, objetivo, produto mínimo, o que fica de fora, riscos assumidos |
| [01. Arquitetura](01-Arquitetura) | Como está construída, e porquê assim |
| [02. Especificação funcional](02-Especificacao-Funcional) | O que cada ecrã faz, e o que não faz |
| [03. Modelo de dados](03-Modelo-de-Dados) | Tabelas, chaves e invariantes |
| [06. Operação e publicação](06-Operacao-e-Publicacao) | Como se publica, como se corrige, o que nunca se toca |
| [07. Plano de verificação](07-Plano-de-Verificacao) | Os três níveis de teste e a lista que só uma pessoa pode fazer |

## Como foi construída

Este projeto foi um exercício de desenvolvimento assistido por IA. Uma pessoa, cinco
papéis de agente em sessões separadas, cada um dono de um conjunto de ficheiros e de mais
nenhum.

| Página | Para quê |
|---|---|
| [Post mortem](Post-Mortem-Desenvolvimento-Assistido) | O que funcionou, o que correu mal, e o que o servidor ensinou em duas horas |
| [Os cinco papéis](08-Prompts-dos-Agentes) | As fronteiras de ficheiros e os encargos de cada papel |
| [Agentes e colaboração agêntica](Agentes-e-Colaboracao-Agentica) | A nota de método por trás da topologia |

## O âmbito, que é a regra mais importante

O briefing fixa quatro funcionalidades e exclui tudo o resto de forma deliberada. As
exclusões não são omissões nem oportunidades de melhoria, e a lista em vigor está no fim
do [02](02-Especificacao-Funcional).

Encolheu duas vezes, cada uma por decisão explícita de quem é dono do produto, registada
com data. Ter encolhido não a torna negociável.
