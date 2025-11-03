# Caso de Teste

**Baseado na ISO-29119-3**

## ID
9

## Título
Validar que é possível cancelar atendimentos já marcados

## Prioridade
média

## Rastreabilidade
RF06

## Pré-Condições
- id de um atendimento marcado com status pendente
- Número de token válido de autenticação


## Passos

| Passo | Ação | Resultado Esperado |
|------|------|-------------------|
| 1 | Enviar requisição post Agendamentos/{id}/cancelar com o id de um atendimento marcado com status pendente| mensagem de sucesso é apresentada|

## Pós-Condições
- deve deixar esse atendimento com status cancelado

---
Material extraído do curso Modelagem, Documentação e Execução de Testes com Júlio de Lima.
Saiba mais em www.juliodelima.com.br.