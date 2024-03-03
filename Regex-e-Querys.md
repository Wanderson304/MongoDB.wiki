**Regex**

[Regex MongoDB](https://docs.mongodb.com/manual/reference/operator/query/regex/) <br>
[Doc de consultas](https://www.mongodb.com/docs/manual/tutorial/query-documents/) <br>

Associado a [Operadores](https://github.com/Wanderson304/MongoDB/wiki/Operadores) <br>
Associado a [Aggregation Framework](https://github.com/Wanderson304/MongoDB/wiki/1.8-Aggregation-Framework) <br>

**Outros**

[Consultas com filtros em MongoDB - Curso - Aula Grátis #20](https://www.youtube.com/watch?v=60ZOCmvj4uk&list=PLsGmTzb4NxK1XnKoB3lWkBsm5-Mfp-vbb&index=6) <br>
[Consultas MongoDB](http://leandroflora-001-site2.htempurl.com/2019/01/26/consultas-mongodb/) <br>
[#12 - Consultar Documento no MongoDB](https://felipetoscano.com.br/consultar-documento-no-mongodb/) <br>
[MongoDB - Documento de consulta](https://www.tutorialspoint.com/mongodb/mongodb_query_document.htm) <br>
[MongoDB: Realizando Consultas](https://www.devmedia.com.br/mongodb-realizando-consultas/27791) <br>
[CONSULTAS AVANÇADAS COM MONGODB](https://bognarjunior.wordpress.com/2015/05/18/consultas-avancadas-com-mongodb/) <br>
[Recurso de consulta --Eval](https://pt.stackoverflow.com/questions/333057/criar-base-de-dados-e-usu%C3%A1rio-mongodb-via-shell) - [[TOP]]<br>

**Outros**

**_Select_**

_Os comandos abaixo usam a base de dados books e a collection books <br>

Selecionar livors que tem mais que 500 Páginas <br>
[[ db.books.find({ pageCount: {$gt: 500}}).count(); ]]

Contar quantos livors tem mais que 500 Páginas <br>
[[ db.books.find({ pageCount: {$gt: 500}}).count(); ]]

Contar quantos itens tem em uma tabela (Conta as linhas) <br>
[[ db.books.find().count(); ]]

Selecionar todos os livros que tem mais que 300 Pgs e que é da categoria Microsoft (Usando AND) <br>
[[ db.books.find({ pageCount: {$gt: 300}, categories: "Microsoft"}); ]]

Selecionar todos os livros que sejam do autor "Bret Updegraff" ou que sejam da categoria "Mobile" (Usando OR)<br> 
[[ db.books.find({ $or: [{authors: "Bret Updegraff"}, {categories: "Mobile"}]}); ]]

_Exemplos com o banco Restalrants _<br>

Encontrar um restaurantes onde a nota é igual a 5 <br>
[[ db.restaurantes.findOne({ rating: { $eq: 5 }}) ]]

Encontrar um restaurantes onde a nota é > 5 ou = 5 <br>
[[ db.restaurantes.findOne({ rating: { $gte: 5 }}) ]] 

Selecionar onde o type_of_food seja igual a "Breakfast" e rating >= 3 [[ Usando AND ]] 
db.restaurants.find({ type_of_food: "Breakfast", rating: { $gte: 3}}).pretty()

Conta a quantidade de rating que é <  2 <br>
[[ db.restaurants.find({rating: { $lt: 2}}).count() ]] 

Conta a quantidade de rating que é < ou =   2 <br>
[[ db.restaurants.find({rating: { $lte: 2}}).count() ]]

Selecionar os type_of_food (Tipos de comida) que seja um dos: "Pizza" ou "China" [[ Usando IN ]]<br>
Exibir qualquer um ou todos os itens que estiver na lista
[[ db.restaurants.find({ type_of_food: { $in: ["Pizza", "Chinese"]}}).pretty(); ]]

Selecionar um itens que o [[rating]] é diferente de 5 <br>
[[ db.restaurants.findOne({ rating: { $ne: 5}}); ]]

Selecionar todos os itens que o [[rating]] é diferente de 5 <br>
Excluí da consulta todos os [[ rating ]] que é igual a 5 <br>
[[ db.restaurants.find({ rating: { $ne: 5}}); ]]

Selecionar todos os itens que o [[ type_of_food ]] é diferente de [[ Chinese ]] <br>
Excluí da consulta todos os [[type_of_food ]] que é igual a Chines <br>
[[ db.restaurants.find({ type_of_food: { $ne: "Chinese"}}); ]]

Selecionar todos os itens onde existe o campo [[ high_score ]]<br>
Pode ser aplicando por Ex: se esite campo [[ Número, Nome, Idade, Idioma Etc ... ]] <br>
[[ db.restaurants.find({high_score: {$exists: true}}); ]]

Usar o operador $text para realizar pesquisa em umcampo especifico - [[ Usando LIKE ]]<br>

 1º - Cria-se um index em um campo especifico. No examplo abaixo vamos criar no campo [[ name ]] de cada documento <br> 

 [[ db.restaurants.createIndex( {  name: "text" } ); ]]

 Em seguida pode usar o idex criado para realizar uma pesquisa no campo nome:

 [[ db.restaurants.find({ $text: {$search: "pizza"}}); ]]

 [Para mais detalhes sobre $text clique AQUI](https://www.mongodb.com/docs/manual/reference/operator/query/text/) <br>

**_Select avançado - consultas embedded_** - [Saiba mais AQUI](https://www.udemy.com/course/mongodb-do-basico-ao-avancado-c-mongoose-e-projetos/learn/lecture/26560514?start=15#questions) <br>

_Aqui usamos a collection pessoas da base masterselect_

Selecionar todas as pessoas onde a cor dos olhos é igual a [[ "castanhos" ]] <br>
[[ db.pessoas.find({ "caracteristicas.cor_dos_olhos": "castanhos" }); ]] 

Selecionar todas as pessoas onde a idade é maior que 20 <br>
[[ db.pessoas.find({ "caracteristicas.idade":{$gt: 20}}); ]] 

Selecionar todas as pessoas onde a idade é maior ou igual a 20 <br>
[[ db.pessoas.find({ "caracteristicas.idade":{$gte: 20}}); ]]

Selecionar todas as pessoas onde a idade é menor que 28 <br>
[[ db.pessoas.find({ "caracteristicas.idade":{$lt: 25}}); ]]  

Selecionar todas as pessoas onde a cor dos olhos seja [[Verde]] ou [[Azuis" ou o quanto correpodenrem aos critérios dentro das chaves <br>
Caso não tenha a cor [[ Azuis ]] ele vai retornar [[ Verdes ]] ou vice e versa. Caso não atenda nenhum dos critérios então nada será retornado. Aqui temos o resultado positivo se pelo menos um dos critérios for atendido - [[ Usando IN ]]<br>
[[ db.pessoas.find({ "caracteristicas.cor_dos_olhos":{$in:["Verde","Verdes", "Azuis"]}}).pretty() ]]

Selecionar todas as pessoas onde o peso seja [[ 80jk ]]  ou [[ 92kg ]] e a idade maior que 20 <br>
Aqui temos o resultado positivo somente se os dois criterios forem atendindos - [[ Usando AND]]<br>
[[ db.pessoas.find({ "caracteristicas.peso":{$in:["80kg", "92kg"]}, "caracteristicas.idade" : { $gt: 20}}) ]] 

Selecionar um Intem especifico dentro de um Array <br>

_Usando a colletion alunos_

Selecionar todos os alunos que a nota em Matemática é igual a 6 <br>
[[ db.alunos.find({matematica: 6}); ]] 

Selecionar todos os alunos que 6, 8 ou ambos - [[ Usando IN ]]<br>
[[ db.alunos.find({matematica: {$in: [6,8]}}); ]]

Selecionar um array com os itens exato ou seja selecionar o Array onde as 4 notas seja 8, 8, 9, 7. Todos os critérios dentro do array devem ser correspondidos, caso contrario nada será retornado <br>
[[ db.alunos.find({ matematica: [8, 8, 9, 7] }) ]]

Selecionar um array com os itens parciais, ou seja buscar um array que contenha [[ 8 ]] e [[ 7 ]] <br>
Aqui a ordem dos itens não importa <br>
[[ db.alunos.find({ matematica: { $all: [8, 7]}}); ]]

COnsultas pelo tamanho do Array. Encontrar Array pela quantidade de elementos <br>
Selecionar todos os Arrays que tem 4 itens <br>
[[ db.alunos.find({ matematica: { $size: 4}}); ]]

COnsultas pelo tamanho do Array. Encontrar Array pela quantidade de elementos <br>
Selecionar todos os Arrays que tem 2 itens <br>
[[ db.alunos.find({ matematica: { $size: 2}}); ]] 

selecionar documento onde a materia de quimica tenha duas notas <br>
[[ db.alunos.find( {quimica: {$size: 2}} ) ]] 

_Usando a colletion produtos_

Selecionar array de documentos. O resultado será positivo somente se todos os itens da consulta forem encontrados <br>
[[ db.produtos.find({ "variacoes" : { cor:  "Azul", "tamanho" : "M", "qtd" : 25 }}).pretty() ]]

Operadores com array de documentos <br>
Selecionar quais itens tem a quantidade maior que 30 <br>
[[ db.produtos.find({"variacoes.qtd" : { $gt: 30}}) ]]

Selecionar quais item a cor é [[ Azul ]] <br>
[[ db.produtos.find({"variacoes.cor" : "Azul"}) ]] 

Usando $elemMatch para realizar buscas customizadas. na consultas abaixo usamos dois argumentos: <br>
[[ tamanho: {$gt: 40} ]] e [[ cor: "Azul" ]] porém podemos adicionais mais argumentos, isso faz com que  <br>
a consulta seja mais personalizada. <br>
[[ db.produtos.find({ variacoes: { $elemMatch: { tamanho: {$gt: 40}, cor: "Azul" }}}).pretty() ]] <br>

Outro exemplo usando $elemMatch: <br>
db.produtos.find({ variacoes: { $elemMatch: { tamanho: {$lt: 38}, qtd: {$gt: 30} }}})

Filtrando campos de embedded. Determinar quais campos a consulta vai retornar [[ Consultando um documento dentro de outro documento ]]  <br>

Exemplo de um Documento pessoal <br>

 "_id" : ObjectId("6337b4ca2d7ac0717a1ebc19"), <br>
  ........"nome" : "Carla", <br>
  ........"caracteristicas" : { <br>
  .............."peso" : "72kg", <br>
  .............."alttura" : "1.72m", <br>
  .............."cor_dos_olhos" : "castanhos", <br>
  .............."idade" : 19 <br>

Retornando apenas o campo [[ nome ]] e [[ idade ]] de todos os documentos. A idade de dentro do subdocumento [[ caracteristicas ]] é retornada <br>
devido ao filtro feiro no comando [[ "caracteristicas.idade" ]]. Isso pode ser feitos para os demais campos do documento <br>
[[ db.pessoas.find({}, { nome: 1, "caracteristicas.idade": 1 }) ]]

Retornando apenas o campo [[ nome ]], [[ idade ]] e [[ peso ]] <br>
[[ db.pessoas.find({}, { nome: 1, "caracteristicas.idade": 1, "caracteristicas.peso": 1 }) ]] <br>

Removendo _id do retorno da consulta <br>

Na consulta abaixo o _id: não será retorno pois estar desligado  no comando [[ _id: 0 ]] <br>
db.pessoas.find({}, {_id: 0, nome: 1, idade: 1}) <br>

Retornar todos os campos, menos o _id: <br>
[[ db.pessoas({}, {_id: 0}) ]] <br>

Removendo campos específicos <br>

Na consulta abaixo os campos [[ altura e cor_dos_olhos ]] não serão retornados, pois o retorno <br>
desses campos estão desligados nos comandos: [[ altura:0 e  cor_dos_olhos:0 ]] <br>
No 1º par de chaves entende que todos os campos devem ser retornados na consulta, no segundo par de chaves excluí os campos que <br>
não devem ser retornados na consulta. A ação pode ser aplicada em um ou vários campos <br>
[[ db.pessoas.find({}, {altura: 0, "caracteristicas.cor_dos_olhos": 0 }) ]]<br>

**_Update_**

Atualizar o número de pages do livro onde o id é igual a 314, para 1000 Pgs. (Usando Update) <br>
[[ db.books.updateOne({_id: 314}, { $set: { pageCount: 1000 }}); ]]

Atualizar o titulo do livro com _id 20, para "Meu primeiro update" <br>
[[ db.books.updateOne({_id: 20}, { $set: { title: "Meu primeiro update" }}); ]] 

Atualizar todos os livros da categoria Java, para o status "UNPUBLISHED". Atualizar vários itens <br>
[[ db.books.updateMany({ categories: "Java" }, { $set: { status: "UNPUBLISHED" }}); ]]

Adiconar o campo downloads em todos os documentos onde o author é igual a "Vikram Goval" <br>
[[ db.books.updateMany({ authors: "Vikram Goyal"}, { $set: { downloads: 1000 }}); ]]

Adicionar a todos os livros o campo "bestseller: true", onde o livro tem mais de 500 Pgs <br>
[[ db.books.updateMany({ pageCount: {$gt: 500}}, { $set: { bestseller: true }}); ]]

Substituir todos os campo do item com id=20, por novos dados (faz o replace)<br>
[[  db.books.replaceOne({ _id: 120 }, { foi: "Substituido"}); ]]

Inserir/atualizar um dado em um array dentro de um documento. O comando abaixo inserir PHP dentro do array categories, do documento onde o _id = 201 [Saiba mais](https://www.udemy.com/course/mongodb-do-basico-ao-avancado-c-mongoose-e-projetos/learn/lecture/26467308#questions) <br>
[[  db.books.updateOne({_id: 201}, { $push: { categories: "PHP"}}); ]] 

Inserir/atualizar o campo atualizado:true, em todos os documentos da coleção (Usando UPDATE sem WHERE) <br>
Se não realizar o filtro no primeiro par de chaves significa que tudoque estar dentro do segundo par de chaves <br>
vai ser inserido em todos os documentos da collection <br>
[[ db.books.updateMany({}, { $set: {atualizado: true } }); ]]

_Usando a collection alunos_ <br>

Atualizando todos os documentos onde a matéria seja química <br>
[[ db.alunos.updateMany( {}, {$set: {quimica: [1, 2, 3, 4]}} ) ]] <br>

Atualizandoa materia de quimica onde o aluno é [[ Josias ]] <br>
Caso o campo [[ Quimica não exista ]] ele será criado <br>
[[ db.alunos.insertOne( {nome: 'Josias', quimica: [1, 20} ) ]] <br>

Inserir a Flag ?? nos documentos onde a a Materia de quimica tenha apenas duas Notas <br>
[[ db.alunos.update( {quimica: {$size: 2}}, {$set: {falta_provas:true}}) ]]

_Usando a collection blog_ 

Atualizar / adicionar 2 ao total do [[ postCount ]] que já existe. Esse tipo de atualização pode aumenta ou diminuir usando [[ + ]] ou [[ - ] <br>
[[ db.blog.update({ author: "Matheus Battisti" }, { $inc: { postCount: 2 } }) ]] <br>

Atualizar / diminuir 2 ao total do [[ postCount ]] que já existe. Esse tipo de atualização pode diminuir  ou aumenta  usando [[ + ]] ou [[ - ] <br>
[[ db.blog.update({ author: "Matheus Battisti" }, { $inc: { postCount: -2 } }) ]] <br>

Atualizar / zerar um ou mais campos de [[ um ]] documento. Aqui o campo [[ postCount ]] do author [[ Maicon Santos ]] será zerado <br>
[[ db.blog.updateOne( { author: "Maicon Santos"}, { $min: { postCount: 0} }); ]] <br>

Atualizar / zerar um ou mais campos de [[ todos ]] os documento. Aqui o campo [[ postCount ]] do author [[ Maicon Santos ]] será zerado <br>
[[ db.blog.updateMany( {}, { $min: { postCount: 0} }); ]] <br>

Atualizando / definindo um ou mais campos de [[ um ]] documento. Aqui definimos o valor de [[ 250 ]] para o campo [[ maxPosts ]] <br>
[[ db.blog.updateOne({ author: "Matheus Battisti"}, {$max: { maxPosts: 250 }}); ]] <br>

Atualizando / definindo um ou mais campos de [[ todos ]] os documento. Aqui definimos o valor de [[ 250 ]] para o campo [[ maxPosts ]] em todos os <br>  
documentos da collection [[ blog ]] <br>
[[ db.blog.updateMany({}, {$max: { maxPosts: 250 }}); ]] <br>

Atualizar / Renomear o nome de um campo em [[ um ]] documento. O campo [[ author ]] será alterado para   <br>
[[ author_fullname ]] no documento onde o [[ author ]] é igual a [[ Matheus Battisti ]] <br>
[[ db.blog.updateOne({author: "Matheus Battisti"}, { $rename: { author: "author_teste" }}) ; ]] <br>

Atualizar / Renomear o nome de um campo em todos os documentos. O campo [[ author ]] será alterado para   <br>
[[ author_fullname ]] em todos os documentos da collection<br>
[[ db.blog.updateMany({}, { $rename: { author: "author_fullname" }}) ; ]] <br>

Atualizar / Remover um campo em todos os documentos. O campo [[ active ]] será removido de todos os documentos da collection<br>
[[  db.blog.updateMany({}, {$unset: { active: "" }}) ]] <br>

Atualizar / Remover um campo de um documento. O campo [[ active ]] será removido do documento onde  o [[ author ]] é igual a [[ Matheus Battisti ]] <br>
[[  db.blog.updateOne({author_fullname: "Matheus Battisti"}, {$unset: { active: "" }}) ]] <br>

Atualizar um documento apenas com um item que não existe, caso ja exista o item, ele não será alterado <br>
Abaixo estamos isnerindo 2 itens [[ PHP ]] e [[ Vue ]] porém apenas [[ Vue ]] será adicionado pois [[ PHP ]] ja existe no documento <br>
Essa ação vale para qualquer item que já exista dentro do documento <br>
[[ db.blog.updateOne({ author_fullname: "Matheus Battisti"}, { $addToSet: { categories: { $each: ["PHP", "Vue"]}} }); ]]  <br>

Outro exemplo porém inserindo um item. [[ JAVA ]] será adicionado pois não existe no documento <br>
[[ db.blog.updateOne({ author_fullname: "Matheus Battisti"}, { $addToSet: { categories: { $each: ["JAVA"]}} }); ]]  <br>

Remover itens de um [[ array ]] <br>

Remover o primeiro item do array [[ categories ]] <br>

Esse remove sempre o 1º item do array, cuidado !
[[ db.blog.updateOne({ author_fullname: "Matheus Battisti" }, { $pop: { categories: -1 }}) ]]

Remover o último item do array [[ categories ]] <br>
[[ db.blog.updateOne({ author_fullname: "Matheus Battisti" }, { $pop: { categories: 1 }}) ]]

Remover o vários itens do array [[ categories ]] onde o [[ author_fullname ]] é igual a [[ Matheus Battisti ]]  <br><br>
[[ db.blog.updateOne({ author_fullname: "Matheus Battisti" }, { $pullAll: { categories: ["Linux","Docker"]}}) ]]

Adicionando itens em um [[ array ]] <br>

Inserir um item na lista do [[ array ]] [[ categories ]] <br>
db.blog.updateOne({ author_fullname: "Matheus Battisti"}, { $push: {categories: "Linux"}}) <br>

Inserir vários itens na lista do [[ array ]] [[ categories ]] onde o [[ author_fullname ]] é igual a [[ Matheus Battisti ]]  <br>
db.blog.updateMany({ author_fullname: "Matheus Battisti"}, { $push: {categories: { $each: ["Linux", "Windows", "Mac"] }}}) <br>

Inserirndo vários itens em todos os documdntos da collections [[ blog ]] <br>
db.blog.updateMany({}, { $push: {categories: { $each: ["HTML", "CSS"] }}}) <br>

**_Delete_**

[Deletar Itens duplicados](https://stackoverflow.com/questions/14184099/fastest-way-to-remove-duplicate-documents-in-mongodb) <br>
[Remover um objecto dentro de um array mongodb](https://pt.stackoverflow.com/questions/227585/remover-um-objecto-dentro-de-um-array-mongodb) <br>

Deletar/excluir um item usando o id <br>
[[ db.books.deleteOne({_id: 20}); ]]

Deletar/excluir vários itens. Deletar todos os itens que pertence a categoria Java <br>
[[ db.books.deleteMany({categories: "Java"}); ]]

Deletar/excluir todos os itens de uma collection <br>
[[ db.books.deleteMany({}); ]]

**Outros**

[Encontrando dados entre duas datas usando uma consulta nos gráficos do MongoDB](https://www.mongodb.com/community/forums/t/finding-data-between-two-dates-by-using-a-query-in-mongodb-charts/102506) <br>
[$elemMatch (query)](https://www.mongodb.com/docs/manual/reference/operator/query/elemMatch/) - Consultas com vários parametros <br>



