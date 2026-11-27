---
title: Integrar o Sites Optimizer com o Jira
description: Saiba como preparar a Jira Cloud, conectá-la ao AEM Sites Optimizer e criar tíquetes Jira a partir de problemas de oportunidade, com e sem anexos de patch de código.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 02af6a1c4620fb1db77dbbb233ec9f7a1c8d5d9d
workflow-type: tm+mt
source-wordcount: '2746'
ht-degree: 3%
---

# Integrar o Sites Optimizer com o Jira

Transforme problemas de oportunidade em tíquetes Jira sem sair do AEM Sites Optimizer. Cada tíquete carrega as páginas afetadas, os detalhes do problema e a correção sugerida, para que sua equipe possa planejar e acompanhar o trabalho no Jira. Quando uma correção de código é sugerida para os problemas selecionados, o Sites Optimizer a anexa ao ticket.

<!-- VIDEO TODO: end-to-end overview (connect, configure, create). Upload through Experience League, then replace this comment with the video shortcode using the hosted video ID. -->

>[!NOTE]
>
>A integração funciona somente com sites da **Jira Cloud**. O Jira Data Center e o Jira Server não são compatíveis.

<!-- CONFIRM: availability wording. Trial users get the integration by default. Confirm what to tell paid customers (enablement through the account team / CSE?). The Create Jira ticket dialog shows a Beta badge, so confirm whether to say Beta or Early Access. -->

>[!AVAILABILITY]
>
>Entre em contato com sua equipe de conta ou com o Engenheiro de sucesso do cliente se você não vir **Conectar-se à Jira Cloud** em **Configurações** ou **Criar tíquete** sobre as oportunidades com suporte.

## Como funciona {#how-it-works}

A configuração da integração envolve três estágios:

| Fase | Quem faz isso | Onde |
|---|---|---|
| [Preparar suas contas](#prerequisites) | Administrador do site Jira e administrador da organização da Adobe | Administração Atlassiana e Adobe Admin Console |
| [Conectar Jira e definir padrões](#configure-jira) | Usuário do Sites Optimizer que autoriza a conexão | **Configurações** no Sites Optimizer |
| [Criar tíquetes](#create-tickets) | Qualquer pessoa que trabalha em oportunidades | Páginas de oportunidade |

Você conclui as duas primeiras etapas uma vez para a sua organização. Depois disso, qualquer pessoa com acesso poderá criar tickets a partir das oportunidades compatíveis.

## Preparar suas contas {#prerequisites}

O Sites Optimizer cria tíquetes Jira em nome da conta que autoriza a conexão. Prepare essa conta no Jira e no Adobe antes de se conectar. Essas etapas se aplicam a todos os sites da Jira Cloud.

>[!TIP]
>
>Use uma conta de serviço dedicada para a conexão, por exemplo `aso-jira@yourcompany.com`, em vez de uma conta pessoal. Uma conta pessoal funciona, mas isso não é recomendado: os tíquetes são criados em nome dessa pessoa e a conexão depende de seu acesso.

### Convidar a conta para o site Jira {#invite-to-jira}

1. Acesse [admin.atlassian.com](https://admin.atlassian.com), selecione sua organização e selecione **Convidar usuários**.

   ![Página de visão geral da Administração Atlassian com a ação rápida Convidar usuários](./assets/jira-integration/atlassian-invite-users.png){align="center"}

1. Digite o endereço de email da conta.
1. Na lista **Aplicativos**, encontre **Jira** e defina **Função** como **Usuário**. Não use o **Convidado**, que dá acesso a apenas um espaço atribuído.

   ![Caixa de diálogo Convidar usuários com a função Jira definida como Usuário](./assets/jira-integration/atlassian-invite-role-user.png){align="center"}

1. Defina a **Associação de grupo** como `jira-users-<site>`, o grupo Jira padrão. Isso concede acesso ao produto e à função de projeto **Membro** interna.

   ![Lista de associação de grupo com o grupo padrão jira-users destacado](./assets/jira-integration/atlassian-invite-group-membership.png){align="center"}

1. Confirme se a função é **Usuário** e o grupo é `jira-users-<site>` e selecione **Enviar convite**.

A conta convidada aceita o convite e entra com, ou cria, uma conta Atlassian.

>[!IMPORTANT]
>
>A conta deve ter permissão para criar problemas em todos os projetos Jira nos quais você deseja que a Sites Optimizer crie tíquetes. Se seus projetos usam esquemas de permissão personalizados, peça ao administrador Jira para conceder à conta a permissão **Criar problemas**.

### Conceder acesso à conta ao Sites Optimizer {#grant-aso-access}

A conta que autoriza a conexão Jira deve poder fazer logon no Sites Optimizer para sua organização. A forma como você concede esse acesso depende do seu plano do Sites Optimizer.

>[!BEGINTABS]

>[!TAB Clientes pagos]

Adicionar a conta a um perfil de produto do AEM Sites Optimizer na Adobe Admin Console:

1. Acesse [adminconsole.adobe.com](https://adminconsole.adobe.com) e selecione **Produtos** > **Adobe Experience Manager Sites Optimizer**.
1. Selecione o perfil de produto de que a conta precisa. A integração do Jira está disponível em todos os perfis de produto do Sites Optimizer.

   ![Adobe Admin Console mostrando os perfis de produto do Sites Optimizer](./assets/jira-integration/admin-console-product-profiles.png){align="center"}

1. Selecione a guia **Usuários**, selecione **Adicionar usuário**, insira o endereço de email da conta e selecione **Salvar**.

Para obter mais informações sobre perfis de produtos e funções, consulte [Gerenciar permissões de usuário](/help/documentation/manage-permissions.md).

>[!TAB Clientes de avaliação]

A versão de avaliação do Sites Optimizer não inclui perfis de produto do Sites Optimizer na Admin Console. Em vez disso, a conta precisa acessar o Adobe Experience Manager em sua organização da Adobe:

1. Verifique se a conta é um usuário em sua organização da Adobe.
1. Verifique se foi atribuído um perfil de produto à conta para pelo menos um destes produtos:

   * **Adobe Experience Manager as a Cloud Service**
   * **Adobe Experience Manager Managed Services**
   * **Adobe Experience Manager Edge Delivery Services**

   Se a conta não tiver um desses perfis de produto, peça ao administrador do sistema da sua organização da Adobe para atribuir um no [Adobe Admin Console](https://adminconsole.adobe.com).

1. Faça logon no Sites Optimizer com a conta e selecione sua organização. Consulte a [avaliação do Sites Optimizer](/help/documentation/trial.md).

>[!ENDTABS]

>[!IMPORTANT]
>
>Adicione a conta à sua organização da Adobe **antes** de autorizar a conexão Jira. Caso contrário, a conexão falhará com &quot;Você não é membro dessa organização&quot;.

## Conectar Jira e definir padrões de tíquete {#configure-jira}

<!-- VIDEO TODO: connect and configure Jira (about 60 seconds). -->

### Conectar ao Jira {#connect-to-jira}

<!-- CONFIRM: only an administrator can connect Jira and set ticket creation defaults? Carried over from PR #162; not confirmed. -->

1. Faça logon no Sites Optimizer com a conta preparada.
1. Selecione **Configurações** e vá para a seção **Conectar-se à Jira Cloud**. Uma nova conexão mostra o status **Não conectado**.

   ![Página Configurações mostrando a seção Conectar ao Jira Cloud com o status Não conectado](./assets/jira-integration/settings-jira-not-connected.png){align="center"}

1. Selecione **Conectar à Jira Cloud**.
1. Na página Atlassian, autorize a conexão e selecione o site Jira quando solicitado.

   <!-- SCREENSHOT TODO: ![Atlassian authorization page listing the Jira site to connect](./assets/jira-integration/atlassian-authorize-site.png){align="center"} -->

Quando você retorna ao Sites Optimizer, o status muda para **Conectado** e a seção mostra **Site conectado** com a URL do site Jira.

>[!NOTE]
>
>A conexão se aplica a toda a organização. Ele é compartilhado por todos os sites e usuários, e qualquer alteração feita em **Configurações** se aplica a todos. Você pode conectar um site Jira de cada vez. Para usar um site Jira diferente, desconecte o atual primeiro.

### Definir padrões de criação de tíquete {#ticket-defaults}

Após se conectar, defina os padrões que o Sites Optimizer aplica a cada ticket.

![Seção Conectar-se à Jira Cloud mostrando o status Conectado, o site Jira conectado e o formulário de padrões de criação de tíquete](./assets/jira-integration/settings-ticket-defaults.png){align="center"}

| Texto | Obrigatório | Descrição |
|---|---|---|
| **Projeto** | Sim | O projeto Jira onde os tíquetes são criados. |
| **Tipo de problema** | Sim | O tipo de problema Jira para novos tíquetes, como **Tarefa**. Disponível após selecionar um projeto. |
| **Rótulos** | Não | Rótulos adicionados a cada tíquete, como `aso` ou `sites-optimizer`. |
| **Prioridade** | Não | A prioridade de tíquete padrão, como **Alta**, **Medium** ou **Baixa**. |
| **Problema principal (épico)** | Não | A chave de uma imagem épica para vincular tíquetes, como `ASO-42`. |

Selecione **Salvar padrões**. Uma mensagem &quot;Padrões de tíquete salvos&quot; confirma a alteração.

>[!IMPORTANT]
>
>Não é possível criar tíquetes até que você defina **Projeto** e **Tipo de problema**. A **Prioridade** e a **Questão principal (épica)** devem corresponder exatamente aos seus valores Jira, incluindo letras maiúsculas e minúsculas.

As alterações feitas nos padrões se aplicam somente a novos tíquetes. Os tíquetes que você já criou não são alterados. Ao criar um ticket, você pode alterar qualquer um desses valores para esse ticket sem afetar os padrões salvos.

### Verifique a conexão {#verify-connection}

Confirme se a configuração funciona:

* A lista **Projeto** em **Padrões de criação de tíquete** mostra seu projeto Jira.
* Criar um tíquete a partir de uma oportunidade retorna uma chave de tíquete Jira e um link.
* Se uma correção de código for sugerida para os problemas, o ticket o incluirá como um anexo.

### Gerenciar a conexão {#manage-connection}

Use os botões na seção **Conectar-se à Jira Cloud** para gerenciar a conexão:

* **Ir para Jira**: abre seu site Jira conectado.
* **Reconectar ao Jira**: aparece quando o status é **Reautorização necessária**. Selecione-a e autorize a conexão novamente com o mesmo site Jira.
* **Desconectar**: remove a integração depois que você confirma **Desconectar Jira?**. Você não pode mais criar tíquetes de oportunidades até se conectar novamente.
* **Limpar padrões**: remove todos os padrões salvos. A criação de tíquete permanece indisponível até que você defina **Projeto** e **Tipo de problema** novamente.

### Solução de problemas de erros de conexão {#connection-errors}

| Mensagem | O que fazer |
|---|---|
| Você não é membro desta organização. Peça ao administrador para adicioná-lo antes de conectar o Jira. | Adicione a conta à sua organização da Adobe e ao perfil do produto. Consulte [Conceder acesso à conta para o Sites Optimizer](#grant-aso-access). |
| Você selecionou um site Jira diferente. Desconecte a conexão atual primeiro e, em seguida, conecte o novo site. | Selecione **Desconectar** e conecte o site Jira desejado. |
| Já existe uma conexão com este site do Jira para sua organização. | O site já está conectado. Abra **Configurações** para examinar a conexão. |
| A autorização Jira foi negada. Tente novamente e conceda acesso quando solicitado. | Selecione **Conectar-se à Jira Cloud** novamente e permita o acesso na página Atlassian. |
| A sessão de autorização expirou. Tente se conectar novamente. | Selecione **Conectar-se à Jira Cloud** novamente e conclua a autorização Atlassian em 10 minutos. |

## Criar tíquetes Jira a partir de oportunidades {#create-tickets}

Você pode criar tíquetes das sete oportunidades a seguir:

* [Texto alternativo ausente](/help/documentation/opportunities/missing-alt-text.md)
* [Backlinks corrompidos](/help/documentation/opportunities/broken-backlinks.md)
* [Links internos corrompidos](/help/documentation/opportunities/broken-internal-links.md)
* [Core Web Vitals](/help/documentation/opportunities/core-web-vitals.md)
* [Problemas de acessibilidade](/help/documentation/opportunities/accessibility-issues.md) (Corrigir rótulos ARIA)
* Contraste de cores
* [Problemas de acessibilidade de formulários](/help/documentation/opportunities/forms-accessibility-issues.md)

<!-- CONFIRM: the docs repo has no page for the Color contrast opportunity (accessibility-issues.md does not mention it). Link it once a page exists. -->

Os exemplos neste artigo usam Texto alternativo ausente, Links retroativos quebrados e Vídeos da Web principais. As etapas são as mesmas para as outras oportunidades.

<!-- VIDEO TODO: create a ticket from an opportunity (about 60-90 seconds). -->

### Criar um tíquete {#create-a-ticket}

As etapas são as mesmas para todas as oportunidades suportadas.

1. Abra a oportunidade e selecione um ou mais problemas.
1. Selecione **Criar tíquete**.

   Se o Jira não estiver conectado, a página exibirá **Configurar Jira**. Selecione para abrir a seção Jira em **Configurações**, conclua o [Conectar Jira e defina os padrões do tíquete](#configure-jira).

1. Na caixa de diálogo **Criar tíquete Jira**, revise os detalhes do tíquete. A caixa de diálogo é pré-preenchida com os padrões e com os problemas selecionados.
1. Selecione **Criar**.

A caixa de diálogo contém os seguintes campos:

| Texto | Descrição |
|---|---|
| **Nome do tíquete** | O resumo do tíquete. Obrigatório. |
| **Tags** | Rótulos adicionados ao tíquete Jira. |
| **Projeto** | O projeto Jira. Obrigatório. |
| **Prioridade** | A prioridade do tíquete. |
| **Tipo de problema** | O tipo de problema Jira. Obrigatório. Selecione um projeto primeiro. |
| **Épico (pai)** | A chave de uma imagem principal, como `ASO-42`. |
| **Nome do Problema** e **Descrição do Problema** | Um par para cada problema selecionada. Edite-as para ajustar o que o ticket diz sobre cada problema. |

O Sites Optimizer cria o ticket e mostra &quot;ticket Jira criado&quot;. A chave Jira do tíquete aparece como um link na coluna **Link do tíquete** da lista de problemas. Selecione o link para abrir o tíquete no Jira. Problemas sem um tíquete exibem um traço (-).

![Lista de problemas de texto alternativo ausente com a coluna Link do tíquete mostrando a chave do tíquete Jira criada para um problema](./assets/jira-integration/ticket-link-column.png){align="center"}

>[!NOTE]
>
>Quando você seleciona mais de um problema, o Sites Optimizer cria **um tíquete agrupado** que lista cada problema selecionado. Ele não cria um tíquete separado para cada problema. Cada problema pode pertencer a apenas um tíquete. **Criar tíquete** está desabilitado quando nenhum problema é selecionado ou quando qualquer problema selecionado já tem um tíquete. Limpe os problemas que já mostram um link de tíquete e selecione **Criar tíquete**.

<!-- CONFIRM: the Accessibility dialog uses a single Title and Description editor (with Preview) instead of per-issue Issue Name/Issue Description cards. Decide whether to call this out. Also confirm the accessibility code-fix attachment wording: it is attached only when the code-patch auto-fix is enabled. -->

Nos campos **Descrição do Problema** e **Descrição**, você pode usar o Markdown, como `**bold**`, `*italic*`, `- bullets` e listas numeradas. Alternar para **Visualização** para verificar a formatação.

Os exemplos a seguir usam oportunidades que cada cliente da Sites Optimizer pode usar, para que você veja a mesma experiência em qualquer plano. O primeiro exemplo cria um tíquete para um problema, o segundo para vários problemas de uma só vez e o terceiro mostra um tíquete com um anexo de correção de código.

### Exemplo: criar um tíquete para um problema {#example-single-issue}

Use um tíquete de problema único quando uma correção precisar de seu próprio proprietário ou data de vencimento. Este exemplo usa **Texto alternativo ausente**.

1. Abra **Texto alternativo ausente** e selecione uma imagem.

   ![Oportunidade de texto alternativo ausente com uma imagem selecionada e a ação Criar tíquete disponível](./assets/jira-integration/alt-text-select-issue.png){align="center"}

1. Selecione **Criar tíquete**.
1. Na caixa de diálogo **Criar tíquete Jira**, mantenha o **Nome do tíquete** preenchido previamente, como `[ASO] Missing alt text – found on https://www.adobe.com/br/products/photoshop/generative-fill.html`, ou edite-o.
1. Revise o **Nome do Problema** e a **Descrição do Problema**. A descrição lista a **URL da Página**, a **URL da Imagem** e o **texto alternativo sugerido**.

   ![Caixa de diálogo Criar tíquete Jira para texto alternativo ausente mostrando o nome do tíquete, o projeto, o tipo de problema e um bloco de problemas](./assets/jira-integration/alt-text-dialog.png){align="center"}

1. Selecione **Criar**.

O tíquete Jira lista a página afetada, seguido pelo problema:

```markdown
**Affected pages:**
- https://www.adobe.com/br/products/photoshop/generative-fill.html

---

**[ASO] Missing alt text – found on https://www.adobe.com/br/products/photoshop/generative-fill.html**

**Page URL:** https://www.adobe.com/br/products/photoshop/generative-fill.html

**Image URL:** https://www.adobe.com/br/cc-shared/fragments/products/photoshop/generative-fill/personalization/media_1986ceaab1420f3df0c4ff92b962e01bd402c0d53.jpg?width=750&format=jpg&optimize=medium

**Suggested alt text:** Photoshop Generate Similar displays three variations of a red-and-green tomato on a plate.
```

![Tíquete Jira criado a partir de um problema de texto alternativo ausente mostrando a página afetada, a URL da imagem e o texto alternativo sugerido](./assets/jira-integration/alt-text-jira-ticket.png){align="center"}

### Exemplo: criar um tíquete para vários problemas {#example-multiple-issues}

Use um tíquete agrupado quando uma equipe corrigir vários problemas juntos. Este exemplo usa **backlinks desfeitos**.

1. Abra **Backlinks desfeitos** e selecione vários backlinks.
1. Selecione **Criar tíquete**.
1. Na caixa de diálogo **Criar tíquete Jira**, revise o **Nome do tíquete**. Com vários problemas selecionados, ele mostra o número de páginas afetadas, como `[ASO] Broken backlink found – 2 pages`. A caixa de diálogo mostra um par de **Nome do Problema** e **Descrição do Problema** para cada backlink selecionado.

   ![Caixa de diálogo Criar tíquete Jira para backlinks desfeitos mostrando um nome de tíquete e um bloco de problemas para cada backlink selecionado](./assets/jira-integration/broken-backlinks-dialog.png){align="center"}

1. Para cada backlink, examine a **URL de destino corrompida** e o **redirecionamento sugerido**. Quando disponível, a descrição também inclui a **lógica da IA**. Se você editou o redirecionamento sugerido na oportunidade, o tíquete usa o URL editado.
1. Selecione **Criar**.

O Sites Optimizer cria um tíquete. Ela lista as páginas de referência, seguidas por uma seção para cada backlink. Linhas horizontais separam as seções:

```markdown
**Referring pages:**

- https://archive.nytimes.com/www.nytimes.com/library/cyber/qa/101797qa.html
- https://www.theguardian.com/education/gcses2003/0,13395,976930,00.html

---

**[ASO] Broken backlink found – https://www.adobe.com/support/flash/how/subjects/jpdemo/**

**Broken target URL:** https://www.adobe.com/support/flash/how/subjects/jpdemo/

**Suggested redirect:** https://www.adobe.com/br/support/flash/

---

**[ASO] Broken backlink found – https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English**

**Broken target URL:** https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English

**Suggested redirect:** https://www.adobe.com/br/shockwave/download/
```

![Tíquete Jira criado a partir de dois backlinks quebrados mostrando as páginas de referência e uma seção para cada backlink](./assets/jira-integration/broken-backlinks-jira-ticket.png){align="center"}

Ambos os links retroativos agora mostram a mesma chave Jira na coluna **Link de tíquete**, pois pertencem a um tíquete agrupado.

![Lista de problemas de backlinks desfeitos com a mesma chave de tíquete Jira mostrada na coluna Link do tíquete para os dois backlinks no tíquete](./assets/jira-integration/broken-backlinks-ticket-links.png){align="center"}

### Exemplo: um ticket com um anexo de correção de código {#example-core-web-vitals}

Quando o Sites Optimizer sugere uma correção de código para os problemas selecionados, a correção é anexada ao ticket Jira. Se mais de um patch for aplicado, eles serão combinados em um único arquivo, para que os desenvolvedores possam revisar e aplicar as alterações. Os sinais vitais da Web principais são um exemplo comum.

1. Abra o **Core web vitals** e selecione as páginas que deseja corrigir.
1. Selecione **Criar tíquete**.
1. Na caixa de diálogo, revise o **Nome do tíquete**, como `[ASO] Core Web Vitals issue – 2 affected pages`, e os detalhes de cada página:

   * **Página**
   * **Problemas da área de trabalho**: as métricas com falha na área de trabalho, com seus valores.
   * **Problemas de publicação de conteúdo para dispositivos móveis**: as métricas com falha nos dispositivos móveis, com seus valores.
   * **Recomendações**: as correções sugeridas para a página.

   ![Caixa de diálogo Criar tíquete Jira para vitais da Web principais mostrando os campos de tíquete e, para uma página afetada, os problemas da área de trabalho, problemas de dispositivos móveis e recomendações](./assets/jira-integration/cwv-dialog.png){align="center"}

1. Selecione **Criar**.

Se uma correção de código for sugerida para as páginas selecionadas, ela será anexada ao tíquete como um único arquivo `.diff`. Um ticket transporta no máximo um anexo, de até 3 MB. Se nenhuma correção for sugerida, o Sites Optimizer ainda criará o ticket com os detalhes e as recomendações, mas sem um anexo.

>[!NOTE]
>
>Se a correção de código combinada para a sua seleção for maior que 3 MB, o tíquete não poderá ser criado. Selecione menos páginas e crie o tíquete novamente.

![Tíquete Jira criado a partir de vitais da Web principais com o arquivo de correção de código combinado na seção Anexos](./assets/jira-integration/cwv-jira-ticket-attachment.png){align="center"}

Baixe o arquivo `.diff` do tíquete Jira e aplique-o ao repositório de código, por exemplo, com `git apply`. O arquivo contém o patch para cada página selecionada:

![O arquivo de correção de código combinado mostrando uma alteração para cada uma das duas páginas selecionadas](./assets/jira-integration/cwv-diff-file.png){align="center"}

Revise as alterações antes de mesclá-las. Para obter mais orientações, consulte [Preparando patches de código](/help/documentation/opportunities/preparing-code-patches.md).

## O que cada tíquete contém {#ticket-contents}

| Oportunidade | Detalhes do tíquete |
|---|---|
| Texto alternativo ausente | Páginas afetadas e, para cada imagem, o URL da página, o URL da imagem e o texto alternativo sugerido. |
| Backlinks corrompidos | Páginas de referência e, para cada backlink, o URL de destino corrompido e o redirecionamento sugerido. Quando disponíveis, a fundamentação da IA. |
| Links internos corrompidos | Páginas de referência e, para cada link, o URL de destino corrompido e o redirecionamento sugerido. Quando disponíveis, a fundamentação da IA. |
| Core Web Vitals | Páginas afetadas e, para cada página, problemas de desktop, problemas com dispositivos móveis e recomendações. Uma sugestão de correção de código é anexada ao ticket. |
| Problemas de acessibilidade (corrija rótulos ARIA), contraste de cores e problemas de acessibilidade do Forms | URLs afetados, descrições de problemas, o local do HTML com falha e correções sugeridas. Quando uma correção de código está disponível, ela é anexada ao ticket. |

## Solução de problemas de criação de tíquete {#ticket-errors}

Se o Sites Optimizer mostrar &quot;Falha ao criar tíquete Jira&quot;, verifique o seguinte:

* **Tipo de projeto e problema**: o projeto selecionado e o tipo de problema ainda existem no Jira, e a conta conectada pode criar problemas nesse projeto.
* **Campos obrigatórios**: o projeto Jira não requer campos extras que a Sites Optimizer não preencha, como um campo obrigatório personalizado. Escolha um projeto ou tipo de problema sem campos obrigatórios extras ou peça ao administrador do Jira para tornar esses campos opcionais.
* **Prioridade e pai**: **Prioridade** e **Épico (pai)** correspondem exatamente aos valores que existem no site Jira, incluindo letras maiúsculas e minúsculas.
* **Tamanho do anexo**: para tíquetes com um patch de código, o patch combinado é de 3 MB ou menor. Selecione menos problemas e tente novamente.
* **Status da conexão**: em **Configurações**, o status **Conectar-se à Jira Cloud** é **Conectado**. Se mostrar **Reautorização necessária**, selecione **Reconectar ao Jira**.

## Perguntas frequentes {#faq}

+++Posso criar um tíquete para cada problema em vez de um tíquete agrupado?

Não. Selecionar vários problemas sempre cria um ticket agrupado.

+++

+++Posso alterar o tipo de projeto ou problema para um tíquete?

Sim. Altere **Projeto** ou **Tipo de problema** na caixa de diálogo **Criar tíquete Jira**. A alteração se aplica somente a esse ticket. Para alterar os padrões de todos os novos tíquetes, atualize os **padrões de criação de tíquete** em **Configurações**.

+++

+++O Sites Optimizer mostra o status de um tíquete Jira?

O Sites Optimizer mostra um link para o tíquete Jira na coluna **Link do tíquete** da lista de problemas. Gerencie o próprio ticket, incluindo seu status, destinatário e comentários no Jira.

+++

+++Posso usar o Jira Data Center ou o Jira Server?

Não. A integração é compatível somente com o Jira Cloud.

+++

## Consulte também {#also-see}

* [Configurações do Sites Optimizer](/help/documentation/settings.md)
* [Visão geral das oportunidades](/help/documentation/opportunities/overview.md)
* [Preparação de patches de código](/help/documentation/opportunities/preparing-code-patches.md)
