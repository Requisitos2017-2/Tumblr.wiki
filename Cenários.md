# Histórico de Versionamento
|Data|Versão|
|----|------|
|  12-09  |  [1. Versão 1](#1-versão-1)  |
|  20-09  |  [2. Versão 2](#2-versão-2)  |
|  07-11  |  [3. Versão 3](#3-versão-3)  |

> Toda versão é sempre um incremento das versões anteriores, junto com as mudanças realizadas em cada cenário, caso haja necessidade.

# Índice

[1. Versão 1](#1-versão-1)
>[1.1 Realizar Cadastro](#11-realizar-cadastro)

>[1.2 Fazer Login](#12-fazer-login)

>[1.3 Conversar através de mensagens](#13-conversar-através-de-mensagens)

>[1.4 Realizar Buscas de Conteúdos e Blogs](#14-realizar-buscas-de-conteúdos-e-blogs)

>[1.5 Curtir Posts](#15-curtir-posts)

>[1.6 Navegar pelo Feed de Conteúdo](#16-navegar-pelo-feed-de-conteúdo)

>[1.7 Acessar o Perfil](#17-acessar-o-perfil)

>[1.8 Realizar uma Publicação](#18-realizar-uma-publicação)

>[1.9 Reblogar Conteúdo](#19-reblogar-conteúdo)

>[1.10 Explorar Conteúdo](#110-explorar-conteúdo)

>[1.11 Seguir um Usuário ou Blog](#111-seguir-um-usuário-ou-blog)

[2. Versão 2](#2-versão-2)

>[2.12 Compartilhar Conteúdo - Guilherme Lacerda](#212-compartilhar-conteúdo---guilherme-lacerda)

>[2.13 Esquecer a Senha - Arthur Diniz](#213-esquecer-a-senha---arthur-diniz)

> [2.14 Configurar Conta - Arthur Diniz](#214-configurar-conta---arthur-diniz)

> [2.15 Visualizar Seguidores e Seguidos - Icaro Oliveira](#215-visualizar-seguidores-e-seguidos---icaro-oliveira)

> [2.16 Acessar Ajuda - Icaro Oliveira](#216-acessar-ajuda---icaro-oliveira)

>[2.17 Enviar Perguntas ao Blog - Bruna Pinos](#217-enviar-perguntas-ao-blog---bruna-pinos)

>[2.18 Acessar outros Blogs - Guilherme Augusto](#218-acessar-outros-blogs---guilherme-augusto)

>[2.19 Visitar Blogs - Guilherme Augusto](#219-visitar-blogs---guilherme-augusto)

[3. Versão 3](#3-versão-3)

>[3.20 Responder Publicação](#320-responder-publicação)

>[3.21 Editar Tema do Blog](#321-editar-tema-do-blog)

>[3.22 Excluir Conta](#322-excluir-conta)

# Introdução
<p align="Justify"> &emsp;&emsp; Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou seu fluxo.</p>

#### Faz uso de algumas abstrações específicas
- Título
- Metas/Objetivos
- Contexto
- Recursos
- Exceção
- Episódios

# 1. Versão 1

## 1.1 Realizar Cadastro

**Objetivo**
- [Cadastrar](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Contexto**
- Local -  [Site Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição - Ter interesse em acessar e participar da [comunidade]() do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Qualquer [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) que deseje participar e interagir com a [comunidade]() [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).- [login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).
- [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).

**Exceção**
- Caso já tenha efetuado o [registro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) posteriormente no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) basta [Fazer Login](#12-fazer-login).
- Na hora de finalizar o [registro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) caso já exista um outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) usando o mesmo [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) ou [nome de usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) será requisitado a troca do mesmo.

**Episódios**
- O [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) acessa o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- O [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) de começar.
- Serão expostos 3 [campos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo) para preenchimento para realizar o [cadastro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche todos os [campos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo) fornecidos.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em “Criar Conta”.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche mais um [campo](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo), que lhe foi solicitado, com a sua idade.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [aceita]() os [termos de uso]().
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) confirma que não é um robô com o [reCAPTCHA]().
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em “pronto”.

##### Data : 12/09   
##### Autor: Guilherme Lacerda

## 1.2 Fazer Login

**Objetivo**
- [Permitir]() que o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [acesse]() o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) e suas demais [funcionalidades]().

**Contexto**
- [Local]():  [Site Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- [Pré-Condição](): [Realizar Cadastro](#11-realizar-cadastro).

**Atores**
- [Usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que já são [cadastrados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado).
- [Blogueiros](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [cadastrados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) que [desejam]() [realizar]()
suas [publicações]().
- [Fotógrafos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [cadastrados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) que [desejam]() [publicar]()
seu [trabalho]().

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).- [Login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).
- [Senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).

**Exceção**
- Caso não tenha [cadastro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), será redirecionado para a tela de [registro](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado).

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) entra no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) e [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em [login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).
- Serão expostos 2 [campos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo) para serem inseridos o [login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login) ou [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) e a [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche o [campo da senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) preenche o [campo do login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).
- Após o preenchimento dos [campos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo), o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) [login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login) onde será redirecionado para seu [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile).

##### Data : 12/09   
##### Autor: Guilherme Augusto

## 1.3 Conversar através de mensagens

**Objetivo**
- Interação por meio de [mensagens]() privadas entre dois [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Contexto**
- Local: [Site Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição: Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) e saber o nome do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) para qual vai enviar a [mensagem]().

**Atores**
- Qualquer [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) e [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- [Fazer Login](#12-fazer-login).

**Exceção**
- Caso a [conexão com a internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet) esteja ruim, não terá como enviar a [mensagem]().
- Não tem como enviar [mensagens]() com [conteúdo]() vazio.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em [Chat](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#1-chat) na barra de navegação.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em nova mensagem.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escolhe um outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) na qual deseja interagir por meio do [chat](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#1-chat).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) digita a mensagem.
- O [segundo usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) recebe a [mensagem]().
- O [segundo usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) responde a [mensagem]().

##### Data : 12/09   
##### Autor: Ícaro Oliveira

## 1.4 Realizar Buscas de Conteúdos e Blogs

**Objetivo**
- Buscar algum [conteúdo]()/[blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) que seja de interesse do [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Contexto**
- Local: [Site Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição: Acessar o [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).
- [Visitantes qualquer](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet)
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceção**
- Não há exceção.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) ou [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) acessa o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)/[visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) [digita]() o que é de seu interesse no [campo de busca](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)/[visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) [acessa]() algum tópico da sua [pesquisa]().

##### Data : 12/09   
##### Autor: Arthur Diniz

## 1.5 [Curtir](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#7-like) [Posts](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post)

**Objetivo**
- [curtir](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#7-like) um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) de um outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Contexto**
- Local: [Site Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-condição: Tem que estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Todos os tipos de [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [logados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet)
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceção**
- Caso não esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) será redirecionado para uma [página]() para [Realizar Cadastro](#11-realizar-cadastro) ou para [Fazer Login](#12-fazer-login).

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [procura]() um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [navega]() pelo seu [feed de conteúdo]().
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) se interessa por um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em [curtir](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#7-like) um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).
- O [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) está [curtido](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#7-like) pelo [usuário](6-feed-de-conteúdo).

##### Data : 12/09   
##### Autor: Bruna Pinos

## 1.6 Navegar pelo feed de Conteúdo

**Objetivo**
- Mostrar as [postagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) dos [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) e/ou [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que você segue.

**Contexto**
- Local: [Site do Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição: O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) deve [Fazer Login](#12-fazer-login) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que já estiver [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Fazer Login](#12-fazer-login).

**Exceção**
- Não há exceção.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [acessa]() seu [feed]() de notícias na aba Painel ([Dashboard]()).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [navega]() pelo seu [feed]() vendo as [postagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) de outros [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) e/ou [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) interage com os [conteúdos exibidos]().

##### Data : 12/09   
##### Autor: Bruna Pinos

## 1.7 Acessar o [Perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile)

**Objetivo**
- Visualizar as [configurações]() e os [dados]() do próprio [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).
- Acessar as propriedades do próprio [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).

**Contexto**
- Local:  [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) no painel de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).
- Pré-Condição:  [Fazer Login](#12-fazer-login) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) e interesse em visualizar o [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile) e seus [dados]().

**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Habilidade para editar o [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).

**Exceção**
- Não há exceção.

**Episódios**
- Os [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clicam](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na barra de navegação na parte superior, na opção [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile).
- O [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile) do [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) é aberto onde pode se alterar as configurações da [conta]() e do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog), visualizar os [posts](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) curtidos, [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) seguidos e ajuda.

##### Data : 12/09   
##### Autor: Guilherme Lacerda

## 1.8 Realizar uma Publicação
**Objetivo**
- [Publicar]() algum tipo [publicação](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) aceita pelo [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição: Tem que estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Atores**
- Todos os tipos de [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [logados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet)
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Tipos de [publicação](): [Texto](), [foto](), [citação](), [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz), [diálogo](), [áudio]() ou [vídeo]().

**Exceção**
- Torna-se impossível a [postagem](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) com [conteúdo]() vazio.
- [Postagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) só podem ser feitas 250 vezes por dia.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) tem vontade de [postar]() algum tipo de [mídia]().
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escolhe qual tipo de [postagem](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) deseja [publicar]().
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escreve/descreve sua [postagem](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em [Publicar]().

##### Data : 12/09   
##### Autor: Guilherme Lacerda

## 1.9 [Reblogar](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#9-reblog) Conteúdo

**Objetivo**
- [Reblogar](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#9-reblog) um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) [publicado]() por outro [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) e/ou [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição: Tem que ser um [usuário cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) e estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet)
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Interesse pelo [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).

**Exceção**
- Caso não esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), ou se não é um [usuário cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio), quando tentar [compartilhar]() alguma [publicação]() será redirecionado para a [página]() de [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado)/[login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) encontra algum [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) de seu interesse, seja acessando o [feed de conteúdo](#16-navegar-pelo-feed-de-conteúdo) ou [realizando buscas de conteúdos e blogs](#14-realizando-buscas-de-conteúdos-e-blogs).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na opção de [compartilhar](), situada abaixo do [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).
- A [publicação]() vai para o [perfil](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#8-profile) do [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

##### Data : 12/09   
##### Autor: Ícaro Oliveira

## 1.10 Explorar Conteúdo

**Objetivo**
- O [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) sugere [postagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) e [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) para o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio), imaginando que seja parecido com o gosto do mesmo.

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-condição: Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Todos os tipos de [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [logados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [Celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceção**
- Não há exceção.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na aba de "Explore" que está situada na [barra de navegação]() do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) escolhe alguma das opções que deseja explorar.
- O [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) mostra ao [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [postagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) e [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) que se pareça com o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

##### Data : 12/09   
##### Autor: Guilherme Augusto

## 1.11 Seguir um [Usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) ou Blog
**Objetivo**
- Acompanhar os conteúdos [postados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) pelo [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) ou [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição: Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Ferramenta para [Realizar Buscas de Conteúdos e Blogs](#13-realizar-buscas-de-conteúdos-e-blogs).
- [Navegar pelo Feed de Conteúdo](#16-navegar-pelo-feed-de-conteúdo)

**Exceção**
- Caso seja um [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) ([usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado)), e tentar seguir um [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog), o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) redireciona diretamente para a página inicial, para o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) poder [Realizar Cadastro](#11-realizar-cadastro) ou [Fazer Login](#12-fazer-login).

**Episódios**

- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [busca]() ou [encontra]() algum [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) de seu interesse.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) de seguir, exposto na parte superior do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).
- Agora o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) poderá acompanhar todo os [conteúdos]() [postados](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) pelo [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) em seu [Feed de Conteúdo](#16-navegar-pelo-feed-de-conteúdo).

##### Data : 12/09   
##### Autor: Arthur Diniz

# 2. Versão 2

## 2.12 Compartilhar Conteúdo - Guilherme Lacerda
**Objetivo**
- Compartilhar um conteúdo via [chat](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#1-chat) com outro [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) ou [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição:
    - Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Ferramenta para [Realizar Buscas de Conteúdos e Blogs](#13-realizar-buscas-de-conteúdos-e-blogs).
- [Navegar pelo Feed de Conteúdo](#16-navegar-pelo-feed-de-conteúdo)

**Exceção**
- Caso seja um [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) ([usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado)), o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) não disponibilizará a funcionalidade.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) encontra um [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) pela ferramenta de [Realizar Buscas de Conteúdos e Blogs](#13-realizar-buscas-de-conteúdos-e-blogs) ou [Navegando pelo Feed de Conteúdo](#16-navegar-pelo-feed-de-conteúdo).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em compartilhar.
- Abre uma pequena tela com o [campo](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo) para enviar a mensagem para um outro [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) ou [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) digita quem ele quer que receba o [post](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post) como mensagem privada.
- Abre um [campo](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo) para digitar uma mensagem, caso o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) queira.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na seta de compartilhar.
- É aberto o [chat](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#1-chat) entre os dois [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que interagiram.

##### Data : 20/09   
##### Autor: Guilherme Lacerda

## 2.13 Esquecer a [Senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha) - Arthur Diniz
**Objetivo**
- Recuperar a [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha) esquecida através do [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) do [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição:
   - Já ter se [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) no [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
   - Ter errado a [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha) pelo menos uma vez na hora de fazer o [login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).


**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que tenha perdido sua [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).


**Exceção**
- Caso seja um [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) ([usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado)), o Tumblr não disponibilizará a funcionalidade.
- Caso o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não confirme o [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) de redefinição de [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha) no seu [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail), a [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha) não será alterada.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) encontra um [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz) embaixo do [campo](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo) de [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz) "Esqueceu sua [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha)".
- Abre uma tela com um [campo](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#19-campo) onde o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) pode colocar seu [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) onde sua conta foi registrada.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em "não sou um robô" para [autenticar]() sua presença e logo após no [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) Redefinir [Senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).
- Uma mensagem notifica que um [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) foi mandado para o endereço digitado acima para redefinir sua [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).
- Deve se acessar o [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail) em que foi enviado e [clicar](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em um [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz) que foi enviado no corpo do [e-mail](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#15-e-mail).
- Esse [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz) irá [redirecionar]() para uma pagina do [tumblr]() onde o [usuario](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) irá digitar sua nova [senha](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#14-senha).

##### Data : 20/09   
##### Autor: Arthur Diniz

## 2.14 Configurar Conta - Arthur Diniz

**Objetivo**
- [Usuario](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) poder alterar [propriedades]() da sua [conta](), Painel, Notificações, Aplicativos e Labs.

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Pré-Condição:
   - Já ter se [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado) no [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).


**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Ferramenta para [Configuração]().


**Exceção**
- Caso seja um [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) ([usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado)), o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) não disponibilizará a funcionalidade.

**Episódios**
- O [usuario](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na [toolbar]() na aba [conta]().
- Seleciona a [opção]() Configurações.
- Uma [janela]() será aberta com todas as [propriedades]() da sua [conta]() e [blog]() que sao possiveis alterar

##### Data : 20/09   
##### Autor: Arthur Diniz

## 2.15 Visualizar seguidores e seguidos - Icaro Oliveira

**Objetivo**
* Conhecer quem são os seguidores do [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) e quem ele está está seguindo.

**Contexto**  
* Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
* Pré-Condição:
	 * Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**  
* Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Recursos**  
* [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
* [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceção**  
* Não há exceção.

**Episódios**  
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em Conta.
* O [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) exibe a quantidade de seguidores que o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) possui e a quantidade de [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que ele segue
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em Seguidores.
* O [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) exibe uma lista com os seguidores que o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) possui e outra com os [usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que ele segue.

##### Data : 20/09   
##### Autor: Ícaro Oliveira

## 2.16 Acessar Ajuda - Ícaro Oliveira
**Objetivo**  
Exibir a página de ajuda.

**Contexto**  
* Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
* Pré Condição: Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Atores**  
* Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Recursos**  
* [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
* [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
* Estar na dashboard.

**Exceção**  
* Caso não esteja [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não conseguirá visualizar a página de ajuda.

**Episódios**  
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) navega até o rodapé da dashboard.
* O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz) de ajuda.
* O [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) exibe a seção de ajuda do [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

##### Data : 20/09   
##### Autor: Ícaro Oliveira

## 2.17 Enviar Perguntas ao [Blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) - Bruna Pinos

**Objetivo**
- Enviar perguntas, ou pequenas [mensagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#25-mensagem---guilherme-lacerda) ao dono do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) [visitado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#28-visitar---bruna-pinos).

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) ou [Blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) [visitado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#28-visitar---bruna-pinos).
- Pré Condição:

**Atores**
- [Usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) ou não no [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr), que esteja [visitando](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#28-visitar---bruna-pinos) outro [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).

**Recurso**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet)
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceção**
- Caso o [dono do blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não tenha ativado esta funcionalidade, esta não aparece para o [[usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)/[visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto)](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio).

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [visita](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#28-visitar---bruna-pinos)  um [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) utilizando a Url deste.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) na aba ou [botão](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#21-bot%C3%A3o) de [Ask me](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#29-ask-me---bruna-pinos)
- O usuário [digita]() sua pergunta ao [dono do blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio)
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) espera a resposta do [dono do blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) na página principal do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) que se enviou a pergunta.

##### Data : 20/09   
##### Autor: Bruna Pinos

## 2.18 Acessar outros [Blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) - Guilherme Augusto

**Objetivo​**  

- Acessar outros [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) para poder visualizar suas [postagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post).

**Contexto**

- Local - [Site Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr)
- Pré-condição: Ter realizado o [cadastro]() no [site]((https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr)) e realizado o [login](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#11-login).

**Atores**
​ 
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que já tenha se [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado).

**Recursos:**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet)
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceções:**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) pode [clicar](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em um [tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) em específico de uma [conta excluída](), ocorrendo a transmissão de informações de forma incorreta.

**Episódios:**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) entra no [site do Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [pesquisa]() por um [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) em específico.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em um item da lista de [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) retornados a partir da [pesquisa]()
feita.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) no [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz) do [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog), disposto no canto superior da [amostra do
blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) é redirecionado ao [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) escolhido.

##### Data : 20/09   
##### Autor: Guilherme Augusto

## 2.19 Visitar [Blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) - Guilherme Augusto

**Objetivo**

- [Visitar]() [blogs](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) de diferentes [temas]() e [conteúdos]().

**Contexto**  

- Local - [Site Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr)
- Pré-condição: Nenhuma

**Atores**  

- Qualquer tipo de [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) que queira visualizar informações relativas a determinado [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).

**Recursos**

- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet)
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceções**  

- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) entra em determinado [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) do [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) e não consegue visualizar as informações, pelo fato do [dono do blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) utilizar o [Modo Seguro]().

**Episódios**  

- O [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) entra em um [link](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#26-link---arthur-diniz) específico de [algum blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog).
- O [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) visualiza as [postagens](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#5-post), caso o [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) correspondente não esteja
com o [Modo Seguro]() [ativado]().

##### Data : 20/09   
##### Autor: Guilherme Augusto

# 3. Versão 3

## 3.20 Responder Publicação

**Objetivo**
- Responder um post feito por um [blog](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#18-blog) na qual o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) segue.

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Pré-Condição**
- Estar [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar) no [site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).
- Seguir o usuário que efetuou o post.

**Atores**
- Usuários que estejam [logado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#10-logar).

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Ferramenta para [Realizar Buscas de Conteúdos e Blogs](#13-realizar-buscas-de-conteúdos-e-blogs).
- [Navegar pelo Feed de Conteúdo](#16-navegar-pelo-feed-de-conteúdo)

**Exceção**
- Caso seja um [visitante](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#33-visitante---guilherme-augusto) ([usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não [cadastrado](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#17-cadastrado)), o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) não disponibilizará a funcionalidade.
- Caso o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) não siga o usuário responsável pela publicação, o Tumblr não disponibiliza a funcionalidade.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) encontra um post de um seguidor pela ferramenta de busca, ou navegando em seu feed de notícia.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em Responder.
- Abre uma dialog que permite o [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) visualizar comentários anteriores de outras pessoas e/ou realizar um novo comentário como resposta.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) digita o texto desejado no campo indicado para a resposta.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em “Responder”.

##### Data : 07/11   
##### Autor: Arthur Diniz


## 3.21 Editar Tema do Blog

**Objetivo**
- Trocar tema do blog próprio blog.

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Pré-Condição**
- Ter criado um blog.
- Ter vontade de trocar o tema.

**Atores**
- [Usuários](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) que estão logados.

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).
- Conhecimento em design.

**Exceção**
- Caso seja visitante e não tenha criado seu blog. Torna-se impossível a troca de tema.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em Perfil.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em Editar Aparência.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em Editar Tema.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) edita o blog e tema a sua vontade.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) [clica](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#22-clicar) em Salvar.

##### Data : 07/11   
##### Autor: Guilherme Augusto

## 3.22 Excluir Conta

**Objetivo**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) deseja excluir sua conta.

**Contexto**
- Local: [Site](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr).

**Pré-Condição**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) deve estar logado.

**Atores**
- Qualquer tipo de [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) cadastrado.

**Recursos**
- [Internet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#13-internet).
- [Computador](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador), [celular](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador) ou [tablet](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#34-computador).

**Exceção**
- Caso seja visitante, o [Tumblr](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#23-tumblr) não disponibilizará a funcionalidade.

**Episódios**
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica em "Perfil".
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica em "Conta".
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) desce a página.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica em "Excluir sua Conta".
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) é redirecionado para uma tela de confirmação.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) digita os dados requeridos nos campos indicados.
- O [usuário](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos#12-usu%C3%A1rio) clica em "Excluir Tudo".
- A conta foi devidamente excluída.

##### Data : 07/11   
##### Autor: Bruna Pinos