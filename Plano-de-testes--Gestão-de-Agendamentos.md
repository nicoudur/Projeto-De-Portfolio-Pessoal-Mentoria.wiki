# Plano e Estratégia de Testes Adaptada  
_Baseado na ISO-29119-3_

---

## 1. Épico e Estimativa Geral de Esforço em Testes

Gestão de Agendamentos Estimativa geral de Esforço em testes Dificil.

---

## 2. User Stories e Estimativa de Esforço em Testes

Definir aqui.

| Código | Descrição | Esforço |
|--------|-------------------------------------------------------------------------------------------------------------------------------|-------|
|  US03  | Como manicure, quero marcar um horário para um cliente, informando os serviços, valor, data, hora de início e fim, para organizar minha agenda.  | 40 min|
|  US04  | Como manicure, quero visualizar todos os agendamentos já feitos para planejar meu dia de trabalho.                    | 10 min|
|  US05  | Como manicure, quero cancelar um agendamento para liberar o horário na agenda.                   | 10 min|
|  US06  | Como manicure, quero concluir um agendamento para registrar que o serviço foi realizado.                    | 10 min|
|  US07  | Como manicure, quero visualizar os detalhes de um atendimento específico, incluindo dados do cliente, serviços, valores e horários, para ter informações completas do serviço prestado.                    | 10 min|
|  US08  | Como manicure, quero que o sistema impeça o agendamento de horários conflitantes para evitar sobreposição de atendimentos.                    | 10 min|



## 3. Condições de Teste e Camadas

Definir aqui.

### US03: Como manicure, quero marcar um horário para um cliente, informando os serviços, valor, data, hora de início e fim, para organizar minha agenda.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | Cadastro de atendimento em horário livre | Os dados do horário serem salvos  | API |
|  2 | Cadastro de atendimento em horário ocupado | o horário não é marcado| API |
|  3 | Cadastro de atendimento sem os dados | o horário não é marcado| API |


---

### US04 : Como manicure, quero visualizar todos os agendamentos já feitos para planejar meu dia de trabalho.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | Realizar listagem após a adição de um novo atendimento | Novo atendimento deve ser adicionado | API |
|  2 | Realizar listagem com banco vazio                      | Não deve ser retornado nada          | API |


---


### US05 : Como manicure, quero cancelar um agendamento para liberar o horário na agenda. 

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | Realizar cancelamento após a adição de um novo atendimento | Novo atendimento deve ser cancelado| API |
|  2 | Realizar cancelamento de atendimento já concluído          | Não deve ser possível cancelar          | API |


---

---


### US06 : Como manicure, quero concluir um agendamento para registrar que o serviço foi realizado. 

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | Realizar conclusão após a adição de um novo atendimento | Novo atendimento deve ser concluído| API |
|  2 | Realizar conclusão de atendimento já cancelado          | Não deve ser possível concluir        | API |

---


### US07 : Como manicure, quero visualizar os detalhes de um atendimento específico, incluindo dados do cliente, serviços, valores e horários, para ter informações completas do serviço prestado. 

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | visualizar dados de um atendimento concluído | ver dados do atendimento| API |
|  2 | visualizar dados de um atendimento pendente  | ver dados do atendimento| API |

---


### US08 : Como manicure, quero que o sistema impeça o agendamento de horários conflitantes para evitar sobreposição de atendimentos.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | cadastrar atendimentos em horários iguais | Não permitir atendimento | API |



## 4. Missões de Teste Exploratório

Definir aqui.

- Missão 1 aqui

---

## 5. Testes Não-Funcionais

Definir aqui.

| Tipo | Teste | Resultado Esperado |
|------|-------|-------------------|
|      |       |                   |
|      |       |                   |
|      |       |                   |

---

## 6. Automação de Testes

Definir aqui.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|    |          |                   |        |
|    |          |                   |        |
|    |          |                   |        |

---

## 7. Mapeamento dos Dados de Teste

Definir aqui.

| Dado | Tipo | Responsável | Status |
|------|------|-------------|--------|
|      |      |             |        |
|      |      |             |        |
|      |      |             |        |

---

## 8. Defeitos Conhecidos

Definir aqui.

| ID | Defeito | Camada |
|----|---------|--------|
|    |         |        |
|    |         |        |
|    |         |        |

---

> _Material extraído do curso **Liderança em Testes de Software** com **Júlio de Lima**. Saiba mais em www.juliodelima.com.br._