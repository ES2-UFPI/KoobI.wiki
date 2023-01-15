Resumo e detalhes sobre a arquitetura da aplicação de compra e venda de livros _KoobI_
***
#### Direto ao ponto:
 > Ir para <a href="#visao">Visão Geral</a><br>
 > Ir para <a href="#modulos">Detalhamento dos Módulos</a><br>
 > Ir para <a href="#implant">Diagrama de Implantação</a><br>
 > Ir para <a href="#tec">Definição Tecnológica</a><br>
***
<h1 id="visao" >Visão Geral </h1>

  O sistema usa o padrão de arquitetura em camadas, sendo esse um padrão de fácil entendimento, implementação e baixo custo. Temos que cada camada disponibiliza uma coleção de serviços e dois conceitos importantes nesse modelo é o fluxo de cada camada, onde definimos que ela será fechada, ou seja, devem processar as requisições através de ordem hierárquica. Também temos o isolamento das camadas, ou seja, a mudança em uma camada não deve impactar outras camadas e além disso cada nível não conhece os detalhes de implementação de outra camada. No projeto temos a divisão em três camadas, sendo elas: 
 

  A camada de apresentação (view) que é representada pelo front-end, onde será feita as interações do usuário com o aplicativo. A tecnologia utilizada será o React Native, framework de criação do Facebook. A camada de negócios, o back-end, será composto por uma API desenvolvida no framework Django e será responsável por realizar a comunicação entre o banco de dados Firebase, que realizará a persistência de dados, e o aplicativo móvel. A comunicação será feita por meio de requisições HTTP pelo envio de arquivos de texto json, JavaScript Object Notation, por se adequar melhor à framework e ser de fácil envio e baixo custo. A API será hospedada no servidor da Amazon AWS em sua versão gratuita.

![Screenshot_4](https://user-images.githubusercontent.com/58229572/212559308-11a1d176-8150-433a-a34f-4114665c1207.png)

<h1 id="modulos" >Detalhamento dos Módulos</h1>

## Camada de Apresentação

![Screenshot_5](https://user-images.githubusercontent.com/58229572/212559415-aa8e344a-7a73-4e0f-8f7e-4564718d58c1.png)

A camada de apresentação é subdivida em três módulos: Navegação, Contas e Produtos. Todos esses módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário para onde ele for na aplicação.

O módulo de navegação é subdividido nas seções Página Inicial, Pesquisa, Notificação e Mensagem. Essas partes não estão necessariamente separadas umas das outras: elas são assim divididas porque cada uma delas trata de conceitos específicos que merecem maior especialização. As peças também podem conter vários componentes ou páginas (relacionados). A seção "Pesquisa" trata da navegação por categoria de produto, aplicação de filtros e busca do usuário por um produto específico. As seções Notificação e Mensagem não formam páginas completas, mas apenas abas onde os usuários podem visualizar as notificações e interagir com outros usuários por meio de mensagens, respectivamente.

O módulo Contas é subdivido nas partes de perfil do usuário, perfil do vendedor e histórico de pedidos e transações. A parte de histórico de pedidos é responsável pelas visualizações centradas no histórico de transações do usuário, enquanto que a parte de Perfil abarca a exibição de informações de conta do usuário e de suas configurações. 

O módulo Produtos é subdivido em Adicionar produto, Fazer pedido e Feedback. “Adicionar Produto” é responsável pelas visualizações do produto do ponto de vista do vendedor, enquanto que a parte de Fazer Pedido é responsável pelas visualizações partindo do ponto de vista do cliente. A parte do Feedback embarca as avaliações feitas pelos clientes para os vendedores.

## Camada de Negócio

![Screenshot_6](https://user-images.githubusercontent.com/58229572/212559484-29764b8f-a236-40bd-9528-c3681e3c6646.png)

O módulo da camada de negócios corresponde à classe principal de dados do produto. Cada um deles é responsável pela lógica relacionada a essa classe específica. Todos eles fazem parte de uma estrutura lógica maior que é responsável por distribuir suas verificações e operações para os módulos apropriados e então se comunicar com a apresentação ou camada de dados ou receber resultados dos módulos.

## Camada de Dados

E por último e não menos importante, a camada encarregada pela gravação de dados do sistema. O módulo que a compõe é o banco de dados da Google, o Firebase.

<h1 id="implant" >Diagrama de Implantação</h1>

![Screenshot_7](https://user-images.githubusercontent.com/58229572/212562890-68c874a6-1061-4543-98cb-d53c0ba1f59c.png)

Na aplicação mobile, o cliente se comunicará com o servidor (REST API) através de requisições. Este servidor de aplicação está implantado em um serviço, e irá comunicar-se com o banco de dados, que deve estar separado. Assim, alterações no cliente, servidor de aplicação ou banco de dados não afetam diretamente as outras camadas citadas, desde que bem definidas as independências.

<h1 id="tec" >Definição Tecnológica</h1>

O projeto pode ser dividido em duas partes, sendo elas o Aplicativo mobile, que
representa o front-end, isto é, o lado de interação dos usuários, e o back-end, composto por
uma API (Application Programing Interface) e o banco de dados da Google, o Firebase.
O front-end será desenvolvido utilizando a framework para criação de aplicativos do
Facebook, React Native.

O back-end será composto por uma API desenvolvida no framework Django e será
responsável por realizar a comunicação entre o banco de dados Firebase, que realizará a
persistência de dados, e o aplicativo móvel. A comunicação será feita por meio de requisições
HTTP pelo envio de arquivos de texto json, JavaScript Object Notation, por se adequar
melhor à framework e ser de fácil envio e baixo custo. A API será hospedada no servidor da
Amazon AWS em sua versão gratuita.

### Diagrama Geral
![Screenshot_1](https://user-images.githubusercontent.com/58229572/212548569-83aa5656-cf79-411c-a8f3-ace1a59cba1d.png)