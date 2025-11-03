# Caso de Teste

**Baseado na ISO-29119-3**

## ID
10

## Título
Validar que é possível concluir atendimentos já marcados

## Prioridade
média

## Rastreabilidade
RF07

## Pré-Condições
- id de um atendimento marcado com status pendente
- Número de token válido de autenticação


## Passos

| Passo | Ação | Resultado Esperado |
|------|------|-------------------|
| 1 | Enviar requisição post Agendamentos/{id}/concluir com o id de um atendimento marcado com status pendente| mensagem de sucesso é apresentada|

## Pós-Condições
- deve deixar esse atendimento com status concluído 

---
Material extraído do curso Modelagem, Documentação e Execução de Testes com Júlio de Lima.
Saiba mais em www.juliodelima.com.br.