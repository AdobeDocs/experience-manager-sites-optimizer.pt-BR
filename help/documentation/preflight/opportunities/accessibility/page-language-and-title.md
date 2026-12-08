---
title: Idioma da página de comprovação e auditoria de título
description: Saiba mais sobre o idioma da página e a auditoria de título em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '747'
ht-degree: 0%
---
# Comprovação - Idioma da página e auditoria de título

A auditoria de **Idioma e título da página** verifica se a página tem um título e se o idioma da página, bem como de quaisquer partes em outro idioma, está identificado corretamente.

## Por que é importante

Os leitores de tela usam o idioma de uma página para escolher como pronunciar seu texto. Um idioma ausente ou incorreto pode fazer com que o conteúdo seja lido com o sotaque errado ou se tornar impossível de entender. O título da página é a primeira coisa que um leitor de tela anuncia e identifica a página nas guias do navegador, marcadores e resultados de pesquisa.

## O que a auditoria verifica

A auditoria relata uma oportunidade para cada um dos seguintes problemas:

* **Título de página ausente:** a página não tem elemento `<title>` ou está vazia.
* **Idioma de página ausente:** o elemento `<html>` não tem atributo `lang`.
* **Idioma inválido:** um atributo `lang` no elemento `<html>` ou em outro elemento não é um código de idioma válido, por exemplo `lang="english"` em vez de `lang="en"`.
* **Idiomas em conflito:** os atributos `lang` e `xml:lang` nos idiomas diferentes de nome de elemento `<html>`.

A auditoria abrange os seguintes critérios de sucesso da WCAG: 2.4.2 Página com título; 3.1.1 Idioma da página; 3.1.2 Idioma de partes.

## Como a página é verificada

* A auditoria verifica a página conforme ela é renderizada sem o editor, em uma janela de navegador tamanho desktop (1920 × 1080 pixels).
* A página inteira é marcada, incluindo o conteúdo do modelo de página, como o cabeçalho, a navegação e o rodapé, e o conteúdo que os scripts adicionam à página, como um banner de cookie.
* O conteúdo dentro de quadros (`<iframe>`), como vídeos, formulários e mapas inseridos, não está marcado.

## Sugestões

Cada oportunidade inclui uma **Descrição** do problema, a **Regra da WCAG** relacionada, que se vincula à explicação do W3C sobre o critério de sucesso e seu **Nível da WCAG**. Abaixo deles, uma lista como **Corrigir qualquer um dos itens a seguir** explica o que alterar. A auditoria de idioma e título da página não gera sugestões de IA.

## Se um valor sinalizado parecer correto para você

O título da página e o elemento `<html>` vêm das propriedades ou dos metadados da página e do modelo de página do site, não do conteúdo da página. Se o valor parecer correto nas propriedades da página, verifique como o modelo o grava na página.

## Limitações conhecidas

* **Somente verificações automatizadas:** a auditoria encontra problemas que podem ser detectados automaticamente. Uma página sem oportunidades não é necessariamente totalmente acessível, portanto, teste a página manualmente também, por exemplo, com um teclado e um leitor de tela.
* **Qualidade do título:** a auditoria verifica se a página tem um título, e não se ele é descritivo ou exclusivo. A auditoria [Metatags](../seo/metatags.md) revisa o comprimento do título.
* **Precisão do idioma:** não foi detectado um código de idioma válido que não corresponda ao conteúdo, por exemplo `lang="en"` em uma página escrita em francês.
* **Partes em outro idioma:** somente `lang` atributos presentes são verificados. O texto em outro idioma que não tem atributo `lang` não foi detectado.
* **Realce do Editor Universal: o realce** ainda não tem suporte para esta auditoria. Use o texto do elemento ou o seletor de CSS para localizá-lo.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **Idioma e título da página** para analisar suas oportunidades.
1. Revise a descrição, a regra WCAG e a lista de o que deve ser corrigido. Use o navegador de instâncias para percorrer cada elemento afetado.
1. Localize o elemento com **Realce na página** ou com o texto ou o seletor de CSS mostrado na seção **Elemento**.
1. Atualize o conteúdo, o componente ou o modelo da página responsável pelo problema:
   * **Título da página:** forneça à página um título que descreva seu conteúdo nas propriedades da página.
   * **Idioma da página:** defina o idioma da página para que o elemento `<html>` tenha um atributo `lang` válido, como `en` ou `fr-CA`.
   * **Partes em outro idioma:** usam um código de idioma válido no atributo `lang` do elemento que as contém.
   * **Idiomas em conflito:** faça com que os atributos `lang` e `xml:lang` nomeiem o mesmo idioma ou remova `xml:lang`.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

O modo como o **Realce na página** funciona depende de onde você executa a Comprovação:

* **Edge Delivery Services:** quando a Comprovação encontrar o elemento na página, ela rola até o elemento e o contorna.
* **Editor de páginas do AEM Sites e Adobe Managed Services (AMS):** quando a Comprovação encontra o elemento na página, ela rola até o elemento e o contorna. O realce requer **Modo de edição**.
* **Editor Universal:** o realce ainda não tem suporte para esta auditoria. Use o seletor de texto ou CSS na seção **Elemento** para localizar o elemento.

Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
