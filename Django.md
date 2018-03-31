# **Bem-vindo ao Django**

##  **Introdução**

O Django é um framework voltado para Web feito totalmente em Python e inspirado na produtividade do Ruby on Rails. Com Django, conseguimos fazer aplicações web rapidamente. Então, já posso sair desenvolvendo uma aplicação Web com Django já que sei Python? Quase isso! O Django, sendo um framework, possui seu modus operandi, isto é, precisamos entender sua estrutura e como tudo se encaixa para então criarmos nossas aplicações.

No lugar de explicarmos cada detalhe do Django de uma vez só, vamos gradativamente construindo nossa aplicação connectedin, um protótipo de uma rede social. Não faremos uma rede social completa, mas lidar com as questões que envolvem as funcionalidades listadas são suficientes para entendermos como o Django funciona.

As instruções de como instalar o Python e o Django em sua plataforma preferida encontram-se no primeiro exercício deste capítulo, não se preocupe. Utilizaremos a versão 1.7.4. É muito importante que você utilize esta versão, pois todo código deste treinamento foi homologado para esta versão.

Com o Python e o Django devidamente instalados, podemos criar um novo projeto.

## **Criando um projeto**

A instalação do Django disponibiliza o arquivo django-admin.py no path (caminho) do sistema operacional. Ele recebe uma série de parâmetros, mas o que nos interessa agora é o startproject, que serve para criarmos um novo projeto.

Um novo projeto do Django nada mais é do que um diretório que contém uma estrutura padronizada pelo Django e arquivos de infraestrutura para subirmos a aplicação. Em nosso caso, nosso projeto se chamará connectedin:

`django-admin.py startproject startTm`

O próximo passo é entrar dentro do diretório do projeto startTm e preparar o banco de dados SQLite, que já vem com o Django:

`cd startTM`

`python manage.py migrate`

O manage.py é um script para gerenciar a aplicação com Django, que deve ser executado através do interpretador python dentro da pasta do projeto.

O comando migrate prepara a aplicação para trabalhar com SQLite, o banco de dados padrão do Django. Ele criará o arquivo startTm/db.sqlite3, que representa nosso banco.

## **Colocando o projeto no ar**

Agora que já temos nosso projeto criado e devidamente preparado, podemos subir nossa aplicação usando novamente o script manage.py. Ele recebe como parâmetro runserver, que sobe efetivamente nossa aplicação:

`python manage.py runserver`

Pronto, neste momento temos um servidor web rodando e podemos acessá-lo através da URL:

http://localhost:8000

Receberemos como resultado a página padrão do Django com a mensagem:

`"It worked!`
`Congratulations on your first Django-powered page.`

`Of course, you haven't actually done any work yet. Next, start your first app by running python manage.py startapp [app_label].`
`You're seeing this message because you have DEBUG = True in your Django settings file and you haven't configured any URLs. Get to work!"`

Quando criamos o projeto startTm no Django não significa que já temos uma aplicação! Na verdade, podemos ter mais de uma aplicação por projeto. Uma aplicação no Django é uma forma de dividir a responsabilidade dentro do projeto, ou seja, é um módulo que confina dentro dele determinada responsabilidade. Criamos uma aplicação através do comando python manage.py startapp perfis. Repare que o último parâmetro é o nome da nossa aplicação, no caso perfis. Esta aplicação será um subdiretório dentro da pasta do projeto startTm:

atenção! deve ser executado dentro da pasta raiz startTM

`python manage.py startapp atleta`

Legal, criamos uma nova aplicação dentro do nosso projeto, mas isso ainda não é suficiente.


## **Registrando a aplicação no projeto**

Precisamos tornar nosso projeto ciente da aplicação que acabamos de criar, registrando-a no arquivo startTm/startTm/settings.py. Vamos encontrar a declaração da tupla INSTALLED_APPS e adicionar a aplicação atleta como último elemento (cuidado: não esqueça as aspas simples):


`INSTALLED_APPS = (`
    `'django.contrib.admin',`
    `'django.contrib.auth',`
    `'django.contrib.contenttypes',`
    `'django.contrib.sessions',`
    `'django.contrib.messages',`
    `'django.contrib.staticfiles',`
    `'atleta'`
`)`
