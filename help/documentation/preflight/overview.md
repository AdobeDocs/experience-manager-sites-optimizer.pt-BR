---
title: Simulação do AEM Sites Optimizer
description: Saiba mais sobre Comprovação e as auditorias que ele executa para avaliar a página antes da publicação.
TQID: https://experienceleague.adobe.com/pZrPXBAaroTlpEsfSluFiLW2Noy4y5sD4dZHTsXgSfA
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 48%
---
# Simulação do AEM Sites Optimizer

![O painel de resultados da Comprovação](./assets/overview/hero.png){align="center"}

>[!NOTE]
>
>A partir do [AEM 2026.7.0 (versão 27083)](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/release-notes/maintenance/2026/2026-7-0#release-27083), a Comprovação é incorporada à barra de ferramentas do Editor de páginas do AEM Sites. Consulte [Configuração de simulação](./setup.md) para obter detalhes.

A comprovação no AEM Sites Optimizer ajuda a validar e otimizar as páginas antes que elas entrem no ar, analisando o conteúdo e a estrutura e apresentando oportunidades com recomendações acionáveis. Ele foi desenvolvido para autores, profissionais de marketing e desenvolvedores que desejam garantir que as páginas tenham alta qualidade, bom desempenho e estejam prontas para publicação, reduzindo o retrabalho.

Inicie a Comprovação do ambiente de criação e selecione **Analisar página** para executar suas auditorias. Uma auditoria avalia um aspecto da página, como metadados, estrutura de cabeçalho ou contraste de cores, e agrupa auditorias relacionadas a grupos de Comprovação em categorias, como **SEO** e **Acessibilidade**. A comprovação relata a porcentagem de auditorias aprovadas na página, juntamente com as oportunidades encontradas — as coisas específicas que você pode melhorar, cada uma com uma recomendação acionável.

## Comece a usar o Preflight

Começar a usar o Preflight é fácil. Configure a Comprovação, abra-a no ambiente de criação, execute uma auditoria na página e a Comprovação faça o resto.

1. [Configurar o Preflight](./setup.md) — Saiba como configurar o Preflight para sua instância do AEM
1. [Acessar o Preflight](./access-preflight.md) — Saiba onde o Preflight aparece no seu ambiente de criação
1. [Executar auditorias](./audits.md) — Saiba como iniciar uma auditoria do Preflight
1. [Resultados e oportunidades da auditoria](./audit-results.md) — Saiba como interpretar os resultados da auditoria

## Comprovar categorias de auditoria

<!--
CARDS

* ./opportunities/accessibility.md
* ./opportunities/seo.md
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight Accessibility Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/accessibility.md" title="Auditorias de acessibilidade de comprovação" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/accessibility/hero.png" alt="Auditorias de acessibilidade de comprovação"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" title="Auditorias de acessibilidade de comprovação">Auditorias de Acessibilidade de Comprovação</a>
                    </p>
                    <p class="is-size-6">Saiba mais sobre as auditorias de acessibilidade de comprovação no Sites Optimizer.</p>
                </div>
                <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Saiba mais</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight SEO Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/seo.md" title="Comprovação de auditorias de SEO" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/seo/hero.png" alt="Comprovação de auditorias de SEO"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/seo.md" target="_blank" rel="referrer" title="Comprovação de auditorias de SEO">Comprovação de Auditorias de SEO</a>
                    </p>
                    <p class="is-size-6">Saiba mais sobre as auditorias de SEO de comprovação no Sites Optimizer.</p>
                </div>
                <a href="./opportunities/seo.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Saiba mais</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->
