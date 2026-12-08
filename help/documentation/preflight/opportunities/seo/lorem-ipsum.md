---
title: Auditoria de comprovação do Lorem Ipsum
description: Saiba mais sobre a auditoria Lorem ipsum em Comprovação para AEM Sites Optimizer.
badgePreflightSEO: label="Comprovação - SEO" type="Caution" url="../seo.md" tooltip="Comprovação - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 1%
---
# Comprovação - auditoria Lorem ipsum

A auditoria **Lorem ipsum** detecta um texto de espaço reservado que foi deixado no conteúdo da página.

>[!NOTE]
>
>A auditoria Lorem ipsum está sendo descontinuada. Em vez disso, use a [Auditoria de pesquisa de termos](./term-search.md). A pesquisa de termos deve estar ativada para o site antes de você usá-la. Configure `lorem ipsum` como um termo de pesquisa para continuar verificando essa frase de espaço reservado. Embora ambas as auditorias estejam habilitadas, cada local correspondente é relatado em **Lorem ipsum** e **Term search**, até que a auditoria Lorem ipsum seja removida.

## Por que é importante

Ao publicar uma página com texto de espaço reservado, ela fica inacabada para os leitores. Os mecanismos de pesquisa podem indexar o texto do espaço reservado e mostrá-lo nos resultados de pesquisa, e as plataformas sociais podem mostrá-lo nas visualizações de link. O texto para espaço reservado geralmente fica oculto da exibição, por exemplo, em texto alternativo de imagem ou rótulos de acessibilidade. Quando estiver, as pessoas que usam leitores de tela ou outras tecnologias assistivas ainda poderão ouvi-lo, mesmo que ele não apareça na página.

## O que a auditoria verifica

A auditoria relata cada local na página em que o texto do espaço reservado é exibido. Ele verifica o texto da página visível, além de vários locais onde pode não ser visível imediatamente ou de forma alguma:

* texto alt da imagem
* rótulos e descrições de acessibilidade
* espaços reservados no campo de formulário
* dicas de ferramentas
* o título da página
* metadados, como a meta descrição e as tags de compartilhamento em redes sociais

O código que não é apresentado aos usuários, como scripts e estilos, não é verificado.

## Como o texto é correspondente

A auditoria procura a frase &quot;lorem ipsum&quot; em qualquer combinação de letras maiúsculas e minúsculas. Ela também encontra a frase quando as palavras são divididas em linhas ou elementos, ou não têm espaço entre elas. Se a frase aparecer mais de uma vez no mesmo elemento ou atributo, esse local será relatado uma vez.

## Limitações conhecidas

* **Somente &quot;lorem ipsum&quot;:** outro texto de espaço reservado, como &quot;TBD&quot; ou outras palavras de preenchimento latinas sem &quot;lorem ipsum&quot;, não foi detectado. Para verificar palavras e frases configuradas, use a [Auditoria de pesquisa de termos](./term-search.md).
* **Destaque na página:** não está disponível para o título ou os metadados da página, pois eles não aparecem na página. Use **Detalhes** e a caixa **Elemento** para localizar o texto.

## Como resolver

Verifique **Detalhes** para o local do texto, como um título de página, texto alternativo ou cabeçalho. **Recomendação** explica como corrigi-la, e a caixa **Elemento** mostra o texto dentro de sua marca.

Use **Realce na página** onde disponível. Um elemento oculto pode aparecer em outros tamanhos de tela ou em um menu ou caixa de diálogo.

Substitua ou remova o texto do espaço reservado. Para rótulos de texto alternativo e acessibilidade, descreva a imagem ou o controle. Consulte [Resultados da auditoria em Comprovação](../../audit-results.md) para obter mais orientações.
