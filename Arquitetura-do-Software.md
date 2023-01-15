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

<center>![arquitetura](https://user-images.githubusercontent.com/58229572/212557449-8f63a089-0854-4d1a-b3cb-c2fcd1a5c636.png) </center>

 
<h1 id="modulos" >Detalhamento dos Módulos</h1>
  Podemos definir mais detalhes sobre os módulos da arquitetura do _KoobI_ :
<h1 id="implant" >Diagrama de Implantação</h1>
  Quisque id diam vel quam. Vulputate odio ut enim blandit volutpat maecenas volutpat blandit aliquam. Ac feugiat sed lectus vestibulum mattis ullamcorper velit. Et malesuada fames ac turpis egestas sed. Diam in arcu cursus euismod quis viverra nibh. Felis eget nunc lobortis mattis aliquam faucibus purus in massa. Vitae tempus quam pellentesque nec nam aliquam sem.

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