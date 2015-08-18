To configure your Momentumjs application, edit the `momentum.json` file at the root path of your application. 

__Note:__ The `momentum.json` is due to security reasons only server side available via `Momentum.config`.

### `version`
```json
{
	"version": "0.0.17"
}
```
The Momentumjs version your application should run.

### `database`

```json
{
	"database": {
  		"driver": "RethinkDriver",
  		"user": "exampleUser",
  		"password": "examplePassword",
  		"port": "3000"
	}
}
```

`database.driver` - Database driver for your application. (currently only the `RethinkDriver` for Rethinkdb is available)

`database.tableName`- Database table

`database.user`- Database user

`database.password` - Database password

`database.port` - Port the database is listening

### `http`

```json
{
	"http": {
		"port": 8000,
		"staticFolder": ["css", "vendor"]
	}
}
```

`http.port` - Port the web server will be bound

`http.staticFolder` - An array of custom folders we should server static files from
