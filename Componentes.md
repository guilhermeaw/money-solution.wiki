[Voltar](https://github.com/guilhermeaw/money-solution/wiki/Documenta%C3%A7%C3%A3o-de-testes)

# Componentes

### 🔝 Header

* Renderização do botão de sair, apenas quando o usuário está logado no sistema;
* Execução de ação ao clicar no botão de sair;
* Não renderiza botão de sair se o usuário não estiver logado no sistema.

### 📦 MainContainer

* Renderização do container com cabeçalho e conteúdo.

### 📃 TransactionsList

* Renderização da lista com as transações;
* Renderizar a lista sem itens, indicando que ela está vazia;
* Indicador de loading quando estiver carregando a listagem de transações.

### 🔴 TransactionItem

* Renderiza com as informações da transação: título, categoria, valor;
* Renderiza o valor em verde se for do tipo "Entrada";
* Renderiza o valor em vermelho se for do tipo "Saída";
* Deve chamar o método de deletar transação quando clicar no botão da lixeira.

### 🚫 WithoutTransactions

* Renderiza o componente com a imagem e o texto indicando que não existem transações.
