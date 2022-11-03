**Index**

[Doc Index](https://www.mongodb.com/docs/manual/indexes/) <br>

[Índices no MongoDB](https://www.youtube.com/watch?v=0ht9g3XExTQ) <br>
[Operador $text](https://www.udemy.com/course/mongodb-do-basico-ao-avancado-c-mongoose-e-projetos/learn/lecture/26517446#questions) - [[ Usado para realizar pesquisa usando index]] <br>
[MongoDB Indexes - The Recipe behind Fast Query - How to Create Indexes and the B-Tree Data Structure](https://www.youtube.com/watch?v=IHQeDEn38BQ) <br>
[MongoDB Indexing ](https://www.youtube.com/watch?v=EtL_DSeWW8Y&list=PLWkguCWKqN9Pokkb0tDgwYxo2vNuc8iFT) <br>
[Curso MongoDB - Índices](https://www.youtube.com/watch?v=K2Ib9DM-5qg) <br>

**Outros**

[???]() <br>
[???]() <br>

**Comandos**

Usando o banco [[ inspectionData ]] e colletion [[ inspections ]] <br.
Criar um index  padrão <br>

Criando um index no campo [[ certificate_number ]] <br>
[[ db.inspection.createIndex({ certificate_number: 1}) ]] <br>

Criando um Index em documentos [[ Embedded ]] <br>
Aqui criamos um index no campo [[ City ]] que estar embedado no doc address ]] <br>
db.inspection.createIndex({ "address.city": 1}); <br>

Exibir todos os Index existentes de uma collection <br>
db.inspection.getIndexes() <br>

Exibir todos os Index existentes de uma base de dados <br>

    db.getCollectionNames().forEach(function(collection) { <br>

    indexes = db[collection].getIndexes()  <br>
    print("Indices de " + collection + ":");  <br>
    printjson(indexes) <br>

    }); <br>


