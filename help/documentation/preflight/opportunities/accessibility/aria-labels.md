---
title: Auditoria de comprovação de rótulos ARIA
description: Saiba mais sobre a auditoria de rótulos ARIA em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '999'
ht-degree: 0%
---
# Comprovação - auditoria de rótulos ARIA

A auditoria **rótulos ARIA** identifica elementos que as tecnologias de assistência não podem identificar ou anunciar corretamente: controles e links sem um nome acessível, campos de formulário sem um rótulo, marcação ARIA inválida e listas que não estão estruturadas corretamente.

## Por que é importante

Os leitores de tela e outras tecnologias de assistência anunciam cada elemento por seu nome, função e estado. Um botão que mostra apenas um ícone, um link sem texto ou um campo de formulário sem um rótulo é anunciado como apenas &quot;botão&quot;, &quot;link&quot; ou &quot;editar texto&quot;, para que as pessoas não possam saber o que ele faz. A marcação ARIA inválida pode ser pior do que nenhuma: ela pode anunciar a função errada ou ocultar completamente o conteúdo das tecnologias assistivas. Nomes e estrutura corretos permitem que todos entendam e operem a página.

## O que a auditoria verifica

A auditoria relata uma oportunidade para cada um dos seguintes tipos de problemas:

* **Nomes acessíveis ausentes:** botões, links, botões de imagem, listas de seleção, `<summary>` elementos, quadros, `<object>` elementos, áreas do mapa de imagem e widgets ARIA, como guias, dicas de ferramentas, alternadores, medidores e barras de progresso que não tenham nome que as tecnologias assistivas possam anunciar.
* **Campos de formulário:** campos sem rótulo e `autocomplete` valores inválidos.
* **Marcação ARIA inválida:** funções que não existem ou estão obsoletas; atributos com erro ortográfico, valores inválidos, não são permitidos para o elemento ou sua função, ou estão ausentes quando a função os exige; e funções usadas sem as funções pai ou filho que eles exigem.
* **Conteúdo oculto das tecnologias assistivas:** `aria-hidden="true"` no corpo da página e elementos ocultos que ainda podem receber foco do teclado.
* **Estrutura de lista e controle:** listas (`<ul>`, `<ol>` e `<dl>`) que contêm elementos que não deveriam, itens de lista fora de uma lista e controles interativos aninhados dentro de outros controles interativos.

A auditoria abrange os seguintes critérios de sucesso da WCAG: 1.1.1 Conteúdo não textual; 1.3.1 Informações e Relações; 1.3.5 Identificar Finalidade da Entrada; 2.4.4 Finalidade do Link (Em Contexto); 4.1.2 Nome, Função, Valor.

## Como a página é verificada

* A auditoria verifica a página conforme ela é renderizada sem o editor, em uma janela de navegador tamanho desktop (1920 × 1080 pixels).
* A página inteira é marcada, incluindo o conteúdo do modelo de página, como o cabeçalho, a navegação e o rodapé, e o conteúdo que os scripts adicionam à página, como um banner de cookie.
* O conteúdo dentro de quadros (`<iframe>`), como vídeos, formulários e mapas inseridos, não está marcado.

## Sugestões

Cada oportunidade inclui uma **Descrição** do problema, a **Regra da WCAG** relacionada, que se vincula à explicação do W3C sobre o critério de sucesso e seu **Nível da WCAG**. Abaixo deles, uma lista como **Corrigir qualquer um dos itens a seguir** explica o que alterar. A auditoria de rótulos ARIA não gera sugestões de IA.

## Se um elemento sinalizado estiver correto para você

Se uma oportunidade não corresponder ao que você espera, um dos motivos a seguir geralmente é:

* **O elemento faz parte do modelo de página ou de um componente compartilhado.** Os elementos no cabeçalho, navegação e rodapé são verificados junto com o conteúdo. A correção do modelo ou componente resolve o problema em todas as páginas que o usam.
* **O elemento vem de um script de terceiros.** Os banners de cookies e outros conteúdos adicionados pelos scripts à página também são verificados, a menos que estejam dentro de um quadro. Corrija-os na configuração da ferramenta ou entre em contato com seu fornecedor.
* **O nome é mostrado visualmente, mas não está disponível para tecnologias assistivas.** Um ícone, uma fonte de ícone ou um texto em uma imagem de fundo CSS não dá um nome a um elemento. Adicione o texto que as tecnologias assistivas podem ler, como um rótulo de acessibilidade.

## Limitações conhecidas

* **Somente verificações automatizadas:** a auditoria encontra problemas que podem ser detectados automaticamente. Uma página sem oportunidades não é necessariamente totalmente acessível, portanto, teste a página manualmente também, por exemplo, com um teclado e um leitor de tela.
* **Qualidade do nome:** a auditoria verifica se um elemento tem um nome, não que o nome seja significativo. Um botão chamado &quot;Clique aqui&quot; não é relatado. Revisar nomes manualmente.
* **Verificações que precisam de revisão:** alguns problemas só podem ser confirmados por uma pessoa, e a Comprovação não os relata no momento: campos de formulário com mais de um rótulo, IDs usadas por atributos ARIA e rótulos que não são exclusivos, quadros com o mesmo título e atributos `aria-braille` sem um equivalente não braille.
* **Quadros:** conteúdo dentro de quadros (`<iframe>`) não está marcado.
* **Realce do Editor Universal: o realce** ainda não tem suporte para esta auditoria. Use o texto do elemento ou o seletor de CSS para localizá-lo.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **rótulos ARIA** para analisar suas oportunidades.
1. Revise a descrição, a regra WCAG e a lista de o que deve ser corrigido. Use o navegador de instâncias para percorrer cada elemento afetado.
1. Localize o elemento com **Realce na página** ou com o texto ou o seletor de CSS mostrado na seção **Elemento**.
1. Atualize o conteúdo, o componente ou o modelo da página responsável pelo problema:
   * **Nome acessível ausente:** adicione texto visível ou um nome acessível, como o rótulo de acessibilidade do componente, `aria-label` ou `aria-labelledby`. O nome deve descrever o que o controle faz ou onde o link vai.
   * **Campo de formulário:** associe o campo a um `<label>` visível e use um valor `autocomplete` válido.
   * **ARIA inválido:** corrija ou remova a função ou o atributo. Elementos nativos do HTML, como `<button>` e `<nav>`, geralmente não precisam de ARIA.
   * **Conteúdo focalizável oculto:** remova `aria-hidden="true"` ou torne os elementos ocultos imfocalizáveis.
   * **Estrutura**: mantenha somente os itens de lista diretamente dentro de listas, coloque os itens de lista dentro de uma lista e não aninhe controles interativos.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

O modo como o **Realce na página** funciona depende de onde você executa a Comprovação:

* **Edge Delivery Services:** quando a Comprovação encontrar o elemento na página, ela rola até o elemento e o contorna.
* **Editor de páginas do AEM Sites e Adobe Managed Services (AMS):** quando a Comprovação encontra o elemento na página, ela rola até o elemento e o contorna. O realce requer **Modo de edição**.
* **Editor Universal:** o realce ainda não tem suporte para esta auditoria. Use o seletor de texto ou CSS na seção **Elemento** para localizar o elemento.

Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
