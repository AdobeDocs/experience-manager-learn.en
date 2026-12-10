---
title: AEM MCP Server
hold: true
description: The AEM Model Context Protocol (MCP) Server brings AEM into your preferred AI-powered IDE or chat-based application to streamline and accelerate your AEM work.
version: Experience Manager as a Cloud Service
role: Leader, User, Developer
level: Beginner
doc-type: Article
duration: 81
last-substantial-update: 2026-09-10T00:00:00.000Z
jira: KT-20473
exl-id: 7f2e4e37-6440-423e-9ba9-9228fe03600b
TQID: 'https://experienceleague.adobe.com/fkxZkeP0nKgKovbmsppOojLRMKwXviuQQNrEthT8yCU'
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: 5be0fc8f-1cff-5c3e-bb92-2903a56a3de6
    internal-label: Migration
  - id: 74ec00bc-0862-520e-86dc-e377aeccc141
    internal-label: Search
  - id: 8a70d214-ab7b-58c1-b001-2ed2e5d6303d
    internal-label: Operations
  - id: a01bfd36-4ab8-4bf8-9dc0-5b45b890552e
    internal-label: APIs
  - id: a5824760-2d72-4638-a27c-4ca7b9390ba2
    internal-label: AEM Content AI
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
---
# AEM MCP Server

The AEM Model Context Protocol (MCP) Server brings AEM into your preferred AI-powered IDE or chat-based application, to streamline and accelerate your AEM work. Describe what you want in natural language instead of writing low-level API code or navigating through the AEM UI.

![AEM MCP Server](../assets/mcp/overview/hero.jpg)


Today, the **AEM MCP Server** covers:

- **Content**: Create, read, update, and delete (CRUD) operations for pages and content fragments, plus asset import, search, and management. Supports both read-write and read-only use; access follows the permissions of your signed-in AEM user.
- **Experience Governance**: Evaluate content (text, images, pages) against your brand governance rules, and list brand configurations and checks. Requires an [Agents trial or paid license](../setup.md#agents-in-aem).

>[!TIP]
>
>The AEM MCP Server's tools will improve and grow over time. To see what's available now, ask your AI `AEM MCP what can you do for me?`.

The [AEM MCP Server section](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service#aem-mcp-server) of the Experience League documentation has the full, up-to-date capability list.

## Connect your AI tool

{{aem-mcp-server-install}}

&nbsp;

>[!NOTE]
>
>Cloud Manager and Cloud Migration are also available through the unified AEM MCP Server. The older domain-specific MCP servers are deprecated. See the [AEM MCP Server documentation](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service#aem-mcp-server) for details.

## Controlled access for enterprise integrations

For enterprise integrations to limit access to specific AEM MCP capabilities, register customer-managed OAuth credentials in Adobe Developer Console and select the AEM MCP capabilities your application can use. Choose OAuth Server-to-Server for autonomous applications, or OAuth Web App or Single-Page App for applications acting on behalf of users. Operations remain subject to the user's or technical account's AEM permissions. This setup does not disable standard MCP connections.

See [Controlled access to AEM MCP servers](./controlled-access-to-aem-mcp-server.md) for more details and a step-by-step walkthrough using Visual Studio Code, ChatGPT, and Claude.

## AEM MCP in action

These examples show how to put the AEM MCP Server to work on real tasks: review and update test content from your IDE, manage and publish live website content by chat, run and debug a Cloud Manager pipeline, check a page against your brand guidelines, or search a Content AI content source. Each one walks through a specific scenario end to end: connect the server in your tool of choice, then get a concrete result back.

<!-- 
CARDS
{target = _self}

* ./accelerate-content-operations-with-aem-mcp-server.md    
  {title = Create test content without leaving your IDE}
  {description = Create and update AEM test content in natural language, right from your IDE.}
  {image = ../assets/content-mcp-server/update-adventure-price-prompt-response.png}
  {cta = Learn more}

* ./manage-your-website-with-ai.md
  {title = Manage your website with the help of AI}
  {description = Update a page and its linked content fragment, publish the changes, and roll them back, all through natural language.}
  {image = https://video.tv.adobe.com/v/3497092?format=jpeg}
  {cta = Learn more}

* ./cloud-manager.md
  {title = Run and debug AEM pipelines from your IDE}
  {description = Run pipelines, debug failures, and manage Cloud Manager programs and environments, no context switching.}
  {image = ../assets/cm-mcp-server/start-pipeline.png}
  {cta = Learn more}

* ./experience-governance-mcp-server.md
  {title = Check AEM content for brand compliance}
  {description = Evaluate AEM content against your brand guidelines and compliance requirements in natural language.}
  {image = ../assets/governance-mcp-server/site-on-brand-check.png}
  {cta = Learn more}

* ./content-ai-mcp-server.md
  {title = Search and analyze AEM content with natural language}
  {description = Search and analyze AEM Content AI content sources with keyword, semantic, hybrid, and generative search.}
  {image = ../assets/content-ai-mcp-server/indexconfig-response.png}
  {cta = Learn more}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Create test content without leaving your IDE">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./accelerate-content-operations-with-aem-mcp-server.md" title="Create test content without leaving your IDE" target="_self" rel="referrer">
                        <img class="is-bordered-r-small" src="../assets/content-mcp-server/update-adventure-price-prompt-response.png" alt="Create test content without leaving your IDE"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./accelerate-content-operations-with-aem-mcp-server.md" target="_self" rel="referrer" title="Create test content without leaving your IDE">Create test content without leaving your IDE</a>
                    </p>
                    <p class="is-size-6">Create and update AEM test content in natural language, right from your IDE.</p>
                </div>
                <a href="./accelerate-content-operations-with-aem-mcp-server.md" target="_self" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Learn more</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Manage your website with the help of AI">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./manage-your-website-with-ai.md" title="Manage your website with the help of AI" target="_self" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3497092?format=jpeg" alt="Manage your website with the help of AI"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./manage-your-website-with-ai.md" target="_self" rel="referrer" title="Manage your website with the help of AI">Manage your website with the help of AI</a>
                    </p>
                    <p class="is-size-6">Update a page and its linked content fragment, publish the changes, and roll them back, all through natural language.</p>
                </div>
                <a href="./manage-your-website-with-ai.md" target="_self" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Learn more</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Run and debug AEM pipelines from your IDE">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./cloud-manager.md" title="Run and debug AEM pipelines from your IDE" target="_self" rel="referrer">
                        <img class="is-bordered-r-small" src="../assets/cm-mcp-server/start-pipeline.png" alt="Run and debug AEM pipelines from your IDE"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./cloud-manager.md" target="_self" rel="referrer" title="Run and debug AEM pipelines from your IDE">Run and debug AEM pipelines from your IDE</a>
                    </p>
                    <p class="is-size-6">Run pipelines, debug failures, and manage Cloud Manager programs and environments, no context switching.</p>
                </div>
                <a href="./cloud-manager.md" target="_self" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Learn more</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Check AEM content for brand compliance">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./experience-governance-mcp-server.md" title="Check AEM content for brand compliance" target="_self" rel="referrer">
                        <img class="is-bordered-r-small" src="../assets/governance-mcp-server/site-on-brand-check.png" alt="Check AEM content for brand compliance"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./experience-governance-mcp-server.md" target="_self" rel="referrer" title="Check AEM content for brand compliance">Check AEM content for brand compliance</a>
                    </p>
                    <p class="is-size-6">Evaluate AEM content against your brand guidelines and compliance requirements in natural language.</p>
                </div>
                <a href="./experience-governance-mcp-server.md" target="_self" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Learn more</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Search and analyze AEM content with natural language">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./content-ai-mcp-server.md" title="Search and analyze AEM content with natural language" target="_self" rel="referrer">
                        <img class="is-bordered-r-small" src="../assets/content-ai-mcp-server/indexconfig-response.png" alt="Search and analyze AEM content with natural language"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./content-ai-mcp-server.md" target="_self" rel="referrer" title="Search and analyze AEM content with natural language">Search and analyze AEM content with natural language</a>
                    </p>
                    <p class="is-size-6">Search and analyze AEM Content AI content sources with keyword, semantic, hybrid, and generative search.</p>
                </div>
                <a href="./content-ai-mcp-server.md" target="_self" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Learn more</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->
