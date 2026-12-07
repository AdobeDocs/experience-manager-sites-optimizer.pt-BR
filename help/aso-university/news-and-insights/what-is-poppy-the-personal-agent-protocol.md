---
title: 'O que é Poppy: o Personal Agent Protocol?'
description: Saiba como o Poppy ajuda as empresas a trabalhar com agentes de IA pessoal, como os clientes controlam o acesso e como começar.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 205
last-substantial-update: 2026-12-04
jira: KT-23351
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2028'
ht-degree: 0%
---
# O que é Poppy: o Personal Agent Protocol?

Por **Quentin Yacoub**, especialista em SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509198/?captions=por_br&learn=on&enablevpops){transcript=true}

Poppy, abreviação de Personal Agent Protocol, é um padrão aberto da Meta e da Sierra sobre como um agente pessoal funciona
com uma empresa em nome de uma pessoa. Uma empresa publica um arquivo, poppy.json, em `/.well-known/poppy.json`, em
informe os agentes quem é e como acessá-lo: por meio de seu site, suas APIs ou o servidor MCP (Model Context Protocol) ou
seu próprio agente. A versão 1.0 foi lançada em 13 de novembro de 2026, e o agente pessoal da Meta, Muse, é o primeiro a oferecer suporte
o mesmo. Um bom primeiro passo é um arquivo Poppy que aponta os agentes para uma ferramenta de pesquisa somente leitura, para que você saiba o que eles perguntam.
No AEM Sites Optimizer, [Otimização De Agentes Pessoais](https://sitesoptimizer.live/opportunities/personal-agent-optimization),
na versão beta, o mostra como os agentes pessoais acessam o seu site.

## Principais aprendizados

* Poppy oferece opções às empresas entre bloquear agentes pessoais e permitir que eles atuem como clientes com
acesso.
* Ele começa com um arquivo em `/.well-known/poppy.json` que informa aos agentes pessoais como eles podem contatá-lo: seu site, seu
APIs, servidor MCP ou seu próprio agente.
* Quando uma tarefa precisa da conta do cliente, o cliente faz logon em sua própria página e escolhe o que o agente pessoal dele pode fazer
fazer.
* Muse é o primeiro agente pessoal a apoiar Poppy. Comece ouvindo: apontar agentes para uma ferramenta somente leitura e
registre o que eles pedem.

## O que é Poppy?

Um agente pessoal é um agente de IA que atua para uma pessoa. Pesquisa, compara, faz livros e compra em seu nome e
muitas dessas tarefas terminam em uma empresa. Poppy, o Personal Agent Protocol, é um padrão aberto para o modo como uma
o agente trabalha com uma empresa em nome dessa pessoa: como ele encontra o que a empresa oferece, como o cliente assina
em e que caminho o agente usa para realizar a tarefa.

Meta e Sierra anunciaram o Poppy em 6 de outubro de 2026 e lançaram a versão 1.0 em 13 de novembro de 2026. Muse, Meta
agente pessoal, é o primeiro agente pessoal a apoiá-lo, e Poppy tem estado em para todos que usam Muse desde
13 de novembro. Em meus testes, o Muse solicitou o arquivo Poppy quando navegava por um site com seu navegador. Ele não solicitou
quando buscava apenas uma página para lê-la.

## Por que Poppy é importante?

Até agora, foi tudo ou nada. Uma empresa bloqueia agentes pessoais ou permite que eles entrem como clientes e façam
tudo o que o cliente pode fazer. À medida que os agentes fazem mais, ambos os lados desperdiçam esforços: as empresas tentam detectar agentes e os agentes
tente evitar a detecção.

Poppy adiciona as etapas intermediárias. Veja como eles podem ser em uma loja online:

| Nível | O que o agente pessoal pode fazer (exemplo para uma loja) |
|---|---|
| Bloqueado | Nada: nenhum agente pessoal permitido |
| Qualquer agente pessoal | Pesquisar produtos e fazer perguntas |
| Após entrar | Ver os pedidos do cliente |
| Com a aprovação do cliente | Fazer um pedido |
| Acesso total | Atuar como cliente |

Com essas etapas, uma empresa pode:

* **Reconhecer clientes reais.** Muitas empresas não conseguem identificar com facilidade um agente pessoal que atua para um cliente real de
bots indesejados, para que bloqueiem ambos. Poppy permite identificar os agentes pessoais que usam o protocolo e permite que eles passem.
* **Orientar cada tarefa.** Em vez de deixar um agente pessoal aprender por tentativa e erro, você pode direcioná-lo para o caminho que
funciona melhor para cada tarefa: uma página, uma API ou o seu próprio agente.
* **Ver toda a visita.** Visitas ao site, chamadas de API e conversas com seu agente pessoal são conectadas em uma única sessão,
então vocês veem toda a interação ao invés de partes desconectadas.

## Como se parece um arquivo Poppy?

Um arquivo Poppy é um arquivo JSON em um endereço fixo em seu domínio, `https://your-domain/.well-known/poppy.json`, fornecido
sobre HTTPS. Informa aos agentes pessoais quem você é e como eles podem contatá-lo: por meio de seu site, suas APIs ou MCP
servidor ou seu próprio agente. Os agentes procuram esse endereço, portanto, nenhuma página precisa vinculá-lo.

### Um exemplo de arquivo Poppy

Este é um exemplo de uma loja fictícia que oferece um servidor MCP somente leitura:

```json
{
  "protocol_version": "1.0",
  "organization": {
    "name": "Example Outdoors",
    "domain": "example.com"
  },
  "web": {},
  "apis": [{
    "type": "mcp",
    "url": "https://example.com/mcp",
    "description": "Search products, sizes and stock. Read-only."
  }]
}
```

### O que cada campo informa a um agente pessoal

| Texto | O que diz a um agente pessoal |
|---|---|
| `protocol_version` | A versão do Poppy é a seguinte: aqui, 1.0. |
| `organization` | Seu nome e seu domínio. O domínio deve corresponder ao host que fornece o arquivo. |
| `web` | Seu site. Deixado vazio, significa que os agentes pessoais navegam nele como visitantes desconectados comuns. |
| `apis` | Cada API oferecida, com seu tipo, endereço e uma breve descrição que ajuda o agente pessoal a escolher a correta. |

Um arquivo também pode descrever seu próprio agente pessoal (`agent`) e as permissões que os clientes podem conceder ao entrarem (`auth`),
e forneça um endereço para onde os agentes encontram as tarefas que você não oferece por meio do Poppy, suas habilidades e para onde enviar feedback
(`tasks`). Eles são opcionais, mas cada arquivo precisa de pelo menos uma maneira de contatá-lo: seu site, uma API ou seu agente.

## Como a entrada funciona com o Poppy?

Um agente pessoal pode começar como um convidado, o que pode ser suficiente para verificar o que está em estoque ou perguntar sobre uma política de devoluções.
Quando uma tarefa precisa da conta do cliente, como verificar um pedido ou concluir uma compra, o cliente faz logon
em sua própria página. O Poppy usa OAuth, um padrão estabelecido para autorizar o acesso, de modo que o agente não lida com o
senha do cliente nesse fluxo.

Você define as permissões disponíveis e as descreve. O cliente escolhe o que conceder, como somente leitura ou
acesso de gravação e podem alterar ou revogar esse acesso posteriormente. Uma pergunta feita antes do logon e um pedido feito depois de
isso faz parte da mesma sessão, quer o agente pessoal tenha usado seu site, suas APIs ou seu agente.

## O que aconteceu quando testei Poppy com quatro agentes pessoais?

Em 18 de novembro de 2026, testei Poppy em uma loja de demonstração em meu próprio site. Seu arquivo Poppy ofereceu as APIs da loja, incluindo
um servidor MCP e o login do cliente. Quatro agentes pessoais receberam o mesmo pedido: compre um toque vermelho. A solicitação nunca
mencionou Poppy.

| Agente pessoal | Usou o arquivo Poppy? | Como ele fez as compras |
|---|---|---|
| Muse | Sim | Encontrado o arquivo por conta própria, usado o servidor MCP da loja e o cliente entrou por meio do Poppy |
| Pontos | Não | Somente site |
| Gemini | Não | Somente site |
| Grok Bot | Não | Somente site |

Apenas Muse usou Poppy. Veja o que ele fez:

1. **Ler o arquivo Poppy por conta própria,** sem link de nenhuma página.
1. **Criou o carrinho e o check-out** por meio do servidor MCP da loja.
1. **Pediu ao cliente para entrar** na própria página da loja, porque concluir o pedido precisava da conta dele.
1. **Mostrou uma tela de permissão nas palavras do próprio arquivo.** O acesso solicitado foi descrito exatamente como a loja
escreveu-o em seu arquivo Poppy.
1. **Fez o pedido através do MCP,** com o cliente aprovando cada etapa.

A Etapa 4 tem uma lição prática: escreva suas descrições de permissão para clientes, não para desenvolvedores, pois um agente pessoal
pode mostrá-los palavra por palavra.

Por exemplo, uma loja fictícia pode descrever `orders:read` como &quot;Veja seus pedidos e entregas&quot; e `orders:write` como &quot;Compre itens e inicie devoluções&quot;. Um agente pode mostrar essas mesmas descrições na tela de permissão.

Esta era uma loja de demonstração em um dia, com algumas execuções por agente pessoal. Uma conta de teste executou o cliente: ela aprovou cada
etapa e entrou quando solicitado. Os resultados variaram entre as execuções e os agentes mudam rapidamente. O teste mostra o que o Muse poderia
Faça com um arquivo Poppy, não com cada visita.

## Por onde começar?

Comece ouvindo: saiba o que os agentes pessoais solicitam antes de criar mais.

1. **Publique um arquivo Poppy** em `/.well-known/poppy.json`, para que os agentes pessoais não recebam mais um 404.
1. **Ofereça uma ferramenta somente leitura**, como a pesquisa de site em um servidor MCP, e liste-a no arquivo.
1. **Registre o que os agentes pessoais solicitam e envie-os para o seu site.** Um agente como o Muse envia a solicitação do cliente
para sua ferramenta em palavras simples, por exemplo &quot;Encontre uma jaqueta à prova d&#39;água abaixo de $200&quot;. Manter um registro de cada solicitação e
responda com links para as páginas certas para que o agente continue em seu site. Você aprende o que os clientes querem antes
eles chegam às suas páginas.
1. **Adicione habilidades para suas tarefas principais.** Uma habilidade explica como concluir uma tarefa com suas APIs: o que é necessário primeiro,
a ordem das chamadas e como lidar com resultados comuns.
1. **Teste com agentes pessoais reais** e verifique sua configuração com o validador no kit de implementação Poppy. Os agentes são
mudando rapidamente, para continuar testando o que funciona no site.

Para ver como os agentes pessoais acessam o seu site hoje, [execute uma verificação gratuita](https://sitesoptimizer.live/agent-ready)
do quão bem eles podem alcançá-lo e lê-lo.

## Como a AEM pode ajudar?

O Adobe Experience Manager (AEM) pode ajudar você a configurar o Poppy de duas maneiras.

### Experience Hub (implantação)

No Experience Hub, você pode ativar o Poppy para seus sites do AEM. O Adobe publica o arquivo Poppy em seus sites e registros
o que os agentes pessoais pedem e os envia para o seu site. Suas páginas não mudam.

### AEM Sites Optimizer (beta)

No [AEM Sites Optimizer](https://sitesoptimizer.live/), a oportunidade Poppy para agentes de IA pessoal rascunha seu
Arquivo Poppy, uma lista de tarefas e uma habilidade por tarefa. As habilidades são escritas de um agente pessoal real que executa suas tarefas principais e
você revisa os rascunhos antes de publicar qualquer coisa. O Sites Optimizer também verifica se o site serve um Poppy válido
e, se não, informa o porquê, como um 404 ou um redirecionamento para a sua página inicial. Esses recursos estão na versão beta, para
clientes de co-inovação.
[Saiba mais sobre Poppy para agentes pessoais de IA](https://sitesoptimizer.live/opportunities/poppy-for-personal-ai-agents)

## Perguntas frequentes

### O Poppy substitui o MCP ou suas APIs?

Não. O Poppy aponta agentes pessoais para as APIs, o servidor MCP ou o agente que você oferece e adiciona o que acontece ao redor deles: como um agente
encontra você, como o cliente entra e o que o agente tem permissão para fazer. A versão 1.0 foi criada principalmente com base em
padrão, como MCP, OpenAPI e o Universal Commerce Protocol (UCP), com OAuth para logon.

### Você precisa fazer logon do cliente para iniciar?

Não. Uma configuração somente de site pode começar com o arquivo Poppy sozinho, sem o logon do cliente. Você pode adicionar APIs, fazer logon e
seu próprio agente pessoal em etapas, começando com uma tarefa do cliente e adicionando mais ao longo do tempo.

### Como você verifica se os agentes pessoais podem ler o arquivo Poppy?

Comece abrindo `https://your-domain/.well-known/poppy.json` em um navegador. Você deve obter o próprio arquivo JSON, não
uma página da Web e o domínio nomeado no arquivo devem corresponder ao host que a fornece, após qualquer redirecionamento. Seu conteúdo
A rede de entrega (CDN) pode tratar agentes pessoais de forma diferente do seu navegador; portanto, verifique se ela serve o `/.well-known/` para
agentes sem bloquear a solicitação ou redirecioná-la para sua página inicial. O kit de implementação Poppy inclui uma
validador que atua como um agente pessoal de teste e relata quais requisitos sua configuração atende. No AEM Sites Optimizer,
a verificação do site Poppy também sinaliza esses problemas.

### O Poppy ajuda na visibilidade do SEO ou das Pesquisas com IA?

Não diretamente. A especificação e os anúncios da Poppy não a apresentam como um sinal de classificação ou citação. Poppy ajuda
um agente pessoal que já chegou ao seu site trabalha com você. A localização ainda depende de rastreamento e utilidade
conteúdo e os princípios básicos usuais de SEO.

## Documentação relacionada

* [Protocolo de agente pessoal](https://personalagentprotocol.org/)
* [Especificação do Personal Agent Protocol 1.0](https://personalagentprotocol.org/docs/1.0/spec)
* [Kit de implementação da empresa, Protocolo de agente pessoal](https://personalagentprotocol.org/kit/company)
* [Mais maneiras de o Muse trabalhar com empresas, blog do Muse](https://muse.ai/blog/poppy-personal-agent-protocol)

## Sobre o autor

**Quentin Yacoub**, especialista SEO/GEO na Adobe

Quentin começou na SEO em 2021. Ele cria ferramentas que otimizam o desempenho orgânico na pesquisa tradicional com o AEM
Descoberta orientada por Sites Optimizer e IA com o Adobe Brand Visibility.

[Conectar no LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
