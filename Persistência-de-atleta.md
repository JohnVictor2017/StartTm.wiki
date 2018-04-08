# Primeiros passos com persistência

Até agora criamos nosso projeto startTm, que possui a aplicação atleta. Aprendemos como o Django estrutura o projeto e aplicações, inclusive aprendemos a criar páginas dinâmicas através de variáveis de templates, exibindo os dados de atleta a partir de seus IDs. O problema é que estes atleta estão fixos em nossa função de view. Imagine adicionar um if para cada pessoa cadastrado em nosso sistema? Se tivéssemos um milhão de atleta? Numa aplicação típica eles viriam de um banco de dados.

Paradigma Orientado a Objetos x Relacional
Como se não bastasse já termos que conhecer Python e Django, precisaremos ainda conhecer a sintaxe SQL (Structured Query Language) utilizada por banco de dados relacionais para criar tabelas e consultas, inclusive precisamos aprender como nossa aplicação se comunicará com o banco. Resumindo: precisamos trabalhar com dois paradigmas diferentes: o do mundo orientado a objetos e o do mundo relacional.

A vida do desenvolvedor idealmente seria menos complicada se pudéssemos nos preocupar apenas com um desses paradigmas, não acha? Preferencialmente o orientado a objetos, já que Django usa Python e esta linguagem suporta recursos deste paradigma. E se eu te dissesse que isso é possível com Django? Curioso em saber como? Antes de esclarecer este mistério, vamos revisar nosso modelo pessoa.

## Revisando nosso modelo pessoa

Vamos abrir o arquivo starttm/atleta/models.py e refletir um pouco sobre sua estrutura:

` startTm/atleta/models.py`

`from django.db import models`

`class pessoa(object):`
    `def __init__(self, nome='', email='', telefone= '', nome_empresa=''):`
        `self.nome = nome`
        `self.email = email`
        `self.telefone = telefone`
        `self.nome_empresa = nome_empresa`

## Definindo o esquema do banco através do nosso modelo pessoa

Nosso modelo pessoa possui quatro atributos: nome, email, telefone e nome_empresa. Podemos criar a partir desse modelo quantos objetos quisermos e cada um terá suas próprias características, mas uma coisa é certa: quando o servidor for parado, perderemos todos os atleta criados e teremos que cadastrar todos novamente. Já vimos que a solução mora na utilização de um banco de dados para armazenar esses atleta. Porém, algumas perguntas precisam ser respondidas:

1) Qual será o nome da tabela utilizada?

2) Quais serão os nomes dos campos?

3) Quais serão os tipos dos campos?

4) Como leremos, gravaremos e apagaremos atleta?

5) Como nos conectaremos no banco de dados?

A boa notícia é que o Django já tem uma resposta convencionada para todas essas perguntas. Para termos acesso a elas, precisamos fazer com que nosso modelo pessoa herde de models.Model, do módulo django.db. Vamos alterar nosso arquivo startTm/atleta/models.py:

`startTm/atleta/models.py`

`from django.db import models`

`class pessoa(models.Model):`
    `def __init__(self, nome='', email='', telefone= '', nome_empresa=''):`
        `self.nome = nome`
        `self.email = email`
        `self.telefone = telefone`
        `self.nome_empresa = nome_empresa`

Ganhamos um bônus ao herdamos de models.Model: não precisamos do construtor __init__. Vamos removê-lo:

` startTm/atleta/models.py`

`from django.db import models`

`class pessoa(models.Model):`
_Mas espere um pouco, onde ficam nossos atributos? Vamos declará-los diretamente no modelo:_

` startTm/atleta/models.py`

`from django.db import models`

`class pessoa(models.Model):`

    `nome `
    `email `
    `telefone `
    `nome_empresa`

Bem mais enxuto e por incrível que pareça já respondemos à algumas das perguntas sobre persistência que fizemos.

Por convenção, o Django criará uma tabela em nosso banco de dados que possui o mesmo nome do modelo, em nosso caso, pessoa. Além disso, para cada atributo do nosso modelo ele criará uma coluna de mesmo nome na tabela. E tudo isso sem um código SQL! Mas e os tipos dos campos? Sabemos que no mundo relacional colunas possuem tipos e tamanhos, qual convenção o Django utilizará? Bem, aqui é um caso em que o desenvolvedor precisa intervir e dar uma pista para Django de como esses atributos devem ser criados, tudo através do objeto models.

 startTm/atleta/models.py

from django.db import models

class pessoa(models.Model):

    nome = models.CharField(max_length=255, null=False)
    email 
    telefone 
    nome_empresa
Bom, nosso atributo nome será um campo caracter no banco de dados com tamanho 255 e não poderá ser nulo, porque não faz sentido termos um pessoa sem nome, correto? Repare que o atributo nome recebe o retorno da função models.CharField. Existem outras funções como models.BooleanField, models.DateField, models.DecimalField e por aí vai. O que nome está realmente guardando é um CharField com algumas propriedades que serão utilizados pelo Django no momento de criação do campo, inclusive para validação. Não se preocupe, num primeiro momento pode parecer estranho o atributo nome guardar um objeto que nem uma string é, mas confie no Django.

Agora, podemos fazer a mesma coisa para os demais atributos:

 `startTm/atleta/models.py`

`from django.db import models`

`class pessoa(models.Model):`

    `nome = models.CharField(max_length=255, null=False)`
    `email = models.CharField(max_length=255, null=False)     `
    `telefone = models.CharField(max_length=15, null=False)`
    `nome_empresa = models.CharField(max_length=255, null=False)`

Será que isso é suficiente? Quase!

## Gerando esquema do banco
Nossa modelo pessoa na verdade não é o responsável pela criação do banco de dados da aplicação. Ele serve apenas como fonte de informação para que o Django crie um esquema do banco de dados. Um esquema nada mais é do que um arquivo SQL, que contém a estrutura de como deve ser o banco, suas tabelas, colunas, etc. Outro ponto importante é que este processo de geração de esquema não é automático e precisa da nossa intervenção.

Criamos esquemas baseados em nossas modelos através do comando makemigrations, que deve ser executado dentro da pasta raiz starttm:

`python manage.py makemigrations`
`Migrations for 'atleta':`
  `0001_initial.py:`
    `- Create model pessoa`

O comando makemigrations é a forma utilizada pelo Django para propagar as mudanças em nosso modelo no esquema do banco de dados. Por exemplo, se adicionarmos mais um atributo em nosso modelo, precisaremos executar novamente o comando makemigrations para que um novo esquema seja criado contendo o novo campo. Esses esquemas ficam armazenados na pasta starttm/atleta/migrations. Porém, o esquema ainda não é aplicado no banco nesta etapa.

## Gerando banco a partir de esquema
Agora, com o esquema do banco criado, podemos aplicá-lo em nosso banco starttm/db.sqlite3 através do comando:

`python manage.py migrate`

`Operations to perform:`
  `Apply all migrations: admin, contenttypes, atleta, auth, sessions`
`Running migrations:`
  `Applying atleta.0001_initial... OK`

O comando migrate é o responsável em efetivar as alterações geradas pelo makemigrations. Ele utiliza os esquemas da pasta startTm/atleta/migrations para então aplicar as modificações no banco startTm/db.sqlite3.

Prontinho! Temos o banco de dados criado, porém vazio! Precisamos persistir alguns atleta para que possamos buscá-los em nossa função de view exibir, declarada em starttm/atleta/views.py, no lugar de retornarmos atleta fixos. Para isso, utilizaremos o shell do Django, já que ainda não temos uma tela de cadastro pronta.

## Salvando atleta
Agora vamos abrir o console do Django, que nos permitirá instanciar um pessoa e testar a persistência:

`python manage.py shell`
Com o console do Django aberto, precisamos importar nosso modelo pessoa:

`>>> from atleta.models import pessoa`

Agora, já podemos instanciar um pessoa:

`>>> pessoa = pessoa(nome='John', email='John@John.com', telefone='n/a', nome_empresa='Alura')`
`>>> pessoa.save()`

Espere um pouco, de onde veio esse método save? Como nosso modelo pessoa herda de models.Model, ele ganhou esse e outros métodos focados em persistência.

Por exemplo, se quisermos buscar no banco o pessoa que acabamos de gravar? Como ele foi nosso primeiro pessoa gravado, temos certeza que ele ganhou automaticamente um ID. O Django criou essa coluna automaticamente para nós e o SQLite à incrementará a cada nova pessoa incluído:

`>>> pessoa_encontrado = Pessoa.objects.get(id=1)`

Repare que agora chamamos um método diretamente no modelo pessoa e não na instância de um pessoa. Faz todo sentido, imagine se tivéssemos que criar uma pessoa qualquer para depois buscarmos pessoas, estranho não? É através de Pessoa.objects.get que podemos obter uma pessoa através do seu ID.

Agora, podemos alterar o nome do pessoa:

`>>> pessoa_encontrado.nome = 'John Alterado'`

E chamamos novamente o método save:

`>>> pessoa_encontrado.save()`

Será que alterou? Nada mais justo do que buscar novamente por esta pessoa:

`>>> pessoa_encontrado = pessoa.objects.get(id=1)`
`>>> pessoa_encontrado.nome`
`'John Alterado'`


` startTm/atleta/views.py `

 `código anterior omitido`

`def exibir(request, pessoa_id):`
    `# precisa agora buscar do banco`
    `return render(request, 'atleta.html', { "pessoa" : pessoa})`
`Por fim, vamos pedir diretamente ao nosso modelo que busque o pessoa com o pessoa_id que estamos recebendo via requisição:`

 `startTm/atleta/views.py `

 `código anterior omitido`

`def exibir(request, pessoa_id):`

    `pessoa= pessoa.objects.get(id=pessoa_id)`
    `return render(request, 'atleta.html', { "pessoa" : pessoa})`

Será que funciona? Só testando para sabermos. Vamos acessar o endereço http://localhost:8000/atleta/1:


