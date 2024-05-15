![diagrama de classes drawio (1)](https://github.com/wholocked1/projeto_eng_software_041/assets/127544304/d79b917f-8dc5-438a-8491-16a8952532b2)

| Classe | Descrição |
| ----- | ----- |
| Cliente | - A classe Cliente é responsável por armazenar as informações: Nome, Telefone e CPF; <br> - O Cliente tem(têm) cachorro(s); <br> - O Cliente tem uma conta; <br> - O Cliente solicita serviço(s); <br> - O Cliente pode cancelar serviço(s); <br> - O Cliente paga serviço(s) solicitado(s); <br> - O Cliente avalia o(s) serviço(s); <br> - O Cliente pode reportar serviço(s); <br> - O Cliente tem uma residência; |
| Prestador de serviço | - A classe Prestador de serviço é responsável por armazenar: Nome, Telefone e CPF; <br> - O Prestador de serviço realiza serviço(s); <br> - O Prestador de serviço recebe pagamento(s); <br> - O Prestador de serviço possui uma conta; <br> - O Prestador de serviço avalia o cliente; <br> - O Prestador de serviço justifica o reporte; |
| Conta | - A classe Conta é responsável por armazenar as informações: Email e Senha; <br> - A Conta possui cliente(s);<br> - A Conta possui prestador(es) de serviço; |
| Serviço | - A classe Serviço é responsável por armazenar as informações: Número de serviço, Data, Horário, Endereço e Tipo de serviço; <br> - O Serviço é solicitado pelo cliente; <br> - O Serviço é realizado pelo prestador de serviço; <br> |
| Cachorro | - A classe Cachorro é responsável por armazenar as informações: Nome, Raça, Idade, Tamanho, Informações adicionais e Cor; <br> - O Cachorro tem um cliente; |
| Cancelamento | - A classe Cancelamento é responsável por armazenar a informação: Número de serviço; <br> - O Cancelamento pode ser cancelado pelo cliente; |
| Endereço | - A classe Endereço é responsável por armazenar as informações: Rua, Número, Bairro, Cidade, Estado e Complemento; <br> - O Endereço é residência de um cliente; |
| Pagamento | - A classe Pagamento é responsável por armazenar as informações: Forma de pagamento e Valor; <br> - O Pagamento é realizado pelo cliente; <br> - O Pagamento é recebido pelo Prestador de serviço; |
| Avaliação | - A classe Avaliação é responsável por armazenar as informações: Nota e Comentário; <br> - A Avaliação é realizada pelo cliente; <br> - A Avaliação é realizada pelo prestador de serviço; |
| Reporte | - A classe Reporte é responsável por armazenar as informações: Comentário e Anexo; <br> - O Reporte é realizado pelo cliente; <br> - O Reporte é justificado pelo prestador de serviço; <br> - O Reporte é analisado pelo funcionário;|
| Funcionário | - A classe Funcionário é responsável por armazenar as informações: Número de pedido e justificativa; <br> - O Funcionário analisa o reporte; |
