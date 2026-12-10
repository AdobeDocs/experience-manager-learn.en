---
title: Controlled access to AEM MCP server
hold: true
description: Learn how to control access to AEM MCP server using customer-managed OAuth credentials in Adobe Developer Console for enterprise integrations and agentic applications.
version: Experience Manager as a Cloud Service
role: Developer, Admin
level: Intermediate
doc-type: Tutorial
last-substantial-update: 2026-12-08T00:00:00.000Z
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a01bfd36-4ab8-4bf8-9dc0-5b45b890552e
    internal-label: APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
---

# Controlled access to AEM MCP server

The AEM MCP (Model Context Protocol) server enables MCP clients and agentic applications to discover and invoke AEM capabilities using natural language.

In this article, an _MCP client_ is a tool such as Visual Studio Code, ChatGPT, or Claude that connects to the AEM MCP server. An _agentic application_ is an application or agent you build that uses AEM MCP server. An AEM MCP _capability_, such as AEM MCP Sites, is a group of related MCP _tools_ that these clients and applications can invoke.

Depending on your requirements and organizational security policies, you can connect to the AEM MCP server using **standard access** or **controlled access**.

_Standard access_ relies on Adobe-provided connectors ([Claude](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-claude), [ChatGPT](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-chatgpt)) or supported MCP clients ([Cursor](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/developer-tools/setup-cursor)). By default, standard access makes available AEM MCP capabilities accessible without customer-managed OAuth credentials, subject to applicable MCP access policies. The signed-in user's AEM permissions determine which content operations can be performed.

_Controlled access_ enables specific AEM MCP capabilities, such as AEM MCP Sites, through OAuth credentials you register in an Adobe Developer Console (ADC) project. The AEM permissions of the signed-in user or a dedicated technical account determine which actions are allowed within the enabled capabilities.

## Understand AEM MCP access models

The diagram below compares standard and controlled access to the AEM MCP server.

![Logical comparison of standard and controlled AEM MCP access](./assets/aem-mcp-access-models.png)

>[!NOTE]
>
> Controlled access is an **additional security option**, not a prerequisite for standard AEM MCP connections. Registering OAuth credentials does not automatically restrict the signed-in user's AEM content permissions or disable other standard MCP connections.

### Compare access models

The table below summarizes the differences between the three connection options.

| | Adobe-provided connector | Direct MCP connection | Customer-managed OAuth connection |
|---|---|---|---|
| **Access model** | Standard | Standard | Controlled |
| **Adobe Developer Console project required** | No | No | Yes |
| **Connection setup** | Add an Adobe-provided connector, such as [Claude](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-claude) or [ChatGPT](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-chatgpt) | Configure the AEM MCP server URL, for example in [Cursor](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/developer-tools/setup-cursor) | Create an Adobe Developer Console project, add an AEM MCP capability card, and configure OAuth credentials and an authentication method. Then configure the MCP client with those credentials. |
| **Authentication** | Standard OAuth | Standard OAuth | OAuth Server-to-Server, Web App, or Single-Page App |
| **Available AEM MCP capabilities** | Available capabilities, subject to applicable access policies | Available capabilities, subject to applicable access policies | Capabilities enabled for the registered OAuth credential |
| **Customer-managed OAuth credentials** | No | No | Yes, with independent credential management |
| **Application authorization** | Existing connector access policies | Existing MCP client access policies | Explicit registration |
| **Execution identity and AEM permissions** | Signed-in Adobe user, with the user's AEM permissions | Signed-in Adobe user, with the user's AEM permissions | Signed-in Adobe user or technical account, with that identity's AEM permissions |
| **Interactive user sign-in** | Required | Required | Not required for Server-to-Server; required for Web App and Single-Page App |
| **Typical use case** | Practitioner workflows | Developer productivity and exploration | Enterprise agentic applications |

Controlled access combines three layers: application authorization through registered OAuth credentials, capability authorization through the associated AEM MCP API cards, and content authorization through the effective AEM permissions of the user or technical account.

## When to use controlled access

Controlled access is particularly useful when building enterprise agentic applications that need more control. For everyday practitioner workflows, standard access may be sufficient if it meets your organization's security requirements.

### What you control

| Control | What you decide |
|---|---|
| **Capabilities** | Which AEM MCP capabilities the application can use, by associating only the required AEM MCP API cards, such as AEM MCP Sites, with the OAuth credential in your Adobe Developer Console project |
| **Credentials** | The application's client ID and, where applicable, client secret, managed independently in your project |
| **Authentication method** | OAuth Server-to-Server, Web App, or Single-Page App, depending on whether the application runs on its own or on behalf of a user |
| **Redirect URIs** | For interactive flows, the callback URLs that are allowed to complete sign-in |
| **Execution identity** | A dedicated technical account with permissions appropriate to the integration, or a signed-in user whose existing AEM permissions govern content operations |

### Example scenarios

The following table outlines three example scenarios, the authentication method used, and the identity and AEM permissions that govern each connection.

The AEM MCP Sites capability here is for illustration purposes; you can use one or more AEM MCP capabilities depending on your application's needs.

| Scenario | Authentication | Execution identity and AEM permissions |
|---|---|---|
| Autonomous agentic application that periodically inventories AEM Sites content and generates governance reports, using only the AEM MCP Sites capability | OAuth Server-to-Server | Dedicated technical account with only the required AEM permissions |
| Server-hosted agentic editorial assistant that helps authors discover, create, and manage pages through AEM MCP Sites on their behalf | OAuth Web App | Signed-in author, with their existing AEM permissions; client secret kept server-side |
| Browser-based agentic assistant that acts on behalf of signed-in authors through AEM MCP Sites and cannot keep a client secret | OAuth Single-Page App | Signed-in author, with their existing AEM permissions; only registered redirect URIs can complete sign-in |

## Choose an access model and authentication method

Use the following decision tree to choose an access model and authentication method for your application.

![Decision tree for selecting an AEM MCP access approach and OAuth authentication method](./assets/aem-mcp-authentication-decision-tree.png)

All three controlled access methods use a client ID from your Adobe Developer Console project.

- **OAuth Server-to-Server**: for autonomous applications and backend services that run without user sign-in. The application uses the client credentials flow with a client secret, and requests run as a technical account with its AEM permissions. No redirect URI applies. This tutorial uses Visual Studio Code.
- **OAuth Web App**: for server-hosted applications that can keep a client secret. Users sign in using the authorization code flow and a registered redirect URI. Requests run with the signed-in user's AEM permissions. This tutorial uses ChatGPT.
- **OAuth Single-Page App**: for public OAuth clients that cannot securely keep a client secret. Users sign in using the authorization code flow with PKCE and a registered redirect URI, without a client secret. Requests run with the signed-in user's AEM permissions. This tutorial uses Claude.

Choose a credential type supported by your MCP client or application. The examples demonstrate OAuth flows; each client may support other credential types.

## About this tutorial

This tutorial uses existing MCP clients and the **AEM MCP Sites** card to demonstrate the three authentication flows without building a custom application.

The same patterns apply to custom integrations that support the corresponding OAuth flows. For other AEM MCP capabilities, select the appropriate MCP capability card and a credential type.

You learn how to:

- Add an AEM MCP card to an Adobe Developer Console project.
- Configure OAuth Server-to-Server, OAuth Web App, or OAuth Single-Page App credentials.
- Connect to AEM MCP server using Visual Studio Code, ChatGPT, or Claude.
- Verify that only configured capabilities are available and that AEM permissions govern access.

## Prerequisites

- Access to an AEM as a Cloud Service environment with AEM Sites and the applicable AEM MCP capabilities enabled.
- Access to [Adobe Developer Console](https://developer.adobe.com/console) in the IMS organization associated with the target AEM environment, with permission to create projects and configure credentials.
- Access to [Adobe Admin Console](https://adminconsole.adobe.com/) to manage the target environment's product profiles, or assistance from an administrator.
- An AEM user who belongs to an AEM environment product profile that grants the required AEM Sites permissions, such as a Sites author profile, for the interactive OAuth examples.
- Access to an MCP client that supports the selected authentication method: Visual Studio Code with MCP support, ChatGPT with custom MCP server support, or Claude with custom connector support.
- An AEM site with pages that you can use to verify access, such as WKND in a development environment.

## Set up an Adobe Developer Console project

1. Sign in to [Adobe Developer Console](https://developer.adobe.com/console) and select the correct IMS organization.
1. Create a project and name it `AEM MCP Integration`.

   ![Create an AEM MCP Integration project](./assets/aem-mcp-create-project.png)

1. Open the project and click **Add API**.

   ![Add API to project](./assets/aem-mcp-add-api.png)

1. In the **Add an API** dialog, filter by **Experience Cloud** and select the **AEM MCP Sites** card or the card for the capability you want to access. Click **Next**.

   ![Select the AEM MCP Sites card](./assets/aem-mcp-select-sites-api.png)

1. Next, configure the OAuth credentials. From the next section, select the tab for your authentication method and follow the steps to configure the credentials and connect to AEM MCP server.

This tutorial uses one Adobe Developer Console project to demonstrate all three credential types. 

For production applications, use a separate project for each application so you can manage credentials independently. Configure only the method your application uses.

## Configure OAuth credentials and connect to AEM MCP


There are three authentication methods you can use to connect to AEM MCP: OAuth Server-to-Server, OAuth Web App, and OAuth Single Page App. 

Select the appropriate **tab** below for your authentication method.

>[!BEGINTABS]

>[!TAB OAuth Server-to-Server]

Use OAuth Server-to-Server when an application needs to access AEM without an interactive Adobe user sign-in. A dedicated technical account represents the application.

### Configure Server-to-Server credentials

1. From the **Configure API** dialog, select **Server-to-Server Authentication** and click **Next**.

   ![Select Server-to-Server Authentication](./assets/aem-mcp-s2s-configure-api.png)

1. You can name the credential for easier identification or keep the default name. Click **Save configured API** to finish adding the credential.

   ![Save configured API](./assets/aem-mcp-s2s-save-configured-api.png)

1. Open the **OAuth Server-to-Server** credential you just created and copy the **Technical Account Email** value. In the next step, you use this email to grant the technical account access to AEM.

   ![Copy the Technical Account Email](./assets/aem-mcp-s2s-copy-technical-account-email.png)

### Grant the technical account access to AEM

1. Sign in to [Adobe Admin Console](https://adminconsole.adobe.com/) and select the same IMS organization.

   ![Sign in to Adobe Admin Console and select the IMS organization](./assets/aem-mcp-s2s-sign-in-admin-console.png)

1. Go to **Products**, select the target AEM as a Cloud Service environment, and open the appropriate product profile, such as **AEM Sites Content Managers - author - Program XXXX - Environment YYYY**.

   ![Open the product profile for the AEM environment](./assets/aem-mcp-s2s-open-product-profile.png)

1. Click **Add users**, enter the technical account email copied from Adobe Developer Console, and click **Save**.

   ![Add the technical account to the AEM environment product profile](./assets/aem-mcp-s2s-add-technical-account.png)

1. Open the **API Credentials** tab and verify that the credential is listed.

   ![Verify the technical account under API Credentials](./assets/aem-mcp-s2s-api-credentials.png)

The product profile and associated _Services_ contribute to the technical account's effective AEM permissions for content operations. Verify that the account has the required content permissions.

   ![Services associated with the product profile](./assets/aem-mcp-s2s-services-associated.png)

Use a product profile appropriate to the application rather than granting administrative access by default.

### Generate an access token

1. Return to the project in Adobe Developer Console. Open the **OAuth Server-to-Server** credential.
1. Click **Generate access token** and copy the generated token.

   ![Generate a Server-to-Server access token](./assets/aem-mcp-s2s-generate-token.png)

### Configure Visual Studio Code

1. Open Visual Studio Code and create or open the `.mcp.json` configuration file. The file could be global or workspace-specific depending on your setup.
1. Add the following server configuration, replacing the placeholder access token with the one you generated. Preserve any existing entries:

   ```json
   {
      "mcpServers": {
         "aem-mcp-sites-s2s": {
            "type": "http",
            "url": "https://mcp.adobeaemcloud.com/adobe/mcp/aem",
            "headers": {
               "Authorization": "Bearer <PLACEHOLDER_ACCESS_TOKEN>"
            }
         }
      }
   }
   ```

1. Connect to the AEM MCP server by opening Copilot Chat and entering a prompt or using the **MCP: List Servers** command from the Command Palette.

   ![Configure the AEM MCP server in Visual Studio Code](./assets/aem-mcp-s2s-vscode-config.png)

1. Open the chat interface and verify that AEM MCP tools are available.

   ![AEM MCP tools available in Visual Studio Code](./assets/aem-mcp-s2s-vscode-tools.png)

No interactive Adobe user sign-in is required for this connection. Requests use the technical account associated with the access token.

>[!IMPORTANT]
>
> The manually generated access token is for demonstration purposes and expires. For a production application, obtain new access tokens programmatically using the OAuth client credentials grant. Store client secrets securely on the server, and never commit secrets or access tokens to source control.

See [OAuth Server-to-Server authentication](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/) and [VS Code MCP configuration](https://code.visualstudio.com/docs/agent-customization/mcp-servers) for more information.

>[!TAB OAuth Web App]

Use OAuth Web App when a registered application needs to access AEM on behalf of a signed-in user and can securely manage a client secret. This example uses ChatGPT as the MCP client.

### Obtain the ChatGPT callback URL

1. Sign in to [ChatGPT](https://chatgpt.com/), go to **Plugins**, and select **Add custom MCP server**.

   ![Add custom MCP server in ChatGPT](./assets/aem-mcp-webapp-chatgpt-add-server.png)

1. In the **Add custom MCP server** dialog, enter the following details:
   - **Name**: `AEM MCP Sites - Web App`
   - **Connection**: The URL of your AEM MCP server, `https://mcp.adobeaemcloud.com/adobe/mcp/aem`
   - **Authentication**: Select **OAuth**.
   - Click **Advanced OAuth settings**.

   ![Advanced OAuth settings in ChatGPT custom MCP server](./assets/aem-mcp-webapp-chatgpt-advanced-oauth.png)

1. In the **OAuth advanced settings**, use the following configuration:
   - **Registration method**: Select **User-Defined OAuth Client**.
   - Copy the displayed **Callback URL**.

   ![Obtain the callback URL for the ChatGPT custom MCP server](./assets/aem-mcp-webapp-chatgpt-callback.png)

   Keep the configuration dialog open while you configure the credential in Adobe Developer Console.

### Configure Web App credentials

1. In Adobe Developer Console, add an **OAuth Web App** credential associated with the AEM MCP Sites card.

   ![Add OAuth Web App credential in Adobe Developer Console](./assets/aem-mcp-webapp-add-credential.png)

1. In the **Configure API** dialog, make sure **OAuth Web App** is selected and click **Next**.

   ![Select OAuth Web App in Adobe Developer Console](./assets/aem-mcp-webapp-configure-api.png)

1. Configure the redirect URI settings using the callback URL from ChatGPT.

   | Field | Example value |
   |---|---|
   | Default redirect URI | `https://chatgpt.com/connector/oauth/<connector-id>` |
   | Redirect URI pattern | `https://chatgpt\.com/connector/oauth/` |

   Replace `<connector-id>` with the actual value from ChatGPT. The pattern shown is the one used in this tutorial's example; restrict the pattern to the exact callback or narrowest supported match wherever possible.

   ![Configure redirect URI settings in Adobe Developer Console](./assets/aem-mcp-webapp-redirect-uri.png)

1. Review the settings and click **Save configured API**.

   ![Save configured API in Adobe Developer Console](./assets/aem-mcp-webapp-save-configured-api.png)

1. Open the **OAuth Web App** credential and copy the **Client ID** and **Client secret**.

   ![Locate the OAuth Web App credentials](./assets/aem-mcp-webapp-credentials.png)

### Configure ChatGPT

1. Return to the custom MCP server configuration in ChatGPT.

1. Enter the Web App **Client ID** and **Client secret** in the corresponding OAuth fields. Select the **acknowledgement** checkbox and click **Create as a plugin**.

   ![Configure customer-defined OAuth credentials in ChatGPT](./assets/aem-mcp-webapp-chatgpt-config.png)

1. When prompted, sign in with your Adobe account and grant consent.

   ![Sign in and authorize access with your Adobe account](./assets/aem-mcp-webapp-adobe-consent.png)

1. Start a new chat and select the AEM MCP Sites plugin to verify the connection.

   ![AEM MCP Sites Web App connection in ChatGPT](./assets/aem-mcp-webapp-chatgpt-connected.png)

ChatGPT initiates OAuth using the client ID that you registered. AEM content operations run on behalf of the signed-in user and remain subject to that user's AEM permissions.

For callback URL requirements, see [ChatGPT plugin authentication](https://developers.openai.com/plugins/build/auth#redirect-url).

>[!TAB OAuth Single-Page App]

Use OAuth Single-Page App for a public OAuth client that authenticates users without a client secret. This example uses Claude with a customer-defined OAuth client. You do not need to build a single-page application to use this credential type in the tutorial.

### Configure Single-Page App credentials

1. In Adobe Developer Console, add an **OAuth Single-Page App** credential associated with the AEM MCP Sites card.

   ![Add OAuth Single-Page App credential in Adobe Developer Console](./assets/aem-mcp-spa-add-credential.png)

1. In the **Configure API** dialog, make sure **OAuth Single-Page App** is selected and click **Next**.

1. Configure the redirect URI settings for Claude:

   | Field | Value |
   |---|---|
   | Default redirect URI | `https://claude.ai/api/mcp/auth_callback` |
   | Redirect URI pattern | `https://claude\.ai/api/mcp/auth_callback` |

   ![Configure Claude redirect URI settings in Adobe Developer Console](./assets/aem-mcp-spa-redirect-uri.png)

1. Review the settings and click **Save configured API**.

   ![Verify and save configured API in Adobe Developer Console](./assets/aem-mcp-webapp-verify-save-configured-api.png)

1. Open the **OAuth Single-Page App** credential and copy the **Client ID**.

   ![Locate the OAuth Single-Page App credentials](./assets/aem-mcp-spa-credentials.png)

### Configure Claude

1. Sign in to [Claude](https://claude.ai/), go to **Plugins**, and select **Add custom connector**.

   ![Add custom connector in Claude](./assets/aem-mcp-claude-add-connector.png)

1. In the **Server URL** field, enter `https://mcp.adobeaemcloud.com/adobe/mcp/aem` and click **Continue**.

   ![Enter the AEM MCP server URL in Claude](./assets/aem-mcp-claude-server-url.png)

1. In the **Add custom connector** dialog, enter the following details:

   - **Name**: `AEM MCP Sites - SPA`
   - **OAuth Client**: Select **Your own OAuth client**.
   - **OAuth Client ID**: Enter the Single-Page App **Client ID** copied from Adobe Developer Console.
   - **OAuth Client Secret**: Leave this field empty.

   ![Configure the customer-defined OAuth client in Claude](./assets/aem-mcp-spa-claude-config.png)

1. Select **Add** and initiate the connection if prompted.

1. Sign in with your Adobe account and grant consent.

   ![Authorize the Single-Page App using Adobe sign-in](./assets/aem-mcp-spa-adobe-consent.png)

1. Start a new chat to verify the connection to the AEM MCP server.

   ![Initiate a conversation in Claude](./assets/aem-mcp-claude-initiate-conversation.png)

The OAuth flow uses the registered public OAuth client with PKCE and user authentication, without a client secret. AEM content operations run on behalf of the signed-in user.

For callback URL requirements, see [Claude connector authentication](https://claude.com/docs/connectors/building/authentication#callback-urls).

>[!ENDTABS]

## Verify capability-scoped access

For each authentication method you configured, verify that the connection can use AEM MCP Sites but cannot use AEM MCP Assets Author, even when the user or technical account has permission to access assets in AEM. 

### Verify access to the configured Sites capability

Start by listing sites:

```text
List the sites in my AEM author environment.
```

Verify that the response contains sites from the intended environment that the authenticated user or technical account is permitted to access. Next, ask the MCP client to list pages from a site returned in the previous response. For example:

```text
Can you list the pages from the WKND site in the same AEM environment?
```

If WKND is not installed, substitute a site available in your environment.

![List AEM Sites and pages using the configured MCP client](./assets/aem-mcp-verify-sites-pages.png)

### Verify that the unconfigured Assets capability is unavailable

Using the same connection and execution identity, request an Assets operation against the known assets folder:

```text
Search for image assets in /content/dam/wknd in the same AEM author environment.
```

The Assets operation should be unavailable or rejected because AEM MCP Assets Author is not configured for this credential, even though the user or technical account can access those assets in AEM. 

Example result in ChatGPT:

![Assets operation unavailable due to unconfigured capability](./assets/aem-mcp-assets-unavailable-gpt-client-error.png)

Example result in Claude:

![Assets operation unavailable due to unconfigured capability](./assets/aem-mcp-assets-unavailable.png)

## Optional: Verify redirect URI restrictions

For the interactive OAuth methods, you can confirm that redirect URI restrictions are enforced. Using a separate test connection so you do not disrupt the working one, try one of the following:

- Configure Claude with the Web App credentials registered for ChatGPT.
- Configure ChatGPT with the Single-Page App client ID registered for Claude.

The OAuth connection should fail. Inspect the error to confirm whether the callback URL was rejected.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Required AEM MCP card is unavailable | Verify the selected IMS organization, your Developer Console permissions, and feature availability. |
| Server-to-Server connection is unauthorized | Check that the access token is valid, unexpired, and issued for the intended credential. |
| Technical account cannot access Sites content | Verify the credential in the target environment's product profile and check effective AEM permissions. |
| OAuth redirect fails | Compare the MCP client's actual callback URL with the registered default URI and allowed pattern. |
| OAuth token exchange fails | Verify the credential type, client ID, secret where required, and token endpoint authentication method. |
| User signs in but cannot list sites or pages | Check the selected IMS organization, target environment, product profile, and AEM content permissions. |

## Next steps

You have configured controlled access to AEM MCP using registered OAuth credentials with a signed-in user or a dedicated technical account. When building an application, choose the credential type based on whether it operates independently or on behalf of a user. Manage credentials securely, assign only the required AEM permissions, and verify both permitted and denied operations before deploying the integration.
