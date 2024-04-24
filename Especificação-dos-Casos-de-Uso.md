
| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-01: Realizar cadastro |
| **Função** | Cadastrar as pessoas no sistema |
| **Atores** | Cliente e prestador de serviço |
| **Pré-condição** | |
| **Pós-condição** | Guardar as informações da pessoa no sistema |
| **Fluxo principal** | 1. A pessoa seleciona a opção de cadastrar; <br> 2. O sistema disponibiliza o formulário de cadastro; <br> 3. A pessoa preenche as informações do formulário (Nome, CPF, telefone, email, endereço e senha); <br> 4. O sistema faz a validação das informações do formulário; <br> 5. O sistema armazena as informações do formulário; <br> 6. O sistema confirma o cadastro;|
| **Fluxo alternativo** | |
| **Fluxo de exceção** | 4e1.1. Sistema notifica que os campos do formulário estão vazios; <br> 4e1.2. Sistema retorna para o passo 2 do fluxo principal; <br> <br> 4e2.1. Sistema notifica que tem um ou mais campos inválidos; <br> 4e2.2. Sistema retorna para o passo 2 do fluxo principal;|


<br>


| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-02: Realizar login |
| **Função** | Logar as pessoas no sistema |
| **Atores** | Cliente e prestador de serviço |
| **Pré-condição** | Estar cadastrado no sistema |
| **Pós-condição** | Liberar o acesso aos serviços do aplicativo |
| **Fluxo principal** | 1. A pessoa informa as informações de login (email e senha);<br>2. Sistema valida as informações;<br>3. Sistema confirma login;|
| **Fluxo alternativo** | 1a1.1. Caso a pessoa não tenha cadastro, selecionar a opção de cadastro.<br>1a1.2. Extensão para o caso de uso UC-01; |
| **Fluxo de exceção** | 2e1.1. Sistema notifica que um ou mais campos estão inválidos;<br>2e1.2. Sistema volta para o passo 1 do fluxo principal; |

<br>

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-03: Solicitar serviço |
| **Função** | Fazer a solicitação de um serviço |
| **Atores** | Cliente e Prestador de serviço |
| **Pré-condição** | Estar cadastrado no sistema |
| **Pós-condição** | Realização do serviço |
| **Fluxo principal** | 1. A pessoa, cliente ou prestador seleciona um dos serviços disponiveis no sistema (PetMovel ou Passeio);<br>2. O sistema disponibiliza o formulário de especificações do cachorro (Nome, Cor, Idade, Raça, Tamanho e informações adicionais);<br>3. A pessoa preenche o formulário de especificações do cachorro;<br>4. O sistema valida as informações do formulário;<br>5. O sistema inicia a busca por um prestador de serviço;<br>6. O sistema notifica para o prestador a solitação de serviço;<br>7. Prestador de serviço aceita a solicitação;<br>8. O sistema confirma a solicitação do serviço a pessoa;|
| **Fluxo alternativo** | 6e1.1. O prestador de serviço não aceita a solicitação de serviço;<br>6e1.2. O sistema retorna ao passo 5 do fluxo principal; |
| **Fluxo de exceção** | 4e1.1. O sistema verifica que há campos do formulário não estão preenchidos;<br>4e1.2. Sistema retorna para o passo 2 do fluxo principal; |

<br>

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-04: Cancelar serviço |
| **Função** | Cancelar previamente o serviço solicitado |
| **Atores** | Cliente e prestador de serviço |
| **Pré-condição** | Ter solicitado um serviço |
| **Pós-condição** | Cancelamento do serviço |
| **Fluxo principal** | 1. A pessoa seleciona a opção de solicitar o cancelamento do atendimento;<br>2. Sistema disponibiliza o formulário de cancelamento;<br>3. A pessoa solicita o cancelamento;<br>4. Sistema confirma o cancelamento do serviço e notifica os atores envolvidos;|
| **Fluxo alternativo** | 2a1.1. Pessoa completa o formulário opcional de justificativa de cancelamento; |
| **Fluxo de exceção** |  |

<br>

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-05: Pagar serviço |
| **Função** | Fazer pagamento de um serviço |
| **Atores** | Cliente, prestador de serviço e banco |
| **Pré-condição** | Serviço em andamento |
| **Pós-condição** | Serviço finalizado (pagamento feito e recebido) |
| **Fluxo principal** | 1. Sistema libera opção que o prestador chegou na residência do cliente;<br>2. Prestador marca que chegou na residência;<br>3. Sistema libera opção de pagamento (cartão de crédito, débito ou pix);<br>4. Cliente escolhe opção de pagamento de preferência;<br>5. Cliente preenche as informações e realiza o pagamento;<br>6. Sistema guarda as informações e manda para o banco verificar o pagamento;<br>7. Banco verifica o pagamento e confirma para o sistema;<br>8. Sistema confirma o pagamento e gera nota fiscal para o cliente;<br>9. Sistema aguarda serviço ser finalizado;<br>10. Sistema libera pagamento para o prestador após término do serviço;<br>11. Prestador de serviço recebe o pagamento;<br>12. Sistema libera opção de avaliação para ambos. |
| **Fluxo alternativo** | 4a1.1. Cliente escolhe a opção de cartão de crédito;<br>4a1.2. Sistema disponibiliza formulário (número do cartão, nome do titular, validade, código de segurança e CPF);<br>4a1.3. Sistema retorna para o passo 5 do fluxo principal;<br><br>4a.2.1. Cliente escolhe a opção de cartão de débito;<br>4a2.2. Sistema disponibiliza formulário (número do cartão, nome do titular, validade, código de segurança e CPF);<br>4a2.3. Sistema retorna para o passo 5 do fluxo principal;<br><br>4a3.1. Cliente escolhe a opção de PIX;<br>4a3.2. Sistema libera código QR code, código copia e cola e área para cliente preencher CPF;<br>4a3.3. Cliente realiza o pagamento do PIX no seu banco;<br>4a3.4. Sistema retorna para o passo 6 do fluxo principal; |
| **Fluxo de exceção** | 7e1.1. Pagamento não é efetuado;<br>7e1.2. Sistema exibe tela de pagamento não efetuado para o cliente;<br>7e1.3. Sistema retorna para o passo 4 do fluxo principal; |

<br>

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-06: Avaliar Serviço |
| **Função** | Avaliar o serviço prestado |
| **Atores** | Cliente e prestador de serviço |
| **Pré-condição** | Serviço deve estar finalizado |
| **Pós-condição** | A nota da pessoa é atualizada de acordo com a avaliação |
| **Fluxo principal** | 1. A pessoa seleciona a opção de avaliar;<br>2. O sistema envia o formulário de avaliação;<br>3. A pessoa avalia conforme sua experiencia dando notas de 1 a 5;<br>4. A pessoa seleciona a opção de finalizar a avaliação;<br>5. Sistema valida as informações do formulário;<br>6. Sistema notifica a pessoa de que sua avaliação foi enviada;<br>7. Sistema atualiza a nota da pessoa de acordo com a avaliação; |
| **Fluxo alternativo** | 1a1.1. A pessoa seleciona a opção de avaliar o aplicativo com uma nota entre 1 e 5;<br>1a1.2. O sistema retorna ao passo 1 do fluxo principal;<br><br>3a1.1. A pessoa preenche o comentário no campo indicado;<br>3a1.2. O sistema retorna ao passo 4 do fluxo principal; |
| **Fluxo de exceção** | 5e1.1. O sistema notifica a pessoa de que um dos campos não foram avaliados;<br>5e1.2. O sistema retorna ao passo 2 do fluxo principal; |

<br>


| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-07: Reportar serviço |
| **Função** | Reportar um serviço que foi considerado mal feito pelo cliente. |
| **Atores** | Cliente, prestador de serviço e funcionário |
| **Pré-condição** | Ter um serviço finalizado. |
| **Pós-condição** |  |
| **Fluxo principal** | 1. Cliente seleciona a opção de reportar serviço;<br>2. Sistema disponibiliza o formulário de reportar serviço;<br>3. Cliente preenche as informações;<br>4. Cliente realiza a solicitação;<br>5. Sistema notifica que a solicitação foi enviada para análise;<br>6. Sistema envia o formulário para um funcionário para análise;<br>7. Funcionário realiza a análise do pedido;<br>8. Funcionário envia para o sistema o pedido para enviar o formulário de justificativa para o prestador de serviço;<br>9. Sistema envia o formulário de justificativa para o prestador de serviço;<br>10. Prestador de serviço preenche o formulário;<br>11. Sistema notifica que o formulário foi enviado com sucesso;<br>12. Sistema envia o formulário para o funcionário;<br>13. Funcionário realiza a análise do formulário do prestador de serviço;<br>14. Funcionário manda para o sistema o veredito da solicitação;<br>15. Sistema notifica cliente e prestador de serviço sobre o veredito do funcionário;<br>16. Sistema fecha a solicitação; |
| **Fluxo alternativo** | 3a1.1. Cliente completa o formulário com imagem e texto;<br>3a2.1. Cliente completa o formulário com somente texto; |
| **Fluxo de exceção** | 3e1.1. Cliente completa o formulário com somente imagem ou sem nenhuma justificativa;<br>3e1.2. Sistema notifica que é necessário uma justificativa por texto podendo conter imagens para poder ajudar na análise do caso;<br><br>10e1.1. Prestador de serviço envia o formulário com somente imagem ou sem nenhuma justificativa;<br>10e1.2. Sistema notifica que é necessário uma justificativa por texto podendo conter imagens para poder ajudar na análise do caso; |