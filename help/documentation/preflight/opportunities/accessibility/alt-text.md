---
title: Auditoria de simulação de texto alternativo
description: Saiba mais sobre a auditoria de texto alternativo em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: a5675957ff4ff7d7097d4c301c991a529fb43010
workflow-type: tm+mt
source-wordcount: '1423'
ht-degree: 0%
---
# Comprovação - Auditoria de texto alternativo

A auditoria **Alt text** identifica imagens na sua página cujo texto alternativo está ausente ou precisa de atenção, para que você possa resolvê-las antes de publicar.

## Por que é importante

O texto alternativo fornece um equivalente em texto do conteúdo e da finalidade de uma imagem, permitindo que as pessoas que dependem de leitores de tela entendam o conteúdo visual e naveguem na sua página de maneira eficaz. Sem ele, as imagens informativas podem criar barreiras de acessibilidade significativas. O texto alternativo também ajuda os mecanismos de pesquisa a entender e indexar imagens, melhorando a descoberta de conteúdo e o desempenho da pesquisa.

## O que a auditoria verifica

A auditoria analisa imagens com um atributo `alt` ausente ou vazio. Ele avalia a função e a relevância de cada imagem na página para determinar se ela precisa de um texto alternativo descritivo ou se deve ser marcada como decorativa, de acordo com as [Diretrizes de Acessibilidade de Conteúdo da Web (WCAG)](https://www.w3.org/TR/WCAG21/).

* **Imagens informativas:** imagens que transmitem informações precisam de um texto alternativo que descreva seu conteúdo e finalidade no contexto. Uma imagem informativa com um atributo `alt` ausente ou vazio foi relatada.
* **Imagens decorativas:** imagens que não transmitem informações devem ter um atributo `alt` vazio (`alt=""`), para que os leitores de tela as ignorem. Uma imagem decorativa que já tem `alt=""`, ou que está oculta dos leitores de tela, não é reportada. Uma imagem decorativa sem nenhum atributo `alt` é relatada com a sugestão `alt=""`, porque os leitores de tela podem anunciar seu nome de arquivo de outra forma. Algumas imagens decorativas sem um atributo `alt` não são relatadas; consulte [Limitações conhecidas](#known-limitations).
* **Imagens que são o único conteúdo de um link:** o texto alternativo da imagem dá ao link seu nome, portanto, a Comprovação nunca sugere `alt=""` para ele. Quando essa imagem não tem atributo `alt` e é exibida decorativa, o Comprovação a relata sem uma sugestão e solicita que você descreva para onde vai o link, por exemplo &quot;Início&quot;.

Cada oportunidade mostra uma **Descrição** do problema, a **Regra WCAG** relacionada, o [Conteúdo não textual 1.1.1](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) e seu **Nível WCAG**, Uma. Uma miniatura da imagem afetada aparece na seção **Elemento: Imagem**. Use o navegador de instâncias para revisar as imagens que precisam de atenção.

## Como as imagens são verificadas

A auditoria lê a página que você está editando e verifica cada elemento `<img>`. Uma imagem tem texto alternativo **ausente** quando não tem atributo `alt` e texto alternativo **vazio** quando seu atributo `alt` não tem valor (`alt=""`).

Um atributo `alt` vazio sozinho não marca uma imagem como decorativa. Para determinar se uma imagem é decorativa, a auditoria considera os seguintes sinais:

* **Marcação de acessibilidade:** `aria-hidden="true"`, `role="presentation"` ou `role="none"` na imagem ou em um elemento que a contenha.
* **Imagens de layout e rastreamento:** pixels de rastreamento e beacons, blocos de mapas e ícones pequenos dentro da navegação.
* **Redundância com texto próximo:** um texto de cabeçalho, legenda, rótulo ou link que já transmite o significado da imagem. Por exemplo, um pequeno ícone dentro de um link cujo texto já nomeia o destino não adiciona nada para usuários de leitores de tela.
* **Função de imagem:** se a imagem é necessária para entender ou usar a página, por exemplo, como o único conteúdo de um link.
* **Conteúdo visual e contexto de página:** quando disponível, a análise visual de IA examina a imagem e seu conteúdo ao redor para avaliar se ela transmite informações ou fornece apenas estilo visual, como um espaçador ou padrão de fundo.

## Sugestões

Para cada problema identificado, a Comprovação pode sugerir um texto alternativo descritivo para a imagem. Ele usa modelos de visão de IA para analisar a imagem e gerar uma descrição que reflete seu conteúdo e função na página, ou reutiliza a descrição existente do ativo no AEM Assets quando uma está disponível. Quando disponível, a seção **Sugestão** mostra este texto alternativo sugerido e inclui uma explicação lógica da recomendação.

Para uma imagem decorativa sem atributo `alt`, a sugestão é `alt=""`, com uma breve explicação.

As recomendações devem ser concisas, relevantes e alinhadas com as práticas recomendadas de acessibilidade. Revise cada sugestão e edite o texto conforme necessário antes de aplicá-lo ao seu ambiente de criação. Verifique se o texto descreve com precisão a finalidade da imagem no contexto da página. Inclua palavras-chave relevantes somente quando elas se encaixarem naturalmente e evite o uso de palavras-chave como recheio.

### Progresso sugerido

A auditoria **Alt text** aparece no painel de resultados assim que a Comprovação encontra as imagens, enquanto as sugestões ainda estão sendo geradas. Até que estejam prontos, a auditoria mostra **Verificando...**; abra-a para acompanhar o progresso. Cada oportunidade mostra **Gerando sugestão...** até que sua sugestão esteja pronta.

A comprovação gera sugestões em um limite de tempo para a página. Quando uma sugestão não está disponível, a seção **Sugestão** explica o motivo, por exemplo:

* Não foi possível gerar a sugestão a tempo.
* Não foi possível baixar ou acessar a imagem.
* A imagem é muito grande ou seu formato não tem suporte.
* Nenhuma sugestão adequada foi encontrada, por exemplo, porque o texto gerado não atendeu às verificações de qualidade.
* Não foi possível gerar sugestões para nenhuma imagem da página.

Se a análise julgar uma imagem decorativa enquanto você a estiver visualizando, sua oportunidade será atualizada. Uma imagem com texto alternativo vazio não é mais uma oportunidade, pois `alt=""` já está correto. Uma imagem sem atributo `alt` mostra a sugestão para adicionar `alt=""`.

## Limitações conhecidas

* **Elementos da imagem:** somente `<img>` elementos são verificados. As imagens de plano de fundo CSS, os elementos `<svg>` embutidos e os elementos não-`<img>` com `role="img"` não estão verificados.
* **Formatos e locais de imagem:** somente arquivos JPEG, PNG, GIF, WebP, BMP, TIFF e SVG e URLs de imagem sem extensão de arquivo são verificados. Imagens em outros formatos, como AVIF, imagens inseridas como URIs de dados e imagens veiculadas por bibliotecas de clientes AEM (`/etc.clientlibs/` ou `/etc/designs/`) não são verificadas.
* **Arquivos SVG:** os arquivos de imagem SVG referenciados por `<img>` elementos são analisados como outras imagens. Uma referência de imagem SVG que aponta para um símbolo em um arquivo maior, como `icons.svg#cart`, é reportada sem uma sugestão.
* **Imagens ocultas:** imagens ocultas por estilos CSS embutidos reconhecidos ou por classes ocultas com suporte, na imagem ou em um elemento que a contenha, são ignoradas. Imagens ocultas de outras maneiras, por exemplo, por uma regra de folha de estilos ou pelo atributo `hidden`, ainda podem ser relatadas.
* **Imagens decorativas sem texto alternativo:** ícones pequenos dentro da navegação e algumas imagens de ícone, logotipo e miniatura reconhecidas pelo nome de arquivo são tratadas como decorativas e não são relatadas, mesmo quando não têm atributo `alt`, a menos que a imagem seja o único conteúdo de um link. Verifique se estas imagens têm `alt=""`.
* **Links cuja única imagem tem texto alternativo vazio:** quando uma imagem que é o único conteúdo de um link tem `alt=""` e é considerada decorativa, ela não é relatada, mesmo que o link não tenha nome para usuários de leitores de tela. Verifique se esses links têm um texto alternativo que descreva para onde vão.
* **Imagens repetidas:** a mesma URL de imagem é relatada no máximo uma vez por página, mesmo quando ela aparece em vários locais. Revise o texto alternativo em cada ocorrência para garantir que ele se encaixe nesse contexto.
* **Texto alternativo existente:** imagens que já têm texto alternativo não vazio não são verificadas em relação à sua qualidade ou precisão. O texto alternativo que contém somente espaços também não é relatado. Revise esse texto manualmente para garantir que ele transmita o conteúdo e a finalidade da imagem.
* Não há suporte atualmente para a análise de animação **GIFs:**. Até que seja compatível, a auditoria trata imagens com uma extensão de arquivo .gif como decorativas e as exclui das descobertas, independentemente do conteúdo, a menos que a GIF não tenha um atributo `alt` e seja o único conteúdo de um link. A WCAG 1.1.1 se aplica a todo o conteúdo não textual, animado ou não. Revise os GIFs manualmente e forneça um texto alternativo descritivo para aqueles que transmitem informações. Use `alt=""` somente para GIFs meramente decorativos.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **Texto alternativo** para analisar suas oportunidades.
1. Revise o problema e qualquer texto alternativo sugerido. Use **Realce na página** para localizar a imagem afetada. Se o realce não estiver disponível, use a miniatura na seção **Elemento: Imagem** para identificá-lo.
1. Atualize o texto alternativo da imagem no seu ambiente de criação:
   * Para obter uma imagem informativa, adicione uma descrição concisa que transmita o conteúdo e a finalidade da imagem no contexto da página.
   * Para uma imagem decorativa, adicione um atributo `alt` vazio (`alt=""`).
   * Para uma imagem que é o único conteúdo de um link, descreva para onde o link vai.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

No Editor de Páginas do AEM Sites e no Adobe Managed Services, o realce requer o **modo de Edição**. No Editor universal, a imagem deve fazer parte do conteúdo editável; se a própria imagem não for diretamente editável, o Preflight realça o bloco editável mais próximo. Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md). Para a oportunidade em todo o site no Sites Optimizer e seu fluxo de trabalho de otimização, consulte [Oportunidade de texto alternativo ausente](/help/documentation/opportunities/missing-alt-text.md).
