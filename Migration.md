# Migration from Original get5-web(and get5-web-go =< v0.1.2)

There's different between original get5-web and get5-web-go.  
So if you're using original get5-web database,you may need to migrate it.  
Database should be still compatible with original get5-web.  
compiled migration file is [here](https://github.com/FlowingSPDG/get5-web-go/releases/tag/v0.1.2-migration).  

## Preparation
If you gonna migrate from original get5-web database, you'll need to execute preparation before start migration.  
**This step is not required if you gonna create new database from empty MySQL database.**  
- go to [migration/migrate_from_original](https://github.com/FlowingSPDG/get5-web-go/tree/master/migration/migrate_from_original) folder. Execute `migrate`(or ``go run main.go``) binary with following args :
  - -db - Database name. e.g. `"get5"`
  - -host - Database host destination. e.g. `"localhost"`.
  - -port - Database password `3306` by default.
  - -user Database user name e.g. `"get5_user"`.
  - -password - Database user password e.g. `"MyGet5Password"`.
- Example: `./migrate -db get5 -host localhost -port 3306 -user get5_user -password MyGet5Password`  

## Migration
**This step is required for all users!**  
This will Add/Modiby Database tables to support new incoming features in get5-web-go.
- goto [migration/migrate](https://github.com/FlowingSPDG/get5-web-go/tree/master/migration/migrate) folder. Execute `migrate`(or ``go run main.go``) binary with following args :
  - -direction - `"up"` or `"down"`. in this case, chose `"up"` or leave it by default value `"up"`.
  - -db - Database name. e.g. `"get5"`
  - -host - Database host destination. e.g. `"localhost"`.
  - -port - Database password `3306` by default.
  - -user Database user name e.g. `"get5_user"`.
  - -password - Database user password e.g. `"MyGet5Password"`.
- Example: `./migrate -direction up -db get5 -host localhost -port 3306 -user get5_user -password MyGet5Password`