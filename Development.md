Commands to use in the plugin root directory:

- `./docker/start.sh` to start in normal mode (1 Redis instance)
- `./docker/start.sh replication` to start in replication mode (1 master, 3 slaves)
- `./docker/start.sh sentinel` to start in sentinel mode (3 sentinels, 1 master, 5 slaves)
- `./docker/start.sh sharding` to start in sharding mode (3 Redis instances)
- `./docker/start.sh cluster` to start in cluster mode (3 Redis instances)
- `./docker/start.sh down` to stop (add `-v` to start clean next time)
- `docker-compose exec wordpress bash` to enter the WordPress container
 
After the webserver on the `wordpress` container started the WordPress installation will be exposed on port 80. Login is `wordpress` `wordpress`