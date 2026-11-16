---
title: Criar e gerenciar fluxos de trabalho de saída
description: Saiba como criar, compartilhar, revisar e gerenciar fluxos de trabalho de saída gerados por IA no [!DNL Adobe Marketo Qualifier] para executar cadências de alcance orientadas por metas.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/n3FbuiM2zF9QSqaKx1bhBSdbsf-w7vEsEGjCQTBo3g4'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: abf46024-b86e-4240-96ee-3f23636dfc27
    internal-label: Outbound Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: adcfe279f38ca319589612820351c48af750bad9
workflow-type: tm+mt
source-wordcount: '3140'
ht-degree: 0%
---

# Fluxos de trabalho de saída

Um fluxo de trabalho de saída é uma cadência de alcance orientada por metas. Você define a meta e os critérios de direcionamento. A IA propõe uma cadência multitoque e grava conteúdo de email personalizado para cada cliente potencial. Antes de ativar a cadência, revise e aprove cada email.

Um fluxo de trabalho de saída conecta quatro elementos:

* **Objetivo** — O resultado desejado do alcance externo, como reservar uma chamada de descoberta ou aumentar o registro de eventos.
* **Filtros de direcionamento** — Condições que determinam quais clientes potenciais estão qualificados.
* **Cadência do ponto de contato** — A sequência ordenada de email, chamada telefônica e etapas do LinkedIn InMail.
* **Conteúdo de email personalizado** — Conteúdo gerado por IA com base no perfil do cliente potencial, no contexto da conta, no histórico de participação e em notícias recentes.

A IA usa a meta para sugerir filtros de direcionamento, projetar a cadência, rascunhos de prompts de ponto de contato e personalizar cada email gerado.

## Principais conceitos

| Conceito | Descrição |
| --- | --- |
| **Fluxo de trabalho de saída** | Uma atividade de saída reutilizável definida por uma meta, filtros de direcionamento, cadência e configurações. |
| **Meta** | O que o alcance externo deve alcançar. |
| **Ponto de contato** | Uma etapa no ritmo (email, chamada telefônica ou LinkedIn InMail), agendada em relação à inscrição. |
| **Prompt do ponto de contato** | As instruções que a IA segue ao gerar uma linha de assunto e um corpo de email para um cliente potencial, incluindo tom, comprimento, foco e call to action. |
| **Cadência** | A sequência completa de pontos de contato: quantos, em que ordem e em que dias. |
| **Filtro de direcionamento** | Uma condição que limita o Fluxo de trabalho de saída a um subconjunto de prospetos. |
| **Rascunho** | Um email gerado que está pronto para revisão, mas ainda não foi aprovado. |
| **Raciocínio** | A explicação da IA sobre como ela escreveu determinado email, incluindo os sinais e as fontes de dados usadas. |
| **Inscrição** | Aprovar rascunhos de um cliente potencial, o que ativa a cadência e enfileira emails a serem enviados durante a janela de envio do Fluxo de Trabalho de Saída. |

As seções a seguir explicam como criar um fluxo de trabalho de saída, revisar emails gerados, aprovar prospetos e gerenciar fluxos de trabalho de saída.

## Criar um fluxo de trabalho de saída

A experiência de configuração compacta organiza a configuração do fluxo de trabalho em torno da meta, do direcionamento, dos pontos de contato e das configurações. Use a navegação de seção para se mover entre elas. Depois de salvar o fluxo de trabalho, adicione prospetos para gerar seus emails.

1. Na navegação à esquerda, selecione **[!UICONTROL Fluxos de trabalho de saída]**.
1. Na guia **[!UICONTROL Procurar]**, selecione **[!UICONTROL + Criar Fluxo de Trabalho de Saída]** no canto superior direito.

Os administradores podem atribuir o Fluxo de trabalho de saída a um colega de equipe, em vez de a eles mesmos. Antes de iniciar o fluxo de trabalho, selecione **[!UICONTROL Atribuir usuário]** na lista suspensa e escolha o colega de equipe.

### Definir sua meta {#step-1-define-your-goal}

A meta define o resultado pretendido e orienta o direcionamento, a cadência e a geração de email.

1. Para gravar sua própria meta, selecione **[!UICONTROL Iniciar do zero]** ou, para usar um modelo salvo, selecione **[!UICONTROL Iniciar do modelo]**.

1. Selecione uma das **[!UICONTROL Metas recomendadas]** correspondentes à sua empresa. Cada recomendação inclui uma breve explicação do por que ela se encaixa. Para preencher a meta, selecione uma recomendação. Para procurar o conjunto completo de recomendações, selecione **[!UICONTROL Exibir todas]** ou insira sua própria meta. Você também pode escolher na lista **[!UICONTROL Metas populares]**.
1. Continue com o direcionamento.

Declarar um resultado específico na meta. Por exemplo, digite `Book a 15-minute discovery call with marketing leaders evaluating campaign automation` em vez de `Promote campaign automation`.

A IA preserva os requisitos na meta exatamente nos pontos de contato gerados. Inclua frases exatas, linhas de abertura ou fechamento necessárias, sessões e datas nomeadas ou uma estrutura específica quando o conteúdo gerado precisar preservá-las.

### Configurar filtros de direcionamento {#step-2-configure-targeting-filters}

Os filtros de direcionamento definem quais clientes potenciais são qualificados. Ao adicionar prospetos posteriormente, somente os prospetos que correspondem a esses filtros são exibidos na lista de seleção.

Descreva os clientes em potencial ou contatos do CRM que deseja acessar em linguagem simples. Por exemplo, digite `Contacts with open opportunities closing in the next 30 days` ou use um prompt de exemplo interno para começar. [!DNL Adobe Marketo Qualifier] converte a descrição em filtros que você pode revisar e editar antes de salvar. Se parte da descrição não puder ser convertida em um filtro, ela será sinalizada para que você possa revisar a condição, em vez de deixá-la de fora sem saber.

O construtor de filtros usa a mesma experiência que os [filtros de Destaques de Marketing](prospects.md#filter-by-marketing-highlights) na página de clientes potenciais. Use-a para adicionar, editar ou limpar condições.

1. Revise os filtros gerados a partir da sua descrição ou selecione um filtro para adicionar uma condição manualmente.
1. Escolha o operador e insira ou selecione os valores para cada condição.
1. Adicione, edite ou limpe condições para refinar o público-alvo.
1. Selecione **[!UICONTROL Visualizar clientes em potencial]** ou **[!UICONTROL Visualizar contatos]** para ver quais clientes em potencial correspondem.
1. Revise a visualização e ajuste os filtros, se necessário, antes de continuar com os pontos de contato.

O direcionamento pode usar o tipo de atividade, a pontuação, a classificação e outros atributos disponíveis. Combine os critérios com [!DNL AND] ou [!DNL OR] e use operadores como &quot;é igual a&quot;, &quot;contém&quot;, &quot;maior que&quot;, &quot;menor que&quot; e &quot;entre&quot;.

Todos os filtros das listas **[!UICONTROL Clientes potenciais]** e **[!UICONTROL Contatos]** podem ser usados no direcionamento, incluindo campos de conta, campos de oportunidade, status de Fluxo de Trabalho de Saída e categorias de contato, como **[!UICONTROL Meus Contatos de Oportunidade]**. Os administradores escolhem quais campos do CRM podem ser filtrados em [mapeamento de entrada](integrations.md#map-crm-fields-inbound-mapping).

Todos os filtros de direcionamento são salvos com o fluxo de trabalho e aplicados automaticamente ao adicionar prospetos. [As sugestões de agente](tasks.md#agent-suggestions) usam o mesmo conjunto completo de filtros, portanto, os prospetos recomendados correspondem aos seus critérios de direcionamento.

### Obter recomendações dos Destaques de marketing {#automatically-enroll-prospects-from-marketing-highlights}

Um Fluxo de trabalho de saída pode avaliar leads e atividades de Destaques de marketing em relação aos critérios de direcionamento. Enviar clientes potenciais de um acionador ou de uma Campanha Inteligente em lote com a etapa de fluxo **[!UICONTROL Enviar para a Marketo Qualifier]** em [!DNL Marketo Engage]. Consulte [Configurar destaques de marketing](marketing-highlights-setup.md).

Quando os critérios são atendidos, [!DNL Marketo Qualifier] resolve o proprietário do cliente potencial do Salesforce ou Microsoft Dynamics 365 e recomenda o cliente potencial somente para esse representante. Os clientes em potencial não são inscritos automaticamente.

As recomendações seguem esta sequência:

1. Um representante define os critérios de direcionamento do workflow.
1. Um lead chega aos destaques de marketing de uma campanha inteligente do Marketo Engage.
1. O Marketo Qualifier corresponde o cliente potencial ao seu proprietário de CRM e avalia o cliente potencial e a atividade em relação aos fluxos de trabalho qualificados do proprietário.
1. Quando os critérios forem atendidos, o proprietário receberá uma recomendação em **[!UICONTROL Tarefas]** > **[!UICONTROL Sugestões do agente]**.
1. O proprietário analisa o cliente potencial recomendado e gera emails e, em seguida, [aprova e registra o cliente potencial](#approve-and-enroll-prospects) antes de o alcance externo começar.

Se outro representante já estiver contatando o cliente potencial, [!DNL Marketo Qualifier] exibe um aviso antes do início do alcance duplicado.

### Configurar pontos de contato {#step-3-generate-and-review-touchpoints}

Após configurar o direcionamento, a IA analisa a meta e os critérios de direcionamento, define a cadência e grava um prompt para cada ponto de contato. A cadência pode incluir email, chamada telefônica e etapas do LinkedIn In InMail.

Os pontos de contato usam um layout de sequência que facilita a verificação da ordem das etapas.

![Pontos de contato](assets/create-workflow-touchpoints.png){width="800" zoomable="yes"}

Para ler o prompt, expanda um ponto de contato de email. O prompt orienta a IA durante a gravação do email de cada cliente potencial, incluindo o tom, o comprimento, o foco e o call to action.

Digitar uma barra `/` exibe a lista de tokens definidos que você pode usar para personalizar o email.

#### Regenerar a cadência

Se a cadência não for o que você deseja, selecione **[!UICONTROL Regenerar]** e insira uma instrução de refinamento. Por exemplo:

* `Use three touchpoints across two weeks`
* `Lead with an executive briefing offer in the first email`
* `Add a nurture touch focused on a relevant case study`

A IA reescreve a cadência completa com base em suas instruções. Para ajustar um ponto de contato de email, edite o prompt em vez de regenerar toda a cadência.

Defina um atraso do ponto de contato em dias, horas e minutos. Defina os dias, horas e minutos como `0` para enviar o ponto de contato sem espera após a inscrição ou a conclusão do ponto de contato anterior. Use um atraso maior para espaçar pontos de contato posteriores na cadência.

#### Usar o Centro de conhecimento em prompts

Se sua organização criou um manual do [Centro de Conhecimento](admin-settings.md#knowledge-center), consulte-o no prompt. Nomeie o documento e descreva o contexto a ser usado. Por exemplo, digite `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`.

Quando a cadência e os prompts estiverem prontos, continue com as configurações.

Refine os prompts de ponto de contato antes de gerar emails de prospecto. A IA usa essas solicitações para cada cliente potencial selecionado.

### Definir configurações do fluxo de trabalho de saída {#step-4-configure-outbound-workflow-settings}

A seção **[!UICONTROL Configurações]** controla como o Fluxo de Trabalho de Saída é executado.

![Painel de configurações](assets/create-workflow-settings.png){width="800" zoomable="yes"}

1. Revise o **[!UICONTROL nome do Fluxo de Trabalho de Saída]** e altere-o se necessário.
1. Em **[!UICONTROL Máximo de prospetos por Fluxo de Trabalho de Saída]**, confirme o número máximo de prospetos que o Fluxo de Trabalho de Saída pode gerenciar ao mesmo tempo.
1. Defina a **[!UICONTROL Janela de envio]** para as horas em que os emails de saída podem ser enviados.
1. Selecione os dias da semana em que os emails podem ser enviados. Para evitar envios no fim de semana, selecione apenas os dias da semana em vez de usar uma configuração **[!UICONTROL Ignorar fins de semana]** separada.
1. Escolha se deseja enviar durante as horas mais ativas de cada cliente potencial.
1. Para interromper pontos de contato de acompanhamento automaticamente depois que um cliente potencial marcar uma reunião, ative a **[!UICONTROL Pausa da Reserva de Reunião]**.
1. Escolha se deseja usar o fuso horário de cada cliente potencial ou o **[!UICONTROL Fuso Horário]** do Fluxo de Trabalho de Saída para o tempo de envio. Se você usar o fuso horário do Fluxo de trabalho de saída, confirme se ele corresponde ao seu público-alvo.
1. Em **[!UICONTROL Permissões]**, mantenha **[!UICONTROL Privado]** (o padrão) ou selecione **[!UICONTROL Compartilhado com todos]**. Para obter detalhes, consulte [Compartilhar um Fluxo de Trabalho de Saída](#share-an-outbound-workflow).
1. Selecione **[!UICONTROL Salvar e adicionar clientes potenciais]** para abrir o modo de exibição de seleção de clientes potenciais.

Para reverter a janela de envio, o fuso horário, os dias, as regras de acompanhamento e de ausência temporária, a visibilidade e a cadência de sugestões para seus padrões, ative **[!UICONTROL Redefinir para as configurações padrão]**. O nome do workflow de saída é deixado inalterado.

Um administrador define o rodapé de recusa globalmente, que se aplica a emails de saída independentemente das configurações do Fluxo de trabalho de saída. Consulte [Configurar recusa de email global](integrations.md#configure-global-email-opt-out).

### Adicionar prospetos e iniciar a geração de email {#step-5-add-prospects-and-start-email-generation}

Depois de salvar, adicione prospetos da visualização de seleção. Os filtros de direcionamento configurados são aplicados.

Você também pode adicionar leads a um Fluxo de Trabalho de Saída existente de uma [lista de Públicos-alvo inteligentes (Beta)](smart-audience.md#add-leads-to-an-outbound-workflow). Revise os clientes potenciais e o fluxo de trabalho selecionados antes de confirmar. A adição de clientes em potencial não substitui as etapas de análise e aprovação de email descritas abaixo.

1. Revise a lista.

   As linhas geralmente incluem nome do cliente potencial, conta, email, cargo, status do engajamento e status do cliente potencial.

1. Ajuste os filtros aqui se precisar expandir ou restringir a lista.
1. Selecione prospetos usando as caixas de seleção.
1. Para iniciar a geração de email por cliente potencial, selecione **[!UICONTROL Próximo: Pontos de contato de revisão]**.

A IA gera um email personalizado para cada cliente potencial selecionado e ponto de contato de email. Os pontos de contato de telefone e do LinkedIn In InMail permanecem como etapas programadas. Para continuar trabalhando durante a geração, selecione **[!UICONTROL Notificar quando estiver pronto]**.

Para cada prospecto, a IA combina o prompt do ponto de contato com dados de pessoa e conta, histórico de engajamento e notícias recentes para produzir uma linha de assunto e um corpo.

Os emails gerados usam quaisquer dados adicionais salvos em relação a um cliente potencial, incluindo [campos personalizados importados com o cliente potencial](prospects.md#build-your-prospect-list), portanto, os rascunhos são mais relevantes. Não há lista fixa de campos compatíveis, e os campos novos ou personalizados funcionam sem configuração extra. A IA usa esses dados quando são relevantes; se um cliente potencial não tiver dados extras, a geração de email funcionará como antes.

Os emails também podem ser gerados no idioma do cliente potencial, com saudações corretas, frases naturais e tom de negócios apropriado. Os idiomas suportados incluem francês, alemão, espanhol e muito mais.

## Revisar e refinar emails gerados

Quando a geração termina, a exibição detalhada do Fluxo de trabalho de saída solicita que você revise os rascunhos. [!DNL Marketo Qualifier] não envia email até que você o aprove.

Antes de um rascunho aparecer para revisão, o [!DNL Marketo Qualifier] o verifica em relação às diretrizes de qualidade. Se for curto, o rascunho será reescrito usando o feedback específico e verificado novamente. As mesmas diretrizes informam o primeiro rascunho, para que a maioria dos emails atenda a eles na primeira aprovação. As verificações asseguram que:

* O corpo do email contém apenas a mensagem para o cliente potencial, sem notas internas, raciocínio ou referências de origem.
* Uma solicitação de reunião é exibida somente quando o seu calendário está conectado em [Configurações de perfil](profile-settings.md), um link de reserva está disponível e o prompt do ponto de contato solicita uma solicitação de reunião.
* As listas com marcadores estão formatadas corretamente.
* O email evita padrões comuns de som de IA, incluindo traços eme, listas de três usados para ritmo, frases &quot;não apenas X, mas Y&quot; e cliques excessivamente usados.

Você ainda revisa, edita e aprova cada email antes que ele seja enviado. O raciocínio, as edições diretas e a **[!UICONTROL Geração com IA]** funcionam como antes.

1. Na exibição detalhada do Fluxo de Trabalho de Saída, selecione **[!UICONTROL Revisar rascunhos]** no banner.
1. A etapa **[!UICONTROL Pontos de contato de revisão]** tem duas guias:
   * **[!UICONTROL Pronto para Revisão]**—Emails que terminaram de ser gerados.
   * **[!UICONTROL Gerando]**—Emails que ainda estão sendo gravados.
1. Para carregar os pontos de contato de um cliente potencial à direita, selecione o nome do cliente potencial na lista à esquerda.
1. Para expandir um ponto de contato e ler toda a linha de assunto e o corpo, use sua divisa (**>**).

### Leia o raciocínio sobre IA

Para cada email gerado, o **[!UICONTROL Raciocínio]** explica como a IA criou essa mensagem, incluindo sinais, atributos e fontes que moldaram o conteúdo e o call to action. Revise essas informações e valide a personalização antes de aprovar.

### Editar emails diretamente

Para pequenas alterações de texto ou tom:

1. Para abrir o editor, selecione o ícone **[!UICONTROL Editar]** no ponto de contato expandido.
1. Edite a linha de assunto ou o corpo.
1. Selecione **[!UICONTROL Salvar]**.

### Refinar emails com IA

Para alterações estruturais ou de ênfase, use **[!UICONTROL Gerar com IA]**. A IA reescreve o email, mantendo seu contexto de personalização.

1. No editor de email, selecione **[!UICONTROL Gerar com IA]**.

1. Digite uma instrução de limpeza, por exemplo:
   * `Make it shorter and more direct. Keep it under 100 words.`
   * `Focus more on the prospect's role and how the solution helps them specifically.`
   * `Change the call-to-action to suggest a 15-minute introductory call instead.`
1. Revise a revisão e edite-a se necessário.
1. Selecione **[!UICONTROL Salvar]**.

>[!TIP]
>
>Use edições diretas para alterações de texto e tom. Use **[!UICONTROL Gerar com IA]** para reescrever o email.

## Aprovar e inscrever clientes potenciais

A aprovação ativa a cadência de um cliente potencial. O sistema não envia emails para um cliente potencial até que você os aprove e inscreva.

1. Na lista de prospetos à esquerda, selecione os prospetos cujos emails você analisou e estão prontos para envio.
1. Selecione **[!UICONTROL Aprovar e inscrever clientes potenciais]** no canto inferior direito.

Os emails aprovados são enviados de acordo com os dias selecionados, a janela de envio, a opção de horas ativas e a configuração de fuso horário do Fluxo de trabalho de saída. Um ponto de contato com atraso zero envia imediatamente; todos os outros pontos de contato seguem seu atraso configurado. Os clientes potenciais não aprovados permanecem em **[!UICONTROL Pronto para Revisão]**.

## Compartilhar um fluxo de trabalho de saída

Cada Fluxo de Trabalho de Saída tem uma configuração **[!UICONTROL Permissões]**. Os fluxos de trabalho de saída são **[!UICONTROL privados]** por padrão. Para disponibilizar um Fluxo de Trabalho de Saída para a equipe, o proprietário pode selecionar **[!UICONTROL Compartilhado com todos]**.

>[!CAUTION]
>
>O compartilhamento é permanente. Depois que um Fluxo de Trabalho de Saída é definido como **[!UICONTROL Compartilhado com todos]**, ele não pode ser alterado novamente para **[!UICONTROL Particular]**.

Em um Fluxo de trabalho de saída compartilhado, os colegas de equipe podem inscrever seus próprios prospetos. Cada pessoa pode gerenciar ou pausar somente os clientes potenciais aos quais se inscreveu, inclusive ao usar ações em massa. Somente o proprietário do Fluxo de trabalho de saída pode editar configurações no nível do plano, como a janela de envio e o fuso horário. Essas configurações são somente leitura para colegas de equipe. Para alterar pontos de contato em um Fluxo de trabalho de saída em execução, duplique-o e edite a cópia.

Ao inscrever prospetos em um Fluxo de trabalho de saída compartilhado, escolha se o email é enviado como o proprietário do fluxo de trabalho ou como cada representante atribuído do lead.

Use esses filtros para manter o foco dos fluxos de trabalho de saída e resultados compartilhados:

* Em **[!UICONTROL Clientes Potenciais Envolvidos]** e **[!UICONTROL Desempenho]**, use **[!UICONTROL Inscrito por]** para filtrar clientes potenciais pela pessoa que os inscreveu. O filtro assume como padrão os clientes potenciais aos quais você se inscreveu.
* Na guia **[!UICONTROL Procurar]**, use o filtro de compartilhamento para selecionar **[!UICONTROL Compartilhado(s) por mim]**, **[!UICONTROL Compartilhado(s) comigo]**, **[!UICONTROL Particular]** ou **[!UICONTROL Todos]**.

## Revisar e enviar respostas de rascunho da IA

Quando um cliente potencial responde a um email de Fluxo de Trabalho de Saída, você pode revisar, editar e enviar uma resposta de rascunho de IA diretamente da exibição **[!UICONTROL Clientes potenciais envolvidos]** do fluxo de trabalho, sem alternar para Tarefas. Para saber como o rascunho usa o contexto da conversa e quais mensagens precisam de uma resposta pessoal, consulte [Responder a um cliente potencial com uma sugestão de agente](tasks.md#reply-to-a-prospect-with-an-agent-suggestion).

1. Abra o Fluxo de Trabalho de Saída e selecione **[!UICONTROL Prospetos envolvidos]**.
1. Selecione a **[!UICONTROL resposta de rascunho de IA para revisar a marca]** ao lado de um cliente potencial.

   O ícone de informações da tag explica que o cliente potencial respondeu e um rascunho está pronto. Você também pode encontrar o rascunho abaixo do email que ele responde nos pontos de contato do cliente potencial, rotulados **[!UICONTROL Responder a este email]**.

1. Leia a mensagem do cliente potencial, exibida acima da resposta sugerida.
1. Edite o rascunho conforme necessário.
1. Selecione **[!UICONTROL Aprovar e enviar]** para enviar a resposta ou **[!UICONTROL Rejeitar resposta]** para descartá-la.

   Uma confirmação é exibida após qualquer uma das ações.

Para abrir a conversa por email completa, selecione **[!UICONTROL Exibir thread]**.

Cada rascunho mostra seu status: **[!UICONTROL Revisão pendente]**, **[!UICONTROL Enviado]**, **[!UICONTROL Rejeitado]** ou **[!UICONTROL Cancelado]**. Somente o proprietário do cliente potencial pode aprovar ou rejeitar um rascunho. Se um rascunho não puder ser ativado, os botões não estarão disponíveis e uma mensagem explicará o motivo.

## Tratamento de respostas fora do escritório

Quando um cliente potencial responde com uma mensagem de ausência temporária, o Fluxo de trabalho de saída trata dele automaticamente.

* **Retomada automática**: ativada por padrão. Se a resposta de ausência temporária incluir uma data de retorno, o Fluxo de trabalho de saída retomará a cadência nessa data. Se nenhuma data de retorno for fornecida, o Fluxo de trabalho de saída será retomado depois de um buffer que sua equipe pode configurar.
* **Opções manuais**: um representante ainda pode selecionar **[!UICONTROL Retomar agora]** ou agendar uma data específica de retomada. Consulte [Gerenciar fluxos de trabalho de saída existentes](#manage-existing-outbound-workflows).

### Solicitações de recusa em respostas

Quando um cliente potencial responde com uma solicitação clara para parar de receber emails, como &quot;pare de enviar emails para mim&quot;, &quot;cancelar inscrição&quot;, &quot;remover-me da lista&quot; ou &quot;me tirar da lista&quot;, o [!DNL Marketo Qualifier] marca automaticamente o cliente potencial como recusa. Este é o mesmo status e selo **[!UICONTROL Recusado]** que selecionar o link para opção de não participação, e nenhum outro ponto de contato será enviado. Qualquer atualização de status do CRM configurada funciona da mesma maneira que em um link para opção de não participação.

Somente limpar a contagem de solicitações. Por exemplo, &quot;Não sou a pessoa certa&quot; ou &quot;não no momento&quot; é tratado como qualquer outra resposta, não como um opt-out. Nenhuma configuração é necessária; os recusas de resposta funcionam juntamente com o link de recusa configurado em [Configurações de administração](admin-settings.md#configure-global-email-opt-out).

## Duplicar um fluxo de trabalho de saída

É possível duplicar um Fluxo de trabalho de saída criado ou compartilhado com você. Duplique-o da lista de Fluxos de Trabalho de Saída da guia **[!UICONTROL Procurar]** ou da exibição detalhada do fluxo de trabalho.

A cópia inclui a meta original, o direcionamento, os pontos de contato e as configurações, mas não seus prospetos. A cópia começa como um **[!UICONTROL Rascunho]** com **[!UICONTROL Permissões privadas]**, para que você possa revisá-lo e editá-lo antes de adicionar prospetos ou compartilhá-lo. O workflow original e seus clientes potenciais não são afetados.

Para alterar os pontos de contato de um Fluxo de trabalho de saída em execução, duplique-o e edite a cópia. Adicione prospetos à cópia; os prospetos já inscritos no original continuam em sua cadência sem interrupção. Cada fluxo de trabalho tem seus próprios resultados em [Desempenho de saída](performance.md).

## Gerenciar fluxos de trabalho de saída existentes

Na página **[!UICONTROL Fluxos de Trabalho de Saída]**, a guia **[!UICONTROL Procurar]** lista todos os Fluxos de Trabalho de Saída disponíveis para você. Cada cartão mostra a meta, os pontos de contato configurados e as métricas de desempenho. Use esta exibição para monitorar Fluxos de Trabalho de Saída, revisar rascunhos, adicionar prospetos ou duplicar um fluxo de trabalho.

## Caixa de saída de email

A [Caixa de Saída de Email](email-outbox.md) lista os emails automatizados enviados em seu nome e todas as respostas.

## Reserva de reunião

Ao conectar o calendário, o Marketo Qualifier gera um link de reserva pessoal que os clientes potenciais podem usar para agendar horas com você.

* **Links de reserva**—Configure a conexão e a disponibilidade do calendário nas [Configurações de perfil](profile-settings.md). Adicione o link de reserva à sua assinatura de email para que ele apareça em emails de saída.
* **Posicionamento de cadência** — o Marketo Qualifier insere seu link de reserva em pontos relevantes em uma cadência. Você pode alterar sua disposição.
* **Pausa de Reserva** — Quando um cliente potencial registra uma reunião, a **[!UICONTROL Pausa de Reserva de Reunião]** interrompe as acompanhamentos adicionais. Consulte [Etapa 4: definir configurações de Fluxo de Trabalho de Saída](#step-4-configure-outbound-workflow-settings).

Acompanhe os resultados da reserva na página [Desempenho de saída](performance.md).

## Práticas recomendadas para fluxos de trabalho de saída

* **Definir uma meta específica.** Direcionamento, cadência e emails são derivados da meta. Indique o resultado que deseja que o workflow de saída alcance.
* **Finalizar prompts de ponto de contato antes de gerar por prospecto.** Após a geração em massa, as alterações normalmente são feitas em um cliente potencial de cada vez.
* **Usar o raciocínio como uma verificação de qualidade.** Se o sinal errado for enfatizado ou um sinal relevante estiver ausente, edite o email ou revise o prompt do ponto de contato e gere novamente a cadência.
* **Corresponder a ferramenta de edição à alteração.** Use edições diretas para texto e tom. Use **[!UICONTROL Gerar com IA]** para reestruturação ou redefinição.
* **Aprove somente o que você revisou.** Expanda os pontos de contato, leia o conteúdo e refine quando necessário antes da inscrição.

>[!MORELIKETHIS]
>
>* [Tarefas](tasks.md)
>* [Centro de conhecimento](admin-settings.md#knowledge-center)
>* [Desempenho de saída](performance.md)
