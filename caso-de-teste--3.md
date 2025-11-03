# Caso de Teste

**Baseado na ISO-29119-3**

## ID
3

## Título
Validar que o cadastro do cliente sem token não é realizado

## Prioridade
média

## Rastreabilidade
RF10

## Pré-Condições
- Ter dados da nova cliente



## Passos

| Passo | Ação | Resultado Esperado |
|------|------|-------------------|
| 1 | Enviar requisição com os dados (nome, telefone e endereço.) válidos | mensagem de erro é apresentada com status code 401|

## Pós-Condições
- Cliente não deve ser registrada no banco de dados

---
Material extraído do curso Modelagem, Documentação e Execução de Testes com Júlio de Lima.
Saiba mais em www.juliodelima.com.br.