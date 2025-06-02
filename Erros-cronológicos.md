**Erros cronológicos**

[Mudar o local de armazenamento do MongoD](https://stackoverflow.com/questions/31657010/how-to-set-default-dbpath-for-mongodb-in-windows-7) <br>
[Mongod Service start exits with code 100](https://stackoverflow.com/questions/45691032/mongod-service-start-exits-with-code-100) <br>
[Failed with result 'exit-code'](https://stackoverflow.com/questions/37565758/mongodb-not-working-on-ubuntu-mongod-service-failed-with-result-exit-code)
[failed with result exit-code](https://stackoverflow.com/questions/60309575/mongodb-service-failed-with-result-exit-code) - Option II <br>
[Error: couldn’t connect to server 127.0.0.1:27017](https://www.mongodb.com/community/forums/t/error-couldnt-connect-to-server-127-0-0-1-27017/705) - [[TOP]]<br>
[Failed to unlink socket file","attr":{"path":"/tmp/mongodb-27017.sock","error":"Permission denied"}}](https://stackoverflow.com/questions/71400834/failed-to-unlink-socket-file-mongodb) <br>
[Mongodb (code=exited, status=14) failed but not any clear errors](https://stackoverflow.com/questions/64608581/mongodb-code-exited-status-14-failed-but-not-any-clear-errors) - [[Mongo 8]] <br>

================================================================================ <br>

[MongoNetworkError: connect ECONNREFUSED 127.0.0.1:27017
](https://serverspace.us/support/help/how-to-solve-mongodb-error-connect-econnrefused/) <br>

Execute os comandos abaixo: <br>

chown -R mongod:mongod /var/lib/mongo/ <br>
chown mongod:mongod /tmp/mongodb-27017.sock <br>
systemctl restart mongod <br>

================================================================================ <br>