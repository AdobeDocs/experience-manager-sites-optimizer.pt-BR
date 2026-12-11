---
title: Notas de versão
description: Saiba mais sobre os novos recursos, melhorias e correções de erros mais recentes no Adobe Experience Manager Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 82dab18ce2ef5c3886ef134ad93f639a9c99c9ae
workflow-type: tm+mt
source-wordcount: '6715'
ht-degree: 1%
---

# Notas de versão

Esta página documenta as atualizações mais recentes, os novos recursos e as melhorias no Adobe Experience Manager Sites Optimizer.

Os recursos marcados como **(Acesso antecipado)** estão disponíveis mediante solicitação — entre em contato com a equipe de sua conta ou o Engenheiro de sucesso do cliente para habilitá-los para sua organização.

## 7-9 de dezembro de 2026 {#december-7-9-2026}

### Aprimoramentos

- **Classificação de Problema de Acessibilidade** — Identifique descobertas de práticas recomendadas e problemas que precisem de revisão manual quando esses resultados estiverem disponíveis, com rótulos consistentes em detalhes de problemas, relatórios e exportações.
- **Detalhes de Validação de Rótulo ARIA** — Antes da implantação, veja quando os rótulos propostos foram verificados no site sem alterá-los, em vez de em uma cópia.
- **Cobertura de Tráfego do Agente Pessoal (Acesso Antecipado)** — Revise o tráfego do Agente Claude quando disponível e veja quando a contagem começou, sem tratar dias anteriores não medidos como tráfego zero.
- **Contabilização de Tráfego de Protocolo do Personal Agent (Acesso Antecipado)** — Totais de tráfego, taxas de sucesso e detalhes do gráfico agora incluem verificações de arquivo de protocolo dos agentes quando essas solicitações são contadas, com explicações quando apenas as verificações de alguns agentes contribuem.

### Correções de erros

- Restauradas as ações **Exibir** para a Política de Segurança de Conteúdo, permissões de site, vulnerabilidades de site e problemas de script entre sites.
- Os resultados de permissão do Relatório de insights agora mostram usuários afetados, caminhos e permissões recomendadas, e os resultados da Política de segurança de conteúdo e do Core Web Vitals exibem recomendações mais claras.
- Os projetos que contêm apenas sites que não podem mais ser acessados agora ficam ocultos antes que você abra o seletor de projetos ou selecione um padrão.
- Um erro temporário de conexão ou de servidor não remove mais um item de navegação da Otimização de agente pessoal disponível para o restante da sessão.
- A disponibilidade do agente pessoal retém verificações quando um site não pode ser acessado e distingue problemas de conexão ou certificado de ocorrências de tempos limite e solicitações bloqueadas.
- A disponibilidade do agente pessoal não exibe mais as datas não confirmadas do próximo teste nem promete uma programação de teste semanal.
- A Otimização do Personal Agent mantém o tráfego oculto quando nenhuma atividade compatível está disponível e mostra suas guias sem alterar a seleção após o carregamento. Visualizações de tarefa, filtros e detalhes de implantação não causam mais saltos de página ou grandes espaços vazios.
- Os cabeçalhos de verificações do Site de Agente Pessoal e as contagens de cheques bloqueados agora permanecem legíveis em larguras estreitas.
- O Tráfego de agente pessoal agora retém o período de registro completo disponível quando uma origem de amostra não adiciona agentes medidos, em vez de reduzir desnecessariamente a janela de relatórios.

## 30 de novembro-6 de dezembro de 2026 {#november-30-december-6-2026}

### Novos recursos

- **Visualização do relatório do Sites Optimizer Insights (Acesso antecipado)** — Os usuários de avaliação podem abrir um relatório da Página inicial para analisar oportunidades de otimização adicionais, classificadas por valor anual projetado, com indicadores de prioridade claros e resumos de valores compactos.
- **Atualização do Conteúdo** — Compare o conteúdo original com as atualizações sugeridas, edite o texto de substituição e implante atualizações qualificadas após uma verificação de acesso de edição. Revisar sugestões ignoradas e atualizações implantadas em guias dedicadas.
- **Rastreamento do Progresso do Problema (Acesso Antecipado)** — Rastreie os problemas restantes e resolvidos com o progresso geral e detalhamentos de categoria. Os totais permanecem estáveis quando você alterna os tipos de oportunidade.
- **Tour de Implantação de Backlinks Quebrados (Acesso Antecipado)** — Siga uma apresentação interativa de correções selecionadas, verificando onde a implantação grava as alterações e localizando correções implantadas.

### Aprimoramentos

- **Acesso ao Perfil do Site** — O Perfil do Site e sua arquitetura, renderização no lado do cliente, inserção de conteúdo e exibições de resolução de imagem agora estão disponíveis para sites do AEM as a Cloud Service e do Edge Delivery Services, sujeitos a permissões de acesso.
- **Revisão de Implantação de Texto Alternativo** — Revise as alterações de conteúdo específicas planejadas para cada correção de texto alternativo selecionada antes da implantação, incluindo campos, ativos e alterações de herança afetados, quando disponíveis.
- **Organização de correção de rótulo ARIA (acesso antecipado)** — Concentre-se em rótulos prontos para corrigir, distinguir problemas que precisam de um desenvolvedor e expandir linhas compactas para revisar correções de código já confirmadas em tempo real.
- **Implantação do Call-to-action no Gerenciador de vários sites do AEM (Acesso antecipado)** — Ao implantar uma correção para um call to action ausente acima da dobra, escolha a página de origem ou a cópia local e revise as consequências da herança e as permissões de destino.
- **Disponibilidade das Configurações de Comprovação** — As configurações agora mostram somente as auditorias de Comprovação habilitadas para o site selecionado, para que você possa se concentrar nas verificações que serão executadas.
- **Solicitações de Acesso Completo de Agentes Pessoais** — Os usuários de avaliação podem solicitar acesso completo à Otimização de Agentes Pessoais mesmo depois de entrar em contato com as vendas sobre outro recurso, e ver quem solicitou acesso e quando.
- **Análise de Correção de Agente Pessoal (Acesso Antecipado)** — Abra a oportunidade relevante a partir de uma conclusão de preparação e veja se as sugestões se aplicam às suas páginas, outras páginas ou correções aguardando um novo teste.
- **Diretrizes de remediação do agente pessoal (acesso antecipado)** — Obtenha orientações específicas sobre barreiras de consentimento de cookies e conteúdo que os agentes não podem ler sem o JavaScript.
- **Diagnóstico do Protocolo do Agente Pessoal (Acesso Antecipado)** — Identifique o endereço do arquivo de protocolo que falhou e para onde um redirecionamento enviou a solicitação.
- **Verificações de Disponibilidade Bloqueadas (Acesso Antecipado)** — Faça a distinção entre as verificações que o site recusou e as que não executou, com detalhes para ajudar a resolver o problema de acesso.

### Correções de erros

- O Tráfego de agente pessoal agora retém medidas de dias de log completos quando outros dias estão incompletos, identifica dias excluídos e torna os avisos de dados acessíveis por clique, toque ou teclado.
- O Tráfego do agente pessoal não relata mais uma tendência de alta ou baixa orientada por um único dia excepcionalmente ocupado e explica quando há muito poucas visitas disponíveis para mostrar o caminho de uma tarefa.
- As correções de Backlinks quebrados elegíveis não são mais bloqueadas incorretamente da implantação no Dispatcher.
- As páginas de sites em um projeto não desaparecem mais atrás de uma tela de carregamento quando a lista de projetos é atualizada.
- As edições de Atualização de conteúdo agora são reabertas com o texto salvo atual, evitam avisos de falsos conflitos e restauram corretamente a regravação de IA ao reverter uma edição.
- Os links da documentação do Centro de ajuda e das notas de versão agora são abertos no idioma selecionado quando a Experience League oferece suporte a eles.
- Os rótulos de status do escopo de auditoria agora envolvem em vez de serem cortados.

## 23-29 de novembro de 2026 {#november-23-29-2026}

### Novos recursos

- **Verificação gratuita de agente pessoal** — Os usuários de avaliação podem revisar as verificações de site selecionadas e o resultado da tarefa de um agente pessoal, com indicadores claros sobre o que o acesso completo desbloqueia. O progresso e os resultados são atualizados automaticamente enquanto a verificação é executada.

### Aprimoramentos

- **Exploração de Relatório de Acessibilidade (Acesso Antecipado)** — Explore todas as páginas auditadas, inspecione descobertas no nível do elemento, exporte detalhes do problema e revise explicações de alterações nos relatórios de acessibilidade atualizados. A orientação do gráfico de tendência distingue as alterações nas páginas auditadas das alterações nos problemas em páginas comparáveis.
- **Edição de Tarefa do Agente Pessoal (Acesso Antecipado)** — As orientações de duração da tarefa e as notificações sobre edições conflitantes ajudam a salvar as tarefas que o próximo teste de preparação pode usar.
- **Detalhes da Pesquisa de Agente Pessoal (Acesso Antecipado)** — Os detalhes da execução de preparação agora listam as pesquisas realizadas em seu site juntamente com as pesquisas da Web, quando disponíveis.
- **Orientação para correção do código Core Web Vitals** — Os patches de código agora têm um rótulo **Beta** com orientação para analisá-los com seus desenvolvedores e testar fora da produção antes da implantação.
- **Áreas de oportunidade sem novos problemas** — Os clientes pagos podem revisar as áreas de oportunidade sem novas otimizações em vez de fazer com que essas áreas desapareçam da lista.
- **Orientação sobre o tamanho do tíquete Jira** — Antes de criar um tíquete, veja quando a descrição excede o limite do Jira e se é necessário encurtar as descrições ou selecionar menos problemas.
- **Revisão do Escopo das Configurações de Comprovação** — Examine as configurações específicas do site junto com as configurações da organização herdadas, altere os escopos autorizados nas caixas de diálogo de edição e identifique as adições não salvas.

### Correções de erros

- **Marcar como implantado** agora atualiza sugestões qualificadas que anteriormente permaneciam inalteradas após a ação, e correções concluídas manualmente são identificadas corretamente em exibições e exportações implantadas.
- A cobertura de auditoria em Configurações agora é carregada quando os resultados da auditoria incluem apenas uma data de última execução e não listam mais verificações de títulos obsoletos.
- As descrições de cobertura de auditoria agora esclarecem que as auditorias são executadas automaticamente em uma programação recorrente e dependem de fontes de dados conectadas.
- A otimização de agente pessoal não solicita mais que você conecte registros que já estão conectados.
- O Tráfego do agente pessoal não conta mais redirecionamentos como solicitações de página bem-sucedidas, identifica páginas de erro 404 detectadas e esclarece quais verificações de protocolo são excluídas dos totais da página.
- O Tráfego de agente pessoal agora explica que as solicitações de agente não assinadas podem resultar em uma contagem menor, em vez de sugerir que todas as visitas estão ausentes.
- O Tráfego de agente pessoal retém as últimas medidas de log completo disponíveis quando os logs mais recentes não foram lidos, com datas que deixam sua idade clara.
- Os relatórios de acessibilidade agora usam o escopo de página auditado real e evitam mostrar uma alteração de porcentagem quando os períodos de relatório não são comparáveis.
- Os links de relatórios de acessibilidade identificam claramente as correções de Texto alternativo e Contraste de cores, e as anotações de gráficos de tendências não são mais cortadas nas bordas do gráfico.
- As oportunidades de acessibilidade agora indicam corretamente se seus problemas contribuem para o relatório de acessibilidade.
- Os avisos de implantação de texto alternativo não sobrepõem mais seus cabeçalhos ou as orientações de permissão de repetição.
- As listas de oportunidades de avaliação não anunciam mais verificações de taxa de cliques obsoletas como recursos bloqueados.

## 16-22 de novembro de 2026 {#november-16-22-2026}

### Novos recursos

- **Prontidão do Agente Pessoal (Acesso Antecipado)** — Revise a pontuação de prontidão do site, os resultados de tarefas testadas e as melhorias priorizadas para agentes de IA pessoal quando os resultados estiverem disponíveis.

### Aprimoramentos

- **Exportação de Correções Implantadas** — Exporte correções da guia **Implantadas** para CSV com datas de implantação, incluindo nomes de arquivo de imagem e URLs para correções de Texto Alternativo.
- **Taxas de conversão de tráfego pago (acesso antecipado)** — Consulte as taxas de conversão do Adobe Analytics por página no Relatório de tráfego pago e sua exportação de CSV quando os dados de conversão estiverem disponíveis para o período selecionado.
- **Insights de avaliação** — Os cartões de métricas de avaliação agora se adaptam a telas menores e explicam que a atualização desbloqueia insights adicionais de acessibilidade e integridade do site.
- **Conexão com a Jira Cloud** — As configurações agora identificam explicitamente a Jira Cloud no cartão de conexão e na ação, esclarecendo qual serviço Jira você pode conectar.
- **Implantação de rótulo ARIA** — Implante correções de rótulo ARIA qualificadas e verificadas para o AEM Author a partir da oportunidade de acessibilidade, em vez de aplicar manualmente cada rótulo.
- **Detalhes da Tarefa de Tráfego do Agente Pessoal (Acesso Antecipado)** — Revise tarefas em uma lista com as páginas visitadas pelos agentes e os erros encontrados, juntamente com caminhos de página mais claros e dados de página superior de logs de tráfego completos, quando disponíveis.

### Correções de erros

- O Monitor de integridade do site agora retém as conclusões existentes quando uma auditoria é desativada e usa qualificação de auditoria consistente para pontuações e guias de problemas.
- As pontuações de categoria do Monitor de integridade do site permanecem alinhadas nas linhas da página, incluindo quando algumas pontuações estão ausentes ou quando os rótulos são quebrados em outros idiomas.
- As sugestões canônicas não recomendam mais alterar um mapeamento que pareça intencional sem explicar a escolha da revisão, e as orientações agora recomendam em vez de exigirem URLs absolutos.
- As correções de código de acessibilidade confirmadas online agora exibem o **Live** em vez do **Patch pronto** e não solicitam que você confirme a implantação novamente.
- O Texto Alt **Detalhes** não mostra mais controles de seleção ou de ação em massa quando nem as correções automáticas nem a criação de tíquete Jira estão disponíveis.
- Os blocos de contagem de perfis de site não incluem mais a palavra em inglês &quot;of&quot; quando outro idioma é selecionado.
- **Últimas datas rastreadas** agora são exibidas corretamente nos idiomas no Core Web Vitals, no Relatório da Área de Trabalho de Acessibilidade e na Análise de Tráfego Paga.
- Os rótulos de problemas de metadados na revisão de implantação do Gerenciador de vários sites da AEM agora usam o idioma selecionado e vinculam sem sobrepor informações adjacentes.
- A implantação de Backlinks quebrados agora explica consistentemente os requisitos de atualização ou bloqueia a implantação quando a configuração do site está incompleta.
- Os botões **Implantar** desabilitados nas tabelas de oportunidade de avaliação agora explicam por que a implantação não está disponível.
- Agora, os filtros de Texto Alternativo distinguem o texto alternativo ausente do texto alternativo vazio, e as mensagens de estado vazio descrevem corretamente a guia selecionada.

## 9-15 de novembro de 2026 {#november-9-15-2026}

### Novos recursos

- **Oportunidades adicionais de acessibilidade (acesso antecipado)** — encontre acesso ao teclado, idioma e título da página, tabela de dados, mídia e movimento, e problemas de espaçamento e tamanho de destino como oportunidades de acessibilidade separadas, cada uma com sua própria página de detalhes.
- **Tráfego do Agente Pessoal (Acesso Antecipado)** — Revise o tráfego estimado dos agentes de IA pessoais, incluindo a atividade diária e as páginas que eles mais solicitam, quando as medidas de tráfego estiverem disponíveis para o seu site.

### Aprimoramentos

- **Painel de Elementos de Comprovação** — A seção **Elemento** agora mostra uma miniatura de imagem ou um texto legível, em vez de um seletor CSS, quando possível, e permite copiar o texto do elemento ou o seletor CSS.
- **Comprovação de HTTPS Canônico** — A auditoria Canônica agora sinaliza uma URL canônica que usa `http://` em vez de `https://`, em vez de sinalizar uma URL canônica cujo protocolo difere do da página.
- **Priorização de correção do Core Web Vitals** — A guia **Atual** agora lista os problemas do Core Web Vitals com os patches de código mais testados primeiro, para que você possa começar com as correções mais confiáveis.
- **Diretrizes do Core Web Vitals** — agora, as sugestões somente de orientação identificam a métrica afetada e o tipo de correção, facilitando a compreensão das alterações recomendadas quando não há patch de código disponível.
- **Links internos corrompidos no Gerenciador de vários sites do AEM (Acesso antecipado)** — Ao implantar uma correção para um link interno corrompido herdado para o AEM Author, escolha se deseja corrigir a página de origem ou a cópia local.
- **Ações de Otimização de Agente Pessoal (Acesso Antecipado)** — As oportunidades vinculadas agora distinguem correções prontas para implantação de patches de código que precisam de revisão e mostram contagens de correções prontas e implantadas quando disponíveis.
- **Exclusões do relatório de acessibilidade** — Os relatórios agora identificam quantos problemas ignorados são excluídos quando essas informações estão disponíveis. Ignorar e reverter mensagens explicam que as alterações se aplicam ao próximo relatório de acessibilidade.
- **Relatórios de tráfego pago do Adobe Analytics (Acesso antecipado)** — Alterne entre o monitoramento de usuário real e o Adobe Analytics no Relatório de tráfego pago do Adobe Analytics quando os dados de tráfego pago do estiverem disponíveis para o período selecionado.

### Correções de erros

- Correção de um problema que poderia ocultar uma oportunidade das guias **Atual** e **Implantado**.
- O link Diretrizes de usuário da IA na divulgação da IA agora é aberto no idioma selecionado.
- Os anúncios de Novidades agora são exibidos em chinês simplificado e tradicional em vez de inglês.
- Correção de um problema que impedia que usuários com a função de Sugestão automática editassem sugestões de links, textos alternativos e metadados corrompidos.
- O Core Web Vitals agora desabilita o **Selecionar tudo** quando nenhuma sugestão pode ser selecionada e explica o motivo, inclusive quando os patches estão disponíveis apenas para download.
- As caixas de diálogo de implantação agora permanecem abertas enquanto uma solicitação de implantação é processada, em vez de fechar imediatamente.
- A implantação de Texto Alternativo agora explica quando a página original não pode ser determinada e o destino **Source** não está disponível.
- A cobertura de auditoria em Configurações agora lista as verificações da cadeia de redirecionamento ativadas em vez das verificações da página de erro 404 e descreve a seção como uma exibição somente leitura das auditorias disponíveis.

## 2-8 de novembro de 2026 {#november-2-8-2026}

### Novos recursos

- **Correções de código de rótulo ARIA (Acesso antecipado)** — Revise e baixe patches de código no nível do componente para problemas de rótulo ARIA compatíveis, veja quais rótulos exigem uma alteração de código primeiro e identifique problemas que precisam de um desenvolvedor.
- **Oportunidades de agente (Acesso antecipado)** — Veja como seu site atende os agentes de IA que navegam em nome dos visitantes, com oportunidades para ferramentas de agente, acessibilidade legível por agente e estabilidade e descoberta do site.

### Aprimoramentos

- **Cobertura de Valor Estimado (Acesso Antecipado)** — O valor estimado agora está disponível para Backlinks Quebrados, Links Internos Quebrados, Dados Estruturados Canônicos, Marcas do Meta, Consentimento de Cookies e oportunidades de conversão de formulários quando os dados de suporte estão disponíveis. As oportunidades de Hreflang também podem mostrar poupanças de mão de obra únicas estimadas.
- **Detalhes do Valor Estimado (Acesso Antecipado)** — Os cartões de oportunidade e as páginas de detalhes agora mostram uma única estimativa de título, com intervalos e explicações mais claras no detalhamento. As economias de mão de obra da Core Web Vitals são identificadas como economias únicas em vez de economias mensais.
- **Tíquetes Jira para Core Web Vitals (Acesso antecipado)** — crie tíquetes Jira para páginas selecionadas com problemas de desktop e dispositivos móveis, recomendações e patches de código disponíveis, mesmo quando uma página não tiver um patch implantável.
- **Tíquetes Jira para Usuários de Avaliação** — Os usuários de Avaliação podem conectar o Jira e criar tíquetes para Texto Alternativo, Backlinks Quebrados, Links Internos Quebrados, Core Web Vitals, Acessibilidade, Contraste de Cores e Problemas de Acessibilidade de Formulário.
- **Imagem-Primeira Revisão de Texto Alternativo** — A guia Texto Alternativo **Atual** agora lista sugestões por imagem, mostra cada página afetada e adiciona um painel de detalhes para edição e implantação. Para sites do AEM Multi-Site Manager, escolha se deseja aplicar uma correção na origem ou localmente no mesmo fluxo de implantação.
- **Confirmação de Implantação de Correção de Código (Acesso Antecipado)** — Confirme se sua alteração implantada está ativa a partir de um cartão de correção de código de rótulo ARIA.
- **Estados de oportunidade de avaliação** — Texto alternativo, Backlinks quebrados e cartões Core Web Vitals permanecem disponíveis quando nenhum problema atual é encontrado, e suas páginas de detalhes distinguem uma lista de problemas vazia de uma cota de otimização mensal concluída.
- **Sugestões de acessibilidade** — as sugestões com patches de código baixáveis aparecem primeiro, facilitando a localização de correções prontas para uso.
- **Diretrizes de Implantação de Formulários de Terceiros** — Exibições de Formulários Altos, Oportunidades de Conversões Baixas agora explicam quando um formulário não é criado no AEM e não pode ser implantado automaticamente, e desabilitam a implantação desses formulários.
- **Recomendações de formulário focadas** — as oportunidades de formulário não mostram mais recomendações incompletas, como aquelas sem uma variação utilizável ou correção implantável, ou suas variações de teste vinculadas.

### Correções de erros

- Os relatórios de acessibilidade móvel agora usam as descobertas da verificação móvel em vez de correções do desktop nos detalhes do problema e nas exportações de CSV. Os relatórios unificados também não são mais vinculados a um relatório detalhado substituído.
- Correção de um problema que podia ocultar as recomendações do Core Web Vitals para páginas de tráfego pago.
- A Velocidade do site e os cartões de tempo médio de carregamento no Monitor de integridade de site e na página inicial agora exibem a unidade de segundos no idioma selecionado.
- Erros genéricos ao adicionar membros em Permissões agora são exibidos no idioma selecionado.
- Os cartões de oportunidade Hreflang não exibem mais um rótulo de subtipo redundante.
- A integração de avaliação agora explica por que um domínio não pode ser adicionado em vez de mostrar um erro genérico.
- As oportunidades de Texto alternativo não listam mais as imagens identificadas como decorativas.
- O espaço reservado &quot;NA&quot; na página inicial agora é exibido no idioma selecionado.

## 26 de outubro-1 de novembro de 2026 {#october-26-november-1-2026}

### Novos recursos

- **Cobertura de auditoria em Configurações** — As configurações agora incluem uma seção **Cobertura de auditoria** que lista as auditorias em execução para seu site, agrupadas por categoria, como SEO, Acessibilidade, Segurança, Conversão e envolvimento, incluindo verificações habilitadas para páginas de erro 404, script entre sites e consentimento de cookies.
- **Valor Estimado (Acesso Antecipado)** — Core Web Vitals, Texto Alternativo, acessibilidade, Contraste de Cores, Acessibilidade de Formulários e oportunidades de segurança agora mostram um valor estimado, como mão de obra salva ou risco evitado, para ajudá-lo a priorizar correções. O trabalho salvo para correções de acessibilidade e segurança é mostrado como um valor único, e as oportunidades Mapa do site e Hreflang mostram quantos problemas foram sinalizados.

### Aprimoramentos

- **Tíquetes Jira para Texto Alternativo (Acesso Antecipado)** — Crie tíquetes Jira para um ou mais problemas de Texto Alternativo, com o URL da página, URL da imagem e texto alternativo sugerido incluído em cada tíquete.
- **Detalhes da Correção do Contraste de Cores** — Em sites com suporte, revise uma linha separada para cada página e causa raiz, com uma correção compartilhada para os elementos afetados e uma explicação do impacto de cada elemento sobre o usuário.
- **Contexto de Implantação do Cloud Manager** — A linha do tempo de Alertas de Site agora identifica **Implantações do Cloud Manager** e explica quais implantações de produção aparecem.
- **Implantação de Marca do Meta** — Quando as informações de relação da página estão disponíveis, a caixa de diálogo de implantação é aberta sem uma conexão adicional com o Autor do AEM, tornando mais confiável escolher se deseja corrigir a página de origem ou uma cópia local no Gerenciador de Vários Sites do AEM.
- **Auditorias de Comprovação Que Não Puderam Ser Concluídas** — Uma auditoria que não pôde ser concluída agora mostra seu motivo em vez de aparecer como aprovado. Conta como não transmitido no **% transmitido** valor, e as exportações de CSV e PDF sempre o listam.
- **Progresso do Texto Alternativo de Comprovação** — Enquanto a verificação da IA para uma imagem ainda estiver em execução, sua oportunidade de Texto Alternativo será exibida com um indicador **Gerando sugestão**. A visualização de detalhes da oportunidade também permanece na oportunidade que você está visualizando quando os resultados são alterados.
- **Motivos de Links Externos de Comprovação** — A auditoria de Links Externos agora explica mais tipos de falha, incluindo erros de servidor, loops de redirecionamento, links que exigem entrada e links indisponíveis por motivos legais. Os links que atingem o tempo limite ou bloqueiam verificações automatizadas agora solicitam sua confirmação manualmente.
- **Detalhes do Lorem Ipsum de Comprovação** — as descobertas do Lorem Ipsum agora identificam onde o texto do espaço reservado é exibido, explicam como corrigi-lo e mostram o texto dentro da marca HTML.
- **Captura de página de comprovação** — A comprovação agora aguarda até 30 segundos para que uma página seja carregada lentamente antes de analisar a página, fora do Editor Universal.

### Correções de erros

- O histórico de eventos Alertas do site agora exibe a métrica correta do Core Web Vitals e o valor para cada incidente, as quedas de desempenho são rotuladas como **Degradação** de forma consistente nos Alertas do site, e os links de sugestão abrem uma sugestão disponível, em vez de uma desatualizada.
- Correção de um problema que poderia impedir a reversão de correções de oportunidades implantadas.

## 19-25 de outubro de 2026 {#october-19-25-2026}

### Novos recursos

- **Relatório de acessibilidade unificado (acesso antecipado)** — O relatório de acessibilidade agora reúne todas as descobertas em um único relatório, com uma visão geral dos problemas e um detalhamento por tipo de problema, grupo de páginas e página. Abra um painel lateral para obter orientação sobre correções no nível do elemento e exporte o relatório como um arquivo CSV.
- **Configuração de Links de Navegação do Site de Comprovação** — Escolha se a auditoria de Links Internos verifica os links dentro dos menus de navegação do site. A configuração está desativada por padrão, portanto, as auditorias são concluídas mais rapidamente e a opção **Reanalisar** mostra quando uma configuração alterada ainda não foi aplicada.
- **Comprovação de Filtros de Instância** — Nas páginas de detalhes de Links Internos e Links Externos, filtre instâncias por **Quebradas** ou **Precisa de verificação**.

### Aprimoramentos

- **Redirecionamentos de Dispatcher de Backlinks Quebrados (Acesso Antecipado)** — Em sites do AEM as a Cloud Service em que o Sites Optimizer implanta redirecionamentos por meio do Dispatcher, as correções de backlink quebradas agora são rotuladas como implantadas no Dispatcher em vez de no AEM Author, e você pode reverter um redirecionamento implantado.
- **Status de Auditoria do Monitor de Integridade do Site** — As pontuações de integridade agora refletem as auditorias habilitadas para o site. Auditorias desativadas são ocultas, auditorias que precisam de configuração são mostradas com uma explicação e não são contadas para pontuações de categoria.
- **Nenhuma CTA Acima das Propostas de Dobra** — Nenhuma sugestão de CTA Acima da Dobra agora mostra uma proposta estruturada do call-to-action com capturas de tela lado a lado do **Controle** e da **Proposta**, e as oportunidades aparecem apenas quando ambas as capturas de tela estão disponíveis.
- **Permissões de grupo (acesso antecipado)** — Conceda acesso ao site a grupos de usuários em sua organização, não apenas a pessoas individuais, e veja um selo de **Usuário inativo** para membros que não estão mais no diretório de sua organização.
- **Ignoras de Dados Estruturados Restauráveis** — Os problemas de Dados Estruturados Ignorados agora aparecem em uma guia **Ignorados**, onde você pode restaurá-los.
- **Sugestões de Dados Estruturados de Perguntas Frequentes** — as sugestões de perguntas frequentes agora mostram exatamente os pares de perguntas e respostas que serão implantados. Pares individuais não podem mais ser excluídos da tabela.
- **Progresso da Auditoria de Comprovação** — O medidor de disponibilidade agora mostra a porcentagem de auditorias que passaram, e cada categoria mostra quando suas auditorias ainda estão em execução, com uma contagem &quot;aprovada até agora&quot; até que seus resultados sejam finais.
- **Cobertura de Links Internos de Comprovação** — A auditoria de Links Internos agora verifica todos os links de mesmo host qualificados na página, incluindo links em componentes repetidos, como listas de cartões. Os links de navegação do site são incluídos somente quando **Mostrar links de navegação do site** é selecionado. Os links fora da navegação do site são listados primeiro e a Comprovação relata claramente quando uma página tem muitos links para check-in a tempo.
- As **Ações do Cabeçalho de Comprovação** — **Reanalisar** e **Fechar** sempre permanecem visíveis no cabeçalho de Comprovação, e as **Exportar** e **Configurações** são movidas para o menu **Mais ações** quando o espaço é limitado.
- **Tentativas de Links Internos de Comprovação** — A auditoria de Links Internos agora repete links que falham temporariamente, portanto, uma pequena interrupção tem menos probabilidade de ser relatada como um link quebrado.
- **Indicadores de Progresso de Comprovação** — Os indicadores de processamento agora aparecem somente nas auditorias que ainda estão em execução, não em suas categorias.
- **Detalhes da oportunidade de comprovação** — as oportunidades não mostram mais medalhas de severidade e as exportações de CSV e PDF não incluem mais a severidade.

### Correções de erros

- A pesquisa de oportunidade agora retorna resultados consistentes independentemente de letras maiúsculas e minúsculas, acentos, traços ou espaços extras, inclusive quando você cola um nome de oportunidade.
- O Site Health Monitor não lista mais os documentos do PDF como páginas.
- **Saiba mais** links na caixa de diálogo Conectar-se ao AEM Sites, rótulos de severidade compostos e cartões de métrica de avaliação da Página inicial agora são exibidos corretamente em todos os idiomas com suporte.
- URLs longos nos detalhes de oportunidade de Comprovação agora envolvem, em vez de ampliar o cartão.

## 12-18 de outubro de 2026 {#october-12-18-2026}

### Aprimoramentos

- **Tíquetes Jira em massa para acessibilidade (acesso antecipado)** — O Select apresenta vários problemas de acessibilidade, contraste de cores e acessibilidade de formulários e cria um tíquete Jira com um título agrupado e um único anexo de correção de código combinado.
- **Métricas do Site Health Monitor** — O Site Health Monitor não usa mais a métrica de taxa de cliques (CTR) desativada em sua lógica de integridade ou painel.
- **Comprovação de Correspondência de Site** — Quando uma página corresponde a mais de um site integrado, a Comprovação explica o problema e permite que você continue com um dos sites correspondentes.
- **Sugestões de Texto Alternativo de Comprovação** — as oportunidades de Texto Alternativo mostram o texto alternativo sugerido como uma sugestão pronta para uso, seguido pelo motivo da sugestão quando ela estiver disponível.
- **Detalhes do Ipsum de Lorem de Comprovação** — Quando um texto de espaço reservado é encontrado em um atributo, como o texto alternativo de uma imagem, a oportunidade mostra qual atributo correspondeu.

### Correções de erros

- Oportunidades com sugestões desatualizadas agora mostram um status consistente na lista de oportunidades e nas páginas de detalhes.

## 5 a 11 de outubro de 2026 {#october-5-11-2026}

### Novos recursos

- **Exibição da Implantação de Dados Estruturados de Perguntas Frequentes (Acesso Antecipado)** — Uma exibição **Implantada** lista as correções de dados estruturados de perguntas frequentes implantadas, mostrando a página em que cada correção foi aplicada com um link para abri-la no AEM.

### Aprimoramentos

- **Alertas do Site e Core Web Vitals (Acesso Antecipado)** — Mova entre Alertas do Site e sugestões do Core Web Vitals com um único clique. Os incidentes de alerta são vinculados às correções disponíveis, e as linhas do Core Web Vitals mostram um símbolo de **Alerta** quando a página tem um alerta de site.
- **Comprovação no Editor Universal** — As auditorias no Editor Universal agora usam o conteúdo renderizado da página, tornando-o mais rápido e confiável.
- **Detalhes do Link de Comprovação** — Os links corrompidos sinalizados pelo verificador de links da AEM agora mostram o texto visível do link em vez de um seletor CSS.

### Correções de erros

- A conexão de uma conta do Google Ads a partir da Experience Cloud agora é concluída com confiança, o seletor de contas não é mais reaberto depois que você salva sua seleção e o cartão de conexão é atualizado depois que você se desconecta.
- **Implantar** em uma linha de dados estruturados de Perguntas frequentes individuais agora abre a caixa de diálogo Gerenciador de Vários Sites para que você possa escolher se deseja atualizar a página de origem ou somente a página local.

## 28 de setembro a 4 de outubro de 2026 {#september-28-october-4-2026}

### Novos recursos

- **Oportunidades do Agente de IA Pessoal (Acesso Antecipado)** — Filtre oportunidades que ajudam os agentes de IA pessoais a ler e interagir com seu site, com medalhas e orientações explicando os benefícios.

### Aprimoramentos

- **Implantação de Link Interno Interna Interrompida (Acesso Antecipado)** — Forneça uma URL de substituição para um link que não pode ser corrigido automaticamente e implante a atualização validada.
- **Status de Publicação de Texto Alternativo** — Veja quando uma alteração de texto alternativo é confirmada em tempo real na página publicada enquanto mantém os estados de falha e redetecção claros.
- **Core Web Vitals Code Patches** — examine os patches arquivo por arquivo com números de linha e adições e exclusões destacadas.
- **Implantação do Core Web Vitals Code (acesso antecipado)** — envie patches de código qualificados como uma solicitação pull no repositório de código configurado.

### Correções de erros

- As oportunidades de acessibilidade do Forms agora oferecem suporte à criação de problemas do Jira.
- Os links de acompanhamento de implantação agora abrem o repositório de código configurado.
- Relatórios detalhados de acessibilidade agora abrem e exibem seu conteúdo em vez de serem redirecionados para a página inicial ou mostrados em branco.
- As contagens implantadas de texto alternativo e os grupos de datas agora correspondem às correções exibidas, sem grupos vazios de implantação com falha.
- Restaurar o mapa do site ignorado e as sugestões do Core Web Vitals agora atualizam o status de forma confiável.

## 21-27 de setembro de 2026

### Aprimoramentos

- **Perguntas frequentes sobre Implantação de Dados Estruturados (Acesso Antecipado)** — Para páginas gerenciadas com o Gerenciador de Vários Sites do AEM, escolha se deseja aplicar atualizações de dados estruturados à página de origem ou somente à página local.
- **Implantação do Formulário** — Implante a correção associada à variação do formulário selecionada de forma confiável.
- **Experiências localizadas** — os rótulos de permissão e o conteúdo de tabela truncado estão mais claros em todos os idiomas com suporte.

### Correções de erros

- Os downloads de patch do Core Web Vitals estão disponíveis sempre que existe um patch.
- As exportações de CSV agora preservam caracteres localizados no Excel.
- As métricas de desempenho não permanecem mais presas ao carregar quando os dados de origem estão incompletos.

## 14-20 de setembro de 2026

### Aprimoramentos

- **Permissões granulares** — Os administradores podem conceder aos membros acesso aos tipos de oportunidades selecionados enquanto gerenciam separadamente as permissões de todo o site.

### Correções de erros

- A implantação de metadados agora restaura o aviso mostrado ao corrigir uma herança de quebras de página locais.

## 7-13 de setembro de 2026

### Novos recursos

- **Exclusões de posicionamento do Google Ads** — Analise os riscos de posicionamento de contas conectadas do Google Ads e baixe listas de exclusão específicas do site para campanhas automatizadas e de Desempenho máximo.

### Aprimoramentos

- **Diretrizes de Falha de Implantação** — As mensagens de falha agora explicam se uma atualização de conteúdo precisa de acesso a conexão, uma nova verificação ou suporte.

### Correções de erros

- Os valores e layouts do relatório de acessibilidade agora são exibidos com mais clareza nos idiomas compatíveis.
- Os totais de canal de tráfego pago e plataforma agora incluem tráfego não classificado anteriormente.
- As contagens de backlinks desfeitos implantados agora correspondem às linhas mostradas, incluindo estados de implantação revertidos e preenchidos retroativamente.
- Os sites elegíveis do Edge Delivery Services não são mais bloqueados incorretamente na implantação de links quebrados.

## 31 de agosto a 6 de setembro de 2026

### Aprimoramentos

- **Conexões de Conteúdo do AEM** — as configurações agora reconhecem configurações do Edge Delivery Services criadas pela AEM, preservam seus detalhes de origem e bloqueiam URLs de origem sem suporte antes de salvar.
- **Integração de avaliação** — A entrada de domínio agora explica os requisitos do site de produção com suporte antes da adição de um site de avaliação.

### Correções de erros

- Os seletores e rótulos do mês de Tráfego pago agora são exibidos corretamente nos idiomas compatíveis.
- As exportações de CSV agora usam o URL da página correto de cada problema de acessibilidade.
- Os sites elegíveis do Edge Delivery Services não são mais bloqueados incorretamente na implantação do Texto alternativo.

## 20-27 de agosto de 2026

### Novos recursos

- **Exibição de Alertas** — Revise um cronograma de 90 dias de incidentes de integridade do site detectados automaticamente, correlacione alterações com implantações e atualizações de conteúdo e inspecione páginas e métricas de desempenho afetadas em um único local.
- **Reports and Wins** — use a seção Reports para analisar o histórico de otimização, as tendências de desempenho e os wins anteriores e posteriores que ajudam a comunicar o impacto do seu trabalho de otimização.
- **Novidades e Central de Ajuda** — Descubra os recursos recém-lançados, abra a documentação do produto e acesse as notas de versão diretamente da Central de Ajuda no aplicativo.
- **Conexão do Google Ads (Acesso antecipado)** — Conecte uma conta do Google Ads para trazer dados de desempenho do tráfego pago para oportunidades e recomendações do Sites Optimizer.

### Aprimoramentos

- **Controles de Lista de Oportunidades** — Filtre e classifique oportunidades por URL, status com estrelas, prioridade ou recenticidade, salve exibições na URL para compartilhamento e exporte dados de sugestão para CSV.
- **Controles de Fluxo de Trabalho de Sugestão** — Edite as sugestões geradas pela IA antes da implantação, ignore as sugestões individuais, ignore as oportunidades completas e restaure as oportunidades ignoradas quando elas se tornarem relevantes novamente.
- **Histórico de Implantação** — Analise o histórico de implantação por data, diferencie implantações automáticas de alterações marcadas como implantadas manualmente e siga os links de solicitação de pull para correções baseadas em código.
- **Integrações de marca e Slack** — Selecione uma marca Adobe GenStudio para gerar conteúdo sobre a marca e compartilhe atualizações de otimização relevantes com um canal do Slack configurado.

## 6-19 de agosto de 2026

### Novos recursos

- **Comprovação no Editor de páginas do AEM Sites** — se o ambiente de criação executar o AEM 2026.7.0 ou posterior, você poderá abrir a Comprovação diretamente na barra de ferramentas do Editor de páginas para analisar a página atual sem sair do fluxo de trabalho de criação.
- **Opções de Exportação de Comprovação** — Exporte os resultados da Comprovação como um CSV ou PDF, com opções para incluir metadados de execução e auditorias que passaram, facilitando o compartilhamento das descobertas e o rastreamento da preparação.

### Aprimoramentos

- **Detalhes da Sessão de Comprovação** — Quando você continua uma sessão de auditoria anterior, a Comprovação mostra quando a execução foi executada e facilita a identificação dos elementos afetados ao exibir texto legível ou um seletor de CSS.

## 1-19 de julho de 2026

### Novos recursos

- **Gerenciamento de Permissões (Acesso Antecipado)** — Os usuários com o recurso Gerenciar usuários agora podem controlar o acesso ao site a partir de uma nova guia Permissões — pesquisar pessoas por nome ou email e conceder ou revogar recursos específicos. As ações que um usuário não tem permissão para executar aparecem desabilitadas com uma dica de ferramenta que explica como solicitar acesso.
- **Emblemas de Status de Implantação** — As correções marcadas como implantadas manualmente agora exibem um emblema distinto &quot;Marcado como implantado&quot; na exibição Implantado, facilitando a diferenciação entre atualizações manuais e implantações automáticas.

### Aprimoramentos

- **Correção automática para GitHub (Cloud Manager)** — A correção automática de código para oportunidades como Core Web Vitals, Segurança e Acessibilidade de formulário agora pode gerar solicitações de pull no Cloud Manager, trazer repositórios Git próprios hospedados no GitHub, correspondendo ao suporte existente para GitLab, Bitbucket e Azure DevOps. A nova opção Configurações permite controlar a confirmação da configuração única do site.
- **Correção automática por ramificação (Cloud Manager Standard)** — A correção automática por ramificação agora está disponível para repositórios padrão do Cloud Manager quando habilitada para seu site.
- **Modo de Exibição Implantado: Executado por** — O modo de exibição Implantado agora mostra quem marcou cada correção como implantada e quando seu status foi atualizado pela última vez, por meio das novas colunas &quot;Executado por&quot; e &quot;Status atualizado pela última vez&quot;.
- **Feedback de Desconexão do Google Ads** — A desconexão de uma conta do Google Ads em Configurações agora mostra um status &quot;Desconectando...&quot;, com uma mensagem de erro invisível se a desconexão falhar, para que você possa tentar novamente.

### Correções de erros

- A oportunidade Corrigir rótulos ARIA agora mostra o URL da página correto na caixa de diálogo Detalhes quando uma correção abrange várias páginas.
- A mensagem de informações da caixa de diálogo Ignorar agora é exibida corretamente, com texto alinhado corretamente, em coreano, chinês simplificado e chinês tradicional.
- As caixas de diálogo de páginas relacionadas para Texto alternativo e Metadados inválidos ou ausentes agora são carregadas de forma confiável, e a exibição Implantada de Metadados inválidos ou ausentes e as correções de metatags agora funcionam corretamente com o formato de sugestão mais recente.

## 11-22 de maio de 2026

### Novos recursos

- **Relatório de Alertas do Site (Acesso Antecipado)** — Um novo Relatório de Alertas do Site de 90 dias fornece uma visão trimestral da integridade do site, usando blocos diários codificados por cores para destacar períodos de alertas elevados, de modo que você possa identificar e investigar rapidamente tendências ao longo do tempo.
- **Integração de Telemetria Operacional** — Os sites que ainda não conectaram dados de telemetria operacional agora recebem um banner persistente na página inicial e uma caixa de diálogo de integração guiada para concluir a configuração, garantindo que você obtenha visibilidade total do desempenho real do usuário.
- **Texto Alternativo: Reconhecimento do Gerenciador de Vários Sites** — Ao gerar correções de Texto Alternativo para sites que usam o Gerenciador de Vários Sites do AEM ou a Cópia de Idioma, a Sites Optimizer agora verifica se as correções podem ser aplicadas com segurança a cada variante de idioma antes de sugerir essas correções.

### Aprimoramentos

- **Precisão do Texto Alternativo** — As sugestões de Texto Alternativo agora são extraídas do sinal de auditoria mais recente, e problemas redetectados são exibidos nas guias Problemas Atuais e Implantados para obter uma imagem completa.

### Correções de erros

- O estado do botão Implantar agora reflete corretamente se uma correção pode realmente ser implantada.
- O tema escuro agora é aplicado corretamente na atualização da página.
- Os relatórios mostram datas na localidade do usuário.
- As preferências regionais para idioma e formato de número/data agora podem ser configuradas independentemente.
- O texto alternativo de imagem corrompido agora pode ser acessado por leitores de tela.

## 21 de abril-10 de maio de 2026

### Novos recursos

- **Nenhum Estado Integrado do Site** — Os clientes que ainda não adicionaram um site agora veem um prompt claro e acionável na home page para começar rapidamente.
- **Documentação na Central de ajuda** — a documentação do AEM Sites Optimizer no Experience League agora pode ser acessada diretamente da central de ajuda no aplicativo, sem sair do produto.

### Correções de erros

- Os sites sem sugestões ativas agora exibem corretamente uma caixa de diálogo Ação necessária.
- As sugestões ignoradas agora aparecem na guia Ignorado, conforme esperado.
- Os menus suspensos do Seletor de tráfego pago não truncam mais o texto traduzido.
- O seletor de página do mapa do site agora está dimensionado corretamente.

## 13 de março a 20 de abril de 2026

### Novos recursos

- **Integração de avaliações** — novos usuários de avaliação agora passam por um fluxo de configuração guiado: insira seu domínio, aguarde a análise e, em seguida, explore suas primeiras oportunidades — nenhuma configuração é necessária para começar.
- **Página de Oportunidades de Avaliação** — Os usuários de avaliação podem pesquisar, classificar e filtrar oportunidades, com três sugestões desbloqueadas e sugestões restantes exibidas em uma visualização bloqueada com um prompt de atualização.
- **Progresso Mensal da Otimização** — Uma barra de progresso na página inicial rastreia quantas ações de otimização você executou este mês, ajudando você a se manter atualizado em relação às metas de integridade do site.
- **URLs de Destino de Auditoria (Acesso Antecipado)** — Em Configurações, você pode especificar até 100 URLs personalizados para garantir que essas páginas sejam sempre incluídas nas auditorias.
- **Configuração do tipo de entrega** — As configurações agora permitem que você especifique o tipo de entrega do seu site (Edge Delivery Services, AEM Cloud Service ou AEM Managed Services) e conecte seu provedor de conteúdo.
- **Redesign do Core Web Vitals** — A oportunidade do Core Web Vitals foi reprojetada com links Jira, download de CSV e suporte a várias seleções para ações em lote.
- **Tabela Unificada de Backlinks Quebrados** — Backlinks quebrados de todas as origens agora são mostrados em uma única tabela unificada, com a capacidade de exportar regras de redirecionamento CDN diretamente.
- **Nenhum CTA acima da dobra: implantar para autor** — correções para a oportunidade Nenhum CTA acima da dobra agora podem ser implantadas diretamente para o autor do AEM.
- **Implantação de correção automática do Forms** — As correções de oportunidades do Forms agora podem ser implantadas diretamente no AEM Author.
- **Suporte ao Gerenciador de Vários Sites da AEM** — As oportunidades que afetam várias cópias de idioma de um site agora indicam em qual site raiz a correção foi aplicada, usando uma coluna &quot;Corrigido em&quot;.
- **Ignorar correções com falha** — Agora você pode ignorar correções individuais que falharam na implantação, mantendo seu fluxo de trabalho desbloqueado.
- **Abrir no AEM Editor** — as sugestões de oportunidade agora incluem um link direto para abrir a página afetada no editor visual do AEM para edições rápidas em linha.

## 28 de fevereiro a 13 de março de 2026

### Novos recursos

- **Oportunidade de Incompatibilidade de Intenção de Anúncio** — Um novo tipo de oportunidade identifica páginas de aterrissagem de tráfego pago que não estão sendo convertidas, apresentando a taxa de rejeição, o custo por clique e as métricas de tráfego para ajudá-lo a priorizar melhorias na página de aterrissagem.
- **Nenhum CTA acima da dobra** — esta oportunidade agora é um tipo dedicado de primeira classe com sua própria página de detalhes e filtragem, facilitando o rastreamento e a priorização de melhorias de conversão.
- **Sugestões de URL do Mapa do Site** — A oportunidade do Mapa do Site agora sugere URLs de substituição para páginas que retornam erros 404, facilitando a correção de entradas quebradas do mapa do site.
- **Backlinks Desfeitos Novamente** — A página de detalhes Backlinks Desfeitos foi reprojetada para maior clareza e usabilidade.

### Aprimoramentos

- **Principais páginas de pesquisa orgânica V2** — Os dados de tráfego orgânico agora são obtidos de um conjunto de dados Ahrefs de 30 dias, fornecendo insights de desempenho de pesquisa mais abrangentes e acionáveis.
- **Vulnerabilidades de Segurança: Árvore de Dependência** — Os detalhes da vulnerabilidade de segurança agora incluem uma visualização de árvore de dependência para que você possa entender todo o impacto de uma vulnerabilidade em seu projeto.

## 14-27 de fevereiro de 2026

### Novos recursos

- **Principais páginas de pesquisa orgânica** — O Monitor de Integridade do Site agora inclui uma guia dedicada que mostra as principais páginas de tráfego orgânico do site, oferecendo visibilidade sobre qual conteúdo direciona mais tráfego de pesquisa.
- **Correção de Texto Alternativo V2** — Antes de implantar uma correção de Texto Alternativo, você pode executar uma avaliação de pré-teste &quot;Verificar Correção&quot; para verificar se a correção pode ser aplicada com êxito ao seu conteúdo.
- **Modo de Exibição Implantado para Texto Alternativo** — As correções de Texto Alternativo agora aparecem em uma guia Implantado, fornecendo um histórico completo de melhorias de acessibilidade junto com os problemas pendentes atuais.
- **Portão de Implantação de Organização Externa** — Ao implantar correções em um site gerenciado externamente, uma etapa de confirmação explícita agora é necessária para evitar alterações acidentais.

### Aprimoramentos

- **Isenções de URL de Marcas do Meta** — URLs específicas agora podem ser excluídas da validação de Marcas do Meta por meio de configuração, reduzindo falsos positivos para títulos intencionalmente curtos ou não padrão.
- **Filtragem avançada de URL** — As listas de oportunidades agora oferecem suporte à correspondência de prefixos de sub-rotas ao filtrar por URL, facilitando o foco em seções específicas do site.
- **Gráficos de tendências aprimorados** — Os gráficos de tendências de tráfego agora tratam corretamente os dados de ano para ano, eliminando declínios enganosos nos limites do ano.

## 6-13 de fevereiro de 2026

### Novos recursos

- **Modo de manutenção** — o Sites Optimizer agora lida com janelas de manutenção planejadas normalmente, exibindo uma mensagem de status clara em vez de dados incompletos ou enganosos durante o tempo de inatividade.
- **Modo de Exibição Implantado de Backlinks Quebrados** — Os backlinks fixos agora são rastreados em uma guia Implantado, agrupados por data para que você possa ver seu histórico de correções rapidamente.
- **Nenhuma CTA Acima da Oportunidade de Dobra** — Um novo tipo de oportunidade exibe páginas em que nenhuma call-to-action clara está visível acima da dobra, ajudando você a identificar e melhorar páginas com baixo potencial de conversão.
- **Integração do Jira para Acessibilidade e Contraste de Cores (Acesso Antecipado)** — As oportunidades de acessibilidade do Forms e do Contraste de Cores agora podem ser vinculadas diretamente aos tíquetes do Jira para um rastreamento simplificado de problemas no seu fluxo de trabalho existente.

### Aprimoramentos

- **Exibições Implantadas para Tags e Segurança do Meta** — As oportunidades de Tags e Segurança do Meta agora incluem guias Implantadas agrupadas por data, consistentes com outros tipos de oportunidade.
- **Rastreamento de Implantação de Texto Alt** — &quot;Marcar como Implantado&quot; agora está disponível para correções de Texto Alt, e o texto alternativo editado manualmente é preservado em execuções de reanálise.

## 26 de janeiro a 6 de fevereiro de 2026

### Novos recursos

- **Exibição Implantada para Canonical &amp; Hreflang** — As alterações nas oportunidades Canonical e Hreflang agora são agrupadas por data de implantação em uma guia Implantada, fornecendo um histórico claro do que foi corrigido e quando.
- **Exportação para CSV** — Agora você pode exportar dados de oportunidade para oportunidades de High Organic Low CTR e Forms para CSV para análise e relatórios offline.
- **Oportunidades favoritas** — Inicie qualquer oportunidade a partir de seu cabeçalho para adicioná-la aos seus favoritos, tornando mais rápido navegar de volta para as oportunidades em que você está trabalhando ativamente.
- **Exibição Implantada para Cadeias de Redirecionamento** — As correções da Cadeia de Redirecionamento agora podem ser marcadas como Implantadas diretamente da página de detalhes.

### Aprimoramentos

- **Estimativas de custo do banner de cookie aprimoradas** — Os cálculos de custo para a oportunidade de Banner de cookie foram refinados para maior precisão.

## 16-23 de janeiro de 2026

### Novos recursos

- **Monitor de Integridade do Site (Disponibilidade Geral)** — O Monitor de Integridade do Site agora está disponível para todos os clientes, fornecendo uma exibição contínua da integridade do desempenho do site. Novos sites são configurados automaticamente após a integração.
- **Suporte a Site de Subcaminho** — Os sites com escopo para subcaminhos de URL específicos agora têm suporte total no Monitor de Integridade do Site.

### Aprimoramentos

- **Avisos de Suficiência de Dados Acionáveis** — Oportunidades de Tráfego Pago com menos de 1.000 visualizações de página agora exibem um aviso de suficiência de dados, ajudando você a concentrar esforços de otimização nos casos em que os dados de tráfego são estatisticamente significativos.
- **Validação flexível de título do Meta** — o requisito mínimo de caracteres para metatítulos foi reduzido, oferecendo mais flexibilidade na criação de títulos de página concisos.
- **Caixa de Diálogo Novidades Localizada** — A caixa de diálogo de anúncios do recurso no aplicativo agora é exibida no seu idioma preferido.
- **Medalha publicada** — As variações na oportunidade Alta de baixa CTR orgânica que foram implantadas agora mostram uma medalha &quot;Publicada&quot;, facilitando a distinção entre alterações ativas e pendentes.
- **Links de Solicitação de Pull em Acessibilidade** — A guia Implantado da oportunidade de Acessibilidade agora mostra a URL de solicitação de pull associada para cada correção, facilitando o rastreamento de alterações de volta ao histórico de controle de origem.
