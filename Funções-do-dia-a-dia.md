**Funções do dia a dia**

_Apagar todos os bancos Exceto ['admin', 'config', 'local']_

Mongo().getDBNames().forEach(function(db) { <br>
    if(['admin', 'config', 'local'].indexOf(db) < 0){ <br>
        Mongo().getDB(db).dropDatabase(); <br>
    } <br>
 }); <br>