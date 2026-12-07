# JSM: Regras de Automação e Notificações por E-mail

Laboratório 6 da minha trilha prática de estudos em **Atlassian: Jira + Confluence**.

## Objetivo

Configurar três regras de automação no **Jira Service Management (JSM)** para otimizar o fluxo de atendimento e reduzir tarefas manuais em um ambiente de Help Desk.

O laboratório aborda o envio automático de notificações por e-mail para tickets urgentes, a reabertura de solicitações após novos comentários dos clientes e o envio de lembretes para tickets sem movimentação.

Também utiliza o **Registro de auditoria (Audit Log)** para verificar a execução e identificar possíveis erros nas regras configuradas.

## Arquitetura

![Arquitetura](prints/arquitetura.png)

## O que foi realizado

1. Acessei a área de automação do projeto no Jira Service Management.
2. Criei a primeira regra para identificar tickets classificados como urgentes e enviar uma notificação por e-mail.
3. Personalizei o assunto e o corpo do e-mail utilizando Smart Values para incluir informações dinâmicas do ticket.
4. Ativei a regra e realizei um teste com a abertura de um ticket urgente.
5. Consultei o Registro de auditoria para verificar a execução da automação.
6. Criei a segunda regra para reabrir automaticamente um ticket quando o cliente adicionasse um novo comentário.
7. Testei a segunda regra realizando o ciclo de atendimento e adicionando um comentário como cliente.
8. Criei a terceira regra, com execução agendada, para enviar lembretes sobre tickets sem movimentação.
9. Conferi as configurações de notificações do projeto e verifiquei o funcionamento das três automações.

## Regras de automação configuradas

### 1. Notificação de ticket urgente

**Objetivo:** enviar automaticamente um e-mail quando um novo ticket atender ao critério de prioridade urgente.

- Gatilho: criação de um ticket.
- Condição: prioridade definida como urgente.
- Ação: envio de notificação por e-mail.
- Personalização: utilização de Smart Values para inserir informações do chamado no assunto e no corpo da mensagem.

### 2. Reabertura após comentário do cliente

**Objetivo:** transferir o ticket no status de aguardando cliente para aguardando suporte quando o cliente adicionar um novo comentário, permitindo que a equipe continue o atendimento.

- Gatilho: adição de um comentário.
- Condição: ticket em status de aguardando cliente, conforme a configuração da regra.
- Ação: transição do ticket para o status de aguardando suporte.

### 3. Lembrete de ticket parado

**Objetivo:** identificar tickets sem movimentação e enviar lembretes para evitar que solicitações fiquem esquecidas na fila de atendimento.

- Gatilho: execução agendada.
- Condição: ticket sem atualização dentro do período definido na regra.
- Ação: envio de lembrete por e-mail.

## Evidências do laboratório

Os prints abaixo registram a configuração das regras, os testes realizados e a validação das execuções pelo Registro de auditoria.

<!-- Salve os prints na pasta /img e adicione as referências abaixo. -->

### 1. Área de automação do projeto

![Automação do projeto](prints/automacao-projeto.png)

### 2. Regra 1 — Notificação de ticket urgente

![Regra de ticket urgente](img/regra-ticket-urgente.png)

### 3. E-mail com Smart Values

![Notificação por e-mail](img/email-smart-values.png)

### 4. Regra 2 — Reabertura após comentário do cliente

![Regra de reabertura](img/regra-reabertura.png)

### 5. Regra 3 — Lembrete de ticket parado

![Regra de lembrete](img/regra-lembrete.png)

### 6. Registro de auditoria

![Registro de auditoria](img/registro-auditoria.png)

### 7. Configurações de notificações do projeto

![Notificações do projeto](img/notificacoes.png)

## O que aprendi

- Como criar e configurar regras de automação no Jira Service Management.
- Como utilizar gatilhos, condições e ações para automatizar processos.
- Como configurar notificações por e-mail de acordo com a prioridade dos tickets.
- Como utilizar Smart Values para inserir informações dinâmicas nas mensagens.
- Como automatizar a reabertura de solicitações após novos comentários dos clientes.
- Como utilizar regras agendadas para identificar tickets sem movimentação.
- Como consultar o Registro de auditoria para validar execuções e identificar falhas nas automações.
- Como a automação contribui para reduzir tarefas repetitivas e melhorar o acompanhamento dos chamados em um Help Desk.

## Área de conhecimento

**Jira Service Management —** automação de processos, gerenciamento de tickets, Smart Values, notificações por e-mail, gatilhos, condições, ações e registro de auditoria.

## Limpeza e gerenciamento de recursos

O laboratório foi realizado utilizando o plano **Atlassian Free**, respeitando os limites de utilização disponíveis.

Como medida de controle, desative as três regras criadas em:

**Automação > Regras > Interruptor de ativação de cada regra.**

Isso evita execuções desnecessárias e ajuda a preservar a cota de automações disponível no plano gratuito.
