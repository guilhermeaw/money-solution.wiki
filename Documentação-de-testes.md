[Voltar](https://github.com/guilhermeaw/money-solution/wiki)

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

### 📃 Teste de listagem das minhas transações

Esse teste verifica se são retornadas apenas as transações do usuário logado, garantindo que não será retornada nenhuma transação de outro usuário.

## 🖥 Frontend

No frontend, foi criado apenas um teste, para o componente de cabeçalho.

### 🔝 Teste de componente cabeçalho

Esse teste valida alguns cenários:

* Renderização do botão de sair, apenas quando o usuário está logado no sistema;
* Execução de ação ao clicar no botão de sair;
* Não renderiza botão de sair se o usuário não estiver logado no sistema.