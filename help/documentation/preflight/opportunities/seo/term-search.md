---
title: Comprovação de auditoria de pesquisa de termo
description: Saiba como a Auditoria de pesquisa de termos em Comprovação encontra palavras e frases configuradas e recomenda substituições antes da publicação.
badgePreflightSEO: label="Comprovação - SEO" type="Caution" url="../seo.md" tooltip="Comprovação - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '692'
ht-degree: 0%
---
# Comprovação - Auditoria de pesquisa de termo

A auditoria de **Pesquisa de termos** encontra palavras e frases que sua organização ou site configurou para revisão antes de publicar. Por exemplo, você pode sinalizar texto de espaço reservado, como `TBD`, um nome de produto desatualizado ou a terminologia que sua organização deseja que os autores substituam. Cada termo pode ter uma substituição recomendada opcional.

## Por que é importante

Nomes desatualizados, cópia não concluída e terminologia inconsistente podem alcançar os leitores por mais do que a página visível. Eles também podem aparecer em resultados de pesquisa, visualizações de compartilhamento em redes sociais, descrições de imagens e rótulos de acessibilidade. A pesquisa de termo ajuda a encontrar essas ocorrências enquanto você ainda está editando a página.

## Antes de começar

Gerencie termos de pesquisa e substituições opcionais recomendadas na página **Configurações de simulação** do AEM Sites Optimizer. Consulte [Configurações de auditoria de comprovação](../../audit-settings.md#term-search-search-terms) para obter instruções sobre configuração, limites, permissões e como os termos do site e da organização se combinam.

Não há termos de pesquisa incorporados. Quando a auditoria está ativada, mas nem sua organização nem seu site têm termos configurados, a Comprovação mostra como foram aprovados. Esse resultado significa que não havia nada a ser pesquisado, não que a página foi verificada em relação a uma lista padrão.

## O que a auditoria verifica

A auditoria pesquisa no HTML de criação da página atual. Ele verifica:

* Texto da página, incluindo cabeçalhos, parágrafos, links, listas e células de tabela.
* Atributos de texto voltados para o usuário, como texto alternativo de imagem, rótulos e descrições de acessibilidade, espaços reservados para campos de formulário e dicas de ferramentas.
* O título da página.
* Metadados de texto, como a meta descrição e os títulos de compartilhamento social, descrições e texto alternativo de imagem.

O conteúdo oculto ou marcado como oculto das tecnologias assistivas ainda é verificado, pois pode ser revelado posteriormente, como em um menu ou caixa de diálogo. Scripts, estilos, conteúdo do modelo e campos de entrada ocultos não são verificados.

## Como o texto é correspondente

O texto de pesquisa é tratado como texto literal, não como uma expressão regular ou um padrão curinga.

* **Case:** a correspondência ignora diferenças de maiúsculas e minúsculas. Por exemplo, `TBD` também corresponde a `tbd`.
* **Palavras inteiras:** para idiomas que usam espaços entre palavras, um termo não corresponde dentro de uma palavra mais longa. Por exemplo, `Ford` não corresponde a `Afford` ou `Stanford`.
* **Frases:** palavras em uma frase configurada podem ser separadas por espaços, quebras de linha ou elementos HTML, ou não ter nenhum espaço em branco entre elas. Por exemplo, `Old Product` também corresponde a `OldProduct`.
* **Idiomas sem espaços de palavras:** termos em scripts, como chinês e japonês, podem corresponder em textos em execução sem espaços ao redor do termo.

A auditoria relata os locais correspondentes, em vez de uma contagem de cada repetição no mesmo texto. Um termo pode ter várias instâncias na página, e um elemento pode conter mais de um termo configurado.

## Como resolver

1. [Executar simulação](../../audits.md) na página que você está editando.
1. Expanda **SEO** no painel de resultados e selecione **Pesquisa de termos** quando relatar oportunidades.
1. Use a **Instância anterior** e a **Próxima instância** para examinar os locais correspondentes.
1. Verifique **Detalhes** para o termo configurado que foi encontrado. A **Recomendação** mostra a substituição configurada ou solicita que você revise o texto quando nenhuma substituição for fornecida. A seção **Elemento** mostra o texto ou seletor afetado.
1. Select **Destaque na página**, onde está disponível para localizar o elemento afetado.
1. Edite o conteúdo no seu ambiente de criação. Revise a recomendação no contexto antes de substituir ou remover o texto, especialmente em descrições de imagem, rótulos de acessibilidade e metadados.
1. Select **Reanalisar** para verificar a página atualizada.

A pesquisa de termo fornece somente recomendações. Ele não substitui automaticamente o texto ou aplica uma regravação gerada por IA. Para obter mais informações sobre resultados de navegação, consulte [Resultados de auditoria em Comprovação](../../audit-results.md).

## Limitações conhecidas

* **Somente termos configurados:** um resultado aprovado não exclui outro texto de espaço reservado ou terminologia inadequada que não esteja na lista configurada.
* **Realçar na página:** os títulos das páginas, metadados e conteúdo oculto podem não ter um elemento visível para realçar. Use os **Detalhes** e a seção **Elemento** para localizar e editar o conteúdo.
* **Conjuntos de resultados grandes:** a auditoria lista até 10.000 locais correspondentes em todos os termos de uma página. Se os resultados forem limitados, **Detalhes** indicará quantos resultados estão listados para o termo afetado. Atualize o conteúdo correspondente e execute a auditoria novamente para ver as conclusões restantes.
