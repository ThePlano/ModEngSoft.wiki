# UC - 01 Realizar Cadastro 

| Identificação                                      | UC - 01 Realizar cadastro                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Realizar cadastro na plataforma|
|**Atores** <br>| Usuário|
|**Pré-condição** <br>| Não há|
|**Pós-condição** <br>| Armazenamento dos dados dos usuários, concedendo acesso a plataforma|                                                   |
| **Fluxo Principal** |1. O Usuário, adentra a seção de cadastramento<br>2. O sistema irá requisitar os dados do usuário (E-mail, nome, senha, CPF)<br>3. Tempo de espera para aprovar a documentação apresentada (Foto segurando RG)<br>4. Após aprovação, o sistema valida e armazena os dados do usuário<br>5. O Sistema envia uma solicitação de verificação no e-mail do usuário<br>6. O usuário verifica a solicitação no e-mail<br>7. O Sistema recebe a resposta da verificação e confirma o cadastramento do usuário |
| **Fluxo Alternativo**<br> |2a1.1. Usuário informa dados a partir da conta do Google<br>2a1.2 Retorna ao passo 2 do Fluxo Principal.<br>7a1.1 Permite a modificação de algum dado apresentado anteriormente no cadastro (Email, senha)<br>7a1.2 Retorna ao passo 7 do Fluxo Principal |
| **Fluxo de Exceção**<br> |2e1.1. O usuário digita um CPF inválido<br>2e1.2. O Sistema informa que o CPF não existe<br>2e1.3. O usuário corrige o CPF<br>2e1.4. Retorna ao passo 2 do Fluxo Principal<br>2e2.1. O usuário não finaliza o preenchimento das caixas de texto de acordo com o requisitado<br>2e2.2. O Sistema informa que os dados não foram completamente preenchidos<br>2e2.3. Retorna ao passo 2 do Fluxo Principal<br>2e1.1. O usuário preenche dados incorretos (e-mail inexistente e/ou senha muito fraca)<br>2e1.2. O Sistema informa que os dados do cliente não condizem com o requerido<br>2e1.3. O usuário corrige os dados<br>2e1.4. Retorna ao passo 2 do Fluxo Principal |


# UC - 02 Preencher Perfil

| Identificação                                      | UC - 02 Preencher Perfil                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Preencher perfil|
|**Atores** <br>| Usuário|
|**Pré-condição** <br>| Possuir um cadastro|
|**Pós-condição** <br>| O usuário terá um perfil característico na plataforma.|                                                   |
| **Fluxo Principal**<br> |1. O sistema envia uma lista de perguntas a serem preenchidas<br>2. O sistema dita as opções de preenchimento<br>3. O usuário informa seu tipo de perfil (Investidor mais conservador, investidor de risco)<br>4. Usuário informa dados mais específicos (Patrimônio, bens ou imóveis)<br>5. O sistema verifica as credenciais apresentadas, valida e armazena os dados do usuário |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |2e1.1. O Usuário preenche as informações de uma maneira inadequada<br>2e1.2. O Sistema informa que alguma das informações requeridas está ou estão erradas<br>2e1.3. O usuário corrige as informações apresentadas<br>2e1.4. Retorna ao passo 2 do Fluxo Principal<br>4e1.1. O usuário apresenta valores incoerentes ou ilógicos (Digitar caracteres indevidos: @, $; valores surreais)<br>4e1.2. O sistema indica que uma ou mais informações fornecidas estão incorretas<br>4e1.3. O usuário ajusta as informações fornecidas<br>4e1.4. Retorna ao passo 4 do Fluxo Principal|

# UC - 03 Logar

| Identificação                                      | UC - 03 Logar                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Logar na plataforma|
|**Atores** <br>| Usuário e Área de Suporte|
|**Pré-condição** <br>| Possuir um cadastro|
|**Pós-condição** <br>| O usuário tem acesso a plataforma e aos seus dados pessoais|                                                   |
| **Fluxo Principal**<br> |1. O usuário acessa a página de login da plataforma<br>2. O sistema informa as opções de acesso<br>3. O usuário informa seus dados (E-mail e senha)<br>4. O sistema verifica as credenciais apresentadas e concede acesso ao cliente |
| **Fluxo Alternativo**<br> |3a1.1. O usuário acessa a área de cadastro<br>3a1.2. Extensão para o caso de uso UC-01 Realizar Cadastro<br>3a1.3. Retorna ao passo 3 do Fluxo Principal<br>3a2.1. O usuário acessa com a conta do Google<br>3a2.2. Retorna ao passo 4 do Fluxo Principal<br>3a3.1. Alterar senha de usuário pelo e-mail, após identificação ou pela área de suporte (Telefone: “0800”)<br>3a3.2. Retorna ao passo 3 do Fluxo Principal |
| **Fluxo de Exceção**<br> |3e1.1. Usuário efetua várias tentativas de acesso, porém sem êxito (Senha ou e-mail incorreto)<br>3e1.2. Sistema informa erro de tentativas e bloqueia usuário por 24h<br>3e1.3. Retorna ao passo 2 do Fluxo Principal<br>4e1.1. O Sistema informa que as credenciais estão erradas<br>4e1.2. O usuário corrige os dados das credenciais<br>4e1.3. Retorna ao passo 4 do Fluxo Principal<br>4e2.1. O usuário continua informando as credenciais erradas<br>4e2.2. O Sistema apresenta uma etapa de verificação humana ao cliente |

# UC - 4 Adicionar OC

| Identificação                                      | UC - 4                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Adicionar OC|
|**Atores** <br>| Cliente, B3 e banco|
|**Pré-condição** <br>| Ter dinheiro na carteira|
|**Pós-condição** <br>| OC adicionada|                                                   |
| **Fluxo Principal** |1. Usuário deve entrar na seção de investimentos<br>2. Usuário deve escolher um ativo de seu interesse de compra<br>3. Usuário deve escolher a quantidade do ativo<br>4. Sistema vai requirir a senha do usuário<br>5. Cliente terá que efetuar o pagamento de acordo com o seu banco, podendo ser por: cartão de crédito/debito, pix ou boleto<br>6. Sistema informa que o pagamento foi realizado e a senha e procede com a compra |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |4e1.1. Sistema informa que a senha está incorreta e solicita novamente<br> 6e1.1. Sistema informa que o pagamento não foi realizado e reinicia o processo de ordem de compra |

# UC - 5 Modificar OC

| Identificação                                      | UC - 5                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Modificar OC|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Ter OC na carteira|
|**Pós-condição** <br>| Disponibilidade para modificar OC|                                                   |
| **Fluxo Principal** |1. Usuário deve entrar na seção de investimentos e selecionar a seção de OVs e OCs<br>2. Usuário deve confirmar qual OC deseja modificar<br>3. Usuário deve selecionar e modificar a OC de acordo com sua necessidade<br>4. Sistema confirma e aprova as modificações |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |4e1.1. Sistema apresenta um erro ao modificar a OC<br> 4e1.2. sistema solicita que o usuário refaça o processo de modificação |


# UC - 6 Remover OV

| Identificação                                      | UC - 6                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Remover OV|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Ter uma OV ativa|
|**Pós-condição** <br>| OV removida|                                                   |
| **Fluxo Principal** |1. Usuário deve entrar na seção de investimentos<br>2. Usuário deve entrar na seção de investimentos e selecionar a seção de OVs e OCs<br>3. Usuário deve escolher a OV que deseja remover<br>4. Sistema vai requirir a senha do usuário<br>5. Sistema informa que a senha está correta e confirma a remoção |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |5e1.1. sistema informa que a senha está incorreta e solicita novamente |

# UC - 7 Visualizar status

| Identificação                                      | UC - 7                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| visualizar status|
|**Atores** <br>| Cliente e B3|
|**Pré-condição** <br>| Ter OC/OV na carteira|
|**Pós-condição** <br>| Visualizar status de suas OC/OV|                                                   |
| **Fluxo Principal** |1. Usuário deve entrar na seção de investimentos e selecionar a seção de OVs e OCs<br>2. Usuário deve confirmar qual OC/OV deseja visualizar o status<br>3. Usuário consegue visualizar todas informações de sua OC/OV escolhida |
| **Fluxo Alternativo**<br> |Não há |
| **Fluxo de Exceção**<br> |Não há |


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