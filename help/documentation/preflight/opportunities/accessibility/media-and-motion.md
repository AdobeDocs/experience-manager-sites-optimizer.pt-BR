---
title: Comprovação de auditoria de mídia e movimento
description: Saiba mais sobre a auditoria de mídia e movimento em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '635'
ht-degree: 0%
---
# Comprovação - Auditoria de mídia e movimento

A auditoria **Mídia e movimento** identifica o conteúdo que move, pisca ou atualiza por conta própria.

## Por que é importante

O conteúdo móvel e intermitente distrai as pessoas com atenção e deficiências cognitivas e pode ser difícil de ler. Uma página que é atualizada ou redirecionada em um temporizador pode afastar as pessoas antes que elas terminem de ler e pode fazer com que os usuários de leitores de tela percam seu lugar.

## O que a auditoria verifica

A auditoria relata uma oportunidade para cada um dos seguintes problemas:

* **Texto intermitente e rolável:** `<blink>` e `<marquee>` elementos.
* **Atualização cronometrada:** um elemento `<meta http-equiv="refresh">` que recarrega a página ou redireciona para outra página após um atraso.

A auditoria abrange os seguintes critérios de sucesso da WCAG: Tempo ajustável 2.2.1; 2.2.2 Pausar, Parar, Ocultar.

## Como a página é verificada

* A auditoria verifica a página conforme ela é renderizada sem o editor, em uma janela de navegador tamanho desktop (1920 × 1080 pixels).
* A página inteira é marcada, incluindo o conteúdo do modelo de página, como o cabeçalho, a navegação e o rodapé, e o conteúdo que os scripts adicionam à página, como um banner de cookie.
* O conteúdo dentro de quadros (`<iframe>`), como vídeos, formulários e mapas inseridos, não está marcado.

## Sugestões

Cada oportunidade inclui uma **Descrição** do problema, a **Regra da WCAG** relacionada, que se vincula à explicação do W3C sobre o critério de sucesso e seu **Nível da WCAG**. Abaixo deles, uma lista como **Corrigir qualquer um dos itens a seguir** explica o que alterar. A auditoria de mídia e movimento não gera sugestões de IA.

## Limitações conhecidas

* **Somente verificações automatizadas:** a auditoria encontra problemas que podem ser detectados automaticamente. Uma página sem oportunidades não é necessariamente totalmente acessível, portanto, teste a página manualmente também, por exemplo, com um teclado e um leitor de tela.
* **Legendas:** se os vídeos têm legendas, elas precisam de uma pessoa para serem revisadas, e a Comprovação não as reporta no momento. As descrições e transcrições de áudio também não são verificadas.
* **A reprodução automática de áudio:** `<video>` e `<audio>` elementos que reproduzem som automaticamente só podem ser confirmados por uma pessoa, e a Comprovação não os reporta no momento. Verifique se as pessoas podem parar ou silenciar o áudio reproduzido por mais de 3 segundos.
* **Animações e carrosséis:** animações CSS, imagens animadas, carrosséis com avanço automático e outros conteúdos em movimento não são verificados. Certifique-se de que as pessoas possam pausá-las, interrompê-las ou ocultá-las.
* **Quadros:** reprodutores de mídia inseridos em quadros (`<iframe>`), como vídeos inseridos, não são verificados.
* **Realce do Editor Universal: o realce** ainda não tem suporte para esta auditoria. Use o texto do elemento ou o seletor de CSS para localizá-lo.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **Mídia e movimento** para analisar suas oportunidades.
1. Revise a descrição, a regra WCAG e a lista de o que deve ser corrigido. Use o navegador de instâncias para percorrer cada elemento afetado.
1. Localize o elemento com **Realce na página** ou com o texto ou o seletor de CSS mostrado na seção **Elemento**.
1. Atualize o conteúdo, o componente ou o modelo da página responsável pelo problema:
   * **Texto intermitente e rolável:** substitua `<blink>` e `<marquee>` por conteúdo estático ou por movimento que as pessoas possam pausar.
   * **Atualização agendada:** remova a atualização atrasada. Em vez disso, redirecione no servidor ou deixe que as pessoas escolham quando continuar.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

O modo como o **Realce na página** funciona depende de onde você executa a Comprovação:

* **Edge Delivery Services:** quando a Comprovação encontrar o elemento na página, ela rola até o elemento e o contorna.
* **Editor de páginas do AEM Sites e Adobe Managed Services (AMS):** quando a Comprovação encontra o elemento na página, ela rola até o elemento e o contorna. O realce requer **Modo de edição**.
* **Editor Universal:** o realce ainda não tem suporte para esta auditoria. Use o seletor de texto ou CSS na seção **Elemento** para localizar o elemento.

Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
