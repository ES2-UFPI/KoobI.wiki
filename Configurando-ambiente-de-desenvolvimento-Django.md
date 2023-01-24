# Instalando Python

Django é um framework web Python e, portanto, requer que o Python esteja instalado em seu computador. Enquanto escrevo isso, o Python 3.5 é a versão mais recente.

Para instalar o Python em sua máquina, visite https://python.org/downloads/. O site exibirá um botão para baixar a versão mais recente do Python. Baixe o executável do instalador e execute-o. 

**Marque a caixa ao lado de Add Python 3.5 to PATH e clique em Install Now.**

Depois de instalado, abra o **cmd** e verifique se a versão do Python é igual à versão instalada executando:

`python --version`

## Sobre o pip

**Pip** é o gerenciador de pacotes para Python. Ele facilita muito a instalação e desinstalação de pacotes Python, como o Django. No restante da instalação, usaremos o pip para instalar os pacotes Python a partir da linha de comando.

Para instalar o "pip" em sua máquina, visite https://pip.pypa.io/en/latest/installing/ e siga as instruções usando get-pip.py para instalar.

## Instalando a IDE PyCharm

PyCharm é a principal IDE para desenvolvimento de aplicações Python do mercado. Desenvolvido pela Jetbrains, o PyCharm é multi-plataforma e possui as versões Professional e Community.
Acesse https://www.jetbrains.com/pycharm/ e siga o padrão (next > next > finish) para instalar.

[Primeiro Programa utilizando o PyCharm](https://youtu.be/ud-RYdyEPUU)

## Instalando virtualenv e virtualenvwrapper

Um problema muito comum é quando precisamos usar diferentes versões da mesma biblioteca em diferentes projetos Python. A forma mais correta de resolver esse problema é criar um ambiente virtual para cada projeto.

Basicamente, o ambiente virtual empacota todas as dependências exigidas pelo projeto e as armazena em um diretório, o que significa que nenhum pacote é instalado diretamente no sistema operacional. Assim, cada projeto pode ter seu próprio ambiente e, assim, versões específicas de bibliotecas.

Para instalar o virtualenv, primeiramente você precisa ter o **pip** instalado. Em seguida, abra o **cmd** e digite:

`pip install virtualenvwrapper-win`

Então crie um ambiente virtual para seu projeto:

`mkvirtualenv meuprojeto`

O ambiente virtual será ativado automaticamente e você irá ver “(meuprojeto)” próximo ao “prompt” na linha de comando que indica isso. Se você iniciar uma nova linha de comando, você irá precisar ativar o ambiente novamente usando:

`workon meuprojeto`

## Instalando o Framework Django

O Django pode ser facilmente instalado dentro de seu ambiente virtual usando o **pip**.

Na linha de comando, assegure-se que seu ambiente virtual esteja ativo, e execute o seguinte comando:

`pip install django`

Espere a instalação terminar e pronto!! Você já está com todas as ferramentas instaladas no computador e pronto para desenvolver seu projeto utilizando o framework Django.


