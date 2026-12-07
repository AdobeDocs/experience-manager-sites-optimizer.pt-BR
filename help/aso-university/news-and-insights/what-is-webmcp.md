---
title: O que é WebMCP
description: Saiba como o WebMCP permite que agentes de IA pessoais usem ferramentas de site diretamente, como ele difere do MCP e como se preparar para interações orientadas por agentes.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2141'
ht-degree: 0%
---
# O que é WebMCP

Por **Quentin Yacoub**, especialista em SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509208/?captions=por_br&learn=on&enablevpops)

WebMCP é um padrão da Web proposto que permite que uma página da Web publique ferramentas que os agentes pessoais podem chamar diretamente, em vez de
ao clicar na página da maneira que uma pessoa faria. Ele está sendo incubado na Comunidade W3C de Aprendizado de Máquina na Web
Grupo e ainda é experimental. Hoje, ele funciona em navegadores baseados em Chromium por meio de testes de origem e no ChatGPT
navegador integrado do aplicativo de desktop. Para a maioria dos sites, o melhor local para começar é um site acessível e uma ferramenta somente leitura
em sua pesquisa ou filtro mais útil. No AEM Sites Optimizer, a variável
[Oportunidade de Integração do WebMCP](https://sitesoptimizer.live/opportunities/webmcp-integration), na versão beta, recomenda
É mais provável que as ferramentas WebMCP para as páginas nas quais os agentes pessoais acessem.

## Principais aprendizados

* O WebMCP permite que uma página informe aos agentes pessoais quais ações ele oferece, para que um agente possa chamar uma ferramenta em vez de adivinhar o seu caminho
por meio da interface.
* O WebMCP é executado no navegador do visitante e complementa o MCP, que conecta plataformas de IA aos seus servidores.
* As ferramentas somente leitura são o local mais seguro para iniciar. Qualquer ferramenta que altere algo deve solicitar que a pessoa confirme.
* O WebMCP é experimental e o suporte é Chromium primeiro, portanto, um site acessível ainda é mais importante.

## Por que os agentes pessoais lutam com os sites hoje?

Agentes pessoais não respondem mais apenas perguntas. Eles pesquisam, comparam produtos e reservam coisas para as pessoas que os utilizam,
em sites projetados para olhos humanos. Para usar uma página, um agente normalmente observa capturas de tela, lê a página
ou lê a árvore de acessibilidade, a versão estruturada da página que os leitores de tela usam. Então funciona
qual controle usar, clica, rola, verifica a página novamente e se repete.

Cada um desses passos leva tempo e custa dinheiro para ser executado, e cada um é uma chance de obter algo errado. Um erro de leitura
filtro ou um menu oculto pode ser suficiente para fazer com que toda a tarefa falhe.

## O que é WebMCP?

O WebMCP permite que uma página da Web publique ferramentas que os agentes pessoais podem chamar diretamente. Uma ferramenta é uma função que o site já conhece
como executar o, como uma pesquisa de produto, descrita de uma maneira que um modelo de IA pode entender.

O WebMCP é um padrão proposto, não um padrão concluído. O grupo comunitário de aprendizado de máquina web W3C está incubando-a como
um padrão da web aberto. Na prática, ela permite que sua interface funcione como uma API para agentes pessoais sem que você precise criar e
mantenha um separado.

## O que muda quando uma página oferece uma ferramenta?

Veja um exemplo: um agente pessoal que compra tênis de corrida de tamanho 42 abaixo de US$ 120.

| Sem WebMCP | Com WebMCP |
|---|---|
| O agente pessoal carrega a página, localiza os filtros, clica em um tamanho e depois em um preço, rola os resultados e verifica a página novamente. | A página informa ao agente que ele tem uma ferramenta chamada `search_products`. O agente o chama uma vez com um query, um tamanho e um preço máximo. |
| Cada etapa depende do agente pessoal interpretar uma interface criada para as pessoas. | O agente recebe de volta resultados estruturados: nomes de produtos, preços e estoque. |

A tarefa é a mesma. A diferença é que o agente pessoal pergunta ao site exatamente o que ele precisa em vez de trabalhar
na página, um clique por vez.

## O que uma ferramenta WebMCP informa a um agente pessoal?

Uma ferramenta WebMCP fornece ao agente pessoal três tipos de informações:

* **Um nome e uma descrição.** A descrição é escrita para um modelo, não para uma pessoa. Funciona como uma meta
descrição da IA: o agente pessoal a lê para decidir se a ferramenta se ajusta à tarefa.
* **Parâmetros.** Uma definição estruturada do que o agente pessoal pode solicitar, como uma consulta de pesquisa, um tamanho ou um máximo
preço.
* **Dicas de segurança.** Uma ferramenta pode declarar que lê apenas dados, portanto, agentes pessoais podem chamá-la sem perguntar à pessoa
primeiro. Uma ferramenta que registra, compra ou envia algo deve ser marcada como consequencial e pedir à pessoa para confirmar.
Os agentes tratam essas dicas como declarações feitas pelo site, não como prova, e ainda aplicam sua própria confirmação
regras.

Os desenvolvedores declaram ferramentas no JavaScript. O Chrome também oferece suporte a uma opção declarativa que transforma um formulário HTML existente
em uma ferramenta; o explicador do W3C ainda descreve essa abordagem baseada em formulários como em exploração.

## Qual é a diferença entre o WebMCP e o MCP?

O MCP, o Protocolo de contexto de modelo, conecta uma plataforma de IA ao back-end de um serviço. O WebMCP traz ferramentas para a página da Web
próprio.

| | MCP | WebMCP |
|---|---|---|
| Onde ele é executado | Nos servidores, conectado a uma plataforma de IA | Na página da Web, no navegador do visitante |
| O que é reutilizado | Uma integração separada que você cria e mantém | O código que seu site já executa |
| Logon e estado do usuário | Administrado pela própria integração | A sessão na qual o visitante já está conectado |
| O que a pessoa vê | Uma conversa com o aplicativo de IA | A página é atualizada à medida que o agente pessoal trabalha |

Os dois não são rivais. O WebMCP foi projetado para complementar o MCP, não para substituí-lo, e um site pode oferecer suporte a ambos.

## Para que você pode usar o WebMCP?

Ajuda pensar em duas direções: da leitura de dados à ação, e do simples à complexa.

| Nível | Exemplos | Exemplo de ferramenta | O que é preciso |
|---|---|---|---|
| Comece aqui: pesquisa de conteúdo | Blog, site de notícias, documentos de ajuda | `search_news(query)` | Somente leitura. Um índice estático do seu conteúdo pode ser suficiente. |
| Ações leves | Formulário de cliente potencial ou contato, solicitação de orçamento | `request_quote(name, email, need)` | Envia informações, mas nenhuma compra ou reserva. |
| Live data | Pesquisa de produtos com filtros, níveis de estoque, datas de abertura | `search_products(query, size, maxPrice)` | Somente leitura, mas precisa das APIs ativas. |
| Fluxos de alto risco | Carrinho, reserva, ações da conta, check-out | `checkout(cartId)` | Uma sessão conectada e confirmação explícita. O pagamento é muitas vezes devolvido à pessoa ou a um protocolo de comércio dedicado. |

Quanto mais você avançar em direção a ações, usuários conectados e pagamento, mais cuidado uma ferramenta precisa.

## Quanto o WebMCP ajuda os agentes pessoais?

A equipe do Adobe Experience Manager (AEM) Forms executou um benchmark controlado em outubro de 2026 em um exemplo de benefícios
aplicação. Comparado ao clicar e digitar com script, o preenchimento do formulário pelas ferramentas WebMCP levou:

* **85% menos tempo de execução:** uma mediana de 4,25 segundos em vez de 28,09 segundos.
* **71% menos etapas:** 5 interações em vez de 17.

O teste abrangeu 6 cenários com 3 execuções cada, usou dados sintéticos e excluiu o tempo que um modelo gasta pensando. É
é uma amostra de formulário em um teste controlado, não uma medida de resultados em um site ativo. Ele mostra a direção: a
uma ferramenta estruturada é mais fácil de usar por um agente pessoal do que uma página criada para olhos humanos.

## Onde está o WebMCP atualmente?

O WebMCP mudou de uma proposta para uso real em cerca de um ano:

* **Agosto de 2025:** engenheiros da Microsoft e da Google publicam o primeiro explicador de WebMCP.
* **Setembro de 2025:** o Grupo da Comunidade de Aprendizado de Máquina Web W3C adiciona o WebMCP à sua carta, para que ele possa se desenvolver como um
open web standard.
* **25 de agosto de 2026:** O OpenAI anuncia o suporte a WebMCP no aplicativo de desktop ChatGPT.

Suporte desde novembro de 2026:

| Navegador ou agente pessoal | Status |
|---|---|
| Google Chrome | Teste de origem do Chrome 149. Os desenvolvedores também podem ativar o WebMCP localmente com um sinalizador Chrome. |
| Microsoft Edge | Teste de origem do Edge 150. |
| aplicativo de desktop ChatGPT | No navegador integrado do aplicativo, o ChatGPT Work e o Codex podem descobrir e usar as ferramentas do WebMCP de uma página, que o OpenAI chama as ferramentas do site. |
| Firefox | A [posição](https://github.com/mozilla/standards-positions/issues/1412) da Mozilla é neutra. |
| Safari | O WebKit [opõe-se](https://github.com/WebKit/standards-positions/issues/670) à proposta. |

## O que você deve ter em mente antes de adotar o WebMCP?

* **WebMCP é experimental.** A especificação de rascunho ainda está sendo revisada e a API pode ser alterada novamente.
* **Suporte limitado.** Hoje, ele funciona principalmente em navegadores baseados em Chromium e no aplicativo de desktop ChatGPT incorporado
navegador.
* **É um protocolo entre vários.** Os agentes pessoais também usam o MCP, o Universal Commerce Protocol (UCP) e o
Protocolo Commerce (ACP), e ainda não está claro quais agentes dependerão mais.
* **As ações precisam de cuidado.** As ferramentas que tocam carrinhos, reservas ou contas precisam de sessões de entrada, etapas de confirmação e
uma análise de segurança adequada.
* **As chamadas de ferramenta não são exibidas como tal nos logs do servidor.** Uma ferramenta é executada no navegador do visitante. O servidor pode ver
As solicitações que uma ferramenta faz às suas APIs, mas nada as marca como uma chamada de ferramenta de agente pessoal. Para medir o uso, registre cada
chame como um evento do analytics.
* **A acessibilidade vem primeiro.** A maioria dos agentes pessoais ainda navega pelas páginas da mesma forma que as pessoas. WebMCP é um bônus sobre um
site sólido e acessível, não é uma substituição de um.

## Por onde começar?

1. **Facilite a leitura do site para os agentes pessoais.** Páginas limpas e acessíveis são a base de que cada agente depende,
com ou sem WebMCP. [Execute uma verificação gratuita](https://sitesoptimizer.live/agent-ready) de como os agentes podem alcançar
e leia seu site.
1. **Piloto de uma ferramenta somente leitura** na pesquisa ou filtro mais útil. O risco é baixo e você aprenderá rapidamente
se os agentes pessoais o utilizam.
1. **Meça a atividade pessoal do agente,** incluindo chamadas de ferramenta, para que você possa ver o que funciona.

## Como a AEM Sites Optimizer pode ajudar?

O [AEM Sites Optimizer](https://sitesoptimizer.live/) tem duas oportunidades beta para as duas formas como os agentes pessoais usam suas páginas:
chamada de ferramentas e leitura da árvore de acessibilidade. As páginas que oferecem ambas são as únicas que um agente pode usar de forma confiável,
portanto, a Sites Optimizer os trata como um trabalho.

### Integração WebMCP (beta)

A oportunidade Integração WebMCP recomenda ferramentas WebMCP para as páginas em que os agentes pessoais têm maior probabilidade de entrar, grupos
em fluxos e mostra quais páginas já os registram. Você pode visualizar as ferramentas recomendadas no seu próprio site
antes de implantá-los. As ferramentas são hospedadas para você: para publicá-las, adicione uma tag de script a cada página, normalmente
uma vez no modelo de cabeçalho compartilhado. [Saiba mais sobre a Integração WebMCP](https://sitesoptimizer.live/opportunities/webmcp-integration)

### Acessibilidade centrada no agente (beta)

Muitos agentes pessoais dependem da árvore de acessibilidade para entender uma página. As verificações de oportunidade de acessibilidade centrada no agente
se essa árvore é legível nas páginas, para que um agente possa nomear, localizar e agir em seus elementos. A correção ajuda
todos os agentes, incluindo aqueles que não podem chamar as ferramentas WebMCP.
[Saiba mais sobre Acessibilidade Centrada no Agente](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

A Sites Optimizer também tem uma nova guia, em beta para clientes de coinovação, que mostra o tráfego de agente pessoal para o seu
para poder medir o resultado.

## Perguntas frequentes

### O WebMCP ajuda na visibilidade de SEO ou Pesquisas com IA?

Não diretamente. Nem o explicador do W3C nem a documentação do Chrome apresentam o WebMCP como um sinal de classificação ou citação.
O WebMCP ajuda um agente pessoal a concluir uma tarefa em uma página já acessada. Ser encontrado ainda depende do rastreável,
conteúdo acessível e os princípios básicos usuais de SEO.

### É possível testar o WebMCP sem afetar os visitantes?

Sim. No Chrome, o sinalizador `chrome://flags/#enable-webmcp-testing` ativa o WebMCP somente no seu navegador, para que você possa
experimente uma ferramenta localmente primeiro. A equipe da Chrome também oferece extensões de teste, como o Inspetor de ferramenta de contexto de modelo,
que permite experimentar as ferramentas de uma página com um agente pessoal usando prompts em linguagem simples. Visitantes do Chrome obtêm somente WebMCP
depois de registrar o site para a avaliação de origem e adicionar o token a suas páginas.

### Uma ferramenta WebMCP altera alguma coisa para visitantes humanos?

Não. O registro de uma ferramenta não altera a página que as pessoas veem. Em navegadores sem suporte a WebMCP, um script de registro
que verifica a API simplesmente não faz nada. A interface humana continua sendo a principal maneira de usar o site e as ferramentas
trabalhe junto com ele para agentes pessoais.

### Um site de conteúdo precisa do WebMCP?

Não necessariamente. A pesquisa de conteúdo é o local mais fácil para começar, e um índice estático de seus artigos pode ser suficiente.
Os maiores ganhos estão em sites que exigem muita ação, como comércio eletrônico, reservas de viagem, painéis de software e aplicativos complexos
formulários, em que uma ferramenta salva muitos passos de um agente pessoal e evita erros dispendiosos. Para qualquer site, a acessibilidade vem primeiro.

## Documentação relacionada

* [Explicador de WebMCP, Grupo da comunidade de aprendizado de máquina Web W3C](https://github.com/webmachinelearning/webmcp)
* [WebMCP, Chrome para desenvolvedores](https://developer.chrome.com/docs/ai/webmcp)
* [Ferramentas do site, Aprendizagem do ChatGPT](https://learn.chatgpt.com/docs/webmcp)
* [Oportunidade de problemas de acessibilidade, AEM Sites Optimizer](https://experienceleague.adobe.com/pt-br/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## Sobre o autor

**Quentin Yacoub**, especialista SEO/GEO na Adobe

Quentin começou na SEO em 2021. Ele cria ferramentas que otimizam o desempenho orgânico na pesquisa tradicional com o AEM
Descoberta orientada por Sites Optimizer e IA com o Adobe Brand Visibility.

[Conectar no LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
