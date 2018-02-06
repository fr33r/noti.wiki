## Up and Running

So you wanna send notifications, do ya? I think we know a service.

### Build and Run

`noti` is built and packaged using `Apache Maven`. Once you have `Maven` is installed, start by changing into the project root directory (the folder with `pom.xml`) and go ahead and run this command:

```bash
mvn package
```

Fire it up with:

```bash
java -jar target/noti-1.0.0-SNAPSHOT.jar server ./src/main/java/configuration/configuration.yml
``` 

### Docker

An alternative to building, packaging, and running `noti` on your machine, there is a Docker container available 🎉! However, `noti` must communicate with it's database using environment variables for configuration. There are two ways to set this up:

Using MySQL Docker Container:
```bash
TBD
```

Using MySQL Installation:
```bash
TBD
```

### Docker Compose

TBD

### Environment Variables

`noti` is configured to substitute several (potentially sensitive) values in `configuration.yml` using environment variables. Below are the environment variables that must be set to get `noti` up and running:

| Variable Name   	    | Value Description                                                                  |
|---	                    |---                                                                                 |
| `$DB_NAME`  	            | The database name that `noti` interacts with.                                      |
| `$DB_HOST`  	            | The host of the database server that `noti` connected to.                          |
| `$DB_PORT`  	            | The port on the database server that receives connections from `noti`.             |
| `$DB_USER`  	            | The username of the database user `noti` connects as.                              |
| `$DB_PASSWORD`  	    | The secret password `noti` must know to connect to the database server.            |
| `$SMS_ACCOUNT_SID`  	    | The identifier of the account that `noti` uses with the 3rd party SMS service.     |
| `$SMS_ACCOUNT_AUTH_TOKEN` | The auth token required for `noti` to interact with the 3rd party SMS service.     |

### Metrics

TBD