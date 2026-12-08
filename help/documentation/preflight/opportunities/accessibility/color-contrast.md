---
title: Auditoria de contraste de cores de comprovação
description: Saiba mais sobre a auditoria de contraste de cores em Comprovação para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprovação - Acessibilidade" type="Caution" url="../accessibility.md" tooltip="Comprovação - Acessibilidade"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '856'
ht-degree: 0%
---
# Comprovação - Auditoria de contraste de cores

A auditoria de **Contraste de cores** identifica texto que não tem contraste suficiente com seu plano de fundo e links dentro de texto que somente uma cor semelhante define à parte do texto ao redor.

## Por que é importante

Texto com baixo contraste é difícil de ler para pessoas com pouca visão ou daltonismo, para leitores mais velhos e para qualquer pessoa lendo em luz forte ou em uma tela de baixa qualidade. Links que diferem do texto ao redor somente pela cor não podem ser encontrados por pessoas que não podem diferenciar as cores. Contraste suficiente e uma dica visual além da cor tornam o conteúdo legível para todos.

## O que a auditoria verifica

A auditoria relata uma oportunidade para cada um dos seguintes problemas:

* **Contraste de texto insuficiente:** texto cuja taxa de contraste em relação ao plano de fundo está abaixo de 4.5:1 ou abaixo de 3:1 para texto grande (pelo menos 24 pixels ou pelo menos cerca de 18.7 pixels em negrito). A lista de correções mostra a taxa de contraste medida, as cores do primeiro plano e do plano de fundo, o tamanho e o peso da fonte, e a taxa esperada.
* **Links diferenciados somente por cor:** links dentro de um parágrafo ou outro bloco de texto que não tem sublinhado ou outra dica visual e cuja cor tem uma taxa de contraste abaixo de 3:1 em relação ao texto ao redor.

A auditoria abrange os seguintes critérios de sucesso da WCAG: 1.4.1 Uso de cor; 1.4.3 Contraste (mínimo).

## Como a página é verificada

* A auditoria verifica a página conforme ela é renderizada sem o editor, em uma janela de navegador tamanho desktop (1920 × 1080 pixels).
* A página inteira é marcada, incluindo o conteúdo do modelo de página, como o cabeçalho, a navegação e o rodapé, e o conteúdo que os scripts adicionam à página, como um banner de cookie.
* O conteúdo dentro de quadros (`<iframe>`), como vídeos, formulários e mapas inseridos, não está marcado.
* O contraste é medido a partir das cores com as quais a página é renderizada, a partir de folhas de estilos e estilos embutidos.

## Sugestões

Cada oportunidade inclui uma **Descrição** do problema, a **Regra da WCAG** relacionada, que se vincula à explicação do W3C sobre o critério de sucesso e seu **Nível da WCAG**. Abaixo deles, uma lista como **Corrigir qualquer um dos itens a seguir** explica o que alterar. A auditoria de Contraste de cores não gera sugestões de IA.

## Se um elemento sinalizado estiver correto para você

Se uma oportunidade não corresponder ao que você espera, um dos motivos a seguir geralmente é:

* **A cor vem do seu tema ou de um componente compartilhado.** As cores de texto e link geralmente são definidas nas folhas de estilos do site, portanto, o mesmo problema aparece em todas as páginas que as utilizam. A correção do estilo resolve o problema em todos os lugares.
* **O texto faz parte de um logotipo ou é meramente decorativo.** A WCAG não requer contraste para logotipos e texto decorativo, mas a auditoria não pode diferenciá-los de outro texto. Se o texto for um logotipo ou decorativo, você poderá deixá-lo como está.

## Limitações conhecidas

* **Somente verificações automatizadas:** a auditoria encontra problemas que podem ser detectados automaticamente. Uma página sem oportunidades não é necessariamente totalmente acessível, portanto, teste a página manualmente também, por exemplo, com um teclado e um leitor de tela.
* **Texto sobre imagens, gradientes ou elementos sobrepostos:** quando a cor do plano de fundo não pode ser determinada automaticamente, o resultado precisa de revisão e a Comprovação não o relata. Verifique o contraste desse texto manualmente.
* **Texto em imagens:** o texto que faz parte de uma imagem não está marcado.
* **Outros estados:** somente a aparência da página quando carregada é marcada. As cores ao passar o mouse, em foco e em outros estados não são exibidas.
* **Quadros:** conteúdo dentro de quadros (`<iframe>`) não está marcado.
* **Realce do Editor Universal: o realce** ainda não tem suporte para esta auditoria. Use o texto do elemento ou o seletor de CSS para localizá-lo.

## Como resolver

1. No painel de resultados, expanda **Acessibilidade** e selecione **Contraste de cores** para analisar suas oportunidades.
1. Revise a descrição, a regra WCAG e a lista de o que deve ser corrigido. Use o navegador de instâncias para percorrer cada elemento afetado.
1. Localize o elemento com **Realce na página** ou com o texto ou o seletor de CSS mostrado na seção **Elemento**.
1. Atualize o conteúdo, o componente ou o modelo da página responsável pelo problema:
   * **Contraste de texto insuficiente:** escurece o texto ou clareia seu plano de fundo, ou o inverso, até que a taxa de contraste atenda à taxa esperada. Quando a cor vier do seu tema, altere-o para lá.
   * **Links diferenciados apenas pela cor:** sublinhe os links dentro do texto ou adicione outra dica visual que não dependa da cor.
1. Execute **Reanalisar** para verificar a página novamente depois de fazer alterações.

O modo como o **Realce na página** funciona depende de onde você executa a Comprovação:

* **Edge Delivery Services:** quando a Comprovação encontrar o elemento na página, ela rola até o elemento e o contorna.
* **Editor de páginas do AEM Sites e Adobe Managed Services (AMS):** quando a Comprovação encontra o elemento na página, ela rola até o elemento e o contorna. O realce requer **Modo de edição**.
* **Editor Universal:** o realce ainda não tem suporte para esta auditoria. Use o seletor de texto ou CSS na seção **Elemento** para localizar o elemento.

Para obter mais informações, consulte [Destaque na página](../../audit-results.md#highlight-on-page).

Para saber como revisar e resolver oportunidades, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).
