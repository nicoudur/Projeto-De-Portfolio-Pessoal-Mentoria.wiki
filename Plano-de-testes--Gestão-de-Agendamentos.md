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

### US01: Como manicure, quero cadastrar um novo cliente informando nome, telefone e endereço para manter o registro dos meus clientes.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | O armazenamento correto das informações da cliente | Os dados da cliente serem salvos  | API |
|  2 | A obrigatoriedade dos campos                       | todos os campos serem obrigatórios| API |


---

### US02 : Como manicure, quero listar todos os clientes cadastrados para consultar rapidamente os dados de contato. 

| ID | Condição | Resultado Esperado | Camada |
|----|----------|-------------------|--------|
|  1 | Realizar listagem após a adição de um novo cliente | Novo Cliente deve ser adicionado | API |
|  2 | Realizar listagem com banco vazio                  | Não deve ser retornado nada      | API |


---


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