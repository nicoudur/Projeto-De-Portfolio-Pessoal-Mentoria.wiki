# Caso de Teste

**Baseado na ISO-29119-3**

## ID
2

## Título
Validar que o cadastro do cliente com dados inválidos não é realizado

## Prioridade
baixa

## Rastreabilidade
RF01

## Pré-Condições
- Ter dados da nova cliente
- Número de token válido de autenticação


## Passos

| Passo | Ação | Resultado Esperado |
|------|------|-------------------|
| 1 | Enviar requisição com os dados (nome, telefone e endereço.) inválidos | mensagem de erro é apresentada|

## Pós-Condições
- Cliente não deve ser registrada no banco de dados

---
Material extraído do curso Modelagem, Documentação e Execução de Testes com Júlio de Lima.
Saiba mais em www.juliodelima.com.br.