### Descrição
Ao tentar finalizar uma compra logado com o usuário `problem_user`, o campo Last Name no formulário de checkout não aceita digitação e sobrescreve o campo First Name, impedindo o avanço da compra.

### Como o defeito foi encontrado
Teste automatizado TA-04, reproduzido no Gravador do Chrome com o usuário `problem_user` (teste de regressão). Com `standard_user`, o mesmo teste passa.

### Ambiente
- Navegador: Google Chrome 158.0.8127.37
- Sistema operacional: Windows 11
- Endereço: https://www.saucedemo.com/

### Passos para reproduzir
1. Acessar https://www.saucedemo.com/ e entrar com `problem_user` e `secret_sauce`.
2. Adicionar o produto Sauce Labs Backpack ao carrinho, abrir o carrinho e clicar em Checkout.
3. Preencher First Name com `Ana` e tentar preencher Last Name com `Silva`.
Ou: importem o arquivo `gravacoes/ta-04-problem-user.json` no Recorder do Chrome e cliquem em Replay.

### Resultado esperado
Os campos First Name, Last Name e Zip/Postal Code são preenchidos normalmente, permitindo clicar em Continue e concluir a compra com a mensagem "Thank you for your order!".

### Resultado obtido
Ao digitar no campo Last Name, o texto é inserido dentro do campo First Name e o Last Name permanece vazio. Ao clicar em Continue, o sistema exibe "Error: Last Name is required" e o teste automatizado falha nessa etapa.

### Severidade e prioridade
- Severidade: Alta porque impede completamente o cliente de concluir uma compra na loja.
- Prioridade: Alta porque bloqueia a funcionalidade principal de venda do sistema.

### Evidência
![Imagem erro](./evidencias/ta-04-problem-user.jpeg)
