# Histórico de Versionamento
|Data|Versão|
|----|------|
|  18-09  |  [Versão 1](#versão-1)  |
|  27-09  |  [Versão 2](#versão-2)  |

# Índice
[Versão 1](#versão-1)

>[UC01 - Realizar Cadastro](#uc01---realizar-cadastro)

>[UC02 - Fazer Login](#uc02---fazer-login)

>[UC03 - Conversar Através de Mensagens](#uc03---conversar-através-de-mensagens)

>[UC04 - Realizar Buscas de Conteúdos e Blogs](#uc04---realizar-buscas-de-conteúdos-e-blogs)

>[UC05 - Curtir Posts](#uc05---curtir-posts)

>[UC06 - Navegar pelo Feed de Conteúdo](#uc06---navegar-pelo-feed-de-conteúdo)

>[UC07 - Acessar o Perfil](#uc07---acessar-o-perfil)

>[UC08 - Realizar uma Publicação](#uc08---realizar-uma-publicação)

>[UC09 - Reblogar Conteúdo](#uc09---reblogar-conteúdo)

>[UC10 - Explorar Conteúdo](#uc10---explorar-conteúdo)

>[UC11 - Seguir um Usuário ou Blog](#uc11---seguir-um-usuário-ou-blog)

[Versão 2](#versão-2)

>[UC12 - Compartilhar Conteúdo - Guilherme Lacerda](#uc12---compartilhar-conteúdo---guilherme-lacerda)

>[UC13 - Esquecer a senha - Arthur Diniz](#uc13---esquecer-a-senha---arthur-diniz)

>[UC14 - Enviar Pergunta ao Blog - Bruna Pinos](#uc14---enviar-pergunta-ao-blog---bruna-pinos)

# Versão 1

## UC01 - Realizar Cadastro  
#### Descrição  
Criar uma conta de acesso à plataforma.  

#### Atores  
Qualquer usuário predisposto a fazer parte da comunidade do Tumblr  

#### Pré-Condições  
O usuário deve possuir um endereço de email válido e acesso à internet  

#### Fluxo Básico  
**FB01** - O [visitante]() acessa o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) do Tumblr.  
**FB02** -  O [visitante]() [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em realizar cadastro  
**FB03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche os dados nos respectivos campos de texto  
**FB04** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) lê e aceita os termos de uso.  
**FB05** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica em criar conta.  
**FB06** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) confirma que não é um robô com o [reCAPTCHA](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#24-captcha)  

#### Fluxo Alternativo  

- Nenhum  

#### Fluxo de Exceção  

**FE01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) informa um [E-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) inválido  
 * O sistema retorna uma mensagem de erro  

**FE02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não aceita os termos de uso  
 * O sistema envia uma mensagem sobre a obrigatoridade de aceitar a caixa de confirmação  

 **FE03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não preenche algum campo  
 * O sistema impede o cadastro enquanto o campo não for preenchido

**FE04** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não pessou pelo teste de diferenciação entre robôs e humanos do [reCAPTCHA](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#24-captcha)  

#### Pós-Condição
O usuário criou ou não um cadastro próprio para acessar o site com suas informações pessoais.

### Regras de Negócio

|   ID | Descrição                                                          | Obrigatoriedade | Passo do Fluxo Associado |
|-----:|--------------------------------------------------------------------|-----------------|--------------------------|
| RN01 | Modelo básico de e-mail sendo: exemplo@dominio.com                 | Sim             | FE01                     |
| RN02 | Senha padronizada com um campo de texto com no mínimo 8 caracteres | Sim             | FE02                     |

##### Data : 18/09   
##### Autor: Arthur Diniz

---
## UC02 - Fazer Login
#### Descrição
Permitir que o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) acesse o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) e suas demais [funcionalidades]().

#### Atores
[Usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).  

#### Pré-Condições
O ator possuir um cadastro válido - [Realizar Cadastro](#uc01---realizar-cadastro).

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche seu email no campo reservado.  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica no botão Next.
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche a senha no campo reservado.  

#### Fluxo Alternativo
Nenhum.

#### Fluxo de Exceção
**FE01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) errou seu email ou sua senha  
  * O sistema retorna uma mensagem com a informação de que algum campo foi preenchido erroneamente.

**FE02** - O usuário não tem [cadastro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr)  

#### Pós-Condição
O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) agora possui acesso livre ao site e suas funcionalidades

### Regras de Negócio

|   ID | Descrição                                                          | Obrigatoriedade | Passo do Fluxo Associado |
|-----:|--------------------------------------------------------------------|-----------------|--------------------------|
| RN01 | Modelo básico de e-mail sendo: exemplo@dominio.com não cadastrado no sistema                | Sim             | FE01                     |
| RN02 | Senha padronizada com um campo de texto com no mínimo 8 caracteres e relacionado com o email, válido, digitado anteriormente| Sim             | FE02                     |

##### Data : 18/09   
##### Autor: Guilherme Augusto

---
## UC03 - Conversar Através de Mensagens
#### Descrição
Troca de mensagens privadas entre dois [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) cadastrados.

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) e [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

#### Pré-Condições
Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) e saber o nome do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) para qual deseja enviar a mensagem

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)  [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em [Chat](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#1-chat) na barra de navegação.  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)  [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em nova mensagem.  
**FB03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escolhe um outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) na qual deseja interagir por meio do [chat](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#1-chat).  
**FB04** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) digita a mensagem.  
**FB05** - O [segundo usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) recebe a [mensagem]().  
**FB06** - O [segundo usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) responde a [mensagem]().  

#### Fluxo Alternativo
Nenhum.  

#### Fluxo de Exceção
**FE01** -  Enviar [mensagens]() com [conteúdo]() vazio.  
**FE02** - Enviar [mensagens]() para blogs inexistentes.  
#### Pós-Condição
Um chat entro os usuários é aberto.  
Os dois podem visualizar a mensagem. 

##### Data : 18/09   
##### Autor: Guilherme Lacerda 

---
## UC04 - Realizar Buscas de Conteúdos e Blogs
#### Descrição
Buscar algum [conteúdo]()/[blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) que seja de interesse do [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).  

#### Atores
- [Usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).
- [Visitante]().  

#### Pré-Condições
Acessar o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) ou [visitante]() acessa o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  
**FB02** -  O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)/[visitante]() [digita]() o que é de seu interesse no [campo de busca](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo).  
**FB03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)/[visitante]() [acessa]() algum tópico da sua [pesquisa]().  

#### Fluxo Alternativo
**FA01** -  O usuário não digita nada e mesmo assim aperta o botão para pesquisar  
  * Ele é redirecionado para a pagina de posts populares  

#### Fluxo de Exceção
Não há exceção.  

#### Pós-Condição
O usuário é redirecionado para a página com o tópico de sua pesquisa.

##### Data : 18/09   
##### Autor: Bruna Pinos  

---
## UC05 - Curtir Posts
#### Descrição
[Curtir](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#7-like) um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) de um outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio). Demonstrar que gostou de certo conteúdo.  

#### Atores
Todos os tipos de [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [logados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
Tem que estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [procura]() um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [navega]() pelo seu [feed de conteúdo]().  
**FB03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) se interessa por um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).  
**FB04** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em curtir um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).  
**FB05** - O [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) está [curtido]() pelo [usuário]().  

#### Fluxo Alternativo
Não há fluxo alternativo.

#### Fluxo de Exceção
Caso não esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) será redirecionado para uma [página]() para [Realizar Cadastro](#1-realizar-cadastro) ou para [Fazer Login](#2-fazer-login).  

#### Pós-Condição
O dono do post recebe uma notificação de curtida. O usuário agora curtiu o post. 

##### Data : 18/09   
##### Autor: Ícaro Oliveira 

---
## UC06 - Navegar pelo Feed de Conteúdo
#### Descrição
Mostrar as [postagens]() dos [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) e/ou [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que você segue.  

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que já estiver [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) deve [Fazer Login](#2-fazer-login) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [acessa]() seu [feed]() de notícias na aba Painel ([Dashboard]()).  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [navega]() pelo seu [feed]() vendo as [postagens]() de outros [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) e/ou [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).  
**FB03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) interage com os [conteúdos exibidos]().  

#### Fluxo Alternativo
Nenhum.  
#### Fluxo de Exceção
Nenhum.  
#### Pós-Condição
O usuário visualiza e interage com os conteudos exibidos conforme rola a página.  

##### Data : 18/09   
##### Autor: Guilherme Lacerda

---
## UC07 - Acessar o Perfil
#### Descrição
- Visualizar as [configurações]() e os [dados]() do próprio [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).  
- Acessar as propriedades do próprio [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).  

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
[Fazer Login](#2-fazer-login) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) e interesse em visualizar o [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile) e seus [dados]().  

#### Fluxo Básico
**FB01** - Os [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clicam](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na barra de navegação na parte superior, na opção [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile).  
**FB02** - O [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile) do [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) é aberto onde pode se alterar as configurações da [conta]() e do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog), visualizar os posts curtidos, usuários seguidos e ajuda.  

#### Fluxo Alternativo
Nenhum.
#### Fluxo de Exceção
Nenhum.
#### Pós-Condição
O usuário está disponivel para editar suas configurações pessoais e de apresentação do perfil.

##### Data : 18/09   
##### Autor: Guilherme Augusto

---
## UC08 - Realizar uma Publicação
#### Descrição
[Publicar]() algum tipo [publicação]() aceita pelo [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Atores
Todos os tipos de [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [logados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
Tem que estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) tem vontade de [postar]() algum tipo de [mídia]().  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escolhe qual tipo de [postagem](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) deseja [publicar]().  
**FB03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escreve/descreve sua [postagem](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).  
**FB04** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em [Publicar]().  

#### Fluxo Alternativo
Nenhum.  

#### Fluxo de Exceção
**FE01** - [Postagens]() só podem ser feitas 250 vezes por dia.  
**FE02** - Torna-se impossível a [postagem](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) com [conteúdo]() vazio.  

#### Pós-Condição
O usuário criou um novo post no seu blog.

##### Data : 18/09   
##### Autor: Arthur Diniz

---
## UC09 - Compartilhar de Conteúdo
#### Descrição
[Reblogar](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#9-reblog) um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) [publicado]() por outro [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) e/ou [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).  

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
Tem que ser um [usuário cadastrado]() e estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) encontra algum [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) de seu interesse, seja acessando o [feed de conteúdo](#6-navegar-pelo-feed-de-conteúdo) ou [realizando buscas de conteúdos e blogs](#4-realizando-buscas-de-conteúdos-e-blogs).  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na opção de [compartilhar](), situada abaixo do [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).  
**FB03** - A [publicação]() vai para o [perfil do usuário]().  

#### Fluxo Alternativo
**FA01** - O usuário rebloga mas deleta a publicação  
  * O dono do post recebe uma notificação mas o conteúdo não aparece no feed do usuário  

#### Fluxo de Exceção
**FE01** - Caso não esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), ou se não é um [usuário cadastrado](), quando tentar [compartilhar]() alguma [publicação]() será redirecionado para a [página]() de [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado)/[login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).  

#### Pós-Condição
A [publicação]() vai para o [perfil do usuário]().

##### Data : 18/09   
##### Autor: Bruna Pinos

---
## UC10 - Explorar Conteúdo
#### Descrição
O [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) sugere [postagens]() e [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) para o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio), imaginando que seja parecido com o gosto do mesmo.  

#### Atores
Todos os tipos de [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [logados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na aba de "Explore" que está situada na [barra de navegação]() do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escolhe alguma das opções que deseja explorar.  
**FB03** - O [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) mostra ao [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [postagens]() e [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) que se pareça com o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).  

#### Fluxo Alternativo
Nenhum.
#### Fluxo de Exceção
Nenhum.
#### Pós-Condição
O usuário interage com as postagens que aparecem pra ele.

##### Data : 18/09   
##### Autor: Guilherme Lacerda

---
## UC11 - Seguir um Usuário ou Blog
#### Descrição
Acompanhar os conteúdos [postados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) pelo [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) ou [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).  

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Fluxo Básico
**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [busca]() ou [encontra]() algum [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) de seu interesse.  
**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) de seguir, exposto na parte superior do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).  
**FB03** - Agora o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) poderá acompanhar todo os [conteúdos]() [postados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) pelo [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) em seu [Feed de Conteúdo](#6-navegar-pelo-feed-de-conteúdo).

#### Fluxo Alternativo
**FA01** - Se o usuário já segue o blog
  - O usuário tem a opção de deixar de seguir o blog.  

#### Fluxo de Exceção
**FE01** - Caso seja um visitante (usuário não cadastrado), e tentar seguir um [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog), o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) redireciona diretamente para a página inicial, para o usuário poder [Realizar Cadastro](#1-realizar-cadastro) ou [Fazer Login](#2-fazer-login).  

#### Pós-Condição
O usuário agora segue o blog

##### Data : 18/09   
##### Autor: Guilherme Augusto

---

# Versão 2

## UC12 - Compartilhar Conteúdo - Guilherme Lacerda

#### Descrição
Compartilhar/enviar um conteúdo [postado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) para um outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) via chat.

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).  

#### Pré-Condições
Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).  

#### Fluxo Básico

**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [busca]() ou [encontra]() algum conteúdo de seu interesse.  

**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) de compartilhar, exposto na parte inferior do [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).

**FB03** - O sistema abre uma tela de compartilhamento que terá campos para escolher a pessoa a quem quer que envie o conteúdo.

**FB04** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escolhe para quem quer enviar o post.

**FB05** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica em compartilhar.

**FB06** - É aberto uma tela de conversa entre os dois usuários mostrando o post que foi compartilhado.

#### Fluxo Alternativo
- Não se aplica

#### Fluxo de Exceção
**FE01** - Caso seja um visitante (usuário não cadastrado), e tentar compartilhar um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post), o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) redireciona diretamente para a página inicial, para o usuário poder [Realizar Cadastro](#1-realizar-cadastro) ou [Fazer Login](#2-fazer-login).  

#### Pós-Condição
O usuário compartilha o [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) com outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) e pode haver uma interação.

##### Data : 27/09   
##### Autor: Guilherme Lacerda 

## UC13 - Esquecer a senha - Arthur Diniz

#### Descrição
Apos a solicitação, enviar um link para o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) recuperar sua [senha]() esquecida.

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que já tenha se [cadastrado]().  

#### Pré-Condições
Ter se [cadastrado]().

#### Fluxo Básico

**FB01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escreve o e-mail que deseja recuperar a senha.  

**FB02** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) de enviar, exposto na parte inferior da área do texto.

**FB03** - O sistema abre uma tela explicando ao [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que foi enviado para o [e-mail]() dele instruções e um [link]() de recuperação da [senha]() esquecida.


#### Fluxo Alternativo
- Não se aplica

#### Fluxo de Exceção
**FE01** - Caso não exista um [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) com aquele [e-mail]()([usuário]() não cadastrado), e tentar recuperar [senha](), o [Tumblr]() irá mostrar uma mensagem dizendo que nao exite nenhum [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) cadastrado com esse [e-mail]() e redirecionará para página inicial, onde o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) poder [Realizar Cadastro]() ou [Fazer Login]().  

#### Pós-Condição
O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) recupera sua [senha]() e consegue fazer o [Login]() no [site]().

##### Data : 27/09   
##### Autor: Arthur Diniz

## UC14 - Enviar Pergunta ao Blog - Bruna Pinos

#### Descrição
O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio), logado ou não, poderá enviar uma mensagem resumida ao dono do blog visitado ou acessado, através do campo "Ask Me".

#### Atores
Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que já tenha se [cadastrado](), ou usuários sem cadastro prévio.  

#### Pré-Condições
O dono do blog visitado ter habilitado seu Tumblr a receber mensagens.

#### Fluxo Básico

**FB01** - O [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) [visita](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#28-visitar---bruna-pinos) o Tumblr.  

**FB02** - O [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) [**Ask Me**](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#29-ask-me---bruna-pinos), exposto no Tumblr de acordo com o tema do [dono do Blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**FB03** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) envia a pergunta e espera sua resposta na página do blog visitado.


#### Fluxo Alternativo
**FA01** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [loga](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) em seu Tumblr.
_Continua no_ **FB02**

Ou

Partindo do **FA01** 
**FA02.1** - O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) navega pelo seu feed de notícia.  
_Continua no_ **FB02**

#### Fluxo de Exceção

**FE01** - Caso o [dono do Blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não tenha habilitado esta funcionalidade, o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não poderá perguntar

#### Pós-Condição
O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) aguardará, se logado, a resposta em sua **caixa de mensagem**. Caso seja visitante, terá que esperar a resposta aparecer na página do blog perguntado.

##### Data : 27/09   
##### Autor: Bruna Pinos
