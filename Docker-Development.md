Using Docker you can simulate any supported Redis environments.

## Requirements
* [Docker](https://www.docker.com/get-started)
* Port 80 available to expose the WordPress installation

## First Startup
As Docker needs to download all container images and build them accordingly, the initial startup might take some time.

After the WordPress container is ready and running it will take some seconds to finish its startup so be patient when trying to reach the WordPress installation on port 80.

## Command Reference for start.sh:
Usage `./docker/start.sh [tags] [type] [docker-params]`

This bash script is designed to help you to simulate all supported Redis environments. It will setup all necessary containers for a specific configuration and configure the plugin using a PHP auto-prepend-file defining connection parameter constants.

Starts 3 Docker containers 1 MariaDB, 1 WordPress and X Redis instances. Only the WordPress container will be exposed to your [localhost on port 80](http://localhost:80). The WordPress credentials will be set to `wordpress`:`wordpress`.

[More information about the connection modes](Replication-&-Clustering)

### Flags:
* `-c|--client` Defines the client to use

### Default usage: `start.sh`
_(type alias`-`, `simple`, `default`, `start`)_

Will start a single Redis container to simulate the simplest mode of operation.

Default client if no `-c|--client` flag is given: `phpredis`

### Replication-Mode: `start.sh replication`
_(type alias: `repl`)_

Starts 4 Redis containers - 1 master and 3 slaves in replication mode.

Default client if no `-c|--client` flag is given: `phpredis`

### Seninel-Mode: `start.sh sentinel`
_(type alias: `sent`)_

Starts 3 sentinel instances and 6 normal Redis containers: 1 master and 5 slaves (replication mode).

Default client if no `-c|--client` flag is given: `predis`

### Sharding-Mode: `start.sh shard`
_(type alias: `sharding`)_

Start in sharding mode (3 Redis instances)

Default client if no `-c|--client` flag is given: `predis`

### Cluster-Mode: `start.sh cluster`
_(type alias: `clustering`)_

Start in cluster mode (3 Redis instances)

Default client if no `-c|--client` flag is given: `predis`

### Stopping: `start.sh down`
_(type alias: `down`)_

Stop all containers (add `-v` to delete all persistent data and start clean next time)

Resets the client to `phpredis` if no `-c|--client` flag is given.

## Mounting Points
The whole plugin folder will be mounted to `/` in the WordPress container so you can change the code on the fly. Keep in mind that changes to `object-cache.php` will only be applied to the plugin itself. In this case you need to disable the caching and activate it again to refresh WordPress' copy of that file.

## Auto-Prepend-File `/docker/apf.php`
The auto-prepend-file will be located under `/docker/apf.php` and is created using `/docker/apf-template.php`. You may adjust your connection parameters using that file. Keep in mind that `start.sh` will replace all items that are necessary to connect to the specified environment on consecutive execution.

## Other useful commands
- `docker-compose exec wordpress bash` to enter the WordPress container's bash shell
- `docker-compose exec redis-master redis-cli` open Redis-CLI on the master instance
- `docker-compose exec --index=2 redis-slave redis-cli` open Redis-CLI on the second Redis slave instance
- `docker-compose exec --index=1 redis-sentinel redis-cli -p 26379` open Redis-CLI on the first Redis sentinel instance
