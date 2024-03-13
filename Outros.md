**Outros**

[Site de exemplo de Json](https://support.oneskyapp.com/hc/en-us/articles/208047697-JSON-sample-files) <br>
[Como criar e configurar um ambiente Cloud MongoDB | Meetup SaveinCloud](https://www.youtube.com/watch?v=oBEhDRzSaf0) <br>
[Como criar conexão com o MongoDb Atlas ?](https://www.youtube.com/watch?v=A8Pk-lkwgaw) <br>
[Deletar Itens duplicados](https://stackoverflow.com/questions/14184099/fastest-way-to-remove-duplicate-documents-in-mongodb) <br>
[Saber tamanho da Base de Dados e das Collections](https://eduardolegatti.blogspot.com/2019/02/obtendo-o-tamanho-dos-bancos-de-dados-e.html) - [[TOP]] <br>

Exibir no cmd informações do banco banco conectado. <br>

crie um arquivo chamado  .mongoshrc.js, no home do  usuário atual <br>

Adicione o seguinte código ao arquivo:

Obs: remova os pontos de marcação <br>

- prompt = () => { <br>

  - let returnString = ""; 
  - const dbName = db.getName();
  - const isEnterprise = db.serverBuildInfo().modules.includes("enterprise");
  - const mongoURL = db.getMongo()._uri.includes("mongodb.net");
  - const nonAtlasEnterprise = isEnterprise && !mongoURL;
  - const usingAtlas = mongoURL && isEnterprise;
  - const readPref = db.getMongo().getReadPrefMode();
  - const isLocalHost = /localhost|127\.0\.0\.1/.test(db.getMongo()._uri);
  - const currentUser = db.runCommand({ connectionStatus: 1 }).authInfo.authenticatedUsers[0]?.user;

 -  if (usingAtlas) {
  -   returnString += `Atlas || ${dbName} || ${currentUser} || ${readPref} || =>`
 -  } else if (isLocalHost) {
  -   returnString += `${nonAtlasEnterprise ? "Enterprise || localhost" : "localhost" } || ${dbName} || ${readPref} || =>`
 -  } else if (nonAtlasEnterprise) {
  -   returnString += `Enterprise || ${dbName} || ${currentUser} || ${readPref} || =>`
 -  } else {
   -  returnString += `${dbName} || ${readPref} || =>`
-   }

  - return returnString;

- };
