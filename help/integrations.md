---
title: Gerenciar integrações
description: Saiba como conectar o Outlook, gerenciar conexões do CRM, mapear campos de entrada, sincronizar atividades e configurar a recusa de email global no Adobe Marketo Qualifier.
feature: Agentic AI, Sales Insights, Account Journeys
role: User, Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
subfeature_v2:
  - id: d2fe5f36-5653-5902-937c-9d3026104284
    internal-label: CRM integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: f8c7c9fa4c2f55360bf4521a3dc6b901af985ac0
workflow-type: tm+mt
source-wordcount: '1770'
ht-degree: 0%
---

# Integrações

Conecte o Outlook para enviar emails, reconhecer respostas de clientes potenciais e agendar reuniões. Para disponibilizar clientes potenciais, contatos, contas, oportunidades, atividades e proprietários para o Account Qualification Agent (AQA) e para Workflows de saída, você também pode conectar o Adobe Marketo Qualifier ao Salesforce ou Microsoft Dynamics 365. O Marketo Qualifier lê os dados do CRM, pode gravar atividades de alcance geral e status de recusa no CRM e pode sincronizar atividades de alcance geral com o Marketo. Caso contrário, ela não modificará os registros do CRM.

Este artigo explica como conectar o Outlook, gerenciar uma conexão de CRM, mapear campos, sincronizar atividades e configurar a opção de não participação de email. Para conectar um CRM pela primeira vez, consulte [Introdução](getting-started.md#connect-your-crm).

Para disponibilizar insights e ações do Marketo Qualifier no Salesforce ou no Microsoft Dynamics 365, consulte [Configurar o plug-in do CRM](crm-plugin-setup.md).

>[!IMPORTANT]
>
>A conexão do Outlook é por representante. As configurações de CRM e conformidade descritas posteriormente neste artigo se aplicam a toda a organização. Para acessar essas configurações em toda a organização, você deve pertencer aos grupos de usuários `Marketo Qualifier` e `Marketo Qualifier Admins`. Os usuários padrão podem usar os dados e filtros do CRM configurados, mas não podem alterar as configurações.

## Conectar o Outlook

Cada representante conecta sua própria conta do Outlook:

1. Selecione **[!UICONTROL Conectar ao Outlook]**.
1. Faça logon com sua conta da Microsoft.
1. Revise e aprove o acesso solicitado.

A conexão permite que o Marketo Qualifier envie de sua caixa de correio, reconheça quando um cliente potencial responde e agende reuniões em seu calendário.

Ao se conectar, você aprova o acesso que permite ao Marketo Qualifier:

* Reconhecer respostas de clientes potenciais.
* Crie e envie emails em seu nome.
* Use seu calendário para agendar reuniões.
* Leia o fuso horário da caixa de correio e o horário de trabalho para agendamento.
* Permaneça conectado automaticamente para que esses recursos continuem funcionando sem exigir logon novamente.

### Aprovações do Outlook (se necessário)

Por padrão, nenhuma ação do administrador é necessária. Cada representante aprova o acesso para si mesmo ao conectar o Outlook.

Se sua organização tiver desativado o consentimento do usuário para aplicativos de terceiros no Microsoft 365 ou Microsoft Entra, um administrador do Microsoft 365 ou Entra deverá aprovar o Marketo Qualifier uma vez para toda a organização. O administrador conclui esta aprovação antes que os representantes conectem suas contas do Outlook. Após a aprovação em toda a organização, cada representante pode conectar sua conta.

### Como o Marketo Qualifier lida com os dados da sua caixa de correio

O Marketo Qualifier lê somente as respostas para emails enviados, não para o restante da caixa de entrada. Ele não armazena anexos ou emails de entrada fora de um envolvimento ativo. As credenciais de entrada armazenadas estão criptografadas.

## Abrir configurações do CRM

Na navegação à esquerda, expanda **[!UICONTROL Administração]** e selecione **[!UICONTROL Configurações de Administração]**. As configurações são organizadas em dois grupos:

| Grupo | Itens |
| --- | --- |
| **[!UICONTROL Integrações]** | **[!UICONTROL Conexões do CRM]**, **[!UICONTROL Centro de Conhecimento]** |
| **[!UICONTROL Conformidade]** | **[!UICONTROL Configurações de email]** |

Para o Centro de Conhecimento, consulte [Criar um manual do Centro de Conhecimento](admin-settings.md#knowledge-center).

## Gerenciar conexões do CRM

Selecione **[!UICONTROL Conexões do CRM]**. A página contém cartões para **[!UICONTROL Salesforce]** e **[!UICONTROL Microsoft]** (Microsoft Dynamics 365). Cada cartão mostra um destes status:

| Status | Significado |
| --- | --- |
| **[!UICONTROL Conectado]** | A conexão está ativa e autenticada. |
| **[!UICONTROL Não ativo]** | Nenhuma conexão está configurada para este CRM. |
| **[!UICONTROL Permissões necessárias]** | A conexão está autenticada, mas os escopos necessários estão ausentes. O cartão lista os escopos ausentes. |

>[!NOTE]
>
>Somente um CRM pode estar ativo por vez. Quando um CRM está conectado, o outro cartão é desabilitado. Desconecte o CRM ativo antes de conectar outro.

Um cartão não configurado mostra **[!UICONTROL Conectar]**. Um cartão configurado mostra o menu **[!UICONTROL Gerenciar]** e **[!UICONTROL Mais]** com **[!UICONTROL Editar configuração]** e **[!UICONTROL Desconectar]**.

### Conectar ou editar uma conexão

1. Para criar uma conexão, selecione **[!UICONTROL Conectar]** no cartão do CRM. Para atualizar uma conexão existente, selecione **[!UICONTROL Mais]** > **[!UICONTROL Editar configuração]**.
1. Insira as credenciais do administrador do CRM.

   >[!BEGINTABS]

   >[!TAB Salesforce]

   Insira a **[!UICONTROL ID do Cliente (Chave do Consumidor)]**, a **[!UICONTROL URL da Instância]** e o **[!UICONTROL Segredo do Cliente]**. Use o formulário de URL da instância canônica `https://{{mydomain}}.my.salesforce.com`.

   ![Credenciais do Salesforce](assets/crm-salesforce-config.png){width="800" zoomable="yes"}

   >[!TAB Microsoft Dynamics]

   Insira a **[!UICONTROL ID do Cliente (Chave do Consumidor)]**, **[!UICONTROL ID do Locatário]**, **[!UICONTROL URL da Instância do Microsoft Dynamics]** e **[!UICONTROL Segredo do Cliente]**. Use o formulário de URL da instância canônica `https://{{mydomain}}.crm.dynamics.com`.

   >[!ENDTABS]

1. Selecione **[!UICONTROL Conectar]** (ou **[!UICONTROL Salvar]** ao editar).

Se o Marketo Qualifier rejeitar as credenciais, identificará a causa, como credenciais inválidas ou expiradas, permissões ausentes ou um locatário não reconhecido do Dynamics. Corrija o valor e tente novamente.

>[!IMPORTANT]
>
>Não envie segredos do cliente por email. Use o canal seguro aprovado da sua organização para compartilhar credenciais com quem quer que as insira no Marketo Qualifier.

### Desconectar uma conexão

1. No cartão do CRM conectado, selecione **[!UICONTROL Mais]** > **[!UICONTROL Desconectar]**.
1. Revise o aviso. Para confirmar, selecione **[!UICONTROL Desconectar]**.

>[!WARNING]
>
>Quando você desconecta um CRM, os fluxos de trabalho de saída são pausados para todos os prospetos em sua organização e nenhum novo prospecto é sincronizado do seu CRM até que você se reconecte.

## Mapear campos do CRM (mapeamento de entrada) {#map-crm-fields-inbound-mapping}

O mapeamento de entrada controla quais campos do CRM o Marketo Qualifier importa e onde eles aparecem. Os campos são agrupados em seções e cada seção pertence a um tipo de entidade.

![Mapeamento de entrada](assets/crm-conn-salesforce.png){width="800" zoomable="yes"}

1. No cartão do CRM conectado, selecione **[!UICONTROL Gerenciar]**.
1. Na guia **[!UICONTROL Mapeamento de entrada]**, selecione **[!UICONTROL Adicionar seção]**.

   ![Adicionar seção](assets/crm-add-section.png){width="800" zoomable="yes"}

1. Na etapa **Selecionar seção**, escolha o tipo de entidade e selecione **[!UICONTROL Avançar]**:

   | Entidade | Onde os campos aparecem |
   | --- | --- |
   | **[!UICONTROL Clientes Potenciais]** | A guia **[!UICONTROL Pessoa]** de um cliente potencial. |
   | **[!UICONTROL Contatos]** | O registro de contato. Os campos de contato mapeados também podem ser exibidos como colunas na lista **[!UICONTROL Clientes potenciais]**. |
   | **[!UICONTROL Contas]** | A guia **[!UICONTROL Conta]**. Consulte [Contas](accounts.md). |
   | **[!UICONTROL Oportunidades]** | Os detalhes da oportunidade da conta. |

1. Insira um **[!UICONTROL Nome da seção]** e uma **[!UICONTROL Descrição]** opcional. Em seguida, selecione **[!UICONTROL Próximo]**.
1. Na etapa **[!UICONTROL Adicionar campo]**, para importar campos do CRM, procure por e selecione-os. Em seguida, para continuar, selecione **[!UICONTROL Avançar]**. Cada campo mostra seu **[!UICONTROL Nome para exibição]**, **[!UICONTROL Nome do campo]** e **[!UICONTROL Tipo de dados]**.
1. Para as seções **[!UICONTROL Clientes Potenciais]**, **[!UICONTROL Contatos]**, **[!UICONTROL Contas]** e **[!UICONTROL Oportunidades]**, ative a opção **[!UICONTROL Filtrável]** para cada campo que os representantes precisam na lista [Clientes Potenciais](prospects.md#filter-and-find-prospects) ou na [Segmentação de Fluxo de Trabalho de Saída](outbound-workflows.md#step-2-configure-targeting-filters).

   Os tipos suportados incluem campos vinculados a outro registro CRM, como Proprietário, Criado por, Campanha ou Conta principal, e campos de número, como Não. de funcionários. Um campo não pode se tornar filtrável se o tipo de dados não for compatível com a filtragem ou se já estiver sendo usado em outra seção.

   Os campos de conta filtráveis permitem que os representantes filtrem contatos por atributos de conta associados, como setor, região ou tipo de conta. Eles podem combinar filtros de conta, contato e oportunidade para definir quais contatos são qualificados para um Fluxo de trabalho de saída. A filtragem de campo de conta está disponível para Salesforce e Microsoft Dynamics 365.

   Campos de conta e contato filtráveis também estão disponíveis na lista **[!UICONTROL Clientes potenciais]**. Os representantes podem combinar esses campos com filtros de lead para encontrar leads pelos detalhes do contato e da conta vinculados. Os mesmos mapeamentos de campo são compatíveis com as listas de Clientes potenciais e Contatos.

   Em **[!UICONTROL Meus Contatos da Oportunidade]**, os campos de oportunidade filtráveis aparecem como colunas separadas com rótulos como **[!UICONTROL Preparo (Oportunidade)]**. O sufixo distingue atributos de oportunidade de campos no contato associado.

1. Na etapa **[!UICONTROL Visualizar]**, confirme sua seleção e selecione **[!UICONTROL Adicionar]**.

Os campos vinculados a outro registro do CRM mostram o nome do registro vinculado em listas de clientes potenciais, em páginas de clientes potenciais e em tokens de personalização do CRM em emails.

Para alterar uma seção posteriormente, selecione **[!UICONTROL Editar]** no cartão de seção. Para remover uma seção, selecione **[!UICONTROL Remover]** no cartão de seção. Para remover um campo individual, selecione a ação de exclusão na linha de campo. Confirme cada remoção.

## Configurar a sincronização de atividades (mapeamento de saída) {#configure-activity-sync-outbound-mapping}

A sincronização de atividades grava atividades de alcance da Marketo Qualifier no seu CRM e [!DNL Marketo Engage]. As atividades de email enviado, aberto, clicado e respondido incluem o nome do Fluxo de trabalho de saída. Reuniões reservadas, LinkedIn InMails e chamadas telefônicas de fluxos de trabalho de saída também são gravadas no **[!UICONTROL Log de atividades]** da pessoa correspondente no Marketo Engage:

| Atividade | Quando é gravado |
| --- | --- |
| **[!UICONTROL Reunião de Vendas Reservada]** | Um cliente potencial registra uma reunião por meio do link de reserva de um representante. |
| **[!UICONTROL Atividade de Vendas do LinkedIn]** | Um representante marca a conclusão de uma tarefa do LinkedIn In InMail. |
| **[!UICONTROL Telefonema de Vendas]** | Um representante marca a conclusão de uma tarefa de telefonema. |

Essas atividades de vendas incluem o nome, o representante e os detalhes do Fluxo de trabalho de saída, como horário da reunião, conteúdo do InMail ou notas de chamada. Eles são registrados automaticamente em segundo plano, sem nenhuma ação extra para os representantes, e estão disponíveis em todas as regiões de produção: América do Norte, EMEA e Austrália.

Os profissionais de marketing podem usar as atividades em acionadores e filtros de Smart List, campanhas, pontuação e relatórios. Por exemplo, use o filtro **[!UICONTROL Reunião de Vendas Reservada]** para localizar pessoas que reservaram uma reunião de vendas de um Fluxo de Trabalho de Saída específico nos últimos 30 dias. As atividades de reunião também têm um gatilho **[!UICONTROL Reunião de Vendas de Livros]** e um filtro **[!UICONTROL Reunião de Vendas Não Reservada]**.

Para configurar a sincronização de atividades:

1. No cartão do CRM conectado, selecione **[!UICONTROL Gerenciar]**.
1. Abra a guia **[!UICONTROL Mapeamento de saída]**.
1. Ative a **[!UICONTROL Sincronização de atividade]**. A configuração é salva imediatamente.

Quando a sincronização de atividades está desativada, o Marketo Qualifier continua a usar dados de entrada do CRM, mas não sincroniza atividades de alcance para o CRM ou o Marketo.

>[!NOTE]
>
>A sincronização de atividades requer acesso de gravação no CRM. Se a permissão necessária estiver ausente, o switch será desativado e a Marketo Qualifier solicitará que você entre em contato com o administrador. Para conceder acesso de gravação à atividade, fale com o administrador do CRM.

## Configurar destaques de marketing {#turn-on-marketo-engagement-filtering}

Os Destaques de marketing permitem que os representantes encontrem e priorizem clientes potenciais por meio do envolvimento ativo de [!DNL Marketo], como aberturas e cliques de email. Consulte [Filtrar por destaques de marketing](prospects.md#filter-by-marketing-highlights).

Adicione a etapa de fluxo **[!UICONTROL Enviar para o Marketo Qualifier]** a um gatilho ou lote de Campanha Inteligente em [!DNL Marketo Engage] para enviar clientes potenciais qualificados, sem webhook ou credenciais de API para configuração. Consulte [Configurar destaques de marketing](marketing-highlights-setup.md) para ver os pré-requisitos e as etapas.

Marketing Highlights está disponível em todas as regiões de produção: América do Norte, EMEA e Austrália.

## Configurar opção de não participação de email global {#configure-global-email-opt-out}

A configuração de recusa anexa um rodapé de cancelamento de inscrição a cada email de saída. Usuários padrão não podem desativá-la para um email individual.

1. Na navegação à esquerda, expanda **[!UICONTROL Administração]** e selecione **[!UICONTROL Configurações de Administração]**.
1. Selecione as **[!UICONTROL Configurações de email]** em **[!UICONTROL Conformidade]**.
1. Ative **[!UICONTROL Incluir link para opção de não participação em todos os emails]**.
1. Em **[!UICONTROL Modelo de mensagem de recusa]**, digite o texto do rodapé. Inclua o token `{opt_out_link}` no qual o link para cancelar inscrição clicável deve aparecer.

   Por exemplo: `If you'd prefer not to receive these emails, you can {opt_out_link}.`

A configuração e o modelo são salvos automaticamente.

Quando um cliente potencial seleciona o link, o Marketo Qualifier interrompe o envio de emails para esse cliente potencial e sincroniza o status de recusa para o CRM conectado. A Marketo Qualifier também reconhece solicitações claras de recusa na resposta por email de um cliente potencial, como &quot;pare de me enviar por email&quot; ou &quot;cancelar inscrição&quot;, e marca o cliente potencial como recusa automática. O mesmo status e selo **[!UICONTROL Opted out]** se aplicam e nenhum outro ponto de contato é enviado. Nenhuma configuração adicional é necessária. Respostas que não pedem claramente para parar, como &quot;não no momento&quot;, não são tratadas como recusas. Consulte [Solicitações de recusa em respostas](outbound-workflows.md#opt-out-requests-in-replies).

## Escopo de acesso do CRM

O Marketo Qualifier lê as entidades de CRM de que precisa e grava apenas um conjunto definido de dados:

* **Leitura** — Usuários, contatos, mapeamentos de proprietários, clientes potenciais, contas, oportunidades e atividades.
* **Gravação**—Atividades de alcance registradas (quando [a sincronização de atividades](#configure-activity-sync-outbound-mapping) está ativada) e status de recusa.

Seu administrador de CRM prepara o acesso à API no Salesforce ou Dynamics. Em seguida, um administrador do Marketo Qualifier conecta o CRM, mapeia campos de entrada e escolhe se deseja sincronizar atividades. A conexão inicial requer acesso somente leitura. A sincronização de atividades e a opção de recusa de gravação exigem o acesso de gravação correspondente.

>[!MORELIKETHIS]
>
>* [Introdução](getting-started.md)
>* [Contas](accounts.md)
