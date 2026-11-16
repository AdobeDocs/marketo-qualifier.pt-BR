---
title: Configurar destaques de marketing
description: Saiba como enviar leads do Marketo Engage para o Marketo Qualifier com uma etapa de fluxo de Campanha inteligente e obter recomendações de destaques de marketing para análise.
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
subfeature_v2:
  - id: 7b0925d9-0dc0-5c75-a54d-2bcc31c6ebe4
    internal-label: Marketing highlights
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: adcfe279f38ca319589612820351c48af750bad9
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 2%
---

# Configurar destaques de marketing

Envie clientes potenciais de [!DNL Adobe Marketo Engage] para [!DNL Adobe Marketo Qualifier] adicionando a etapa de fluxo **[!UICONTROL Enviar para o Marketo Qualifier]** para uma Campanha Inteligente. Os representantes veem os clientes potenciais e a atividade que os enviou em **[!UICONTROL Clientes potenciais]** > **[!UICONTROL Destaques de marketing]**.

A etapa de fluxo funciona com ambos os tipos de Campanha inteligente:

* **Campanhas de acionamento** enviam engajamento conforme ocorre, como aberturas e cliques de email, cliques em links, preenchimentos de formulário e visitas a páginas da Web.
* **Campanhas em lote** enviam clientes em potencial qualificados sempre que a campanha é executada.

Quando um cliente potencial corresponde a um critério de direcionamento de um Fluxo de trabalho de saída, a Marketo Qualifier recomenda o cliente potencial ao seu proprietário no CRM conectado. O representante responsável revisa e aprova o cliente potencial antes da inscrição e do alcance. Os clientes em potencial não são inscritos automaticamente.

Marketing Highlights está disponível em todas as regiões de produção: América do Norte, EMEA e Austrália.

## Antes de começar {#before-you-begin}

Confirme esses pré-requisitos antes de adicionar a etapa de fluxo:

* Um administrador do Marketo ativou o **[!UICONTROL Enviar para o Marketo Qualifier]** para sua instância do Marketo Engage no **[!UICONTROL Administrador]**.
* O Marketo Qualifier está [conectado ao Salesforce ou ao Microsoft Dynamics 365](getting-started.md#connect-your-crm), portanto, cada cliente potencial pode corresponder ao seu proprietário de CRM.

>[!IMPORTANT]
>
>A etapa de fluxo **[!UICONTROL Enviar para o Marketo Qualifier]** não requer um webhook, URL de ponto de extremidade ou credenciais de API. Você não precisa de acesso à Adobe Developer Console para usá-la. Se a etapa de fluxo não estiver disponível, entre em contato com o administrador do Marketo.

## Enviar clientes em potencial com uma campanha inteligente {#send-leads-with-a-smart-campaign}

Use uma Campanha inteligente existente ou crie uma para os clientes potenciais e as atividades que deseja enviar.

1. Na Marketo Engage, abra uma Campanha Inteligente ou selecione **[!UICONTROL Atividades de Marketing]** > **[!UICONTROL Novo]** > **[!UICONTROL Campanha Inteligente]** para criar uma.
1. Na guia **[!UICONTROL Smart List]**, defina quais clientes em potencial se qualificarão.

   * Para uma campanha de acionador, adicione acionadores para as atividades que deseja enviar, como **[!UICONTROL Página da Web de Visitas]**, **[!UICONTROL Link de Cliques na Página da Web]** ou **[!UICONTROL Link de Cliques no Email]**.
   * Para uma campanha em lote, adicione filtros para os clientes potenciais que deseja enviar.

1. Na guia **[!UICONTROL Fluxo]**, adicione a etapa de fluxo **[!UICONTROL Enviar para o Marketo Qualifier]**.
1. Ative a campanha de acionador ou execute ou agende a campanha em lote.
1. No Marketo Qualifier, abra **[!UICONTROL Clientes potenciais]** > **[!UICONTROL Destaques de marketing]** para analisar os clientes potenciais e suas atividades.

   A atividade mostra como um cliente potencial chegou, por exemplo **[!UICONTROL Adicionado da Campanha em Lote]**.

Clientes potenciais que correspondem a um critério de direcionamento de Fluxo de trabalho de saída são recomendados somente ao proprietário do CRM. Para examinar as recomendações, abra **[!UICONTROL Tarefas]** > **[!UICONTROL Sugestões do agente]**. Consulte [Obter recomendações dos Destaques do Marketing](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights) e [Sugestões do agente](tasks.md#agent-suggestions).

## Configurações de webhook existentes {#existing-webhook-setups}

As instruções a seguir descrevem a configuração anterior do webhook. Eles não são necessários para a etapa de fluxo **[!UICONTROL Enviar para o Marketo Qualifier]**. Se sua organização já usar um webhook, trabalhe com o administrador do Marketo e o contato da Adobe antes de alterar essa configuração.

+++Instruções de configuração do Webhook

Estas instruções exigem acesso à Adobe Developer Console e ao **[!UICONTROL Administrador]** no Marketo Engage.

### Parte A: Criar credenciais de API {#part-a-create-api-credentials}

Essas credenciais permitem que o [!DNL Marketo] se autentique com segurança no Marketo Qualifier.

Para criar as credenciais:

1. Acesse o [Adobe Developer Console](https://developer.adobe.com/console/) e faça logon com seu Adobe ID.
1. Selecione **[!UICONTROL Criar novo projeto]** ou abra um projeto existente.
1. Para renomear o projeto, selecione **[!UICONTROL Editar projeto]**, insira um nome identificável como `Marketo Qualifier Marketing Highlights` e selecione **[!UICONTROL Salvar]**.
1. Selecione **[!UICONTROL Adicionar API]**, selecione **[!UICONTROL API Experience Platform]** e **[!UICONTROL Avançar]**.
1. Escolha **[!UICONTROL OAuth Server-to-Server]** como o tipo de autenticação e selecione **[!UICONTROL Avançar]**.

   O **[!UICONTROL OAuth Server-to-Server]** permite que o [!DNL Marketo] chame a API do Marketo Qualifier diretamente do servidor, sem exigir que uma pessoa entre.

1. Insira um nome de credencial com 45 caracteres ou menos, como `Marketo Qualifier Marketing Highlights Creds`.
1. Para associar o perfil de produto, selecione-o e, em seguida, selecione **[!UICONTROL Salvar API configurada]**.
1. Em **[!UICONTROL Credenciais conectadas]**, abra a credencial **[!UICONTROL servidor para servidor OAuth]**. Selecione **[!UICONTROL Recuperar segredo do cliente]** e copie a **[!UICONTROL ID do Cliente]** e o **[!UICONTROL Segredo do Cliente]**. Você usa estes valores na [Parte C](#part-c-configure-the-marketo-webhook).

>[!WARNING]
>
>Mantenha o segredo do cliente privado. Tratá-la como uma senha e não enviá-la por email. Use o canal seguro aprovado da sua organização para compartilhá-lo com quem configurar o webhook.

### Parte B: Coletar endpoint e identificadores {#part-b-gather-your-endpoint-and-identifiers}

Você precisa de três valores para a [Parte C](#part-c-configure-the-marketo-webhook):

* **URL do Ponto de Extremidade** — O endereço do webhook do Marketo Qualifier para sua região.
* **imsOrg ID** — O identificador da sua organização no Adobe Identity Management System (IMS), no formato `{ORG_ID}@AdobeOrg`.
* **Nome da sandbox** — O nome da sandbox do AEP exatamente como aparece no URL do Marketo Qualifier (o valor `sname`), não o nome de exibição mostrado na interface. Use o valor de URL em minúsculas, por exemplo `prod`, não `Prod`.

| Região | URL do ponto de extremidade do Webhook |
| --- | --- |
| América do Norte | `https://5r6xakp9k3.execute-api.us-east-1.amazonaws.com/prod/external/marketo/signals` |
| EMEA | `https://pc72i8q1k3.execute-api.eu-west-1.amazonaws.com/prod/external/marketo/signals` |
| APAC / Austrália | `https://5cxxxyqlai.execute-api.ap-southeast-2.amazonaws.com/prod/external/marketo/signals` |

{style="table-layout:auto"}

Se você não tiver certeza da sua região, ID imsOrg ou nome da sandbox, o contato da Adobe poderá confirmá-los.

### Parte C: Configurar o webhook do Marketo {#part-c-configure-the-marketo-webhook}

Para criar o webhook:

1. Em [!DNL Marketo], selecione **[!UICONTROL Admin]** > **[!UICONTROL Webhooks]**.
1. Selecione **[!UICONTROL Novo Webhook]**.
1. Defina a **[!UICONTROL URL]** para a URL do ponto de extremidade da sua região da [Parte B](#part-b-gather-your-endpoint-and-identifiers).
1. Definir **[!UICONTROL Tipo de Solicitação]** como `POST`.
1. Defina **[!UICONTROL Solicitar Codificação de Token]** para `JSON`. Esta configuração é obrigatória.
1. Cole o modelo de conteúdo abaixo no **[!UICONTROL Modelo]**. Use o **[!UICONTROL Token de Inserção]** de [!DNL Marketo] para corresponder aos nomes de campo na sua instância.

   >[!NOTE]
   >
   >Com a codificação JSON, não coloque os tokens de sequência entre aspas. [!DNL Marketo] os adiciona automaticamente.

   ```json
   {
     "leadId": {{lead.Id:default=0}},
     "email": {{lead.Email Address:default=}},
     "fullName": {{lead.Full Name:default=}},
     "company": {{company.Company Name:default=}},
     "title": {{lead.Job Title:default=}},
     "department": {{lead.Department:default=}},
     "country": {{lead.Country:default=}},
     "score": {{lead.Lead Score:default=0}},
     "rating": {{lead.Lead Rating:default=}},
     "leadStatus": {{lead.Lead Status:default=}},
     "leadSource": {{lead.Lead Source:default=}},
     "isCustomer": {{lead.Is Customer:default=false}},
     "industry": {{company.Industry:default=}},
     "annualRevenue": {{company.Annual Revenue:default=0}},
     "numEmployees": {{company.Num Employees:default=0}},
     "campaignId": {{campaign.id:default=0}},
     "campaignName": {{campaign.name:default=}},
     "programName": {{program.name:default=}},
     "occurredAt": {{system.dateTime:default=}},
     "munchkinId": {{system.munchkinId:default=}},
     "triggerName": {{trigger.Trigger Name:default=}},
     "crmId": {{lead.SFDC ID:default=}},
     "crmType": {{lead.SFDC Type:default=}},
     "crmOwnerEmail": {{lead.Lead Owner Email Address:default=}},
     "crmOwnerFirstName": {{lead.Lead Owner First Name:default=}},
     "crmOwnerLastName": {{lead.Lead Owner Last Name:default=}},
     "attributes": {
       "asset": {{trigger.Name:default=}},
       "link": {{trigger.Link:default=}},
       "subject": {{trigger.Subject:default=}},
       "webPage": {{trigger.Web Page:default=}},
       "category": {{trigger.Category:default=}},
       "details": {{trigger.Details:default=}},
       "sentBy": {{trigger.Sent By:default=}},
       "receivedBy": {{trigger.Received By:default=}},
       "referrer": {{trigger.Referrer:default=}},
       "searchEngine": {{trigger.Search Engine:default=}},
       "searchQuery": {{trigger.Search Query:default=}},
       "imDescription": {{lead.Last Interesting Moment Desc:default=}},
       "imType": {{lead.Last Interesting Moment Type:default=}},
       "imDate": {{lead.Last Interesting Moment Date:default=}},
       "imSource": {{lead.Last Interesting Moment Source:default=}},
       "chatAgentName": {{trigger.Agent Name:default=}},
       "chatAgentEmail": {{trigger.Agent Email:default=}},
       "chatConversationStatus": {{trigger.Conversation Status:default=}},
       "chatConversationSummary": {{trigger.Conversation Summary:default=}},
       "chatGoalName": {{trigger.Goal name:default=}},
       "chatMeetingStatus": {{trigger.meeting status:default=}},
       "chatScheduledFor": {{trigger.Scheduled For:default=}},
       "chatDocumentName": {{trigger.Document Name:default=}},
       "chatDocumentUrl": {{trigger.Document URL:default=}},
       "chatPageUrl": {{trigger.Page URL:default=}}
     }
   }
   ```

1. Selecione **[!UICONTROL Ações do Webhook]** > **[!UICONTROL Definir Cabeçalho Personalizado]** e adicione os seguintes cabeçalhos, usando os valores da [Parte A](#part-a-create-api-credentials) e da [Parte B](#part-b-gather-your-endpoint-and-identifiers):

   | Header | Valor |
   | --- | --- |
   | `Content-Type` | `application/json` |
   | `x-client-id` | Sua ID do cliente |
   | `x-client-secret` | Segredo do cliente |
   | `x-gw-ims-org-id` | Sua ID imsOrg |
   | `x-sandbox-name` | O nome da sua sandbox |

   {style="table-layout:auto"}

1. Selecione **[!UICONTROL Salvar]**.

### Parte D: Adicionar o webhook a um acionador de Campanha inteligente {#part-d-add-the-webhook-to-a-trigger-smart-campaign}

Adicione uma etapa de fluxo do **[!UICONTROL Webhook de chamada]** para acionar uma Campanha Inteligente, existente ou nova. Os acionadores da Smart List nessa campanha decidem quais atividades são enviadas para o Marketo Qualifier.

Para adicionar o webhook:

1. Abra uma Campanha Inteligente de acionador existente ou crie uma nova (**[!UICONTROL Atividades de Marketing]** > **[!UICONTROL Novo]** > **[!UICONTROL Campanha Inteligente]**).
1. Na guia **[!UICONTROL Smart List]**, adicione o(s) acionador(es) para as atividades que deseja enviar, por exemplo **[!UICONTROL Link de Cliques no Email]**, **[!UICONTROL Preenche o Formulário]** ou **[!UICONTROL Página da Web de Visitas]**.
1. Na guia **[!UICONTROL Fluxo]**, adicione a etapa **[!UICONTROL Chamar Webhook]** e selecione o webhook criado na [Parte C](#part-c-configure-the-marketo-webhook).
1. Ative a Campanha inteligente.

A atividade dessa Campanha inteligente agora flui para o Marketo Qualifier. Os representantes veem e filtram esta atividade em **[!UICONTROL Clientes potenciais]** > **[!UICONTROL Destaques de marketing]**.

+++

>[!MORELIKETHIS]
>
>* [Gerenciar integrações](integrations.md)
>* [Clientes Potenciais](prospects.md)
>* [Introdução](getting-started.md)
