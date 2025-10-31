# User Stories, Requisitos e Critérios de Aceite

## US01: Cadastro de Cliente
- **User Story:** Como manicure, quero cadastrar um novo cliente informando nome, telefone e endereço para manter o registro dos meus clientes.
- **Requisitos:**
  - RF01: O sistema deve permitir o cadastro de clientes com nome, telefone e endereço.
- **Critérios de Aceite:**
  - O cadastro deve exigir nome, telefone e endereço.
  - O cliente cadastrado deve aparecer na listagem de clientes.

## US02: Listagem de Clientes
- **User Story:** Como manicure, quero listar todos os clientes cadastrados para consultar rapidamente os dados de contato.
- **Requisitos:**
  - RF02: O sistema deve listar todos os clientes cadastrados.
- **Critérios de Aceite:**
  - Deve retornar todos os clientes cadastrados.

## US03: Marcação de Horário
- **User Story:** Como manicure, quero marcar um horário para um cliente, informando os serviços, valor, data, hora de início e fim, para organizar minha agenda.
- **Requisitos:**
  - RF03: O sistema deve permitir o agendamento de horários para clientes, informando serviços, valor, data, hora de início e fim.
- **Critérios de Aceite:**
  - O agendamento deve exigir cliente, serviços, valor, data, hora de início e fim.
  - O agendamento criado deve aparecer na agenda.

## US04: Visualização de Agenda
- **User Story:** Como manicure, quero visualizar todos os agendamentos já feitos para planejar meu dia de trabalho.
- **Requisitos:**
  - RF05: O sistema deve listar todos os agendamentos realizados.
- **Critérios de Aceite:**
  - Deve retornar todos os agendamentos realizados.

## US05: Cancelamento de Agendamento
- **User Story:** Como manicure, quero cancelar um agendamento para liberar o horário na agenda.
- **Requisitos:**
  - RF06: O sistema deve permitir o cancelamento de agendamentos.
- **Critérios de Aceite:**
  - Só pode ser cancelado se estiver agendado.
  - O status do agendamento deve ser alterado para "cancelado".

## US06: Conclusão de Agendamento
- **User Story:** Como manicure, quero concluir um agendamento para registrar que o serviço foi realizado.
- **Requisitos:**
  - RF07: O sistema deve permitir a conclusão de agendamentos.
- **Critérios de Aceite:**
  - Só pode ser concluído se estiver agendado.
  - O status do agendamento deve ser alterado para "concluido".

## US07: Visualização de Atendimento Específico
- **User Story:** Como manicure, quero visualizar os detalhes de um atendimento específico, incluindo dados do cliente, serviços, valores e horários, para ter informações completas do serviço prestado.
- **Requisitos:**
  - RF08: O sistema deve exibir os detalhes completos de um atendimento específico.
- **Critérios de Aceite:**
  - Deve retornar todos os dados do cliente, serviços, valor, data, hora de início e fim.

## US08: Impedir Conflito de Horários
- **User Story:** Como manicure, quero que o sistema impeça o agendamento de horários conflitantes para evitar sobreposição de atendimentos.
- **Requisitos:**
  - RF04: O sistema deve impedir o agendamento de horários conflitantes.
- **Critérios de Aceite:**
  - Não deve ser possível agendar horários conflitantes.

## US09: Autenticação
- **User Story:** Como usuária, quero fazer login para acessar as funcionalidades do sistema com segurança.
- **Requisitos:**
  - RF10: O sistema deve exigir autenticação via login para acesso às funcionalidades.
- **Critérios de Aceite:**
  - Todas as rotas (exceto login) devem exigir token JWT válido.
  - O login deve retornar um token JWT válido ao usuário com credenciais corretas.

## US10: Faturamento
- **User Story:** Como manicure, quero visualizar o faturamento total dos atendimentos concluídos para acompanhar meus ganhos.
- **Requisitos:**
  - RF09: O sistema deve calcular e exibir o faturamento total dos agendamentos concluídos.
- **Critérios de Aceite:**
  - Deve somar apenas os valores dos agendamentos concluídos.

## Requisitos Não Funcionais
- RNF01: O sistema deve armazenar os dados em memória.
- RNF02: O sistema deve expor uma API RESTful.
- RNF03: O sistema deve documentar a API utilizando Swagger.
- RNF04: O sistema deve utilizar autenticação JWT.
- RNF05: O sistema deve ser implementado em Node.js com Express.