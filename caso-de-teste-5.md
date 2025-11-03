# Caso de Teste

**Baseado na ISO-29119-3**

## ID
5

## Título
Validar que ao realizar a listagem de clientes sem o token válido Não é retornado nada 

## Prioridade
baixa

## Rastreabilidade
RF10

## Pré-Condições
- Número de token inválido de autenticação


## Passos

| Passo | Ação | Resultado Esperado |
|------|------|-------------------|
| 1 | Enviar requisição para o endpoint Get clientes | mensagem de erro é apresentada|

## Pós-Condições
- O usuário não deve ver informações sobre as clientes 

---
Material extraído do curso Modelagem, Documentação e Execução de Testes com Júlio de Lima.
Saiba mais em www.juliodelima.com.br.