# Caso de Teste

**Baseado na ISO-29119-3**

## ID
11

## Título
Validar que é possível ver um  atendimento especifico 

## Prioridade
média

## Rastreabilidade
RF08

## Pré-Condições
- id de um atendimento marcado 
- Número de token válido de autenticação


## Passos

| Passo | Ação | Resultado Esperado |
|------|------|-------------------|
| 1 | Enviar requisição post Agendamentos/{id} com o id de um atendimento marcado | mensagem de sucesso é apresentada|

## Pós-Condições
- deve apresentar esse atendimento especifico ao usuário 

---
Material extraído do curso Modelagem, Documentação e Execução de Testes com Júlio de Lima.
Saiba mais em www.juliodelima.com.br.