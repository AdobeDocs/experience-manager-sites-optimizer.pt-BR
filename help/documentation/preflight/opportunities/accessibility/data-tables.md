---
title: Auditoria de tabelas de dados de comprovação
description: Saiba mais sobre a auditoria de tabelas de dados em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '602'
ht-degree: 0%
---
# Comprovação - Auditoria de tabelas de dados

A auditoria **Tabelas de dados** verifica se as células de tabela que nomeiam seus cabeçalhos com o atributo `headers` apontam para células de cabeçalho na mesma tabela.

## Por que é importante

Quando um usuário leitor de tela se move por uma tabela de dados, o leitor de tela anuncia os cabeçalhos de cada célula para que o usuário saiba o que cada valor significa. Quando os cabeçalhos e células não são associados corretamente, esses anúncios estão incorretos ou ausentes e os dados da tabela tornam-se difíceis de entender.

## O que a auditoria verifica

A auditoria relata uma oportunidade para o seguinte problema:

* **Cabeçalhos que fazem referência às células erradas:** células cujo atributo `headers` faz referência a IDs que não são células de cabeçalho (`<th>`) na mesma tabela.

A auditoria abrange os seguintes critérios de sucesso da WCAG: Informações e relações 1.3.1.

## Como a página é verificada

* A auditoria verifica a página conforme ela é renderizada sem o editor, em uma janela de navegador tamanho desktop (1920 × 1080 pixels).
* A página inteira é marcada, incluindo o conteúdo do modelo de página, como o cabeçalho, a navegação e o rodapé, e o conteúdo que os scripts adicionam à página, como um banner de cookie.
* O conteúdo dentro de quadros (`<iframe>`), como vídeos, formulários e mapas inseridos, não está marcado.

## Sugestões

Cada oportunidade inclui uma **Descrição** do problema, a **Regra da WCAG** relacionada, que se vincula à explicação do W3C sobre o critério de sucesso e seu **Nível da WCAG**. Abaixo deles, uma lista como **Corrigir qualquer um dos itens a seguir** explica o que alterar. A auditoria de Tabelas de dados não gera sugestões de IA.

## Limitações conhecidas

* **Somente verificações automatizadas:** a auditoria encontra problemas que podem ser detectados automaticamente. Uma página sem oportunidades não é necessariamente totalmente acessível, portanto, teste a página manualmente também, por exemplo, com um teclado e um leitor de tela.
* **Células de cabeçalho sem células de dados:** células de cabeçalho que não descrevem nenhuma célula de dados só podem ser confirmadas por uma pessoa, e a Comprovação não as relata no momento.
* **Tabelas sem cabeçalhos:** tabelas de dados que não têm células de cabeçalho e legendas gravadas como célula de tabela não são verificadas.
* **Tabelas de layout:** se uma tabela é usada para layout ou para dados não está marcada.
* **Quadros:** conteúdo dentro de quadros (`<iframe>`) não está marcado.
* **Realce do Editor Universal: o realce** ainda não tem suporte para esta auditoria. Use o texto do elemento ou o seletor de CSS para localizá-lo.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **Tabelas de dados** para analisar suas oportunidades.
1. Revise a descrição, a regra WCAG e a lista de o que deve ser corrigido. Use o navegador de instâncias para percorrer cada elemento afetado.
1. Localize o elemento com **Realce na página** ou com o texto ou o seletor de CSS mostrado na seção **Elemento**.
1. Atualize o conteúdo, o componente ou o modelo da página responsável pelo problema:
   * **Cabeçalhos que fazem referência às células erradas:** faça com que cada atributo `headers` faça referência às IDs das células de cabeçalho na mesma tabela, ou use `scope` nas células de cabeçalho.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

O modo como o **Realce na página** funciona depende de onde você executa a Comprovação:

* **Edge Delivery Services:** quando a Comprovação encontrar o elemento na página, ela rola até o elemento e o contorna.
* **Editor de páginas do AEM Sites e Adobe Managed Services (AMS):** quando a Comprovação encontra o elemento na página, ela rola até o elemento e o contorna. O realce requer **Modo de edição**.
* **Editor Universal:** o realce ainda não tem suporte para esta auditoria. Use o seletor de texto ou CSS na seção **Elemento** para localizar o elemento.

Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
