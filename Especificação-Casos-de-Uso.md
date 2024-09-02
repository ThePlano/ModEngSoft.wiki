

# UC - 8 Adicionar OV

| Identificação                                      | UC - 8                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Adicionar OV|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Ter ativo financeiro na carteira|
|**Pós-condição** <br>| OV adicionada|                                                   |
| **Fluxo Principal** |1.  O usuário deve entrar na seção de investimentos<br>2.  O usuário deve escolher um ativo presente na sua carteira<br>3. O usuário deve escolher a quantidade do ativo e o valor de sua venda por unidade<br>4. O sistema vai requirir a senha do usuário<br>5. O sistema aceita a senha e aguarda pelos valores anunciados <br>6. O sistema monitora o valor na B3 dos ativos, quando o valor estiver no qual o usuário definiu haverá uma solicitação para a venda na B3<br>|
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |e4.1. O sistema apresenta um erro sobre a senha digitada e solicita tentar novamente |


# UC -9 Modificar OV 

| Identificação                                      | UC - 9                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Modificar OV|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Ter OV na carteira|
|**Pós-condição** <br>| |                                                   |
| **Fluxo Principal** |1. O usuário deve entrar na seção de investimentos e selecionar a seção de OVs e OCs<br>2. O usuário deve confirmar qual OV deseja modificar<br>3. O usuário deve selecionar e modificar o valor dos ativos, assim como sua quantidade<br>4. O sistema pede a senha ao usuário <br>5. O sistema modifica o valor e monitora na B3 a partir do novo valor<br>6. Cliente revisa os dados da venda e confirma digitando a senha de transação (FS06)<br>7. Sistema envia um pedido de venda para B3<br> 8. B3 permite pedido de venda (FS08)<br>9. B3 envia autorização de venda para o sistema<br>10. Sistema emite um e-mail ou SMS para o cliente com os dados da transação || **Fluxo Alternativo**<br> |3.1 O sistema apresenta um aviso que o valor de venda é o preço de mercado e caso o usuário continueocorrera uma venda instantânea  <br>3.2 O sistema solicita a senha do usuário e faz o OV <br>|
| **Fluxo de Exceção**<br> |E 3.1.O sistema apresenta um erro ao modificar a quantidade para um valor não presente em sua conta<br>E 3.1.O sistema solicita que o usuário redigite a quantidade de ativos para a venda <br>E4.1 O sistema apresenta erro e pede a digitação da senha  <br>|
|

# UC - 10 Visualizar histórico 

| Identificação                                      | UC - 10                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Visualizar histórico|
|**Atores** <br>| Cliente |
|**Pré-condição** <br>| Ter OV na carteira|
|**Pós-condição** <br>| |                                                   |
| **Fluxo Principal** |1.O usuário deve entrar na seção de histórico de investimentos <br>2.O usuário terá a opção de filtrar seus ativos, por tipo, por quantidade ou/e valor. <br>3.O sistema retorna a partir dos filtros selecionados <br>|
| **Fluxo Alternativo**<br> |sem fluxo|
| **Fluxo de Exceção**<br> |e3.1O Filtro pode resultar em nenhum ativo  <br>|
# UC - 11 Criar Alerta 

| Identificação                                      | UC - 11                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Criar Alerta|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Não existe|
|**Pós-condição** <br>| Alerta no dispositivo|                                                   |
| **Fluxo Principal** |1.O usuário deve entrar na seção de investimentos  <br>2.O usuário deve selecionar o tipo de ativo financeiro<br>3.O usuário pode criar um aviso a partir do ativo selecionado, podendo escolher um alertar com opções de aumento porcentual de valor, valor, compra e venda de quantidades. <br>4.O sistema vai monitorar os preços dos ativos na B3 apresentara um alerta quando o valor do ativo escolhido ocorrer |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |E3.1O Sistema apresentara um erro caso o tipo de alerta já ter sido feito anteriormente|
# UC - 12 Simular home broker

| Identificação                                      | UC - 12                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Vender ações|
|**Atores** <br>| Cliente|
|**Pré-condição** <br>| Cliente precisa ter ações na carteira|
|**Pós-condição** <br>| O usuário terá uma noção de como navega no sistema|                                                   |
| **Fluxo Principal** |1.O usuário acessara o simulador  <br>2.O usuário terá uma cópia do sistema onde ele pode comprar e vender ativos financeiros, sem gastos para o aprendizado na plataforma|
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |Não existe |


# UC - 13 Vender ações 

| Identificação                                      | UC - 13                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Vender ações|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Cliente precisa ter ações na carteira|
|**Pós-condição** <br>| Cliente recebe o valor da venda na conta|                                                   |
| **Fluxo Principal** |1. Cliente entra em sua carteira de ações<br>2. Cliente seleciona a ação que deseja vender<br>3. Sistema exibe informações sobre a ação como preço atual e gráfico do histórico de valor<br>4. Cliente insere a quantidade de ações que deseja vender e define o tipo de ordem como market order, stop order, limit order, trailing stop order<br>5. Sistema mostra o resumo da ordem de venda como o tipo de ordem, a quantidade que está sendo vendida e o preço<br>6. Cliente revisa os dados da venda e confirma digitando a senha de transação<br>7. Sistema envia um pedido de venda para B3<br> 8. B3 permite pedido de venda<br>9. B3 envia autorização de venda para o sistema<br>10. Sistema emite um e-mail ou SMS para o cliente com os dados da transação |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |4e1.1. Quantidade de ações selecionada pelo cliente é inválida<br>4e1.2. O sistema exibe uma mensagem de erro indicando que a quantidade selecionada é inválida<br>4e1.3. Cliente coloca novamente a quantidade que deseja vender<br>4e2.1. Erro no tipo de ordem devido a problemas do mercado<br>4e2.2. Sistema exibe uma mensagem ao cliente mostrando que a ordem selecionada está inválida devido a problemas do mercado<br>4e2.3. Cliente pode escolher outro tipo de ordem, acionar o suporte ou visualizar a definição e características de cada tipo de ordem<br>6e1.1. A senha digitada pelo cliente é inválida<br>6e1.2. Sistema exibe mensagem de senha inválida e permite mais 3 tentativas<br>6e1.3. Cliente digita a senha novamente<br>8e1.1. B3 nega pedido de venda<br>8e1.2. B3 envia mensagem de pedido negado para o sistema<br>8e1.3. Sistema exibe mensagem para o cliente de venda negada<br>8e1.4. Sistema retorna à carteira |

# UC - 14 Comprar ações 

| Identificação                                      | UC - 14                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Comprar ações|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Cliente precisa ter saldo suficiente na conta|
|**Pós-condição** <br>| Ações guardadas em sua carteira de ações|                                                   |
| **Fluxo Principal** |1. Cliente entra na seção de ações<br>2. Cliente seleciona as ações que deseja comprar<br>3. Cliente insere a quantidade de cada ação que deseja comprar<br>4. Sistema exibe o resumo de compra do cliente como a quantidade de ações e o preço de compra de cada ação<br>5. Cliente revisa os dados do resumo de compra e confirma a compra inserindo a senha de transação<br>6. Sistema verifica se há saldo suficiente na conta<br>7. Sistema envia pedido de compra para B3<br> 8. B3 permite compra de ações<br>9. B3 envia autorização de compra para o sistema<br>10. Sistema debita o valor de compra do saldo da conta do cliente<br>11. Sistema emite um e-mail ou SMS com os dados da transação<br>12. Sistema insere as ações que foram compradas na carteira do cliente |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |4e1.1. Cliente cancela compra antes da confirmação<br>4e1.2. Sistema cancela o processo e retorna para a secção de ações<br>5e1.1. Senha digitada pelo cliente é inválida<br>5e1.2. Sistema exibe mensagem de senha inválida e permite mais 3 tentativas<br>5e1.3. Cliente digita a senha novamente<br>6e1.1. Saldo na conta é insuficiente<br>6e1.2. Sistema exibe uma mensagem de saldo inválido<br>6e1.3. Cliente deposita mais saldo em sua conta ou volta para a seção de ações para realizar outra compra<br>8e1.1. B3 nega pedido de compra<br>8e1.2. B3 envia mensagem de pedido negado para o sistema<br>8e1.3. Sistema exibe mensagem para o cliente de compra negada<br>8e1.4. Sistema retorna à carteira |


# UC - 15 Organizar a carteira 

| Identificação                                      | UC - 15                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Organizar a carteira|
|**Atores** <br>| Cliente|
|**Pré-condição** <br>| Cliente deve ter ativos em sua carteira|
|**Pós-condição** <br>| Carteira é atualizada de acordo com as modificações realizadas pelo cliente|                                                   
| **Fluxo Principal** |1. Cliente acessa sua carteira<br>2. Cliente organiza seus ativos de acordo com sua preferência como por exemplo por tipo de ordem que pretende vender; por tipo de ativo, ações,fundos; ativos que pretende vender; por data de compra<br>3. Sistema exibe as modificações que foram realizadas pelo cliente<br>4. Cliente revisa suas alterações e confirma modificação<br>5. Cliente revisa os dados do resumo de compra e confirma a compra inserindo a senha de transação<br>6. Sistema aplica as modificações na carteira |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |6e1.1. Cliente cancela as moficações após serem realizadas<br>6e1.2. Sistema retorna a organização anterior à modificação |


# UC - 16 Sugerir investimentos

| Identificação                                      | UC - 16                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Sugerir investimentos|
|**Atores** <br>| Cliente e acessor|
|**Pré-condição** <br>| Cliente deve estar registrado e ter um perfil de investimento|
|**Pós-condição** <br>| Cliente recebe sugestões de investimento|                                                   
| **Fluxo Principal** |1. Cliente acessa a seção de sugestão de investimento<br>2. Cliente escolhe receber ajuda de um acessor da plataforma<br>3. Sistema exibe um chat para o cliente entrar em contato com o acessor<br>4. Acessor responde as dúvidas do cliente e o auxilia de acordo com o seu perfil de investidor |
| **Fluxo Alternativo**<br> |2a1.1. Cliente opta por receber sugestão rápida de investimento do sistema<br>2a1.2. Sistema exibe os melhores investimentos para o cliente de acordo com o seu perfil de investidor<br>3a1.1. Cliente opta por escolher outro acessor<br>3a1.2. Sistema exibe lista e informações dos acessores disponíveis<br>3a1.3. Cliente escolhe o acessor de sua preferência<br>3a1.4. Sistema exibe um chat para o cliente entrar em contato com o acessor |
| **Fluxo de Exceção**<br> |Não há |