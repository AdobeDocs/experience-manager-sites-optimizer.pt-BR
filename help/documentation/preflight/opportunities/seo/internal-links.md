---
title: Auditoria de links internos de comprovação
description: Saiba mais sobre a auditoria de Links internos em Comprovação para AEM Sites Optimizer.
badgePreflightSEO: label="Comprovação - SEO" type="Caution" url="../seo.md" tooltip="Comprovação - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: b9b85a69fbf835d4e9e3268803f690b53e1d4e6e
workflow-type: tm+mt
source-wordcount: '1621'
ht-degree: 0%
---
# Comprovação - Auditoria de links internos

A auditoria de **Links internos** analisa os links na sua página que apontam para o seu próprio site. A auditoria verifica cada link interno da página que você está editando e sinaliza aqueles que estão quebrados, inseguros ou apontados para algum lugar que um visitante não pode seguir.

## Por que é importante

Um link interno quebrado é um beco sem saída para o leitor e um rastreo desperdiçado para um mecanismo de busca, que não passa nenhum valor para a página que deveria alcançar. Links internos também são o tipo mais fácil de quebrar por acidente: uma página é movida ou renomeada, e cada link para ela silenciosamente para de funcionar. Como os links estão todos no seu próprio site, eles também são aqueles que você pode corrigir a si mesmo.

## O que a auditoria verifica

A auditoria relata uma oportunidade para cada link interno que tem um dos seguintes problemas:

* **Link corrompido:** o link retorna `Status 404`, `Status 405` ou `Status 410`, ou redireciona em um loop por mais de 20 vezes. Um link que atinge um desses erros após um redirecionamento é relatado da mesma forma.
* **Link não seguro:** o link usa `http://` em vez de `https://`. Quando a versão segura do mesmo URL funcionar, a Comprovação oferecerá como sugestão.
* **URL do Editor:** o link aponta para uma URL do editor do AEM em vez da página de conteúdo. O link funciona durante a criação, que é o que facilita a perda, mas cada visitante acessa a interface de criação do. A comprovação sugere o URL do conteúdo.
* **Fragmento ausente:** o link aponta para uma âncora, como `#pricing`, que a página de destino não tem. A página ainda abre, mas o leitor chega no topo dela em vez da seção desejada, portanto, é menos sério do que um link quebrado. Se a página tiver a mesma âncora com maiúsculas diferentes, a opção Comprovação sugerirá a âncora corrigida. Se a própria página de destino estiver corrompida, ela será relatada como **Link interrompido**.
* **Link não verificado:** A simulação não pode informar se o link funciona, portanto, ela solicita que você verifique o link sozinho em vez de relatá-lo como corrompido. Isso acontece quando:
  * A verificação atinge ou atinge um erro de rede.
  * O link solicita que você entre: retorna `Status 401` ou redireciona para a página de entrada.
  * O link retorna `Status 403` (talvez você não tenha acesso à página), `Status 429` (muitas solicitações) ou um erro de servidor, como `Status 500` ou `Status 503`.
  * A auditoria fica sem tempo antes de terminar de verificar o link.
  * A comprovação não solicita o link porque ele não é seguro, por exemplo, um link para um caminho de sistema do AEM como `/libs`.

Um link que é resolvido com sucesso não é sinalizado, mesmo quando tem vários redirecionamentos no caminho. Nenhum é um link que redireciona para um site diferente, porque não é mais um link interno.

## Quais links são verificados

Um link é interno quando seu host é o host da página que você está editando. O host é o nome do domínio mais qualquer porta não padrão. Os links para qualquer outro host, incluindo um subdomínio de seu site, são externos. A auditoria [Links Externos](./external-links.md) verifica-os.

Ao editar uma página em uma instância de autor, um link com uma URL completa para o site publicado, como o `https://www.example.com/en/page.html`, tem um host diferente. A auditoria de Links externos a verifica.

A auditoria ignora dois tipos de links:

* Links de navegação do site, a menos que você os inclua. Consulte [Incluir links de navegação do site](#include-site-navigation-links).
* Links que correspondem a uma entrada em **URLs a serem ignorados**. Consulte [Ignorar URLs específicas](#ignore-specific-urls).

## Como os links são verificados

A auditoria verifica os links da sua sessão de criação, para que eles sejam exibidos da maneira que você está conectado. Uma página que existe somente na instância do autor é resolvida corretamente em vez de parecer corrompida. Como o site está em execução e você está conectado, um erro como `Status 404` aponta para um problema com a página vinculada.

Os links para a página que você está editando, incluindo os links para uma seção da mesma página, são verificados em relação à página quando a Comprovação é capturada. A simulação não carrega a página novamente. Em um site do Universal Editor, um link para a página que tem uma entrada na folha de redirecionamentos segue esse redirecionamento.

Os links que o verificador de links do AEM já marcou como inválidos são incluídos na auditoria, mesmo que o editor remova o link clicável da página. Eles são então verificados novamente, em vez de considerados confiáveis, para que um link que tenha começado a funcionar desde então não seja relatado.

Cada link tem até 30 segundos. Uma verificação que atinge o limite de tempo não é repetida. Uma verificação que atenda a um erro de rede ou de servidor é repetida uma vez. Um link que funciona na tentativa não é relatado.

Um link que a Comprovação não pode verificar não interrompe a auditoria. Comprove relatórios que vinculam como não verificados e verifique o restante. A auditoria não pode ser concluída quando a sessão de logon não é mais válida, por exemplo, quando todos os links respondidos pela instância do autor solicitavam que você fizesse logon. Consulte [Auditorias que não puderam ser concluídas](../../audit-results.md#audits-that-could-not-be-completed).

Em um site lento, a auditoria pode levar vários minutos. Se a auditoria for executada fora de tempo, os links já verificados manterão seus resultados. Os links que não foram verificados são relatados como não verificados, não como aprovados.

Uma oportunidade é relatada para cada local em que um link é exibido, portanto, um link incorreto usado em três pontos fornece três instâncias para correção, cada uma destacando seu próprio ponto na página. Quando um desses pontos tiver mais de um problema, o comando Comprovação os mostrará juntos em uma única placa.

## Incluir links de navegação do site

Por padrão, a auditoria de Links internos ignora os links de navegação do site. Esses links não estão verificados nem são relatados. Um link no corpo da página ainda será verificado, mesmo se o mesmo URL também aparecer em um menu.

Um link conta como navegação se o próprio link ou qualquer ancestral for um elemento `<nav>` ou tiver um atributo `role="navigation"`.

Para incluir links de navegação na próxima execução de auditoria:

1. Antes de iniciar uma auditoria ou após a conclusão de uma execução, abra **Opções** (o ícone de controles deslizantes) no cabeçalho Comprovação. Se o ícone de controles deslizantes não estiver visível, abra **Mais ações** (**...**) e selecione **Opções**.
1. Select **Mostrar links de navegação do site**.
1. Select **Analisar página** para iniciar uma execução ou **Reanalisar** se os resultados já estiverem exibidos.

![O menu Opções de Comprovação com a opção Mostrar links de navegação do site](./assets/internal-links/options-menu.png){align="center"}

**Mostrar links de navegação do site** controla quais links são verificados pela auditoria, e não apenas quais resultados são exibidos.

A alteração da configuração não inicia uma auditoria nem altera os resultados já exibidos na tela. Quando esses resultados usarem uma configuração diferente, um ponto aparecerá em **Reanalyze**, com o rótulo **Reanalyze para aplicar as novas configurações**. Execute as auditorias novamente para aplicar a alteração ou restaure a configuração anterior para limpar o ponto.

A comprovação salva a configuração no navegador e a retém depois que você sai. Guias no mesmo site compartilham a configuração. Para ignorar os links de navegação novamente, desmarque **Mostrar links de navegação do site** antes da próxima execução.

A configuração não está disponível durante a execução de auditorias.

## Ignorar URLs específicos

Alguns links funcionam, mas a auditoria os relata de qualquer maneira. Por exemplo, um link com um fragmento manipulado pelo JavaScript, como uma rota em um aplicativo de página única, pode ser relatado como um **Fragmento ausente**. Para interromper o relatório desses links, adicione-os a **URLs a serem ignorados** nas [configurações de auditoria de simulação](../../audit-settings.md#internal-links-urls-to-ignore). A auditoria não verifica, conta ou relata um link que corresponda a uma entrada.

Você pode definir **URLs a serem ignoradas** para um site ou para toda a sua organização, se você tiver permissão. Em resumo:

* Insira o caminho ao qual a página está vinculada. Em um site do AEM, esse é o caminho do conteúdo, por exemplo `/content/site/en/page.html`. Em um site do Editor Universal com Edge Delivery Services, é o caminho do site, por exemplo `/en/page`.
* A correspondência é exata e diferencia maiúsculas de minúsculas. Não há suporte para curingas.
* A sequência de consulta e a barra à direita são ignoradas.
* Uma entrada sem um fragmento ignora cada link para essa página. Uma entrada com um fragmento, como `/page#pricing`, ignora somente links com exatamente esse fragmento.

A auditoria de Links internos verifica apenas os links para o host da página que você está editando. Para interromper a verificação de links para outro site, adicione seu domínio a **Domínios a serem ignorados** para a auditoria de [Links Externos](./external-links.md).

Para todas as regras, consulte [Links Internos: URLs a serem ignoradas](../../audit-settings.md#internal-links-urls-to-ignore). As configurações se aplicam à próxima execução de Comprovação.

Para abrir essas configurações em Comprovação, selecione **Configurações de links internos** (o ícone de engrenagem) no final do título de auditoria na página de detalhes. Eles abrem em uma nova guia do navegador.

## Filtrar os resultados

Na página de detalhes, use o filtro ao lado do cabeçalho **Instâncias** para mostrar apenas algumas das oportunidades:

| Filtro | Oportunidades mostradas |
|---|---|
| **Todos** (padrão) | Todas as oportunidades |
| **Quebrado** | Links quebrados e URLs do editor |
| **Precisa de verificação** | Links inseguros, fragmentos ausentes e links não verificados |

Um link `http://` inseguro cuja versão `https://` está quebrada tem duas oportunidades no mesmo cartão. **Quebrado** mostra somente a oportunidade de link quebrado, e **Precisa de verificação** mostra somente a oportunidade de link inseguro. Para obter mais informações, consulte [Instâncias de filtro](../../audit-results.md#filter-instances).

## Onde a auditoria é executada

A auditoria é executada no Editor de páginas do AEM Sites, no Editor universal, no Adobe Managed Services (AMS) e na criação baseada em documentos por meio da Sidekick.

## Como resolver

Quando a auditoria encontra oportunidades, cada uma descreve o problema e a alteração recomendada e identifica o link envolvido. Use o **Destaque na página** para ir para o link em seu conteúdo e use a seção **URL Atual** para copiar a URL ou abri-la em uma nova guia, para que você possa confirmar o problema. Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
