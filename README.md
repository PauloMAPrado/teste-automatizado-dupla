# teste-automatizado-dupla

# Atividade 2: Teste Automatizado no Navegador

**Dupla:** Sara Luiz de Farias e Paulo Martins Alves do Prado
**Usuários do GitHub:** @saraafariass e @paulomaprado
**Curso:** Bacharelado em Sistemas de Informação, 8º período
**Disciplina:** Teste de Software
**Ferramenta:** Gravador (Recorder) do Google Chrome, versão 158.0.8127.37
**Sistema testado:** SauceDemo (https://www.saucedemo.com/)
**Data da execução:** 02 de dezembro de 2026.

## Classificação do teste

| Critério | Rótulo | Justificativa |
|---|---|---|
| Nível | Sistema | A loja inteira é utilizada pelo navegador, simulando o fluxo completo de um cliente |
| Objetivo | Funcional | Verifica se as funcionalidades de login, carrinho e finalização de compra operam corretamente |
| Visão do código | Caixa-preta | A execução observa apenas as entradas e saídas nas telas, sem acesso ao código-fonte |
| Execução | Dinâmico | O sistema funciona de verdade a cada reprodução realizada pelo navegador |
| Modo | Automatizado | O Gravador do Chrome executa os passos e confere as verificações automaticamente |
| Motivo | Teste novo e regressão | Primeiro os testes são gravados para validar os fluxos e depois reproduzidos com outro usuário para verificar falhas |

## Testes automatizados

| ID | O que o teste faz | Verificação (resultado esperado) | Arquivo |
|---|---|---|---|
| TA-01 | Entra na loja com `standard_user` e `secret_sauce` | O título `Products` aparece na página de produtos | gravacoes/ta-01.json |
| TA-02 | Tenta entrar com `standard_user` e `senha_errada` | A mensagem de erro vermelha aparece na tela de login | gravacoes/ta-02.json |
| TA-03 | Entra na loja e clica em `Add to cart` no produto 'Sauce Labs Backpack' | O ícone do carrinho mostra o número `1` | gravacoes/ta-03.json |
| TA-04 | Entra, adiciona a mochila, abre o carrinho, preenche o checkout e conclui a compra | Aparece a mensagem `Thank you for your order!` | gravacoes/ta-04.json  |

## Resultados

| Teste | standard_user | problem_user | Observação |
|---|---|---|---|
| TA-01 | Passou | Passou | O login é realizado, mas todas as fotos dos produtos aparecem trocadas por um cachorro de óculos |
| TA-02 | Passou | Não se aplica | Teste negativo já utiliza senha incorreta propositalmente |
| TA-03 | Passou | Passou | O item é adicionado ao carrinho e o contador exibe `1` normalmente |
| TA-04 | Passou | Falhou | Falha na etapa do formulário de checkout, pois o campo Last Name não aceita preenchimento |

## Evidências

![TA-01](evidencias/ta-01-passou.jpeg)
![TA-02](evidencias/ta-02-passou.jpeg)
![TA-03](evidencias/ta-03-passou.jpeg)
![TA-04](evidencias/ta-04-passou.jpeg)
![TA-01 problem_user](evidencias/ta-01-problem-user.jpeg)
![TA-03 problem_user](evidencias/ta-03-problem-user.jpeg)
![TA-04 problem_user](evidencias/ta-04-problem-user.jpeg)

Vídeo da reprodução: [Reprodução em dupla](WhatsApp%20Video%202026-12-02%20at%2019.38.55.mp4)

## Defeito encontrado
https://github.com/PauloMAPrado/teste-automatizado-dupla/issues/1

## Como reproduzir estes testes
1. Abra o Google Chrome em https://www.saucedemo.com/
2. Abra as Ferramentas do desenvolvedor e o painel Recorder
3. Clique em Import e escolha um arquivo da pasta gravacoes
4. Clique em Replay

## Respostas às perguntas para refletir

1. **O que mudou entre a atividade anterior e esta na classificação do teste? O que continuou igual?**
   Mudou o modo de execução, que passou de manual para automatizado (o Gravador do Chrome executa os passos), e o motivo que além de teste novo passou a incluir o teste de regressão. Continuaram iguais o nível (sistema), o objetivo (funcional), a visão do código (caixa-preta) e a execução (dinâmico).

2. **Por que um teste automatizado precisa de uma verificação? O que aconteceria sem ela?**
   A verificação traduz o resultado esperado para a ferramenta conferir se a tela ficou como deveria. Sem ela, o navegador apenas repetiria os cliques e digitações automaticamente, mas não saberia dizer se o sistema funcionou ou se ocorreu um erro.

3. **Qual teste falhou com o problem_user, e em qual passo? Algum defeito que vocês conhecem do problem_user não foi percebido pela automação? Por quê?**
   O teste TA-04 (Finalizar compra) falhou no passo de preenchimento do formulário de checkout (campo Last Name). Já o defeito das imagens trocadas nos produtos (cachorro de óculos) não foi percebido pela automação porque nenhuma asserção foi configurada para validar o arquivo ou endereço de cada imagem.

4. **Em que situações vale a pena automatizar um teste, e em quais o teste manual é melhor? Dêem um exemplo de cada.**
   Vale a pena automatizar fluxos repetitivos executados com frequência, como um teste de regressão de login e compra a cada atualização do site. O teste manual é melhor para explorar o sistema pela primeira vez e identificar problemas visuais ou de usabilidade, como notar que as fotos dos produtos estão erradas mesmo carregando na tela.

5. **Se a loja ganhasse uma versão nova toda semana, como os arquivos .json que vocês criaram ajudariam a equipe?**
   A equipe poderia importar os arquivos `.json` no Recorder do Chrome e clicar em Replay para testar todos os fluxos principais em poucos segundos a cada nova versão, descobrindo rapidamente se alguma mudança quebrou o que já funcionava.
