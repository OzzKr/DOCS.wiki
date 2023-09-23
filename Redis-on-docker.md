# Redis on docker

[ref redis docs](<https://redis.io/docs/getting-started/install-stack/docker/>)

To start a Redis Stack container using the redis-stack image, run the following command in your terminal:

redis/redis-stack

Run Redis Stack on Docker

```bash
docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest
```

Connect with redis-cli

```bash
docker exec -it redis-stack redis-cli
```