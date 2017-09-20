# Índice

- [UC01 - Realizar Cadastro](#uc01---realizar-cadastro)
- [UC02 - Fazer Login](#uc02---fazer-login)
- [UC03 - Conversar Através de Mensagens](#uc03---conversar-através-de-mensagens)
- [UC04 - Realizar Buscas de Conteúdos e Blogs](#uc04---realizar-buscas-de-conteúdos-e-blogs)
- [UC05 - Curtir Posts](#uc05---curtir-posts)
- [UC06 - Navegar pelo Feed de Conteúdo](#uc06---navegar-pelo-feed-de-conteúdo)
- [UC07 - Acessar o Perfil](#uc07---acessar-o-perfil)
- [UC08 - Realizar uma Publicação](#uc08---realizar-uma-publicação)
- [UC09 - Reblogar Conteúdo](#uc09---reblogar-conteúdo)
- [UC10 - Explorar Conteúdo](#uc10---explorar-conteúdo)
- [UC11 - Seguir um Usuário ou Blog](#uc11---seguir-um-usuário-ou-blog)

*** 

# Especificações dos Casos de Uso

## UC01 - Realizar Cadastro
#### Descrição
Criar uma conta de acesso à plataforma.

#### Atores
Qualquer usuário predisposto a fazer parte da comunidade do Tumblr

#### Pré-Condições
O usuário deve possuir um endereço de email válido e acesso à internet

#### Fluxo Básico
* O visitante acessa o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) do Tumblr.
* O visitante [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em realizar cadastro
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche os dados nos respectivos campos de texto
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) lê e aceita os termos de uso.
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica em criar conta.
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) confirma que não é um robô com o [reCAPTCHA](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#24-captcha)

#### Fluxo Alternativo
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) informa um [E-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) inválido
  * O sistema retorna uma mensagem de erro
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não aceita os termos de uso
  * O sistema envia uma mensagem sobre a obrigatoridade de aceitar a caixa de confirmação
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não preenche algum campo
  * O sistema impede o cadastro enquanto o campo não for preenchido

#### Fluxo de Exceção
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não pessou pelo teste de diferenciação entre robôs e humanos do [reCAPTCHA](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#24-captcha)

#### Pós-Condição
O usuário criou ou não um cadastro próprio para acessar o site com suas informações pessoais.

---
## UC02 - Fazer Login
#### Descrição
Permitir que o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) acesse o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) e suas demais [funcionalidades]().

#### Atores
[Usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).
[Blogueiros](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).
[Fotógrafos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

#### Pré-Condições
O ator possuir um cadastro válido - [Realizar Cadastro](#uc01---realizar-cadastro).

#### Fluxo Básico
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche seus dados
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) faz o teste de verificação [reCAPTCHA](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#24-captcha) 

#### Fluxo Alternativo
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) errou seu email ou sua senha
  * O sistema retorna uma mensagem com a informação de que algum campo foi preenchido erroneamente.

#### Fluxo de Exceção
Caso não tenha [cadastro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), será redirecionado para a tela de [registro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado).

#### Pós-Condição
O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) agora possui acesso livre ao site e suas funcionalidades

---
## UC03 - Conversar Através de Mensagens
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC04 - Realizar Buscas de Conteúdos e Blogs
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC05 - Curtir Posts
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC06 - Navegar pelo Feed de Conteúdo
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC07 - Acessar o Perfil
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC08 - Realizar uma Publicação
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC09 - Compartilhar de Conteúdo
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC10 - Explorar Conteúdo
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---
## UC11 - Seguir um Usuário ou Blog
#### Descrição
#### Atores
#### Pré-Condições
#### Fluxo Básico
#### Fluxo Alternativo
#### Fluxo de Exceção
#### Pós-Condição
---