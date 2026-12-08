---
title: Configurações de auditoria de comprovação
description: Saiba como configurar auditorias de Comprovação para um site ou para toda a organização no AEM Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '2412'
ht-degree: 0%
---
# Configurações de auditoria de comprovação

![A página Configurações de Comprovação com a auditoria de Links Internos foi expandida, mostrando os URLs a serem ignorados para o site e para a organização](./assets/audit-settings/hero.png){align="center"}

Algumas auditorias de Comprovação têm configurações que alteram o que verificam, como links a serem ignorados. Você gerencia essas configurações no AEM Sites Optimizer, na página **Configurações de simulação**. Você pode definir cada um para um único site ou para toda a organização, se tiver permissão. Consulte [Quem pode alterar as configurações](#who-can-change-the-settings).

As seguintes auditorias têm configurações:

| Auditoria | Configuração | O que faz |
|---|---|---|
| [Links externos](./opportunities/seo/external-links.md) | **Domínios a serem ignorados** | Os links para esses domínios e seus subdomínios não são verificados ou relatados. |
| [Links internos](./opportunities/seo/internal-links.md) | **URLs a serem ignoradas** | Os links que correspondem a essas entradas não são verificados, contados ou relatados. |
| [Pesquisa de termos](./opportunities/seo/term-search.md) | **Pesquisar termos** | Localiza palavras e frases configuradas, com substituições opcionais recomendadas. |

## Abra as configurações de Comprovação

1. Ir para [AEM Sites Optimizer](https://experience.adobe.com/sites-optimizer/home).
1. Select **Configurações** (o ícone de engrenagem) na navegação à esquerda.
1. No cartão **Configurações de Comprovação**, selecione **Gerenciar configurações**.

A página **Configurações de simulação** é aberta para o site selecionado no Sites Optimizer. O texto sob o título da página inclui o domínio do site, para que você possa ver qual site está alterando.

A página lista cada auditoria que tem configurações e execuções para este site. Se uma auditoria não for executada para o site, suas configurações não serão mostradas. Expanda uma auditoria para ver e alterar suas configurações.

Se nenhuma auditoria com configurações for executada para o site, a página mostrará **Nenhuma configuração de Comprovação para este site**. Para ativar uma auditoria, entre em contato com o Suporte ao cliente da Adobe.

### Abrir as configurações em Comprovação

* **Todas as auditorias:** selecione **Configurações** (o ícone de engrenagem) no cabeçalho Comprovação ou em **Mais ações** (**...**).
* **Uma auditoria:** na página de detalhes **Links Internos** ou **Links Externos**, selecione **Configurações de Links Internos** ou **Configurações de Links Externos** (o ícone de engrenagem) no final do título de auditoria. A página é aberta com essa auditoria expandida.

A página é aberta em uma nova guia do navegador para o site da página que você está editando. Se você pertencer a mais de uma organização, ela será aberta na organização usada pela última vez na Experience Cloud. Se o site estiver em outra organização, alterne para essa organização e abra as configurações novamente.

### Link para as configurações de Comprovação

Para vincular diretamente à página **Configurações de Comprovação** de um site, use a URL a seguir. Substitua `<org>` com sua organização e `<site id>` com a ID do site:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight
```

Para abrir a página com uma auditoria já expandida, adicione o parâmetro `audit` com o nome da auditoria da tabela abaixo. Por exemplo:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight?audit=internal-links-preflight
```

| Auditoria | Valor de `audit` |
|---|---|
| Links externos | `external-links-preflight` |
| Links internos | `internal-links-preflight` |
| **Pesquisa de Termos** | `term-search` |

Sem o parâmetro `audit`, a página é aberta com todas as auditorias recolhidas. O mesmo acontece quando o valor não está na tabela ou quando a auditoria não é executada para o site. Nesses casos, a página também remove o parâmetro do URL.

## Quem pode alterar as configurações

Qualquer pessoa que possa exibir um site pode abrir a página **Configurações de Comprovação**. Para alterar as configurações, você precisa do seguinte acesso. Para obter mais informações, consulte [Gerenciar permissões de usuário](../manage-permissions.md).

* **Este site:** o recurso **Configurar** para o site. Sem ele, a página mostra **Você pode exibir essas configurações, mas não tem permissão para alterá-las.** Se o [gerenciamento de usuários e acessos](../manage-permissions.md#turn-on-user-and-access-management) não estiver ativado para sua organização, qualquer pessoa que possa abrir a página poderá alterar as configurações deste site.
* **Organização:** o recurso **Configurar** para o site e o acesso em toda a organização que inclui **Configurar**. Consulte [Funções em toda a organização](../manage-permissions.md#organization-wide-roles-admin-console).

Quando é possível alterar as configurações desse site, mas não da organização, você pode ver as entradas da organização, mas não pode alterá-las. A página mostra uma das seguintes observações para explicar o motivo:

| Nota | O que fazer |
|---|---|
| **Você pode alterar as configurações deste site, mas não da organização. Para obter acesso, peça a um administrador em sua organização.** | Solicite acesso a toda a organização a um administrador em sua organização. |
| **Você pode alterar as configurações deste site, mas não da organização. Para alterar as configurações da organização, entre em contato com o Suporte ao Cliente da Adobe.** | O gerenciamento de usuários e de acesso não está ativado para sua organização, portanto, somente a Adobe pode alterar as configurações da organização. Entre em contato com o Suporte ao cliente da Adobe. Consulte [Ativar o gerenciamento de usuários e acessos](../manage-permissions.md#turn-on-user-and-access-management). |
| **Não foi possível verificar se você pode alterar as configurações da organização. Tente novamente mais tarde.** | O Sites Optimizer não pôde verificar seu acesso. Recarregue a página mais tarde. |

## Configurações do site e da organização

Cada configuração tem duas listas de entradas:

* **Este site:** entradas que se aplicam somente ao site que você está alterando.
* **Organização:** entradas que se aplicam a todos os sites da organização.

A auditoria utiliza ambas as listas em conjunto. Por exemplo, se a lista de organizações ignora `example.com` e a lista deste site ignora `example.org`, a auditoria de Links Externos para este site ignora ambos os domínios.

A página mostra as entradas de ambas as listas em uma tabela. A coluna **Escopo** mostra a lista em que cada entrada está:

| Escopo | A entrada está em | Aplica-se | **Aplica-se a** na caixa de diálogo |
|---|---|---|---|
| **Site** | A lista deste site | Somente este site | **Este site** |
| **Org** | A lista de organizações | Todos os sites da organização | **Organização** |
| **Org** e **Site** | Ambas as listas | Todos os sites da organização | **Organização** |

A próxima coluna, nomeada com base na configuração, como **URLs a serem ignoradas**, mostra a entrada. Se você puder alterar a entrada, sua linha também terá os botões editar e remover.

Para **Domínios a serem ignorados** e **URLs a serem ignorados**, as seguintes regras se aplicam:

* Uma entrada para este site não pode repetir uma entrada da organização, pois a entrada da organização já se aplica a este site. A página mostra **Esta entrada já se aplica à organização.**
* Quando você adiciona uma entrada de organização que a lista deste site já tem, a página remove a entrada da lista deste site e informa isso. As listas de outros sites não são alteradas.
* Uma entrada pode estar em ambas as listas se tiver sido salva em ambas antes. Quando você pode alterar as configurações da organização e editar esta entrada, a caixa de diálogo começa em **Organização** e sua alteração substitui ambas as cópias.

**Os termos de pesquisa** usam colunas separadas para **Texto de pesquisa** e **Substituição recomendada**. Uma entrada de site pode repetir um termo de pesquisa de organização para fornecer uma substituição diferente para esse site. Consulte [Pesquisa de termos: Termos de pesquisa](#term-search-search-terms).

## Adicionar, alterar e remover entradas

Para adicionar uma entrada:

1. Expanda a auditoria.
1. Selecione **Adicionar**. Uma caixa de diálogo é aberta.
1. Informe a entrada.
1. Se você puder alterar as configurações da organização, escolha **Aplica-se a**: **Este site** (o padrão) ou **Organização**. Caso contrário, a entrada se aplica a este site.
1. Selecione **Adicionar**. Se a entrada não for válida, a caixa de diálogo informará o motivo e nada será adicionado.

Uma nova entrada mostra **Novo** na parte superior da tabela até que você salve.

Para alterar uma entrada existente, use os botões em sua linha:

* Para alterar a entrada, selecione o botão Editar (o ícone de lápis). Altere a entrada e selecione **Aplicar**. Se você puder alterar as configurações da organização, também poderá alterar **Aplica-se a** para mover a entrada para outra lista.
* Para excluir a entrada, selecione o botão remover (o ícone da lixeira).

Você pode alterar e deletar as entradas da organização somente se puder alterar as configurações da organização.

Suas alterações não serão salvas até que você selecione **Salvar**. Até lá, o título da auditoria mostra **Alterações não salvas**. Para desfazer todas as alterações não salvas da auditoria, selecione **Descartar alterações**.

## Salve as configurações

Select **Save** para salvar as alterações para uma auditoria. Cada auditoria tem seu próprio botão **Salvar**.

Se suas alterações incluírem entradas da organização, o **Salvar alterações para a organização?** A caixa de diálogo solicita sua confirmação, pois as alterações se aplicam a todos os sites da organização. Select **Salve** para continuar.

Quando o salvamento for concluído, a página mostrará **as configurações de Comprovação salvas.**

Se outro usuário alterou as configurações da organização enquanto você estava editando, o salvamento é interrompido e a página recarrega as configurações. Faça as alterações novamente e salve.

As configurações se aplicam à próxima execução de Comprovação. Eles não alterarão os resultados que a Comprovação já mostra. Para aplicar as novas configurações a uma página, selecione **Reanalisar** em Comprovação. Consulte [Resultados de auditoria em Comprovação](./audit-results.md#toolbar).

## Links externos: domínios a serem ignorados

Os links para um domínio em **Domínios a serem ignorados** e para seus subdomínios não são verificados e não são relatados. Por exemplo, `example.com` também ignora `www.example.com` e `blog.example.com`. No entanto, `www.example.com` não ignora `example.com`.

Digite apenas um nome de domínio:

* Não inclua `https://`, um caminho, uma porta, espaços ou curingas como `*`.
* Inclua pelo menos um ponto, como `example.com`.
* Use somente letras, números, hifens e pontos. Um hífen não pode ser o primeiro nem o último entre dois pontos.
* Insira um nome de domínio internacionalizado em sua forma `xn--` (punycode). Por exemplo, digite `bücher.example` como `xn--bcher-kva.example`.

As letras maiúsculas se tornam minúsculas e um ponto no final é removido. Cada lista pode ter até 200 domínios.

Para obter mais informações sobre a auditoria, consulte [Auditoria de Links Externos](./opportunities/seo/external-links.md).

## Links internos: URLs a serem ignorados

A auditoria de Links Internos não verifica, conta ou relata um link que corresponda a uma entrada em **URLs a serem ignoradas**.

### Insira uma entrada

Insira o caminho ao qual a página está vinculada:

* Em um site do AEM, insira o caminho do conteúdo, por exemplo `/content/site/en/page.html`.
* Em um site que usa o Editor Universal com Edge Delivery Services, insira o caminho do site, por exemplo `/en/page`.

Os espaços antes e depois de uma entrada são removidos. Cada lista pode ter até 200 entradas. Cada entrada pode ter até 2.048 caracteres, contando o caminho, o `#` e o fragmento.

### Como os links são correspondidos

* **Distinção entre maiúsculas e minúsculas:** uma entrada corresponde apenas ao mesmo caminho. Não há suporte para curingas.
* **A cadeia de caracteres de consulta e a barra à direita:** são ignoradas. `/a` e `/a/` são a mesma entrada, mas `/a.html` é uma entrada diferente.
* **Página inicial:** `/` ignora apenas links para a página inicial, não para todo o site.
* **Fragmentos:** uma entrada sem um fragmento ignora todos os links para essa página. Uma entrada com um fragmento, como `/page#pricing`, ignora somente links com exatamente esse fragmento.
Adicione o fragmento quando o JavaScript manipulá-lo, por exemplo, uma rota como `/app#/settings` ou uma guia que é criada quando a página é carregada. Em seguida, a verificação **Fragmento ausente** não relata um link que funcione.
* **Caracteres codificados:** um caractere codificado e o caractere simples são iguais. Por exemplo, `/fr/%C3%A9t%C3%A9.html` e `/fr/été.html` correspondem um ao outro. Um `%`, `/`, `?`, `#` codificado ou um espaço, como `%20`, permanece codificado. Um `%` que não inicia um caractere codificado é salvo como `%25`.
* **Segmentos de pontos:** `.` e `..` segmentos são resolvidos. Por exemplo, `/a/../b` é salvo como `/b`.
* **Host:** uma entrada com um host, como `https://www.example.com/a`, corresponde somente a links para esse host e porta. `http` e `https` são a mesma coisa.
A auditoria de Links internos verifica apenas os links para o host da página que você está editando. Portanto, uma entrada com outro host geralmente não tem efeito. Para ignorar links para outro site, adicione seu domínio a [Domínios a serem ignorados](#external-links-domains-to-ignore).

### Entradas que não são válidas

A página não adiciona uma entrada e o Sites Optimizer não a salva quando a entrada:

* não tem host e não inicia com `/`. Por exemplo, `page.html`, `../page.html`, `?x` e `..` não são válidos. Elas não são salvas como página inicial.
* começa com `//`.
* contém um espaço ou um caractere de controle no host, no caminho ou no fragmento. Um espaço na cadeia de caracteres de consulta é permitido, pois ela é ignorada.
* contém uma tabulação ou uma quebra de linha.
* contém `*`, também quando está codificado como `%2A`.
* contém um nome de usuário ou senha, como `user:password@`.
* usa um esquema diferente de `http` ou `https`.
* O tem um endereço IPv6 entre parênteses como host.
* O tem um host internacionalizado que não está no código de interrupção.

### Avisa quando você adiciona uma entrada

Depois de adicionar uma entrada, a página pode mostrar um aviso em sua linha. Um aviso informa quando:

* a página alterou a entrada para o formulário que ela salva, por exemplo, sem uma sequência de consulta ou uma barra à direita.
* a entrada tem um host, portanto, ela só corresponde aos links para esse host. Consulte **Host** em [Como os links são correspondidos](#how-links-are-matched).
* a entrada também abrange entradas que já estão na lista. Por exemplo, você adicionou `/my/page` enquanto `/my/page#hello` está na lista. A página mantém `/my/page#hello`, mas não tem mais efeito. Remova-a se não precisar mais dela.

A página não adiciona uma entrada que uma entrada mais ampla já cobre. Por exemplo, `/a` já ignora `/a#top` e `https://www.example.com/a`, então você não pode adicioná-los. Para ignorar apenas os links mais estreitos, remova primeiro a entrada mais ampla.

Para obter mais informações sobre a auditoria, consulte [auditoria de Links Internos](./opportunities/seo/internal-links.md).

## Pesquisa de termos: Pesquisar termos

A auditoria Pesquisa de termos encontra as palavras e frases em **Termos de pesquisa** e recomenda a substituição configurada para cada uma. As configurações de **Pesquisa de Termos** aparecem somente quando a auditoria está habilitada para o site.

### Adicionar um termo de pesquisa

1. [Abra as configurações de Comprovação](#open-the-preflight-settings) e expanda **Pesquisa de Termos**.
1. Em **Termos de pesquisa**, selecione **Adicionar**.
1. Insira o **Texto de pesquisa**, até 200 caracteres. Este campo é obrigatório. Espaços em branco à esquerda e à direita são removidos e espaços em branco consecutivos se tornam um único espaço.
1. Opcionalmente, insira uma **Substituição recomendada**, até 500 caracteres. Deixe em branco para solicitar que os autores revisem o texto correspondente sem recomendar uma redação específica.
1. Se você puder alterar as configurações da organização, escolha **Aplicável a**: **Este site** ou **Organização**.
1. Select **Adicionar**, depois **Salvar** para a auditoria. Confirme quaisquer alterações em toda a organização quando solicitado.

Cada lista aceita até 100 termos, portanto, um site pode usar até 200 termos em suas listas de site e organização. Uma substituição recomendada que é idêntica ao texto de pesquisa após a normalização de espaço em branco é rejeitada. Uma substituição que altera somente as letras maiúsculas, como `tbd` para `TBD`, é permitida.

### Como os termos do site e da organização se combinam

A auditoria verifica os termos de ambas as listas. O texto de pesquisa é comparado independentemente de letras maiúsculas ou minúsculas ao combinar entradas:

* Um termo de site que não está na lista de organizações adiciona outro termo para verificação.
* Uma entrada de site com o mesmo texto de pesquisa substitui a substituição recomendada da organização quando o site fornece uma substituição.
* Uma substituição de site em branco mantém a substituição da organização. A tabela identifica a substituição como herdada.
* Remover uma entrada de site restaura a entrada da organização, se existir. Isso não impede que a auditoria verifique o termo dessa organização.

Use os botões editar e remover para alterar as entradas existentes e selecione **Salvar**. As configurações se aplicam à próxima execução de Comprovação. Select **Reanalisar** para verificar uma página com os termos salvos.

Não há termos incorporados. Se ambas as listas estiverem vazias, uma auditoria de pesquisa de termo ativada será exibida como aprovada, pois não há nada a ser pesquisado.

Para obter regras e orientações sobre como resolver resultados, consulte [Auditoria de pesquisa de termo](./opportunities/seo/term-search.md).
