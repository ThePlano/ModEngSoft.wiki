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