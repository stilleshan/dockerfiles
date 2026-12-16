# silo

GitHub [stilleshan/dockerfiles](https://github.com/stilleshan/dockerfiles)  
Docker [stilleshan/silo](https://hub.docker.com/r/stilleshan/silo)
> *docker image support for X86 and ARM*

## 简介
基于 [pgsty/silo](https://github.com/pgsty/silo) 项目的 docker 镜像.
SILO 是 MinIO 的社区维护分支, 兼容 S3 API, 保留 Web Console.

## 使用
参照示例, 挂载数据目录.
```shell
docker run -d \
    --name silo \
    --restart unless-stopped \
    -p 9000:9000 \
    -p 9001:9001 \
    -e MINIO_ROOT_USER=admin \
    -e MINIO_ROOT_PASSWORD=password \
    -v /data/path:/data \
    stilleshan/silo server /data --console-address ":9001"
```

或使用 docker-compose.yml 部署.
