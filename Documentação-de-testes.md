# ⚙ Documentação de testes

Essa seção é destinada para documentar os testes do sistema.

## ❇ Backend

No backend, foram criados testes para todo o módulo de transações, incluindo um total de 3 testes.

### ➕ Teste de criação de transação

Esse teste apenas verifica se a criação da transação é realizada sem nenhum problema e se o resultado obtido é uma transação com os dados enviados, mais um ID gerado automaticamente pelo banco de dados.

### ❌ Teste de exclusão de transação

Esse teste verifica se é possível excluir uma transação com sucesso e retorna um erro nos seguintes casos:

* _O ID informado é do tipo inteiro?_ -> **O ID informado não é do tipo inteiro.**
* _A transação informada foi encontrada no banco de dados?_ -> **Transação não encontrada.**

## 🖥 Frontend