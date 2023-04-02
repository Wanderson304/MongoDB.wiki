**Comandos do dia a dia**

Obs:<br>

- As palavras entre colchetes devem ser substituídas pelas informações do seu sistema.<br>
- Os colchetes não fazem parte do código.<br>
- Os -- (Os traços iniciais não fazem parte do código)<br>

Exibir ajuda sobre os comandos Shell do MongoDB <br>
-- db.help() <br>

Selecionar uma base de dados da instância<br>
-- Use [Nome_da_base]

Exibir os bancos de Dados da instância<br>
-- show dbs;

Exibir informações do banco em que estar logado
-- db.status()   [[Precisa estar com um banco selecionado

Exibir informações sobre um banco de Dados<br>
-- É necessário selecionar a base com o comando Use [Nome_da_base]<br>
-- db.stats();<br>

Exibir informações detalhas sobre o schema de banco de dados e sua coleção<br>
-- É necessário selecionar a base com o comando Use [Nome_da_base]<br>
-- db.[loja].[produtos].stats();<br>

Exibir as coleções de uma banco de dados<br>
-- show collections<br>

Exibir o conteúdo de uma coleção<br>
-- db.[nome_da_coleção].find()

Exibir informações sobre o mongoDB instalado <br>
-- db.serverBuildInfo() <br>

Exibir versão do MongoDB instalado <br>
-- mongod --version <br> [[Executar fora do Shell]] <br>
[[ou]] <br>
-- db.version() [[Executar dentro do Shell]] <br>

Exibir versão do MongoDB Shell instlado <br>
-- mongo --version  <br>



