# **Preparação do ambiente**

Nosso primeiro passo será preparar nosso ambiente de desenvolvimento, isto é, a instalação do Python e Django. Os passos que precisamos adotar podem variar de plataforma para plataforma. Por isso veremos cada uma delas antes.

Vamos utilizar a versão 3.x do Python. No Ubuntu 14.04 o Python 3.4 já vem instalado nativamente. Ou  você pode fazer o download. Recomenda-se a versão 3.5. Dependendo da sua plataforma, alguns cuidados precisam ser tomados:

## Instalação no Windows

É muito importante utilizar a versão 3.6 do Python ou superior a ela. Essas versões já vêm com o instalador de pacotes do Python (pip) instalado por padrão. Para instalar o Python no Windows siga um dos links abaixo:

    Windows 32bits

    Windows 64bits

Durante o assistente de instalação do Python, pode deixar marcada a opção Install for all Users e confirmar a pasta padrão C:\Python36\. No entanto, não deixe de marcar a opção Add python.exe to Path, selecionando Will be installed on local hard drive:

## **Instalação do Python no Windows**

Quando a instalação terminar, abra o terminal e digite o comando python --version, que exibirá a versão do Python instalada em sua máquina. Caso o comando não seja encontrado, verifique os passos da instalação e tente novamente.


## **Instalação no Linux (Ubuntu)**

Quase todas as distribuições Linux vêm com o Python instalado por padrão, porém pode acontecer do pip (instalador de pacotes do Python) não estar instalado, o que pode ser facilmente resolvido através do apt-get:

`sudo apt-get install python-pip`

## **Instalando o Django**

Para instalar o Django usaremos o pip. O pip é a ferramenta de instalação de pacotes do Python. Com ele, podemos baixar diretamente da web pacotes com as mais diversas funcionalidades, através da sintaxe pip install nome_do_pacote==versao. Em nosso caso, estamos interessados no Django. Para instalar o Django na versão 1.7.4 digite no terminal:

`pip install django==1.7.4`

> ATENÇÃO: dependendo da sua máquina pode ser necessário permissão de administrador. Se você usa Windows, caso o comando django-admin.py não funcione, você pode usar o executável exclusivo dessa plataforma. Basta trocar de django-admin.py para django-admin