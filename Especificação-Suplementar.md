# Histórico de Versionamento
|Data|Versão|
|----|------|
|  27-09  |  [Versão 1](#versão-1)  |
|  13-10  |  [Versão 2](#versão-2)  |

# Índice
## Versão 1 
[1. Introdução](#1-introdução)  

 > [1.1 Finalidade](#11-finalidade)    
 > [1.2 Escopo](#12-escopo)  
 > [1.3 Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)  
 > [1.4 Referências](#14-referências)  
 > [1.5 Visão Geral](#15-visão-geral) 
   
[2. Funcionalidade](#2-funcionalidade)  

 > [2.1 Requisito Funcional 1](#21-requisito-funcional-1)  
 > [2.2 Requisitos Não Funcionais](#22-requisitos-não-funcionais)  

[3. Usabilidade](#3-usabilidade)  

> [3.1 Requisito de Usabilidade Um](#31-requisito-de-usabilidade-um)  

[4. Confiabilidade](#4-confiabilidade)  

> [4.1 Requisito de Confiabilidade Um](#41-requisito-de-confiabilidade)  

[5. Desempenho](#5-desempenho)  

> [5.1 Requisito de Desempenho Um](#51-requisito-de-desempenho-1) 
 
[6. Suportabilidade](#6-suportabilidade)  

> [6.1 Requisito de Suportabilidade de Navegação](#61-requisito-de-suportabilidade-de-navegação)  

[7. Restrições de Design](#7-restrições-de-design)  

 > [7.1 Restrição de Design de Linguagem de Programação](#71-restrição-de-design-de-linguagem-de-programação)    
 > [7.2 Restrição de Design de Ferramenta](#72-restriçao-de-design-de-ferramenta)   

[8. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line](#8-requisitos-de-sistema-de-ajuda-e-de-documentação-de-usuário-on--line)  

[9. Componentes Comprados](#9-componentes-comprados)  

[10. Interfaces](#10-interfaces)  

> [10.1 Interfaces de Usuário](#101-interfaces-de-usuário)  
> [10.2 Interfaces de Hardware](#102-interfaces-de-hardware)  
> [10.3 Interfaces de Software](#103-interfaces-de-software)  
> [10.4 Interfaces de Comunicações](#104-interfaces-de-comunicações)  

[11. Requisitos de Licenciamento](#11-requisitos-de-licenciamento) 
 
[12. Observações Legais, de Direitos Autorais etc](#12-observações-legais-de-direitos-autorais-etc)  

[13. Padrões Aplicáveis](#13-padrões-aplicáveis)  

## Versão 2

[Introdução](#introdução)
> [Finalidade](#finalidade)
> [Escopo](#escopo)
> [Definiçoes, Acrônimos e Abreviações](#defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)
> [Referências](#referências)
> [Visão Geral](#visão-geral)

[Usabilidade](#usabilidade)
> [Facilidade de uso](#facilidade-de-uso)
> [Mensagens de erro](#mensagens-de-erro)

[Confiabilidade](#confiabilidade)
> [Garantia de Persistência de Dados](#garantia-de-persistência-de-dados)
> [Garantia de Confiabilidade de Dados](#garantia-de-confiabilidade-de-dados)
> [Garantia de Disponibilidade](#garantia-de-disponibilidade)

[Desempenho](#desempenho)

[Suportabilidade](#suportabilidade)

[Restrições de Design](#restrições-de-design)

[Interfaces](#interfaces)
> [Usuário](#usuário)
> [Hardware](#hardware)
> [Software](#software)
> [Comunicação](#comunicação)

[Requisitos de Sistema](#requisitos-de-sistema)

[Informações Legais](#informações-legais)

# Versão 1

## 1 Introdução
### 1.1 Finalidade
A finalidade deste documento é especificar os requisitos que não constam nos casos de uso e que são essenciais para garantir a qualidade do *software* em termos de funcionalidade, usabilidade, confiabiliade, desempenho e suportabilidade.
### 1.2 Escopo
O objetivo do Tumblr é ser uma rede social pra compartilhamento de mídia entre seus usuários, garantindo o anonimato e qualidade de agregadores de conteúdo.

### 1.3 Definições, Acrônimos e Abreviações
**MySQL** - é um sistema de gerenciamento de banco de dados (SGBD), que utiliza a linguagem SQL (Linguagem de Consulta Estruturada, do inglês Structured Query Language).  
**HTML5** - Linguagem de Marcação de HiperTexto, do inglês HyperText Markup Language.  
**Javascript** - Linguagem de programação interpretada.  
**RUP** - Rational Unified Process.  
**PHP5** - Linguagem de programação web orientada a objetos.  
Para mais definições,  ver [Léxicos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos).  

### 1.4 Referências
Documentos anteriores e [Tumblr](https://tumblr.com).  
### 1.5 Visão Geral
Este documento está dividido em requisitos de funcionalidade, usabilidade, confiabilidade, desempenho e suportabilidade. Tratando, assim, uma visão geral de todos os requisitos não listados na Especificação de Caso de Uso.   
## 2. Funcionalidade
### 2.1 Requisito Funcional 
Ver [Especificação de Casos de Uso](https://github.com/Requisitos2017-2/Tumblr/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso).  
### 2.2 Requisitos não funcionais
Servidores para banco de dados e suporte ao usuário.   
## 3. Usabilidade
### 3.1 Requisito de Usabilidade 1
O usuário deve possuir um dispositivo (computador, celular ou tablet) com acesso à Internet e conhecimento sobre o uso dela.  
## 4. Confiabilidade
### 4.1 Requisito de Confiabilidade de Dados
O sistema não divulgará nenhum dado confidencial do usuário para terceiros.  
### 4.2 Requisito de Confiabilidade de Suporte
O sistema estará disponível 24 horas por dia, 7 dias por semana.  
## 5. Desempenho
### 5.1 Requisito de Desempenho 1
## 6. Suportabilidade
### 6.1 Requisito de Suportabilidade de Navegação
O usuário será capaz de utilizar o sistema em qualquer navegador de internet.  
## 7. Restrições de Design
### 7.1 Restrição de Design de Linguagem de Programação
O sistema utilizará as tecnologias padrão web atuais, como PHP5, mySQL, Javascript e HTML5.
### 7.2 Restrição de Design de Ferramentas 
As ferramentas utilizadas no desenvolvimento do projeto do software serão da RUP.
## 8. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line
Será disponibilizado uma página com perguntas feitas com frequência, ajuda ao usuário automatizada através de tutoriais e um canal de comunicação com a equipe de suporte. 
## 9. Componentes Comprados
Não se aplica.
## 10. Interfaces
### 10.1 Interfaces de Usuário
Terá uma interface gráfica para ser usada diretamente pelo usuário final.
### 10.2 Interfaces de Hardware
Será responsável por manter a comunicação entre todas as partes
### 10.3 Interfaces de Software
PHP5.
### 10.4 Interfaces de Comunicações
Estabelecida através de servidores exclusivos que se comunicam via Internet.
## 11. Requisitos de Licenciamento

## 12. Observações Legais, de Direitos Autorais etc
O Tumblr está sob a licença DMCA (Digital Millennium Copyright Act). 
## 13. Padrões Aplicáveis

##### Data : 27/09   
##### Autor: TODOS

# Versão 2

## Introdução

### Finalidade
A finalidade deste documento é especificar os requisitos que não constam nos casos de uso e que são essenciais para garantir a qualidade do *software* em termos de funcionalidade, usabilidade, confiabiliade, desempenho e suportabilidade.

### Escopo
O objetivo do Tumblr é ser uma rede social pra compartilhamento de mídia entre seus usuários, garantindo o anonimato e qualidade de agregadores de conteúdo.

### Definições, Acrônimos e Abreviações
**MySQL** - é um sistema de gerenciamento de banco de dados (SGBD), que utiliza a linguagem SQL (Linguagem de Consulta Estruturada, do inglês Structured Query Language).  
**HTML5** - Linguagem de Marcação de HiperTexto, do inglês HyperText Markup Language.  
**Javascript** - Linguagem de programação interpretada.  
**RUP** - Rational Unified Process.  
**PHP5** - Linguagem de programação web orientada a objetos.  
Para mais definições,  ver [Léxicos](https://github.com/Requisitos2017-2/Tumblr/wiki/L%C3%A9xicos).  
**DCMA** - Digital Millennium Copyright Act.

### Referências
Documentos anteriores e [Tumblr](https://tumblr.com).  

###  Visão Geral
Este documento está dividido em requisitos de funcionalidade, usabilidade, confiabilidade, desempenho e suportabilidade. Tratando, assim, uma visão geral de todos os requisitos não listados na Especificação de Caso de Uso.   

##  Usabilidade

### Facilidade de uso
A aplicação deve ser intuitiva e, embora possua muitas funcionalidades, elas devem ser de fácil entendimento e localização ao utilizar o software.

### Mensagens de Erro 
Mensagens de erro devem ser exibidas caso o usuário tente realizar uma ação inválida (como não inserir dados obrigatórios no cadastro ou login, por exemplo).

##  Confiabilidade

### Garantia de Persistência de Dados
O software deve manter os dados pessoais do usuário, posts feitos, blogs que segue, temas escolhidos etc.

### Garantia de Confiabilidade de Dados
O sistema deve garantir o controle de dados e garantir que, caso sejam privados, não sejam disponibilizados ao público. 

### Garantia de Disponibilidade 
O sistema deve ser estável e não prejudicar o usuário.  

##  Desempenho
A aplicação deve ser fluida e não deve gerar atraso ou desconforto no uso.

##  Suportabilidade
A aplicação deve funcionar em qualquer desktop e/ou *smartphone* que possua um navegador e acesso à Internet.

##  Restrições de Design
O design do produto deve ser simples, leve e intuitivo.

##  Interfaces

### Usuário
Será por meio de um *website* que funcionará em qualquer navegador.

### Hardware
O servidor deverá ser estável e garantir a conexão entre o usuário e o sistema.

### Software
A aplicação será construida em PHP5, HTML, CSS, Javascript e mySQL.

### Comunicação
A comunicação se dará dentro do aplicativo via chat e mensagens.

##  Requisitos de Licenciamento
Software proprietário da empresa Tumblr sob a licença DCMA.

## Informações Legais
Ver [Tumblr Law Enforcement Guidelines](https://www.tumblr.com/docs/en/law_enforcement).

