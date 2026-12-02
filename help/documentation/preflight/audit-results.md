---
title: Resultados de auditoria na simulação
description: Saiba como interpretar os resultados da auditoria de Comprovação, o medidor de resultados e as categorias de auditoria e navegar até oportunidades na visualização.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '1849'
ht-degree: 1%
---

# Resultados de auditoria na simulação

Quando as auditorias forem concluídas, a Comprovação exibirá os resultados no painel de resultados. O painel mostra um medidor de resultados geral e as oportunidades encontradas, agrupadas por categoria de auditoria. Em cada categoria, as auditorias individuais identificam itens específicos a serem revisados ou corrigidos.

## Barra de ferramentas

A barra de ferramentas na parte superior do painel de resultados fornece ações para a execução atual:

* **Reanalisar** - Inicie uma auditoria totalmente nova na página atual. A opção Reanalisar sempre descarta os resultados exibidos e executa cada auditoria novamente, portanto, use-a sempre que desejar novos resultados — por exemplo, após editar a página. Select **Reanalisar** na barra de ferramentas.
* **Exportar** - Baixe a execução atual como um arquivo **CSV** (compatível com planilha) ou **PDF** (um documento formatado). Dependendo do seu ambiente, selecione **Exportar** na barra de ferramentas ou em **Mais ações** (**...**) menu.
* **Opções** - Use **Mostrar links de navegação do site** para incluir links de navegação do site (atualmente apenas Links Internos). **Opções** do Select (o ícone de controles deslizantes) ou abrir **Mais ações** (**...**) e selecione **Opções**. As opções estão disponíveis antes ou depois de uma execução ser concluída, mas não durante a execução de auditorias. Consulte [Incluir links de navegação do site](./opportunities/seo/internal-links.md#include-site-navigation-links).
* **Configurações** - Abra as [configurações de auditoria de Comprovação](./audit-settings.md) do site, como os links a serem ignorados, no AEM Sites Optimizer em uma nova guia do navegador. Diferentemente das **Opções**, essas configurações se aplicam a todos que executam a Comprovação no site. **Configurações** do Select (o ícone de engrenagem) ou abra **Mais ações** (**...**) e selecione **Configurações**.
* **Ajuda** - Abra a documentação de Comprovação em uma nova guia do navegador. Select **Ajuda** (o ícone de ponto de interrogação) ou abra **Mais ações** (**...**) e selecione **Ajuda**. A ajuda também está disponível durante a execução de auditorias.

![O menu Mais ações no cabeçalho Comprovação, com Exportação, Opções, Configurações e Ajuda](./assets/audit-results/more-actions-menu.png){align="center"}

Se você alterar uma configuração após uma execução, um ponto em **Reanalisar** e o rótulo **Reanalisar para aplicar novas configurações** indicarão que os resultados exibidos usaram uma configuração diferente. Select **Reanalyze** para aplicar a configuração salva a uma nova execução.

Ao exportar, você também pode escolher o que incluir:

* **Incluir tabela de metadados** - Adicione uma tabela de detalhes de execução, como o host, o caminho de conteúdo e os detalhes de geração.
* **Incluir auditorias aprovadas** - Inclua as auditorias aprovadas que não tiveram oportunidades, não apenas as oportunidades encontradas.

Auditorias que não puderam ser concluídas são sempre incluídas, qualquer que seja a sua escolha. Para obter mais informações, consulte [Auditorias que não puderam ser concluídas](#audits-that-could-not-be-completed).

>[!NOTE]
>
>As exportações de CSV e PDF usam o idioma da interface. O texto da página, como texto de elemento e URLs, não é traduzido. Alguns detalhes da auditoria estão disponíveis apenas em inglês.

## Medidor de resultados

Na parte superior do painel, o medidor de resultados reflete os resultados gerais da auditoria. Ela mostra a porcentagem de auditorias que terminaram sem oportunidades, rotuladas como **% aprovadas**, juntamente com o número total de oportunidades encontradas em todas as auditorias. Por exemplo, **85% aprovado** significa que 85% das auditorias concluídas não encontraram oportunidades. Essa porcentagem descreve os resultados da auditoria, não o progresso da execução.

![O medidor de resultados e as categorias de auditoria no painel de Comprovação](./assets/overview/hero.png){align="center"}

Quando você está visualizando uma execução que foi recarregada de uma sessão anterior, o cabeçalho mostra há quanto tempo ela foi executada — por exemplo, *ontem*. Para obter mais informações, consulte [Continuar uma sessão anterior](./audits.md#continue-a-previous-session).

Enquanto as auditorias ainda estão em execução, o painel mostra a **página Análise**, com um status curto abaixo dela. Uma barra de progresso é exibida inicialmente, antes da chegada das categorias de auditoria nomeadas. Depois disso, um indicador de processamento será exibido somente ao lado de cada auditoria que ainda estiver em execução, não em sua categoria. Quando todas as auditorias forem concluídas, o medidor exibirá a porcentagem final aprovada e a contagem de oportunidades.

## Categorias de auditoria

Comprove auditorias relacionadas a grupos em categorias, como **SEO** e **Acessibilidade**. Cada categoria aparece como um cartão que mostra o número de oportunidades encontradas ou indica que todas as auditorias foram aprovadas sem oportunidades.

Expanda uma categoria para ver suas auditorias individuais. Cada auditoria mostra se passou ou encontrou oportunidades, uma breve descrição e uma contagem das oportunidades encontradas. A Select fez uma auditoria que encontrou oportunidades para abrir sua página de detalhes.

Uma categoria pode mostrar resultados enquanto algumas de suas auditorias ainda estão em execução. Seu status diz, por exemplo, **3/3 auditorias aprovadas até agora**. Essa contagem inclui apenas as auditorias que retornaram resultados, portanto, pode ser alterada à medida que mais resultados chegam. Expanda a categoria para ver quais auditorias ainda estão em execução. Uma categoria sem oportunidades mostra a marca de seleção totalmente limpa somente após a conclusão do trabalho pendente.

### Auditorias que não puderam ser concluídas

Ocasionalmente, uma auditoria não pode ser concluída para uma página, por exemplo, porque a verificação não pôde avaliar a página ou ocorreu um erro. A comprovação não mostra essa auditoria como aprovada. Em vez disso:

* A linha da auditoria mostra um ícone neutro e o motivo pelo qual a auditoria não pôde ser concluída, no lugar de sua descrição normal. Quando o motivo sugerir, execute a Comprovação novamente para tentar novamente.
* A auditoria conta como não aprovada no **% aprovado** valor e na contagem de auditorias de sua categoria aprovada.
* Sua categoria não mostra a marca de seleção totalmente limpa.
* O relatório exportado sempre lista a auditoria e seu motivo, mesmo quando **Incluir auditorias aprovadas** não está selecionado. O resumo do relatório nunca diz que todas as verificações foram aprovadas.

Para obter a lista completa das categorias de auditoria e das auditorias em cada uma, consulte [Categorias de auditoria de comprovação](./overview.md#preflight-audit-categories).

## Detalhes da oportunidade

A página de detalhes mostra as oportunidades que a auditoria selecionada encontrou. Quando o mesmo problema ocorre em mais de um local, cada ocorrência é chamada de instância. Use o navegador (**Instância anterior** e **Próxima instância**) para percorrê-las; ele mostra sua posição, por exemplo *1 de 5 instâncias encontradas*. Para retornar ao painel de resultados, selecione a seta para trás ao lado do título da auditoria; o painel é reaberto com a categoria da auditoria expandida.

Nas páginas de detalhes **Links Internos** e **Links Externos**, um ícone de engrenagem no final do título de auditoria abre as [configurações](./audit-settings.md) da auditoria no AEM Sites Optimizer, em uma nova guia do navegador. Sua dica de ferramenta nomeia a auditoria, por exemplo **configurações de Links Internos**.

Para auditorias que identificam uma URL específica na página, a seção **Elemento** aparece na parte superior do cartão para introduzir o item, e o restante da oportunidade segue abaixo dele em sua própria seção.

Quando mais de uma oportunidade afeta o mesmo item (por exemplo, vários problemas com o mesmo link), a Comprovação os mostra juntos em um cartão, cada um em sua própria seção intitulada com seu número de instância, como **Instância 3**. O navegador mostra um intervalo em vez de uma única posição, por exemplo *3-5 de 12 instâncias encontradas*.

![A página de detalhes da auditoria de Links Internos, mostrando o ícone de engrenagem das configurações de Links Internos, o filtro da instância, uma oportunidade e a seção URL Atual](./assets/audit-results/audit-detail.png){align="center"}

Cada oportunidade inclui:

* Detalhes sobre a oportunidade, como uma descrição do problema, uma recomendação e, para acessibilidade, a regra WCAG relacionada e o nível de conformidade.
* Uma seção **Element** que identifica o elemento afetado. Seu título mostra o que ele exibe:
  * **Elemento: Texto** - o texto do elemento ou o endereço ao qual ele está vinculado.
  * **Elemento: Imagem** - uma miniatura da imagem, por exemplo, em **Texto alternativo** e outras oportunidades de **Acessibilidade**.
  * **Elemento: Seletor** - o seletor de CSS do elemento, quando nenhum texto ou imagem está disponível.

  Para copiar, passe o mouse sobre ou focalize a seção. **Elemento: Texto** mostra **Mais ações** (**...**) menu com **Copiar texto** e **Copiar seletor**. **Elemento: Imagem** e **Elemento: Seletor** mostram um ícone de cópia que copia o seletor de CSS. Uma mensagem de confirmação é exibida quando a cópia é bem-sucedida.
* Para oportunidades de **Links Internos** e **Canônico**, uma seção **URL Atual** que mostra a URL envolvida. Select **Copie a URL** para copiá-la, ou **Abra em uma nova guia** para abri-la.
* Uma seção **Sugestão** com uma correção recomendada. Quando a sugestão é gerada pela IA, ela é marcada como uma sugestão gerada pela IA e pode incluir um breve raciocínio explicando a correção sugerida.

### Filtrar instâncias

Algumas auditorias fornecem um filtro que focaliza a página de detalhes nas instâncias que você deseja revisar. Quando uma auditoria fornece um, um ícone de filtro aparece ao lado do cabeçalho **Instâncias**. Select o ícone e escolha uma opção. A página de cada auditoria descreve suas opções de filtro.

Quando você seleciona uma opção diferente do padrão, seu nome aparece ao lado do ícone de filtro e o navegador percorre somente as instâncias correspondentes. Se não houver correspondência, a Comprovação mostrará **Nenhuma instância corresponde a este filtro.** Quando um cartão mostra mais de uma oportunidade para o mesmo item, o filtro pode ocultar algumas delas.

O filtro não altera as contagens de oportunidades no painel de resultados ou no relatório exportado.

## Realçar na página

Após a conclusão das auditorias, é possível localizar e entender rapidamente uma oportunidade, destacando-a diretamente na página.

A comprovação destaca o elemento afetado no contexto, conectando o resultado no painel à sua localização no conteúdo. No Editor universal, a comprovação usa o contorno de seleção do editor. Em outros ambientes de criação, o destaque usa anéis de contorno contrastantes para permanecer visível no plano de fundo da página.

1. Abra o painel Comprovação no contexto da página para auditar e selecione **Analisar página** para executar as auditorias.
1. O Select realiza uma auditoria no painel de resultados e, em seguida, seleciona uma oportunidade para revisar.
1. Select **Destaque na página**. A visualização rola automaticamente para a área relevante e realça o elemento correspondente, para que você possa identificar e otimizar facilmente a oportunidade no contexto. Select **Destaque na página** novamente para remover o destaque sem sair da oportunidade.

O realce não é possível para todas as oportunidades — por exemplo, quando uma oportunidade não está vinculada a um elemento específico, o elemento é oculto ou não está mais na página. Nesses casos, o botão **Realçar na página** está esmaecido; passe o mouse sobre ele para ver o motivo.

No Editor Universal, o realce é suportado para oportunidades **SEO** e **texto alternativo** na categoria **Acessibilidade**. Outras oportunidades de **Acessibilidade** ainda não são permitidas. Nesses casos, o botão **Realçar na página** está esmaecido; passe o mouse sobre ele para ver o motivo.

No Editor universal, a simulação só pode realçar o conteúdo editável. Se o elemento afetado não fizer parte do conteúdo editável, o botão **Realçar na página** ficará esmaecido; passe o mouse sobre ele para ver o motivo. Se o elemento em si não for diretamente editável, mas o bloco editável mais próximo for, o Preflight realçará esse bloco e adicionará uma nota explicando o porquê.

No Editor de páginas do AEM Sites e no Adobe Managed Services (AMS), o realce também requer o **modo de Edição**. No **Modo de visualização**, a Comprovação mostra um aviso de **Problemas de destaque não disponíveis**; alterne para o **Modo de edição** para destacar elementos na página.

## ID da tarefa

Cada execução de comprovação tem uma ID de tarefa exclusiva, mostrada na parte inferior do painel. É útil principalmente quando um administrador está solucionando problemas em uma execução específica. Passe o mouse sobre a ID e selecione o ícone de cópia que aparece à direita; a ID é copiada para a área de transferência e uma mensagem de confirmação é exibida. Inclua essa ID ao relatar um problema.

Quando você usa a opção Comprovação fora do Editor universal (por exemplo, por meio do Sidekick ou de um bookmarklet), o rodapé do painel também mostra o nome da organização acima da ID da tarefa. No Editor universal, sua organização aparece no cabeçalho do AEM.
