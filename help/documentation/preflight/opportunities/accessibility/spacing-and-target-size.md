---
title: Auditoria de Espaçamento de Comprovação e Tamanho de Destino
description: Saiba mais sobre a auditoria de Espaçamento e tamanho de destino em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 0%
---
# Comprovação - Auditoria de espaçamento e tamanho de destino

A auditoria **Espaçamento e tamanho de destino** verifica se as pessoas podem ajustar o espaçamento do texto e aplicar zoom à página, e se os destinos de toque são grandes o suficiente ou têm espaço suficiente ao redor deles.

## Por que é importante

Pessoas com pouca visão ampliam ou ampliam o texto, e as pessoas com dislexia geralmente aumentam o espaçamento entre letras, palavras ou linhas para ler mais facilmente. Pessoas com deficiências motoras, e qualquer pessoa usando uma tela sensível ao toque, precisam de controles que sejam grandes o suficiente para serem ativados sem atingir um controle vizinho por engano.

## O que a auditoria verifica

A auditoria relata uma oportunidade para cada um dos seguintes problemas:

* **Espaçamento de texto bloqueado por estilos embutidos:** `letter-spacing`, `word-spacing` ou `line-height` definido com `!important` no atributo `style` de um elemento para menos do que o espaçamento que a WCAG diz que as pessoas devem ser capazes de aplicar (espaçamento entre letras 0,12 vezes maior que o tamanho da fonte, espaçamento entre palavras 0,16 vezes e altura da linha 1,5 vezes), o que impede que as pessoas aumentem o espaçamento usando sua própria folha de estilos. A altura da linha é verificada somente no texto que envolve mais de uma linha.
* **Zoom desabilitado:** um elemento viewport `<meta>` com `user-scalable=no` ou `maximum-scale` abaixo de 2, o que impede o zoom.
* **Destinos de toque pequeno:** botões, links e outros controles menores que 24 por 24 pixels CSS que não têm espaço suficiente ao redor deles. As exceções da WCAG, como links em uma frase, se aplicam.

A auditoria abrange os seguintes critérios de sucesso da WCAG: 1.4.4 Redimensionar texto; 1.4.12 Espaçamento de texto; 2.5.8 Tamanho de destino (mínimo).

## Como a página é verificada

* A auditoria verifica a página conforme ela é renderizada sem o editor, em uma janela de navegador tamanho desktop (1920 × 1080 pixels).
* A página inteira é marcada, incluindo o conteúdo do modelo de página, como o cabeçalho, a navegação e o rodapé, e o conteúdo que os scripts adicionam à página, como um banner de cookie.
* O conteúdo dentro de quadros (`<iframe>`), como vídeos, formulários e mapas inseridos, não está marcado.
* Os tamanhos de destino são medidos no tamanho da janela do desktop de 1920 × 1080 pixels.

## Sugestões

Cada oportunidade inclui uma **Descrição** do problema, a **Regra da WCAG** relacionada, que se vincula à explicação do W3C sobre o critério de sucesso e seu **Nível da WCAG**. Abaixo deles, uma lista como **Corrigir qualquer um dos itens a seguir** explica o que alterar. A auditoria de Espaçamento e tamanho do destino não gera sugestões de IA.

## Limitações conhecidas

* **Somente verificações automatizadas:** a auditoria encontra problemas que podem ser detectados automaticamente. Uma página sem oportunidades não é necessariamente totalmente acessível, portanto, teste a página manualmente também, por exemplo, com um teclado e um leitor de tela.
* **Somente tamanho da área de trabalho:** os layouts para dispositivos móveis e tablets não estão marcados, portanto, os controles menores em telas pequenas não são relatados.
* **Espaçamento em folhas de estilos:** o espaçamento bloqueado com `!important` em uma folha de estilos, em vez de em um atributo `style` embutido, não é relatado.
* **Refluxo e redimensionamento de texto:** a forma como a página reflui em níveis de zoom elevados ou com texto ampliado não é verificada.
* **Quadros:** conteúdo dentro de quadros (`<iframe>`) não está marcado.
* **Realce do Editor Universal: o realce** ainda não tem suporte para esta auditoria. Use o texto do elemento ou o seletor de CSS para localizá-lo.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **Espaçamento e tamanho de destino** para analisar suas oportunidades.
1. Revise a descrição, a regra WCAG e a lista de o que deve ser corrigido. Use o navegador de instâncias para percorrer cada elemento afetado.
1. Localize o elemento com **Realce na página** ou com o texto ou o seletor de CSS mostrado na seção **Elemento**.
1. Atualize o conteúdo, o componente ou o modelo da página responsável pelo problema:
   * **Espaçamento entre texto:** remova `!important` dos estilos embutidos `letter-spacing`, `word-spacing` e `line-height` ou defina-os para pelo menos os valores WCAG.
   * **Zoom:** remova `user-scalable=no` e qualquer `maximum-scale` abaixo de 2 do elemento viewport `<meta>`.
   * **Destinos de toque pequeno:** torna o controle no mínimo 24 por 24 pixels CSS ou adiciona espaço ao redor dele para que seu destino não se sobreponha a um vizinho.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

O modo como o **Realce na página** funciona depende de onde você executa a Comprovação:

* **Edge Delivery Services:** quando a Comprovação encontrar o elemento na página, ela rola até o elemento e o contorna.
* **Editor de páginas do AEM Sites e Adobe Managed Services (AMS):** quando a Comprovação encontra o elemento na página, ela rola até o elemento e o contorna. O realce requer **Modo de edição**.
* **Editor Universal:** o realce ainda não tem suporte para esta auditoria. Use o seletor de texto ou CSS na seção **Elemento** para localizar o elemento.

Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
