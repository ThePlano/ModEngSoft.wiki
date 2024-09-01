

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
| **Fluxo Principal** |1. Cliente entra em sua carteira de ações<br>2. Cliente seleciona a ação que deseja vender<br>3. Sistema exibe informações sobre a ação como preço atual e gráfico do histórico de valor<br>4. Cliente insere a quantidade de ações que deseja vender e define o tipo de ordem como market order, stop order, limit order, trailing stop order (FS04)<br>5. Sistema mostra o resumo da ordem de venda como o tipo de ordem, a quantidade que está sendo vendida e o preço (FS05)<br>6. Cliente revisa os dados da venda e confirma digitando a senha de transação (FS06)<br>7. Sistema envia um pedido de venda para B3<br> 8. B3 permite pedido de venda (FS08)<br>9. B3 envia autorização de venda para o sistema<br>10. Sistema emite um e-mail ou SMS para o cliente com os dados da transação |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |4e1.1.1. O usuário não finaliza o preenchimento das caixas de texto de acordo com o requisitado<br>4e1.2. O Sistema informa que os dados não foram completamente preenchidos<br>4e1.3. Retorna ao passo 2 do Fluxo Principal<br>5e1.1. O Cliente preenche dados incorretos (e-mail inexistente e/ou senha muito fraca)<br>5e1.2. O Sistema informa que os dados do cliente não condizem com o requerido<br>5e1.3. O Cliente corrige os dados<br>5e1.4. Retorna ao passo 4 do Fluxo Principal  |


