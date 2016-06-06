# Passo-a-passo para usar o aplicativo de caronas:

## 1.0 Página Inicial

![](http://i.imgur.com/pLLb8Nh.jpg)

Ao iniciar, o aplicativo abrirá uma página inicial com quatro opções: "Login", "Cadastrar-se", "Sobre", "Contato".

### 1.1 Abrindo a página "Login".

![](http://i.imgur.com/9sN5As8.jpg)

1.1.1 Abre uma página requisitando um nome de usuário e a senha. Ao preencher os campos, o programa verifica no servidor de armazenamento (firebase) se as informações estão corretas.
    Caso um dos dois esteja errado, uma mensagem de erro informa isto ao usuário. 
    Caso as informações estejam corretas, o usuário segue para a Página Principal (2.0). 
    Um Botão "Voltar" no canto inferior esquerdo da Página permite que o usuário principal volte para a Página Inicial (1.0). 

### 1.2 Abrindo a página "Cadastrar-se".

![](http://i.imgur.com/R2b11sj.jpg)

1.2.1 Abre uma página com 6 campos para preenchimento de informações pessoais. Ao finalizar o preenchimento e verificar as informações, basta clicar "Confirmar".
    Caso algum dos campos seja deixado em branco uma mensagem de erro aparece e deve-se preencher o campo para prosseguir. O mesmo ocorre caso o campo "Senha" difira do campo "Confirma Senha".
    Caso tudo esteja correto, o cadastro é registrado no nosso banco de dados (FireBase) e o usuário volta para a Página Inicial (1.0). 
     Um Botão "Voltar" no canto inferior esquerdo da Página permite que o usuário principal volte para a Página Inicial (1.0). 


### 1.3 Abrindo a página "Sobre".

![](http://i.imgur.com/HTvRnkQ.jpg)

1.3.1 Abre uma página com uma breve descrição do projeto e uma apresentação de seus criadores. Um Botão "Voltar" no canto superior esquerdo da Página permite que o usuário principal volte para a Página Inicial (1.0)

### 1.4 Abrindo a página "Contato".

![](http://i.imgur.com/obMJUBc.jpg)

1.4.1 Abre uma página que permite que os usuários reportem qualquer Bug, Crítica, Dúvida ou Sugestão que tenham identificado. Há dois campos: o primeiro pede o e-mail do usuário e o segundo sua mensagem. Basta preencher os dois e clicar em "Enviar" que um e-mail com a mensagem chegará para o Caronas Insper. Um Botão "Voltar" no canto inferior esquerdo da Página permite que o usuário principal volte para a Página Inicial (1.0)





## 2.0 Página Principal

![](http://i.imgur.com/IYeK1DY.jpg)

A página inicial possui seis opções: "Pedir Carona", "Agendar Carona", "Remover Pedido", "Remover Oferta", "Alterar Perfil" e "Log Out".

### 2.1 Abrindo a página "Pedir Carona".

![](http://i.imgur.com/kQG6B48.jpg)

2.1.1 Abre uma página requisitando informações sobre o pedido da carona (Local de Partida, Local de Destino, Dia, Horário e Lugares Necessários). Ao clicar em "Confirmar", o servidor verificará se algum usuário possui uma oferta de carona com informações iguais às inseridas, caso contrário, apenas registra o pedido até que uma oferta apareça e volta para a Página Principal (2.0. 
    Quando ocorrer o 'match' com uma oferta igual, o pedido é apagado do banco de dados e um e-mail com todas as informações será enviado para o usuário que está pedindo e para o usuário que está ofertando a carona.
    Um Botão "Voltar" no canto inferior esquerdo da Página permite que o usuário principal volte para a Página Principal (2.0)

### 2.2 Abrindo a página "Oferecer Carona".

![](http://i.imgur.com/XfUEgSH.jpg)

2.2.1 Abre uma página requisitando informações sobre a oferta de carona (Local de Partida, Local de Destino, Dia, Horário e Lugares Disponíveis). Ao clicar em "Confirmar", o servidor verificará se algum usuário possui um pedido de carona com informações iguais às inseridas, caso contrário, apenas registra a oferta até que um pedido apareça e volta para a Página Principal (2.0). 
    Quando ocorrer o 'match' com um pedido igual, um e-mail com todas as informações será enviado para o usuário que está pedindo e para o usuário que está ofertando a carona e o número de Lugares Necessários será subtraído do número de Lugares Disponíveis. 
    Caso o segundo seja 0, a oferta é apagada do banco de dados. 
    Um Botão "Voltar" no canto inferior esquerdo da Página permite que o usuário principal volte para a Página Principal (2.0)

### 2.3 Botão "Remover Carona Pedida".

2.3.1 Ao clicar no botão, os pedidos feitos pelo usuário serão apagados do banco de dados.
    Caso não haja nenhuma carona pedida no nome daquele usuário, uma mensagem de erro informará isto ao usuário. 
   

### 2.4 Botão "Remover Carona Oferecida".

2.4.1 Ao clicar no botão, as ofertas feitas pelo usuário serão apagadas do banco de dados. 
    Caso não haja nenhuma carona oferecida no nome daquele usuário, uma mensagem de erro informará isto ao usuário.

### 2.5 Abrindo a página "Alterar Perfil".

![](http://i.imgur.com/lvYMFLP.jpg)

2.5.1 Abre uma página semelhante à Cadastrar-se (1.2), porém com os campos preenchidos. O usuário pode alterar todas suas informações, exceto o nome de usuário, visto que esse é utilizado como chave para a oferta e o pedido de caronas e sua alteração implicaria em problemas logísticos. 
    Ao clicar em "Confirmar", o programa verifica se todas os campos estão preenchidos e se não há diferença de entrada nos campos "Senha" e "Confirma Senha", caso não haja erros, as alterações são registradas no banco de dados e o usuário volta para a Página Principal (2.0), caso haja, uma mensagem de erro é mostrada. 
    Um Botão "Voltar" no canto inferior esquerdo da Página permite que o usuário principal volte para a Página Principal (2.0)

### 2.6 Botão "Log Out".

2.6.1 Executa o Log Out da conta do usuário, levando o de volta para a Página Inicial (1.0)  