**Funcionais:**

RF01 - Sistema deve mostrar uma tela inicial de login com a opção de cadastro;

RF02 - Sistema deve exibir formulário de cadastro tanto de cliente (Nome, CPF, telefone, endereço, email e senha) e do prestador de serviço (Nome, CPF, telefone, email, endereço e senha);

RF03 - Sistema deve que mostrar os serviços disponíveis (motor dog (banho e/ou tosa) e passeador) no aplicativo (cliente);

RF04 - Sistema deve mostrar um formulário para cadastrar as informações do cachorro (Nome, cor, idade, raça, tamanho e informações adicionais) (cliente);
RF05 - Sistema deve exibir os prestadores disponíveis na região (cliente);

RF06 - Sistema deve exibir as informações do cliente e do cachorro para o prestador disponível na região (prestador de serviço);
RF07 - Sistema deve dar opção de escolha de aceitação de serviço (prestador);

RF08 - Sistema deve apresentar uma tela de chat de conversação entre cliente e prestador de serviço;

RF09 - Sistema deve permitir que o usuário cancele o serviço previamente;

RF10 - Sistema deve notificar o prestador de serviço sobre o cancelamento feito pelo cliente;

RF11 - Sistema deve gerar número de identificação de pedido;

RF12 - Sistema deve exibir a opção de check in para cliente e prestador de serviço;

RF13 - Sistema deve mostrar as opções de pagamento para o serviço, dentre elas são: cartão de crédito, cartão de débito e PIX;

RF14 - Sistma deve mostrar, caso a opção seja cartão de crédito, o formulário com: número do cartão, nome do titular, validade, código de segurança, CPF;

RF15 - Sistma deve mostrar, caso a opção seja cartão de débito, o formulário com: número do cartão, nome do titular, validade, código de segurança, CPF;

RF16 - Sistema deve mostrar, caso a opção seja PIX, a tela com o QRcode e o código do serviço de Copia e Cola;

RF17 - Sistema deve verificar o pagamento do cliente;

RF18 - Sistema deve exibir a tela de pagamento efetuado caso o pagamento tenha sido confirmado e pagamento não efetuado caso o pagamento não confirmado;

RF19 - Sistema deve gerar nota fiscal;

RF20 - Sistema deve mostrar uma tela de serviço finalizado;

RF21 - Sistema deve liberar o pagamento do prestador de serviço ao final do serviço efetuado;

RF22 - Sistema deve mostrar a tela de pagamento recebido para o prestador e notifica-lo;

RF23 - Sistema deve mostrar uma tela para o cliente em que dá a opção de avaliação do aplicativo e do prestador de serviço;

RF24 - Sistema deve mostrar uma tela para o prestador de serviço em que dá a opção de avaliação do aplicativo e do cliente;

RF25 - Sistema deve mostrar uma tela, se o cliente desejar avaliar o prestador de serviço, uma tela com o formulário com as perguntas que devem ser respondidas escolhendo uma opção entre 5 círculos que representaria uma nota de 0 a 5 para avaliar pontualidade, satisfação com o serviço, classificação do atendimento, classificação do cuidado com o pet, classificação de higiene das instalações e um espaço para escrever, opcionalmente, alguma crítica ao prestador;

RF26 - Sistema deve mostrar uma tela, se o prestador de serviço desejar avaliar o cliente, uma tela com o formulário com as perguntas que devem ser respondidas escolhendo uma opção entre 5 círculos que representaria uma nota de 0 a 5 para avaliar pontualidade, classificação do respeito do cliente ao estabelecimento do prestador, classificação da atitude dos cliente ao serviços, classificação da facilidade de comunicação com o cliente, classificação do nível de cooperação do cliente ao serviço e uma área opcional para que possa escrever qualquer crítica ao cliente;

RF27 - Sistema deve notificar que a avaliação foi enviada com sucesso em ambas as avaliações;

RF28 - Sistema deve disponibilizar a opção de reportar um serviço mal feito;

RF29 - Sistema deve verifica o estado do serviço, que deve estar finalizado;

RF30 - Sistema deve pedir justificativa do reporte do cliente podendo incluir texto e imagens;

RF31 - Sistema deve notificar o cliente de que o reporte foi enviado para a equipe responsável por analisar reportes;

RF32 - Sistema deve notificar o cliente que o analista avaliou que o serviço não foi defeituoso;

RF33 - Sistema deve notificar o prestador de serviço, caso o analista tenha avaliado o serviço como mal feito, sobre o ticket aberto;

RF34 - Sistema deve pedir uma justificativa ao prestador de serviço, mostrando número do serviço, data, horário e endereço do serviço realizado, que pode conter texto e imagens;

RF35 - Sistema deve notificar o cliente se depois de análise do caso junto com as justificativas dadas pelo prestador de serviço o feedback quanto ao veredito do caso, podendo ser positivo ou negativo;

RF36 - Sistema deve disponibilizar a opção de reembolso ou de crédito no app;

RF37 - Sistema deve atualizar a avaliação do cliente depois de toda avaliação de prestador de serviço;

RF38 - Sistema deve atualizar a avaliação do prestador de serviço depois de toda avaliação do cliente;

`<br>`

**Não funcionais (4 de qualidade de software; 3 de restrições técnicas):**

RNF01 - Sistema deve guardar as especificações de cada um dos clientes;

RNF02 - Sistema tem que mostrar se há prestadores disponíveis naquela área;

RNF03 - Sistema tem que guardar as informações de login dos prestadores e dos clientes em um banco de dados;

RNF04 - Sistema deve seguir LGPD (Lei Geral de Proteção de Dados);

RNF05 - Sistema tem que ser seguro por meio de capchas no login e criptografias dos dados do cliente;

RNF06 - Sistema deve estar disponível o dia inteiro durante toda a semana;

RNF07 - Sistema deve, para atualizar a avaliação do cliente, fazer a média de todas avaliações feitas pelos prestadores de serviço;

RNF08 - Sistema deve, para atualizar a avaliação do prestador de serviço, fazer a média de todas as avaliação feitas pelos clientes;

RNF09 - Sistema deve dar opção de autenticação por biometria;

RNF10 - Sistema deve usar a cloud da AWS para desenvolvimento da solução;

RNF11 - Sistema deve usar o banco de dados Oracle;
