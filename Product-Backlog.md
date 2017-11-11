# Histórico de Versionamento
|Data|Versão|
|----|------|
|  27-10  |  [Versão 1](#versão-1)  |
|  11-11  |  [Versão 2](#versão-2)  |

# Versão 1

## Tema

| ID | DESCRIÇÃO |
|----|-----------|
|TM01| Rede Social|

## Épicos

| ID | DESCRIÇÃO |
|----|-----------|
| EP01 | Acesso a todas as funcionalidades do site. |
| EP02 | Sugerir blogs e noticias para o usuário. |
| EP03 | Interação do usuário com os post. |
| EP04 | Interação entre usuários e blogs. |
| EP05 | Ajustes de perfil e blog. |
| EP06 | Suporte ao usuário. |
 
## Funcionalidades (Features)

| ID | DESCRIÇÃO |
|----|-----------|
| FT01 | Publicar diferentes tipos de mídias e textos em um post. |
| FT02 | Pesquisar blogs e posts. |
| FT03 | Sugerir assuntos e blogs específicos ao usuário. |
| FT04 | Chat entre usuários. |
| FT05 | Explorar conteúdos. |
| FT06 | Opção de contas. |
| FT07 | Alterar dados pessoais. | 
| FT08 | Alterar layout do blog. |
| FT09 | Compartilhamento de conteúdo. |
| FT10 | Organizar _feed_ de conteúdo. |

## User Story

|    ID   |      Tipo     |     Eu como    |      Desejo       | De modo que | Prioridade | Status    |
|:-------:|:-------------:|:--------------:|:-----------------:|:-----------:|:----------:|:---------:|
|    US01    |   Funcional   | Usuário        | cadastrar no site | possa logar no site | Alta | To Do |
|    US02    |   Funcional   | Usuário        | logar no site | tenha acesso a todas funcionalidades do Tumblr | Alta | To Do |
|    US03    |   Funcional   | Usuário        | navegar pelo feed de conteúdo |    consiga ver todos os post em um só lugar | Alta | To Do |
|    US04    |   Funcional   | Usuário        | realizar publicação contendo foto, GIFs, textos, videos... | - | Alta | To Do |
|    US05    |   Funcional   | Usuário        | seguir outros usuários ou blogs | consiga visualizar os posts feitos pelos usuários seguidos | Alta | To Do |
|    US06    |   Funcional   | Usuário        | atribuir tags aos meus posts | a partir da busca realizada pelos usuários, o conteúdo possa ser filtrado | Alta | To Do | 
|    US07    |   Funcional   | Usuário        | ter um chat | permita uma interação mais direta entre os usuários | Baixa | To Do | 
|    US08    |   Funcional   | Usuário        | curtir posts | - | Media | To Do |
|    US09    |   Funcional   | Usuário        | realizar busca de conteúdos e blogs | a busca filtre o conteúdo desejado e mostre ao usuário | Alta | To Do |
|    US10    |   Funcional   | Usuário        | acessar o perfil | consiga visualizar as informações de meu perfil, podendo fazer alterações nele  | Média | To Do |
|    US11    |   Funcional   | Usuário        | compartilhar conteúdo | o conteúdo compartilhado fique disponível em meu feed de conteúdo | Média | To Do |
|    US12    |   Funcional   | Usuário        | configurar minha conta | consiga trocar informações e preferências | Média |To Do |
|    US13    |   Funcional   | Usuário        | editar a aparência do blog | consiga trazer um melhor design e customização do blog | Baixa| To Do |
|    US14    | Não Funcional | Usuário        | ver as atividades recentes do blog | me atualize de minhas ultimas novidades | Baixa | To Do | 
|    US15    | Não Funcional | Desenvolvedor  | criar uma pagina de ajuda | auxilie os usuários a terem uma melhor interação com o site | Média | To Do |
|    US16    |   Funcional   | Desenvolvedor  | criar um algoritmo de recomendação | os usuários possam visualizar, em seu feed de conteúdo, publicações de seu gosto | Alta| To Do |
|    US17    |   Funcional   | Desenvolvedor  | resgatar do banco os posts e informações necessárias | os usuários possam visualizar suas publicações | Alta | To Do|
|    US18    |   Funcional   | Desenvolvedor  | salvar no banco os posts de um usuário | seja mantido os dados de forma persistente | Alta | To Do |
|    US19    | Não Funcional | Desenvolvedor  | realizar testes na API  | para garantir uma melhor qualidade do código e evitar erros|  Média | To Do | 
|    US20    | Não Funcional | Usuário        | dar upload de uma imagems ou GIFs com tamanho maior que 50Mb | consiga postar imagens com uma melhor qualidade | Média | To Do |
|    US21    | Não Funciona  | Desenvolvedor  | limitar tamanho de upload de imagens para ?MB | evite latência no servidor e recupere os dados mais rapidamente | Alta | To Do |
|    US22    |   Funcional   | Desenvolvedor  | criar e utilizar algoritmo de redução de resolução de imagens, videos, GIFs, áudios, etc | carregar paginas mais rápido e utilizar menos dados | Alta | To Do |
|    US23    |   Funcional   | Usuário        | poder editar meu posts | consiga realizar alterações nos textos nele contido | Alta | To Do |

##### Data : 27/09   
##### Autor: TODOS






# Versão 2

## Tema
| ID | DESCRIÇÃO |
|----|-----------|
|TM01| Rede Social|

## Épicos
| ID | DESCRIÇÃO | ID RELACIONADO (TEMA) |
|----|-----------|----------------|
| EP01 | Acesso a todas as funcionalidades do site. | TM01 |
| EP02 | Sugerir blogs e noticias para o usuário. | TM01 |
| EP03 | Interação do usuário com os post. | TM01 |
| EP04 | Interação entre usuários e blogs. | TM01 |
| EP05 | Ajustes de perfil e blog. | TM01 |
| EP06 | Suporte ao usuário. | TM01 |
 
## Funcionalidades (Features)
| ID | DESCRIÇÃO | ID RELACIONADO (ÉPICOS) |
|----|-----------|----------------|
| FT01 | Publicar diferentes tipos de mídias e textos em um post. | EP01, EP03 |
| FT02 | Pesquisar blogs e posts. | EP01, EP03, EP04 |
| FT03 | Sugerir assuntos e blogs específicos ao usuário. | EP02 |
| FT04 | Chat entre usuários. | EP01 |
| FT05 | Explorar conteúdos. | EP01 |
| FT06 | Opção de contas. | EP01, EP05 |
| FT07 | Alterar dados pessoais. | EP01, EP05 |
| FT08 | Alterar layout do blog. | EP01, EP05 |
| FT09 | Compartilhamento de conteúdo. | EP01 |
| FT10 | Organizar _feed_ de conteúdo. | EP01 |
| FT11 | Recomendar conteudos. | EP03, EP04 |
| FT12 | Pagina de ajuda. | EP06 |

## User Story

|    ID   |      Tipo     |     Eu como    |      Desejo       | De modo que | Prioridade | Status    | ID RELACIONADO (FEATURES) |
|:-------:|:-------------:|:--------------:|:-----------------:|:-----------:|:----------:|:---------:|:-------------------------------:|
|    US01    |   Funcional   | Usuário        | cadastrar no site | possa logar no site | Alta | To Do | FT05 |
|    US02    |   Funcional   | Usuário        | logar no site | tenha acesso a todas funcionalidades do Tumblr | Alta | To Do | FT06 |
|    US03    |   Funcional   | Usuário        | navegar pelo feed de conteúdo |    consiga ver todos os post em um só lugar | Alta | To Do | FT02, FT03, FT10 |
|    US04    |   Funcional   | Usuário        | realizar publicação contendo foto, GIFs, textos, videos... | - | Alta | To Do | FT01 |
|    US05    |   Funcional   | Usuário        | seguir outros usuários ou blogs | consiga visualizar os posts feitos pelos usuários seguidos | Alta | To Do | FT02, FT03 |
|    US06    |   Funcional   | Usuário        | atribuir tags aos meus posts | a partir da busca realizada pelos usuários, o conteúdo possa ser filtrado | Alta | To Do | FT05 |
|    US07    |   Funcional   | Usuário        | ter um chat | permita uma interação mais direta entre os usuários | Baixa | To Do | FT04 |
|    US08    |   Funcional   | Usuário        | curtir posts | - | Media | To Do | FT02 |
|    US09    |   Funcional   | Usuário        | realizar busca de conteúdos e blogs | a busca filtre o conteúdo desejado e mostre ao usuário | Alta | To Do | FT05 |
|    US10    |   Funcional   | Usuário        | acessar o perfil | consiga visualizar as informações de meu perfil, podendo fazer alterações nele  | Média | To Do | FT07 |
|    US11    |   Funcional   | Usuário        | compartilhar conteúdo | o conteúdo compartilhado fique disponível em meu feed de conteúdo | Média | To Do | FT09 |
|    US12    |   Funcional   | Usuário        | configurar minha conta | consiga trocar informações e preferências | Média |To Do | FT08 |
|    US13    |   Funcional   | Usuário        | editar a aparência do blog | consiga trazer um melhor design e customização do blog | Baixa| To Do | FT08 |
|    US14    | Não Funcional | Usuário        | ver as atividades recentes do blog | me atualize de minhas ultimas novidades | Baixa | To Do |  FT10 |
|    US15    | Não Funcional | Desenvolvedor  | criar uma pagina de ajuda | auxilie os usuários a terem uma melhor interação com o site | Média | To Do | FT12
|    US16    |   Não Funcional   | Desenvolvedor  | criar um algoritmo de recomendação | os usuários possam visualizar, em seu feed de conteúdo, publicações de seu gosto | Alta| To Do | FT11
|    US17    |   Não Funcional   | Desenvolvedor  | resgatar do banco os posts e informações necessárias | os usuários possam visualizar suas publicações | Alta | To Do| FT05
|    US18    |   Não Funcional   | Desenvolvedor  | salvar no banco os posts de um usuário | seja mantido os dados de forma persistente | Alta | To Do | FT05
|    US19    | Não Funcional | Desenvolvedor  | realizar testes na API  | para garantir uma melhor qualidade do código e evitar erros|  Média | To Do | - 
|    US20    | Não Funcional | Usuário        | dar upload de uma imagems ou GIFs com tamanho maior que 50Mb | consiga postar imagens com uma melhor qualidade | Média | To Do | FT01
|    US21    | Não Funciona  | Desenvolvedor  | limitar tamanho de upload de imagens para ?MB | evite latência no servidor e recupere os dados mais rapidamente | Alta | To Do | FT01
|    US22    |   Não Funcional   | Desenvolvedor  | criar e utilizar algoritmo de redução de resolução de imagens, videos, GIFs, áudios, etc | carregar paginas mais rápido e utilizar menos dados | Alta | To Do | FT01
|    US23    |   Funcional   | Usuário        | poder editar meu posts | consiga realizar alterações nos textos nele contido | Alta | To Do | FT10 |

##### Data : 27/09   
##### Autor: TODOS