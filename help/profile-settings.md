---
title: Definir configurações de perfil
description: Saiba como configurar sua conexão de email, assinatura e disponibilidade de calendário nas configurações de perfil do Adobe Marketo Qualifier.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/YsrBduYA7jKhgxttexqMBBpgDIq23s6wUb4Wp6y6h3g'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8c781b4-253f-436e-b9f1-a71172814e41
    internal-label: Profile Settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: f8c7c9fa4c2f55360bf4521a3dc6b901af985ac0
workflow-type: tm+mt
source-wordcount: '451'
ht-degree: 2%
---

# Configurações do perfil

Na navegação à esquerda, expanda **[!UICONTROL Configuração]** e selecione **[!UICONTROL Configurações de perfil]**. Use essas configurações para gerenciar seus detalhes pessoais, conexão de email, calendário e disponibilidade de chat.

![Configurações de perfil](assets/profile-email-config.png)

## Configurações de email

Na guia **[!UICONTROL Configurações de email]**, configure suas conexões de email.

* **[!UICONTROL Conexões de email]** — Selecione Microsoft Outlook ou Google e siga o processo de entrada. Consulte [Conectar-se ao Outlook](integrations.md#connect-outlook) para obter o acesso que você aprova e o caminho de aprovação do administrador, se necessário.
* **[!UICONTROL Assinatura de email]** — Adicione ou atualize a assinatura usada nos emails gerados.

### Contexto de redação do email

![Contexto do email](assets/profile-email-instructions.png)

Use o **[!UICONTROL Contexto de rascunho de email]** para definir o tom, a estrutura e o estilo do email, de forma que os emails sejam consistentes.

Escreva seu contexto em marcação simples na área **[!UICONTROL Contexto de rascunho de email]**.
Use-a para definir:

* Tom e voz
* Estrutura e comprimento
* Personalization e regras de saudação
* Estilo da linha de assunto
* Como os sinais de engajamento são usados
* Como métricas, pontos de prova e histórias de clientes são enquadradas

Por padrão, os rascunhos usam um contexto de estilo doméstico, de modo que os rascunhos existentes não são alterados até que você adicione seu próprio contexto.

## Configuração do calendário

Conectar um calendário configura sua página de reserva pessoal e o link de reserva no [!DNL Adobe Marketo Qualifier]. Os clientes potenciais verão seus horários abertos em seu próprio fuso horário. O Marketo Qualifier adiciona o link de reserva aos emails de alcance geral, para que você não precise criar ou colar um URL de agendamento.

Na guia **[!UICONTROL Configuração do calendário]**, conecte o calendário e configure as preferências da reunião.

* **[!UICONTROL Conexão de calendário]**—Selecione **[!UICONTROL Conectar-se ao Outlook]** ou **[!UICONTROL Conectar-se ao Google]** e siga o processo de entrada.
* **[!UICONTROL Email de confirmação da reunião]** — Defina o assunto e o corpo do email de confirmação que um cliente potencial recebe após reservar uma reunião. Para adicionar um link Equipes à reunião, selecione **[!UICONTROL Incluir link de reunião do Microsoft Teams]**.
* **[!UICONTROL Preferências]** — Defina a duração padrão da reunião e o buffer entre reuniões.

Os horários de abertura seguem as configurações de [Disponibilidade do calendário](#calendar-availability). Para obter a experiência de reserva de cliente potencial e como as reservas são registradas, consulte [Reserva da reunião](outbound-workflows.md#meeting-booking).

Se você desconectar seu calendário:

* Os links de reserva ativos param de funcionar.
* A página de reserva mostra uma mensagem de indisponibilidade temporária.
* Suas configurações são preservadas quando você se reconecta.

## Disponibilidade do calendário

A disponibilidade de seu calendário no Adobe Marketo Qualifier é baseada em duas entradas:

* Seu calendário conectado do Outlook ou Google
* As regras de disponibilidade e intervalo de tempo na **[!UICONTROL Disponibilidade do calendário]**

O Marketo Qualifier lê o status de disponibilidade, não os detalhes do evento, do calendário conectado. Ele combina esse status com suas regras para determinar os intervalos de tempo que os clientes potenciais podem reservar.

Você pode configurar:

* Horas de trabalho por dia da semana
* Vários blocos por dia, por exemplo, das 9h às 13h e das 13h às 17h.
* Seu fuso horário
* Duração da reunião
* Buffer antes e depois de reuniões
* Aviso mínimo
* Janela de reserva

>[!MORELIKETHIS]
>
>* [Fluxos de Trabalho de Saída](outbound-workflows.md)
>* [Integrações](integrations.md)
>* [Tarefas](tasks.md)
