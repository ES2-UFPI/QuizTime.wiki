# Visão Geral #

O projeto será construído em uma arquitetura baseada em camadas por tornar mais simples a implementação e testes dos componentes, também não há uma preocupação com a realização de múltiplos deploys da aplicação, ou com a performance da aplicação (pela natureza do projeto), que são dois pontos fracos da arquitetura em camadas. Foram escolhidos a camada cliente (camada de apresentação) vai ser responsável por demonstrar as questões dos simulados criados, seguido pela camada da API usada para comunicação do banco de dados com a camada de apresentação. Além disso, a ultima camada do banco onde será a camada lógica fará o armazenamento e recuperação de todos os dados.


![](https://github.com/ES2-UFPI/QuizTime/blob/main/.images_wiki/Diagrama%20sem%20nome.drawio(3).png)



# Detalhamento dos módulos 



## Camada de apresentação

A camada de apresentação terá módulos de comunicação com o usuário, e módulos de comunicação com a API.

Comunicação com o usuário: serão os módulos de interface web para interação do usuário com a aplicação, ela apresenta, recebe inputs do usuário e devolve resultado para o usuário.

Comunicação com a API: serão módulos responsáveis pela comunicação com a camada de API da aplicação, ela recebe dados coletados pelos módulos de comunicação com o usuário e também repassa respostas da API a eles.
<br><br>


##  Camada da API 

A camada da API ficará dividida em 3 grupos de módulos diferentes, responsáveis pela comunicação com a camada de apresentação, responsável pela comunicação com o banco de dados, e por todas as operações de negócio.

requisição/resposta: Módulos que se encarregarão de receber requisições vindas da camada de apresentação e as repassa para os outros módulos desta camada ou repassa respostas destes módulos para a camada de apresentação.

Processamento: Módulos que farão processamento de quaisquer dados antes de enviá-los para a camada de apresentação ou camada de database.

Acesso aos dados: Serão os módulos correspondentes a comunicação com a camada de database. Eles realizarão leitura e escrita com o banco.
<br><br>


# Camada de database

O banco de dados da aplicação será o banco postgresql. O banco será hospedado em um servidor remoto.
<br><br>



# Diagrama de implantação
<br><br>
![](https://github.com/ES2-UFPI/QuizTime/blob/main/.images_wiki/Diagrama%20sem%20nome.drawio(1).png)
<br><br>
A aplicação Web (cliente) se comunicará com o servidor através de requisições usando HTTP Verbs (GET, PUT, POST, UPDATE, DELETE). 
<br> O servidor hospedará a aplicação como um serviço RESTful, no qual se comunicará com o banco de dados (localizado no mesmo servidor) afim de fazer modificações ou obter informações dos dados requeridos pelo cliente e intermediado pelo Rails.
<br>


# Definição tecnológica 

O projeto irá utilizar as seguintes tecnologias para implementação:

faz a tabela
               tecnologia  linguagem
cliente        eRuby       html, ruby
API            ruby on rails  ruby
bando de dados postgresql  sql

|             | Tecnologia  |  Linguagem  |
| ----------- | ------------------- | ------------------- |
|  Cliente |  eRuby |  html, ruby |
|  API |  ruby on rails |  ruby |
|  banco de dados |  postgresql |  sql |

Outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:
* Visual Studio Code: editor de código-fonte;

# Links
[Product Backlog](https://docs.google.com/spreadsheets/d/1zEpkPoDKH3QRaBmZtF1maegpYPCQsA9GYrj4pgSzWHI/edit?usp=sharing)




