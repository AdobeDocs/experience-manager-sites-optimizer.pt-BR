---
title: O que é um agente pessoal de IA?
description: Saiba como os agentes pessoais de IA encontram, leem e agem nas páginas da Web e como preparar seu site para eles.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '1833'
ht-degree: 1%
---
# O que é um agente pessoal de IA? {#personal-ai-agent-overview}

Por **Quentin Yacoub**, especialista em SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509217/?captions=por_br&learn=on&enablevpops)

Um agente de IA pessoal é um assistente de IA que pega uma meta de uma pessoa e a conclui na Web para ela. Ele usa seu próprio navegador para pesquisar, clicar e preencher formulários, e continua trabalhando depois que a pessoa fecha o aplicativo. Ao contrário de um chatbot, que lê suas páginas para responder a uma pergunta, um agente opera seu site, portanto, ele precisa de uma interface que possa usar. Tornar suas páginas acessíveis é a maneira mais prática de se preparar, e as mesmas correções ajudam as pessoas também.

**Nesta página**

* [O que é um agente pessoal de IA?](#what-is-a-personal-ai-agent)
* [Com que rapidez as pessoas estão adotando agentes pessoais?](#adoption)
* [Qual a diferença entre um agente pessoal e um chatbot de IA?](#agent-vs-chatbot)
* [Como um agente pessoal usa seu site?](#how-agents-use-your-site)
* [Por que a acessibilidade é importante para os agentes de IA?](#why-accessibility-matters)
* [Como saber quando os agentes visitam o seu site?](#detecting-agents)
* [Como a AEM Sites Optimizer pode ajudar?](#how-sites-optimizer-helps)
* [Perguntas frequentes](#faq)
* [Documentação relacionada](#related-documentation)

## Principais aprendizados

* Os agentes pessoais atuam em nome de uma pessoa. Eles não respondem apenas a perguntas; pesquisam, clicam e preenchem formulários no site.
* Os agentes que operam um navegador dependem da estrutura da página, a mesma árvore de acessibilidade que os leitores de tela usam. Nomes claros, formulários rotulados e um layout estável facilitam as tarefas para agentes e pessoas.
* Nenhum sinal único mostra cada visita de agente. A combinação de logs CDN, solicitações assinadas, agentes de usuário, beacons de página e arquivos somente de agente oferece uma melhor estimativa.

## O que é um agente pessoal de IA? {#what-is-a-personal-ai-agent}

Um agente de IA pessoal é um assistente que atua para uma pessoa. Você dá uma meta, como &quot;encontrar uma máquina de café expresso abaixo de US$ 300 com ótimas críticas e comprá-la&quot;, e ela funciona através das etapas na web até que o trabalho seja feito.

Quatro características diferenciam um agente pessoal de outras ferramentas de IA:

* **É preciso ter uma meta, não apenas uma pergunta.** A pessoa descreve um resultado, não uma pesquisa.
* **Ele usa um navegador real.** O agente é executado em seu próprio computador na nuvem, onde pesquisa, clica e preenche formulários.
* **Está sempre ativo.** Ele continua funcionando depois que a pessoa fecha o aplicativo e pode executar tarefas de acordo com um agendamento.
* **Ele pergunta antes de agir.** Reservas, pagamentos e mensagens aguardam a aprovação da pessoa.

Exemplos bem conhecidos incluem Muse da Meta, Pontos da OpenAI e Grok Bot.

## Com que rapidez as pessoas estão adotando agentes pessoais? {#adoption}

Até recentemente, agentes como esses eram, em sua maioria, ferramentas para usuários técnicos. No último trimestre de 2026, as versões para consumidores atingiram grandes públicos-alvo rapidamente:

* **Muse:** Mais de 10 milhões de pessoas nos EUA e no Canadá criaram o Muse depois que ele foi disponibilizado em 8 de setembro de 2026, Mark Zuckerberg, CEO da Meta, disse no [telefonema sobre ganhos de 21 de outubro](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html) da empresa. Isso dura cerca de seis semanas.
* **Pontos:** O OpenAI [apresentou os Pontos](https://openai.com/index/introducing-dots/) em 29 de setembro de 2026. Em 11 de outubro, Thibault Sottiaux da OpenAI postou que 1 milhão de pontos estavam correndo para seus usuários. Esse número conta agentes, não pessoas únicas.
* **Grok Bot:** O Grok Bot atingiu 800.000 usuários pagos semanalmente em outubro, mais do que dobrando em um mês, de acordo com Gwynne Shotwell no telefonema de ganhos do terceiro trimestre de 2026 da SpaceX em 20 de outubro.

## Qual a diferença entre um agente pessoal e um chatbot de IA? {#agent-vs-chatbot}

Um chatbot responde a perguntas enquanto você conversa com ele. Um agente pessoal conclui tarefas em segundo plano. Essa diferença altera o que cada um precisa do seu site.

| | chatbot de IA | Agente pessoal |
|---|---|---|
| O que você dá a ele | Uma pergunta | Uma meta ou um trabalho permanente |
| Quando funciona | Enquanto você conversa com ele | Em segundo plano, mesmo com o aplicativo fechado |
| O que ele faz com seu site | Lê páginas e cita-as em uma resposta | Pesquisas, cliques e preenchimentos em formulários |
| O que é necessário do seu site | Conteúdo que pode ser lido | Uma interface que pode operar |

Alguns chatbots já podiam navegar na web, por exemplo, modo de agente ChatGPT ou Perplexity Comet. A novidade é que os agentes pessoais atuam sozinhos, ao fundo, sem que a pessoa veja cada passo.

## Como um agente pessoal usa seu site? {#how-agents-use-your-site}

Uma visita típica de agente tem quatro etapas e cada uma pode ser interrompida.

1. **Localizar.** O agente encontra o site, geralmente por meio de um mecanismo de Pesquisa com IA, antes que ele chegue às suas páginas.
1. **Ler.** Geralmente carrega a página em seu navegador, como uma pessoa faria. Alguns agentes também podem buscar somente o HTML bruto.
1. **Ato.** Ele usa a estrutura da página para localizar o botão ou campo certo e, em seguida, cliques e tipos.
1. **Confirmar.** Para qualquer coisa sensível, como um pagamento, ele entrega o controle de volta para a pessoa.

Pontos comuns de falha:

* **Acesso bloqueado.** Um desafio de firewall ou bot pode interromper o agente antes que a página seja carregada.
* **Conteúdo oculto.** O conteúdo que aparece somente após a execução do JavaScript é invisível para um agente que buscou apenas o HTML bruto.
* **Estrutura não limpa.** Um botão de ícone sem um nome acessível, como um atributo `aria-label` ausente, não fornece ao agente nenhuma maneira de saber o que o botão faz. Ele pode clicar no errado.

![Diagrama da visita de um agente pessoal em quatro etapas. Localizar: ele encontra seu site, geralmente por meio de um mecanismo de Pesquisa com IA. Lido: carrega a página em seu navegador ou busca o HTML bruto. Act: usa a estrutura da página para localizar o botão ou campo direito. Confirme: ele entrega etapas confidenciais, como pagamento, de volta à pessoa. A etapa de Leitura pode falhar quando um desafio de firewall ou bot bloquear o agente ou quando o conteúdo for exibido somente após a execução do JavaScript. A etapa Agir pode falhar quando um botão de ícone não tem nome acessível.](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*Uma visita de agente tem quatro etapas. A maioria das falhas ocorre enquanto ele lê a página ou tenta agir nela.*

[Exibir diagrama em tamanho real](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## Por que a acessibilidade é importante para os agentes de IA? {#why-accessibility-matters}

Quando uma pessoa visualiza uma página, um agente que opera um navegador lê a árvore de acessibilidade. Esta é a versão estruturada da página que os leitores de tela usam: a função de cada elemento, como cabeçalho, caixa de texto ou botão, e seu nome, como &quot;Email&quot; ou &quot;Reservar uma chamada&quot;. Se esses nomes estiverem ausentes ou vagos, o agente tem que adivinhar.

![Diagrama ilustrativo de um formulário mostrado de duas maneiras. O que uma pessoa vê: um formulário com o cabeçalho Reservar uma demonstração, um campo Email e um botão vermelho Reservar uma chamada. O que o agente lê: a árvore de acessibilidade do mesmo formulário, listando uma região principal, um cabeçalho chamado Reservar uma demonstração, uma caixa de texto chamada Email e um botão chamado Reservar uma chamada.](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*O mesmo formulário visto por uma pessoa e lido por um agente.*

[Exibir diagrama em tamanho real](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

Quatro áreas são mais importantes:

| Prioridade | O que significa |
|---|---|
| Limpar nomes | Use links e botões reais, rotulados para o que realmente fazem. |
| Nada no caminho | Evite pop-ups e murais de cookies que ocultam conteúdo. |
| Um layout estável | O conteúdo que é alterado enquanto é carregado pode fazer com que um agente clique no item errado. |
| Formulários rotulados | Atribua um rótulo visível a cada campo para que o agente saiba o que digitar. |

Esse trabalho não é apenas para agentes. As mesmas correções tornam o site mais fácil de usar para as pessoas, incluindo pessoas que usam leitores de tela e outras tecnologias de assistência.

## Como saber quando os agentes visitam o seu site? {#detecting-agents}

Detectar agentes pessoais é mais difícil do que parece. A maioria não se identifica. Ela navega em computadores na nuvem que se parecem com visitantes comuns, e as tags do Analytics os perdem ou os contam como pessoas.

Nenhum sinal único vê cada agente, então combine vários:

| Sinal | O que ele pode mostrar |
|---|---|
| Logs da CDN | Todas as solicitações, incluindo rastreadores de IA que nunca executam o JavaScript |
| Solicitações assinadas | Agentes que assinam suas solicitações com a Autenticação de bot da Web. OpenAI [documents](https://developers.openai.com/commerce/agent-access) para certas solicitações do navegador de nuvem do ChatGPT. |
| Agentes do usuário | Agentes que se nomeiam na sequência user-agent |
| Sinais de página | Agentes que carregam a página em um navegador e executam tags, como Adobe Analytics |
| Arquivos somente de agente | Solicitações de arquivos feitas para agentes, como `llms.txt` ou versões Markdown de páginas. As pessoas raramente solicitam isso, então elas são um sinal forte. |

Cada sinal tem pontos cegos. Juntos, eles fornecem uma estimativa da atividade de cada agente.

![Diagrama que agrupa cinco maneiras de detectar visitas de agente pelas quais cada uma observa a visita. Na própria solicitação: a sequência user-agent, quando um agente se nomeia, e uma assinatura de autenticação de bot da Web, que alguns agentes adicionam. Nos seus servidores e CDN: registros CDN, que registram cada solicitação, incluindo rastreadores de IA que nunca executam o JavaScript, e solicitações de arquivos somente de agente, como llms.txt ou versões Markdown de páginas. No navegador: beacons de página, como o Adobe Analytics, que veem somente os visitantes que carregam a página e executam suas tags. Uma observação diz que cada sinal tem pontos cegos e, juntos, eles estimam visitas para cada agente.](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*Cada sinal vê visitas de agentes de um local diferente. Nenhum deles vê todos os agentes.*

[Exibir diagrama em tamanho real](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## Como a AEM Sites Optimizer pode ajudar? {#how-sites-optimizer-helps}

O AEM Sites Optimizer pode detectar problemas de acessibilidade em todo o site e sugerir correções com base nas Diretrizes de acessibilidade de conteúdo da Web (WCAG). A lição da ASO University também observa que a Sites Optimizer oferece um painel que rastreia os agentes pessoais que visitam seu site e as tarefas que eles realizam.

### Oportunidade de problemas de acessibilidade

A [Oportunidade de problemas de acessibilidade](https://experienceleague.adobe.com/pt-br/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) lista cada problema com sua diretriz da WCAG, seu impacto nos usuários, os elementos com falha e onde eles aparecem na página. As sugestões geradas pela IA aparecem em **Como corrigir o problema**. A implantação de correções exige automaticamente o Sites Optimizer Ultimate; caso contrário, **Solicitar aprovação** notifica o administrador do site do AEM. Verifique a documentação atual dos requisitos do site antes de aplicar as alterações.

## Perguntas frequentes {#faq}

### Você deve bloquear agentes pessoais?

Essa é uma decisão de negócios, mas revisá-la deliberadamente. Um desafio de firewall ou bot configurado para bots indesejados também pode impedir que um agente conclua uma tarefa para um cliente real antes que a página seja carregada.

### Um site acessível garante que os agentes concluam suas tarefas?

Não. A acessibilidade remove obstáculos comuns, como botões sem nome e campos sem rótulo, mas um agente ainda pode ser bloqueado no nível da rede ou perder conteúdo que é carregado somente com o JavaScript. Os agentes também entregam etapas sensíveis, como pagamento, de volta à pessoa.

## Documentação relacionada {#related-documentation}

* [Introdução ao AEM Sites Optimizer](https://experienceleague.adobe.com/pt-br/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Oportunidade de problemas de acessibilidade](https://experienceleague.adobe.com/pt-br/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentação do desenvolvedor do OpenAI: acesso do agente](https://developers.openai.com/commerce/agent-access)
* [O que é Poppy: o Personal Agent Protocol?](what-is-poppy-the-personal-agent-protocol.md)
* [O que é WebMCP](what-is-webmcp.md)

## Sobre o autor

**Quentin Yacoub**, especialista em SEO/GEO

Quentin Yacoub é um especialista em SEO e GEO que trabalha como especialista no domínio com a equipe de engenharia por trás da AEM Sites Optimizer.
