**Troubleshooting**

[Doc MongoDB log](https://www.mongodb.com/docs/manual/reference/log-messages/) <br>
[Doc Log Messages](https://www.mongodb.com/docs/manual/reference/log-messages/) <br>
[Doc Error Codes](https://www.mongodb.com/docs/manual/reference/error-codes/) <br>
[Doc Diagnostic Commands]() - [[TOP]] <br>

**Logs**

[Como analisar e monitorar logs do MongoDB?](https://www.scaler.com/topics/mongodb-log/) <br>
[How to Analyze MongoDB Logs for Troubleshooting](https://www.loggly.com/use-cases/how-to-analyze-mongodb-logs-for-troubleshooting/) <br>

[How to Read MongoDB Log Error Messages](https://kb.objectrocket.com/mongo-db/how-to-read-mongodb-log-error-messages-430) <br>
[Decoding the MongoDB Error Logs](https://severalnines.com/blog/decoding-mongodb-error-logs/) <br>

**Outros**

- Local do Log de erros do Linux: <br>
/var/log/syslog <br>

- Local do Log de erros do MongoDB: <br>
/var/log/mongodb

- Exibir as 5 ultimas linhas do log de erros do mongodb <br>
Após o número após o n determina a quantidade de linha que você pode vizualizar <br>
tail -n 5 /var/log/mongodb/mongod.log

- Exibir as mensagens de log no formato .Json: <br>
tail -n 5 /var/log/mongodb/mongod.log | jq

- Exibir as mensagens de log formatadas e limitando a quantidade <br>
 de linhas/erros que será exibido. troque -1 pelo numero de linhas que deseja que seja retornado <br>
cat mongod.log | tail -1 | jq