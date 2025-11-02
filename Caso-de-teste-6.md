# Caso de Teste

**Baseado na ISO-29119-3**

## ID
6

## Título
Validar que o marcação de horário com dados válidos é realizada

## Prioridade
média

## Rastreabilidade
RF03

## Pré-Condições
- Ter dados da nova cliente
- Número de token válido de autenticação


## Passos

| Passo | Ação | Resultado Esperado |
|------|------|-------------------|
| 1 | Enviar requisição Post Agendamentos com os dados ( clientes, informando serviços, valor, data, hora de início e fim.) válidos | mensagem de sucesso é apresentada|

## Pós-Condições
- o novo atendimento deve ser registrado no banco de dados

---
Material extraído do curso Modelagem, Documentação e Execução de Testes com Júlio de Lima.
Saiba mais em www.juliodelima.com.br.