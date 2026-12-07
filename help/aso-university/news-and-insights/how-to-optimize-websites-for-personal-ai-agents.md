---
title: Como otimizar um site para agentes de IA pessoais?
description: Saiba como ajudar os agentes pessoais de IA a acessar, ler e usar seu site e como testar o progresso deles.
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2331'
ht-degree: 1%
---
# Como otimizar um site para agentes de IA pessoais?

Por **Quentin Yacoub**, especialista em SEO/GEO

Para otimizar um site para agentes de IA pessoais, verifique se os agentes podem acessar suas páginas, ler o conteúdo principal mesmo quando não executam o JavaScript e operar os botões e formulários. A lição da Universidade ASO chama esse trabalho de Otimização de agente pessoal (PAO), um novo termo em vez de um padrão do setor. O PAO se baseia na otimização de mecanismo de pesquisa (SEO) e na otimização de mecanismo generativo (GEO), pois um agente ainda precisa encontrar seu site primeiro. O que muda é como você avalia o sucesso: pela tarefa que o agente conclui, como uma reserva ou uma compra, e não por um clique ou uma citação.

**Nesta página**

* [O que é a Otimização de agente pessoal (PAO)?](#what-is-pao)
* [Como o PAO difere do SEO e do GEO?](#pao-vs-seo-geo)
* [Como você garante que os agentes possam acessar seu site?](#access)
* [Como você garante que os agentes possam ler o seu conteúdo?](#read)
* [Como você ajuda os agentes a usarem seus botões e formulários?](#interact)
* [Por onde começar?](#where-to-start)
* [Como a AEM Sites Optimizer pode ajudar?](#how-sites-optimizer-helps)
* [Perguntas frequentes](#faq)
* [Documentação relacionada](#related-documentation)

## Principais aprendizados

* Os agentes pessoais não apenas leem o seu site. Eles a usam para finalizar uma tarefa para alguém, portanto, o sucesso é a tarefa concluída, como uma reserva ou uma compra.
* A maioria dos problemas se enquadra em três áreas: o agente não consegue acessar a página, não consegue ver o conteúdo ou não pode operar os botões e formulários.
* O trabalho de acessibilidade ajuda agentes e pessoas, mas uma boa pontuação de acessibilidade não prova que os agentes tenham sucesso. Teste suas principais jornadas com agentes reais.

## O que é a Otimização de agente pessoal (PAO)? {#what-is-pao}

A Otimização de agente pessoal (PAO) é o trabalho de facilitar a localização, o acesso, a leitura e o uso de seu site por agentes pessoais para que eles possam concluir a tarefa que foram incumbidos de fazer. Um agente pessoal é um assistente de IA que pega uma meta de uma pessoa, como reservar uma tabela ou comprar um produto, e a conclui na Web para ela. O termo vem do apresentador da lição da Universidade ASO. É novo e ainda não é um padrão do setor.

O PAO é mais fácil de seguir na ordem em que um agente trabalha:

1. **Localizar.** O agente encontra seu site quando pesquisa na Web. Esse é o trabalho da SEO e da GEO.
1. **Acesso.** O agente chega às suas páginas sem bloqueios, desafios ou becos sem saída.
1. **Ler.** O agente visualiza seu conteúdo, incluindo preços e datas.
1. **Interagir.** Sua pesquisa, botões e formulários funcionam para o agente.
1. **Faixa.** Você pode ver quais agentes visitam e onde eles falham.

Acesso, Leitura e Interação são o núcleo. O que conta é o resultado ao qual levam: uma reserva, uma inscrição, uma resposta ou uma compra.

![Diagrama da Otimização do Agente Pessoal em ordem. Antes: encontre, onde os agentes encontram seu site quando pesquisam na Web, que é trabalho de SEO e GEO. Depois, as três etapas principais: Acesso, onde os agentes chegam ao site sem bloqueios, desafios ou becos sem saída; Leitura, onde os agentes veem o conteúdo, os preços e as datas; e Interação, onde pesquisa, botões e formulários funcionam para os agentes. O núcleo termina em uma tarefa concluída: uma reserva, uma inscrição, uma resposta ou uma compra. Depois: controle, onde você vê quais agentes visitam e onde eles falham.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*Encontrar o site vem primeiro, mas as três etapas principais decidem se o agente conclui a tarefa.*

## Como o PAO difere do SEO e do GEO? {#pao-vs-seo-geo}

O PAO não substitui o SEO ou o GEO. Ele se baseia neles, pois um agente precisa encontrar seu site e lê-lo antes que ele possa agir. A diferença é quem usa o site e o que você obtém quando ele funciona.

| | SEO | GEO | PAO |
|---|---|---|---|
| Quem usa seu site | Mecanismos de pesquisa | Mecanismos geradores | Agentes pessoais |
| O que eles fazem | Rastrear, indexar e classificar suas páginas | Leia suas páginas e cite-as em uma resposta | Usar seu site para concluir uma tarefa |
| Do que ele depende | Páginas que podem ser rastreadas e indexadas | Conteúdo legível, estruturado e citável | Acesso, agentes de interface podem operar e protocolos de agente |
| O que você ganha | A click | Uma citação | Uma reserva, uma compra ou uma inscrição |

O trabalho de pesquisa e conteúdo que você já faz é transferido. A novidade é deixar os agentes passarem e dar a eles uma interface que possam operar.

## Como você garante que os agentes possam acessar seu site? {#access}

O acesso começa com uma decisão: quais agentes você deseja receber? Bloquear alguns agentes é uma opção válida, desde que sua configuração realmente aplique a escolha que você fez.

Na experiência do apresentador, o bloqueador mais comum hoje não é o robots.txt. É a rede de entrega de conteúdo (CDN) ou o firewall. As orientações do próprio OpenAI também observam que os firewalls podem [bloquear ou interromper seu navegador de nuvem](https://developers.openai.com/commerce/agent-access). Três situações a serem verificadas:

| O que atrapalha | O que fazer |
|---|---|
| **Um desafio de bot.** Um desafio de CAPTCHA ou JavaScript interrompe o navegador do agente antes que a página seja carregada. | Permita que os agentes sejam bem-vindos por meio do CDN e do firewall. |
| **Um padrão que você não escolheu.** Desde 15 de setembro de 2026, os [novos domínios do Cloudflare bloqueiam bots classificados como Agente ou Treinamento em páginas que exibem anúncios](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/), enquanto os bots de Pesquisa permanecem permitidos. Os clientes podem alterar a configuração. | Verifique as configurações de bot de IA do CDN. |
| **Uma regra para um nome que ninguém envia.** Alguns agentes pessoais navegam com um agente de usuário comum do Chrome, portanto, as regras do robots.txt escritas para o nome de um agente não as seguem. | Não confie apenas no robots.txt. |

### Verificação rápida: localizar agentes em seus registros

Esta é uma solicitação real do agente Dots do OpenAI, retirada dos registros do site de teste do apresentador em novembro de 2026:

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

O agente do usuário parece um navegador Chrome comum no Linux, portanto, uma regra que procura um nome de bot OpenAI não corresponderia a ele. O cabeçalho `Signature-Agent` é o que o oferece: OpenAI [documents](https://developers.openai.com/commerce/agent-access) que as solicitações do navegador de nuvem do ChatGPT podem carregar uma assinatura com esse cabeçalho. Em seguida, verifique o código de status retornado pelo site. Um 200 significa que o agente passou. Um 403 significa que foi bloqueado.

## Como você garante que os agentes possam ler o seu conteúdo? {#read}

Depois que um agente entrar, ele precisará ver seu conteúdo. Alguns agentes leem o HTML bruto primeiro, sem executar o JavaScript. Se a página carregar conteúdo principal, como o preço, com o JavaScript, esse HTML pode ser um shell vazio:

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

Para um agente que lê somente esse HTML, a página não tem produto, preço e botão. No teste do apresentador, o Meta Muse levou o dobro do tempo para encontrar um preço que foi carregado pelo JavaScript.

Para tornar seu conteúdo legível:

* **Renderize páginas principais no servidor ou use páginas estáticas** para que o conteúdo esteja no HTML desde o início.
* **Mantenha o conteúdo principal visível sem um login, um mural de cookies ou um intersticial** na frente.
* **Use cabeçalhos claros e escreva preços e datas como texto** para facilitar a localização dos detalhes.

## Como você ajuda os agentes a usarem seus botões e formulários? {#interact}

Para agir, os agentes que operam um navegador leem a árvore de acessibilidade da página. Essa é a estrutura que os leitores de tela usam: a função de cada elemento, como botão ou caixa de texto, e seu nome, como &quot;Adicionar ao carrinho&quot;. Isso faz da acessibilidade a aposta mais segura e ajuda as pessoas primeiro.

Os nomes devem corresponder ao que cada botão faz. No teste do apresentador com quatro agentes pessoais em novembro de 2026, cada agente teve de adicionar um produto ao carrinho:

* **Nomes trocados.** Quando o botão do carrinho foi chamado &quot;Adicionar à lista de desejos&quot; e o botão da lista de desejos &quot;Adicionar ao carrinho&quot;, os agentes clicaram na lista de desejos primeiro em 5 das 10 execuções. Todos os cinco ainda colocaram o produto no carrinho, mas, em um botão Pagar ou Excluir, um clique errado não pode ser desfeito.
* **Nenhum nome.** Quando os botões do ícone não tinham nomes, os agentes clicavam na lista de desejos primeiro em 0 de 12 execuções.

É um pequeno teste, mas a lição é clara: um nome errado pode ser pior do que nenhum nome. Um nome perdido não é a correção, no entanto. Os agentes podem adivinhar por um ícone, mas os leitores de tela não podem.

![Diagrama ilustrativo de dois botões de ícone, um carrinho e um coração, nomeados de três maneiras diferentes na leitura dos agentes de código. Nomes trocados: o botão do carrinho é chamado Adicionar à lista de desejos e o botão do coração Adicionar ao carrinho. No teste do apresentador, os agentes clicaram na lista de desejos primeiro em 5 das 10 execuções. Sem nomes: nenhum botão tem um nome e os agentes clicaram na lista de desejos primeiro em 0 de 12 execuções, mas os leitores de tela não podem adivinhar o nome de um botão em sua imagem. Nomes correspondentes: o botão do carrinho é chamado Adicionar ao carrinho e o botão cardíaco Adicionar à lista de desejos, que funciona para agentes e leitores de tela.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*Um nome incorreto pode enganar um agente mais do que nenhum nome, e somente um nome correspondente também funciona para leitores de tela.*

Três outras coisas podem atrapalhar:

* **Botões somente de ícone.** Dê a cada botão e link um nome claro que corresponda ao que ele faz.
* **Pop-ups.** No benchmark WebMCP do apresentador em outubro de 2026, um banner de cookie bloqueou o Gemini. Mantenha os pop-ups longe dos botões que os agentes precisam.
* **Forms sem rótulos.** Campos sem rótulo visível deixam o agente adivinhando o que digitar. Atribua um rótulo visível a cada campo.

Lembre-se de um limite: as pontuações de acessibilidade verificam os pré-requisitos, não os resultados. Uma boa pontuação mostra que as noções básicas estão em vigor, não que um agente possa concluir a tarefa. Teste suas principais jornadas com agentes reais.

## Por onde começar? {#where-to-start}

1. **Verificar acesso.** Certifique-se de que os agentes possam acessar seu site sem blocos CDN, desafios de bot ou conteúdo exclusivo do JavaScript.
1. **Testar jornadas de chave.** Execute suas tarefas mais importantes com agentes reais e veja onde eles ficam presos. As correções de acessibilidade removem muitos bloqueadores.
1. **Experimento, depois medida.** Experimente o que ainda não foi comprovado, como as versões Markdown de suas páginas, llms.txt ou WebMCP, e meça o que cada uma traz.
1. **Rastrear agentes.** Combine análises, arquivos somente de agente e logs CDN. Nenhum deles vê tudo sozinho.

Os agentes estão mudando rapidamente, portanto, continue testando o que funciona no seu site.

## Como a AEM Sites Optimizer pode ajudar? {#how-sites-optimizer-helps}

O AEM Sites Optimizer pode ajudar em várias dessas etapas, desde a correção de problemas de acessibilidade até testar o nível de preparação de seu site para agentes pessoais.

### Oportunidade de problemas de acessibilidade

A [Oportunidade de problemas de acessibilidade](https://experienceleague.adobe.com/pt-br/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) encontra problemas de acessibilidade em todo o site e mapeia cada um deles para as Diretrizes de Acessibilidade de Conteúdo da Web (WCAG). Para cada problema, ele mostra a diretriz, o impacto nos usuários, os elementos com falha e onde eles aparecem na página, com sugestões geradas por IA em **Como corrigir o problema**. A implantação de correções exige automaticamente o Sites Optimizer Ultimate. Caso contrário, **Solicitar aprovação** enviará ao administrador do site da AEM um email com os detalhes da correção.

### Otimização de agente pessoal (beta)

A otimização de agentes pessoais está disponível em beta para clientes de coinovação. Ele mostra quais agentes pessoais visitam seu site e onde eles falharam, classifica o nível de preparação do site fazendo com que um agente real teste suas principais tarefas e sugere uma correção para cada problema encontrado. A guia **Disponibilidade** divide a pontuação nas mesmas áreas que este artigo cobre: Acesso, Leitura e Interação, além da pontuação **Teste de agente**.

![A página Otimização do Agente Pessoal no AEM Sites Optimizer, na guia Disponibilidade, para o site de demonstração frescopa.coffee, marcado como Dados de exemplo. Uma pontuação de prontidão de 51 de 100 vem de um teste do Muse com 5 tarefas em 12 de novembro de 2026. A pontuação é dividida em Access 14.4 de 25, Read 15.5 de 25, Interact 6.2 de 25 e Agent test 15 de 25. Uma observação diz que o Muse concluiu 2 de 5 tarefas no último teste, com um link para 19 correções de alta prioridade.](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*A guia Disponibilidade, em Personal Agent Otimization (beta). frescopa.coffee é o site de demonstração da Adobe e os números são dados de exemplo. [Exibir captura de tela em tamanho real](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png).*

Para ver se seu próprio site está pronto para agentes pessoais, execute a [verificação gratuita em sitesotimizer.live](https://sitesoptimizer.live/). Insira seu domínio; nenhuma entrada é necessária.

## Perguntas frequentes {#faq}

### Você pode deixar agentes pessoais entrarem sem deixar cada bot entrar?

Sim, se o CDN ou firewall puder verificar quem está solicitando o acesso. Como alguns agentes usam um agente de usuário de navegador comum, uma regra baseada somente no agente do usuário não pode isolá-los. Alguns agentes assinam suas solicitações com a Autenticação de bot da Web, uma assinatura que pode ser verificada pelo CDN. OpenAI, por exemplo, [documentos](https://developers.openai.com/commerce/agent-access) que as solicitações do navegador de nuvem do ChatGPT podem ser assinadas, e que Akamai, Cloudflare, HUMAN e Vercel verificam essas assinaturas automaticamente. O Cloud Flare também permite [gerenciar o tráfego de IA por categoria](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/): Pesquisa, Agente e Treinamento.

### Você precisa do llms.txt ou WebMCP?

Não necessariamente. Ambos valem a pena serem testados, mas nenhum deles está comprovado ainda. O [llms.txt](https://llmstxt.org/) é uma proposta de arquivo do Markdown que ajuda os agentes a usar um site e também sugere a oferta de versões Markdown de suas páginas. [WebMCP](https://webmachinelearning.github.io/webmcp/) é uma API de rascunho do JavaScript de um grupo da comunidade W3C que permite que um site ofereça seus recursos aos agentes como ferramentas que eles podem chamar. Trate ambos como experimentos: adicione um e, em seguida, meça o que muda.

## Documentação relacionada {#related-documentation}

* [Introdução ao AEM Sites Optimizer](https://experienceleague.adobe.com/pt-br/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Oportunidade de problemas de acessibilidade](https://experienceleague.adobe.com/pt-br/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentação do desenvolvedor do OpenAI: acesso do agente](https://developers.openai.com/commerce/agent-access)
* [Log de alterações do Cloud Flare: novas opções para gerenciar o tráfego de IA](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [A proposta llms.txt](https://llmstxt.org/)
* [Especificação de rascunho de WebMCP](https://webmachinelearning.github.io/webmcp/)

## Sobre o autor

**Quentin Yacoub**, especialista em SEO/GEO

Quentin Yacoub é um especialista em SEO e GEO que trabalha como especialista no domínio com a equipe de engenharia por trás da AEM Sites Optimizer.
