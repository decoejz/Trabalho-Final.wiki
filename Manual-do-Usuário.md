# Passo-a-passo para usar o aplicativo de caronas:

## 1.0 Página Inicial

Ao iniciar, o aplicativo abrirá uma página inicial com quatro opções: "Login", "Cadastrar-se", "Sobre", "Contato".

#### 1.1 Abrindo a página "Sobre".

1.1.1 Abrirá uma página com as informações do projeto e sobre seus criadores.

#### 1.2 Abrindo a página "Contato".

1.2.1 Abrirá uma página com um breve texto e dois campos de preenchimento. O primeiro pede o e-mail do usuário e o segundo sua mensagem. Basta preencher os dois e clicar em "Enviar" que um e-mail com a mensagem chegará para o Caronas Insper.

#### 1.3 Abrindo a página "Cadastrar-se".

1.3.1 Abrirá uma página com as informações de cadastro, basta preencher o que se pede com informações verdadeiras. Ao final, basta clicar "Confirmar" para que o cadastro seja registrado no nosso banco de dados (FireBase).


### 1.4 Abrindo a página "Login".

1.4.1 Abrirá uma página requisitando um nome de usuário e a senha. Ao preencher os campos corretamente, o programa verificará no servidor de armazenamento (firebase) se as informações estão corretas, levando o usuário para a página principal.

## 2.0 Página Principal

A página inicial possui seis opções: "Pedir Carona", "Agendar Carona", "Remover Pedido", "Remover Oferta", "Alterar Perfil" e "Log Out".

### 2.1 Abrindo a página "Pedir Carona".

2.1.1 Abrirá uma página requisitando informações sobre o pedido da carona (Dia, Horário, Partida, Destino e Lugares Necessários). Ao clicar em "Confirmar", o servidor verificará se algum usuário possui uma oferta de carona com informações iguais às inseridas, caso contrário, apenas registrará o pedido até que uma oferta apareça.

### 2.2 Abrindo a página "Agendar Carona".

2.2.1 Abrirá uma página requisitando informações sobre o agendamento da carona (Dia, Horário, Partida, Destino e Lugares Disponíveis). Ao clicar em "Confirmar", o servidor verificará se algum usuário possui um pedido de carona com informações iguais às inseridas, caso contrário, apenas registrará a oferta até que um pedido apareça.

### 2.3 Botão "Remover Pedido".

2.3.1 Ao clicar no botão, os pedidos feitos pelo usuário serão apagados.

### 2.4 Botão "Remover Oferta".

2.4.1 Ao clicar no botão, as ofertas feitas pelo usuário serão apagadas.

### 2.5 Abrindo a página "Alterar Perfil".

2.5.1 Abrirá uma página com as informações de cadastro do usuário, sendo possível alterá-las (exceto o nome de usuário). Ao clicar em "Confirmar", o servidor registrará as alterações.

### 2.6 Botão "Log Out".

2.6.1 Redireciona o usuário para a página inicial, sendo necessário fazer o login novamente.