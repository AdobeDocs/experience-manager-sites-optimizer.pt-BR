---
title: Comprovação de auditoria de acesso ao teclado
description: Saiba mais sobre a auditoria de acesso ao teclado em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 0%
---
# Comprovação - Auditoria de acesso ao teclado

A auditoria **Acesso ao teclado** identifica áreas roláveis que as pessoas que usam um teclado não podem alcançar ou rolar.

## Por que é importante

Muitas pessoas navegam na Web com um teclado em vez de um mouse, incluindo pessoas com deficiências motoras, pessoas que usam leitores de tela e pessoas que usam dispositivos de switch. Eles se movem por uma página com as teclas Tab e de seta, de modo que o conteúdo que não pode receber o foco do teclado é o conteúdo que não pode ser usado.

## O que a auditoria verifica

A auditoria relata uma oportunidade para o seguinte problema:

* **Áreas roláveis sem acesso ao teclado:** uma área com sua própria barra de rolagem que não pode receber foco e não contém nada focalizável, portanto, os usuários de teclado não podem rolá-la.

A auditoria abrange os seguintes critérios de sucesso da WCAG: Teclado 2.1.1.

## Como a página é verificada

* A auditoria verifica a página conforme ela é renderizada sem o editor, em uma janela de navegador tamanho desktop (1920 × 1080 pixels).
* A página inteira é marcada, incluindo o conteúdo do modelo de página, como o cabeçalho, a navegação e o rodapé, e o conteúdo que os scripts adicionam à página, como um banner de cookie.
* O conteúdo dentro de quadros (`<iframe>`), como vídeos, formulários e mapas inseridos, não está marcado.

## Sugestões

Cada oportunidade inclui uma **Descrição** do problema, a **Regra da WCAG** relacionada, que se vincula à explicação do W3C sobre o critério de sucesso e seu **Nível da WCAG**. Abaixo deles, uma lista como **Corrigir qualquer um dos itens a seguir** explica o que alterar. A auditoria de acesso ao teclado não gera sugestões de IA.

## Limitações conhecidas

* **Somente verificações automatizadas:** a auditoria encontra problemas que podem ser detectados automaticamente. Uma página sem oportunidades não é necessariamente totalmente acessível, portanto, teste a página manualmente também, por exemplo, com um teclado e um leitor de tela.
* **Verificações que precisam de revisão:** alguns problemas só podem ser confirmados por uma pessoa, e a Comprovação não os relata no momento: se a página oferece um link para ignorar, pontos de referência ou cabeçalhos para ignorar blocos repetidos e imagens que usam um mapa de imagem do lado do servidor (o atributo `ismap`), cujos links funcionam apenas com um mouse.
* **Ordem de foco, foco visível e armadilhas do teclado:** não são verificados automaticamente. Teste-os percorrendo a página com a tecla Tab.
* **Quadros:** o conteúdo dentro de quadros (`<iframe>`) não está marcado, portanto, um quadro com `tabindex="-1"` que mantém seu conteúdo focalizável fora da ordem de tabulação não é relatado.
* **Realce do Editor Universal: o realce** ainda não tem suporte para esta auditoria. Use o texto do elemento ou o seletor de CSS para localizá-lo.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **Acesso ao teclado** para analisar suas oportunidades.
1. Revise a descrição, a regra WCAG e a lista de o que deve ser corrigido. Use o navegador de instâncias para percorrer cada elemento afetado.
1. Localize o elemento com **Realce na página** ou com o texto ou o seletor de CSS mostrado na seção **Elemento**.
1. Atualize o conteúdo, o componente ou o modelo da página responsável pelo problema:
   * **Área rolável:** torne a área focalizável, por exemplo, com `tabindex="0"` e um nome acessível, ou verifique se ela contém conteúdo focalizável.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

O modo como o **Realce na página** funciona depende de onde você executa a Comprovação:

* **Edge Delivery Services:** quando a Comprovação encontrar o elemento na página, ela rola até o elemento e o contorna.
* **Editor de páginas do AEM Sites e Adobe Managed Services (AMS):** quando a Comprovação encontra o elemento na página, ela rola até o elemento e o contorna. O realce requer **Modo de edição**.
* **Editor Universal:** o realce ainda não tem suporte para esta auditoria. Use o seletor de texto ou CSS na seção **Elemento** para localizar o elemento.

Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
